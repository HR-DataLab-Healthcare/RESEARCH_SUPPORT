# Langflow Docker Update Protocol — Deploying the Latest Version

This protocol describes the steps required to safely rebuild and update the Langflow container, while preserving the PostgreSQL database and all persistent data.

**Applies to:** `~/LANGFLOW` deployment (Traefik + Langflow + Postgres via `docker-compose.yaml`), FQDN `nseresearch.analysisnsedata.src.surf-hosted.nl`

**Current approach (as of August 2026):** custom Dockerfile built on `python:3.12-slim`, NOT on `langflowai/langflow:latest`. See "Why we stopped using langflowai/langflow:latest" below for the reason.

## Prerequisites

- SSH access to `nseresearch` host
- Working directory: `~/LANGFLOW`
- Docker and Docker Compose installed and running

## Important: How to Reach Langflow

The `langflow` service has **no published host port**. Access always goes through Traefik on the FQDN defined in `.env` (`MYFQDN`), never through `localhost:7860` on the host.

```bash
grep MYFQDN .env
curl -skL https://<value-of-MYFQDN>/api/v1/version; echo
```

## The Verified, Working Dockerfile

```dockerfile
# Custom Langflow image built on Python 3.12 instead of langflowai/langflow:latest.
#
# WHY: as of Langflow 1.10+, the official langflowai/langflow:latest image runs
# on Python 3.14. spaCy 3.8.15 has no published wheels for Python 3.14 (cp314) —
# only cp310 through cp313 are available on PyPI. Installing spaCy therefore
# fails inside the official image with:
#   "No solution found... spacy==3.8.15 has no wheels with a matching Python ABI tag"
#
# This Dockerfile installs Langflow itself via pip on top of a Debian-based
# Python 3.12 image, which is within spaCy's supported range, and avoids the
# RHEL/UBI microdnf workaround entirely since python:3.12-slim is Debian-based.

FROM python:3.12-slim

USER root

# System dependencies for Docling (OpenCV/PDF rendering deps) and ffmpeg for video input.
# Debian-based image, so apt-get works normally (no microdnf/static-binary workaround needed).
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libgl1 \
    libglib2.0-0 \
    ffmpeg \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --upgrade pip uv

# Core Langflow install
RUN uv pip install --system langflow==1.11.4

# PostgreSQL drivers — not bundled by default when installing langflow via pip.
# Langflow uses BOTH:
#   - psycopg2 (sync)  -> for the startup version-check (check_postgresql_version_sync)
#   - psycopg (async)  -> for the actual async database engine (create_async_engine)
# Missing either one causes a ModuleNotFoundError at startup.
RUN uv pip install --system psycopg2-binary
RUN uv pip install --system "psycopg[binary]"

# MySQL driver extra used by this deployment
RUN uv pip install --system pymysql

# Docling extras
RUN uv pip install --system 'langflow[docling]' lfx-docling

# spaCy + Dutch model — pinned versions matching the verified local Windows environment
RUN uv pip install --system spacy==3.8.15
RUN python -m spacy download nl_core_news_sm

# Additional pinned dependencies used by the standalone survey flow,
# kept in sync with the verified local package list.
RUN uv pip install --system \
    pandas==2.3.3 \
    openpyxl==3.1.5 \
    SQLAlchemy==2.0.52 \
    openai==2.54.0 \
    python-dotenv==1.2.3

# Switch back to a non-root user for runtime, matching langflowai images (uid 1000)
RUN useradd -m -u 1000 langflow || true
USER 1000

EXPOSE 7860

CMD ["langflow", "run", "--host", "0.0.0.0", "--port", "7860"]
```

This Dockerfile has been built, deployed, and confirmed working end-to-end: container starts healthy, database connects, spaCy loads `nl_core_news_sm` correctly, and flows run successfully through Traefik on the production FQDN.

## Update Steps

**Step 1 — Back up the database:**

```bash
cd ~/LANGFLOW
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
ls -la langflow_backup_*.sql
```

Run this **before** `docker compose down`, since it requires the `db` container running.

**Step 2 — Stop containers:**

```bash
docker compose down
```

Preserves named volumes (`langflow_data`, `postgres_data`) and bind mounts. Never add `-v`.

**Step 3 — Rebuild with a forced pull of the base image:**

```bash
docker compose build --pull
```

`--pull` here refreshes `python:3.12-slim` to its latest patch, not `langflowai/langflow:latest` (which this Dockerfile no longer uses as a base).

**Step 4 — Start services:**

```bash
docker compose up -d
```

**Step 5 — Verify database connection succeeded** (this is the step most likely to fail after any dependency change):

```bash
docker compose logs --tail=80 langflow
```

Look for `✓ Connecting Database...` — if you see `✗` followed by `ModuleNotFoundError`, a required driver is missing (see Troubleshooting below).

**Step 6 — Verify spaCy and the Dutch model:**

```bash
docker compose exec langflow python -c "import spacy; nlp = spacy.load('nl_core_news_sm'); print('spaCy OK:', spacy.__version__, '| model:', nlp.meta['version'])"
```

**Step 7 — Verify version and reachability:**

```bash
curl -skL https://$(grep MYFQDN .env | cut -d= -f2)/api/v1/version; echo
```

**Step 8 — Sanity-check the UI:** log in through the browser, confirm flows load, and run a flow that actually exercises the NER component to confirm spaCy works inside the running application, not just at the Python import level.

## Full Command Sequence

```bash
cd ~/LANGFLOW
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
ls -la langflow_backup_*.sql
docker compose down
docker compose build --pull
docker compose up -d
docker compose logs --tail=80 langflow
docker compose exec langflow python -c "import spacy; nlp = spacy.load('nl_core_news_sm'); print('OK:', nlp.meta['version'])"
curl -skL https://$(grep MYFQDN .env | cut -d= -f2)/api/v1/version; echo
```

## Notes

- **Data safety:** `postgres_data`, `langflow_data`, `chroma_data`, and `langflow_cache` are all preserved across rebuilds as long as `docker compose down -v` is never used.
- **Version pinning:** `langflow==1.11.4` is explicitly pinned in the Dockerfile. To update Langflow itself, bump this version number deliberately — this setup no longer auto-tracks `latest`.
- **Rollback:** restore the database with:
  ```bash
  cat langflow_backup_YYYYMMDD_HHMM.sql | docker compose exec -T db psql -U langflow -d langflow
  ```

---

## Why We Stopped Using `langflowai/langflow:latest`

As of Langflow 1.10 (June 2026), the official Docker image moved to **Python 3.14** as its runtime. spaCy's latest release (3.8.15) only ships wheels for Python 3.10–3.13 (`cp310`–`cp313`) — there is no `cp314` wheel on PyPI. Attempting `uv pip install spacy==3.8.15` inside the official image fails with:

```
No solution found when resolving dependencies:
  Because spacy==3.8.15 has no wheels with a matching Python ABI tag (e.g., `cp314`)...
```

This is a hard blocker, not a configuration mistake — there is currently no version of spaCy that supports Python 3.14. The only practical fix is to stop using the official image as a base and install Langflow via `pip`/`uv` on top of an older, spaCy-compatible Python version instead (`python:3.12-slim`).

### Trade-offs of this approach

- **Lost:** the `langflowai/langflow:latest` image no longer auto-updates Langflow; version is now explicitly pinned via `langflow==1.11.4` in the Dockerfile.
- **Gained:** full compatibility with spaCy and the Dutch NER model; also incidentally resolves the RHEL/UBI `microdnf`/static-ffmpeg workarounds from the previous Dockerfile, since `python:3.12-slim` is Debian-based and `apt-get`/`ffmpeg` work normally.
- **New maintenance burden:** installing Langflow via pip instead of using the pre-built image means several dependencies that used to be bundled implicitly must now be added explicitly (see below). More may surface as additional flow components are used.

### Hidden dependencies discovered so far when installing Langflow via pip

The official Docker image bundles these implicitly; a plain `pip install langflow` does not:

| Package | Why it's needed | Symptom if missing |
|---|---|---|
| `psycopg2-binary` | Sync Postgres driver, used by Langflow's startup version-check (`check_postgresql_version_sync`) | `ModuleNotFoundError: No module named 'psycopg2'` during `✗ Connecting Database...` |
| `psycopg[binary]` | Async Postgres driver, used by the actual SQLAlchemy async engine (`create_async_engine`) at runtime | `ModuleNotFoundError: No module named 'psycopg'`, container exits with code 3 and restarts in a loop |

> ⚠️ If more `ModuleNotFoundError` failures appear after future rebuilds (e.g. for Redis, a specific vector store, or another optional integration used by a flow), the fix follows the same pattern: identify the missing import from the traceback, install it explicitly via `uv pip install --system <package>`, rebuild.

## Troubleshooting: `AttributeError: module 'langflow' has no attribute '__version__'`

Recent Langflow releases dropped the top-level `__version__` attribute. Use `importlib.metadata.version('langflow')` or `curl .../api/v1/version` instead of `langflow.__version__`.

## Troubleshooting: No response from `curl http://localhost:7860/...`

The `langflow` service has no `ports:` entry — only Traefik publishes `80`/`443`/`8080` to the host. Always test through the Traefik-routed FQDN, or run curl inside the container.

## Troubleshooting: `307` / `403` on API endpoints — this is normal

Endpoints like `/api/v1/folders/` redirect (`307`) without a trailing slash, and correctly return `403 Forbidden` for unauthenticated requests. Both confirm the API and auth layer are functioning, not signs of a broken deployment. Use `curl -L` to follow redirects.

## Troubleshooting: `ValueError: Fernet key must be 32 url-safe base64-encoded bytes`

`LANGFLOW_SECRET_KEY` must be a real Fernet key, not a placeholder string. Generate one with:

```bash
docker compose exec langflow python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Set it in `docker-compose.yaml` — remove any old placeholder line entirely, don't leave two `LANGFLOW_SECRET_KEY` entries in the same `environment:` list. After rotating the key, existing JWT sessions will fail with `InvalidSignatureError` until users log in again — this is expected security behavior, not a bug.

## Troubleshooting: "Bad Gateway" from Traefik

This means Traefik cannot reach the `langflow` container — check `docker compose logs langflow` for the real underlying error (most likely a missing Python dependency after a Dockerfile change, as documented above), not a Traefik configuration issue. Also confirm the container's `CMD` explicitly binds to the port Traefik expects:

```dockerfile
CMD ["langflow", "run", "--host", "0.0.0.0", "--port", "7860"]
```

---

# Appendix A: Loading Credentials Without a Local `.env` File

The standalone survey flow (`standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json`) includes a `LoadEnvConfiguration` component that reads settings directly from a `.env` file on the Langflow host filesystem via `dotenv_values()`. As an alternative that avoids managing a plaintext file on the VM, sensitive values (Azure/WILLMA API keys) can instead be stored in Langflow's own **Global Variables**, encrypted with `LANGFLOW_SECRET_KEY`.

## Steps

1. In the Langflow UI, go to **Settings → Global Variables**.
2. Click **Add New** and create one variable per credential, e.g. `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `WILLMA_API_KEY`, etc. Set **Type** to **Credential** so the value is masked.
3. Open the flow, select the `ConfigureAzureLLM` component, expand **Advanced**, and for each secret field (`Azure OpenAI API Key`, `WILLMA API Key`, etc.) click the linking icon next to the field and select the matching Global Variable instead of typing a value directly.
4. Keep the `LoadEnvConfiguration` component only for non-sensitive path settings (`DATASETPATH`, `EXCELOPENANSWERSDBPATH`) — these can remain in a plain `.env` file since they contain no secrets. Component logic uses `self.field or settings.get(...)`, so a Global-Variable-linked field always takes precedence over the `.env` fallback.
5. Save and test with a question that triggers the LLM summary step (not a deterministic route), and confirm via **Diagnostics** output that the LLM call succeeds.

This requires a valid `LANGFLOW_SECRET_KEY` (see Fernet key troubleshooting above) since Global Variables of type Credential are Fernet-encrypted in the Postgres database.

---

# Appendix B: What Needs to Be Installed (Standalone Flow)

Standalone installation checklist for `standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json` outside the main `~/LANGFLOW` deployment.

## B.1 Common Requirements

- Langflow 1.11.4, Python 3.12 (not 3.14 — see spaCy compatibility note above)
- `pandas==2.3.3`, `openpyxl==3.1.5`, `SQLAlchemy==2.0.52`
- `spacy==3.8.15` with Dutch model `nl_core_news_sm==3.8.0`
- `openai==2.54.0`, `python-dotenv==1.2.3`
- `psycopg2-binary` and `psycopg[binary]` if using PostgreSQL as the Langflow backend database
- An Excel workbook containing the survey data
- A writable directory for the SQLite database, cache metadata, and lock files
- Credentials for Azure OpenAI or WILLMA SURF AI-Hub, via `.env` or Global Variables (see Appendix A)

## B.2 Native Windows 11 Installation

```powershell
py -3.12 -m venv venv
venv\Scripts\Activate
pip install --upgrade pip setuptools wheel
pip install langflow==1.11.4
pip install pandas==2.3.3 openpyxl==3.1.5 SQLAlchemy==2.0.52
pip install spacy==3.8.15
python -m spacy download nl_core_news_sm
pip install openai==2.54.0 python-dotenv==1.2.3
```

Create working directories and `.env` as needed, then launch:

```powershell
langflow run
```

## B.3 Docker on Ubuntu 24.04 VM

Use the same verified Dockerfile documented above (Python 3.12 base). Install Docker Engine per standard instructions, then:

```bash
docker build --pull -t langflow-standalone:1.11.4 .
docker run -d \
  --name langflow-standalone \
  -p 7860:7860 \
  --env-file .env \
  -v $(pwd)/data:/app/langflow \
  langflow-standalone:1.11.4
```

## B.4 Verification Checklist

- [ ] Python 3.12 active (not 3.14)
- [ ] Langflow 1.11.4 installed (verify via `importlib.metadata.version('langflow')` or `/api/v1/version`)
- [ ] `psycopg2-binary` and `psycopg[binary]` installed if using Postgres
- [ ] `spacy==3.8.15` installed with `nl_core_news_sm==3.8.0` model downloaded and loadable
- [ ] `pandas==2.3.3`, `openpyxl==3.1.5`, `SQLAlchemy==2.0.52`, `openai==2.54.0`, `python-dotenv==1.2.3` installed
- [ ] `LANGFLOW_SECRET_KEY` is a valid, generated Fernet key
- [ ] Excel workbook accessible; writable directory available for SQLite/cache
- [ ] Credentials available via `.env` or Global Variables
- [ ] Flow JSON imported with no missing-component errors
- [ ] Login, flow loading, and flow execution (including the NER step) all confirmed working in the browser UI
