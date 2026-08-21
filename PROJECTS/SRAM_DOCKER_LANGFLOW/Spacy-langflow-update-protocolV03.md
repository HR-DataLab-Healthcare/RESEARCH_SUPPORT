# Langflow Docker Update Protocol — Deploying the Latest Version

This protocol describes the steps required to safely rebuild and update the Langflow container, while preserving the PostgreSQL database and all persistent data.

**Applies to:** `~/LANGFLOW` deployment (Traefik + Langflow + Postgres via `docker-compose.yaml`), FQDN `nseresearch.analysisnsedata.src.surf-hosted.nl`

**Current approach (as of August 2026):** custom Dockerfile built on `python:3.12-slim`, NOT on `langflowai/langflow:latest`. See "Why we stopped using langflowai/langflow:latest" below for the reason.

> **Note on tooling:** always use `docker compose` (space, Compose V2, built into the Docker CLI) — never `docker-compose` (hyphen, the deprecated, unmaintained Compose V1 standalone tool). All commands in this protocol use the space form.

## Prerequisites

- SSH access to `nseresearch` host
- Working directory: `~/LANGFLOW`
- Docker and Docker Compose V2 installed and running (verify with `docker compose version`)

## Important: How to Reach Langflow

The `langflow` service has **no published host port**. Access always goes through Traefik on the FQDN defined in `.env` (`MYFQDN`), never through `localhost:7860` on the host.

```bash
grep MYFQDN .env
curl -skL https://<value-of-MYFQDN>/api/v1/version; echo
```

## The Verified, Working `docker-compose.yaml`

```yaml
services:
  traefik:
    image: traefik:v2.11
    container_name: traefik
    dns:
      - 8.8.8.8
    restart: unless-stopped
    command:
      - --api.dashboard=true
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --entrypoints.web.http.redirections.entryPoint.to=websecure
      - --entrypoints.web.http.redirections.entryPoint.scheme=https
      - --certificatesresolvers.le.acme.httpchallenge=true
      - --certificatesresolvers.le.acme.httpchallenge.entrypoint=web
      - --certificatesresolvers.le.acme.storage=/letsencrypt/acme.json
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./acme.json:/letsencrypt/acme.json

  langflow:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: langflow
    restart: unless-stopped
    environment:
      - LANGFLOW_DATABASE_URL=postgresql://langflow:langflow@db:5432/langflow
      - LANGFLOW_AUTO_LOGIN=false
      - LANGFLOW_NEW_USER_SIGNUP=true
      # ADD FERNET KEY
      # ===> docker compose exec langflow python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
      - LANGFLOW_SECRET_KEY=GrSI-MTpCJwuSinrGgdvnSJKeTB3x05neLOq91xb5xA=
      - LANGFLOW_LANGFLOW_USER_DEFAULT=false
      - LANGFLOW_CACHE_DIR=/app/langflow/cache
      - DO_NOT_TRACK=true
      # ADD THESE TWO LINES:
      - LANGFLOW_SUPERUSER=admin
      - LANGFLOW_SUPERUSER_PASSWORD=b854406c-3d71-4222-9c9a-09aa3e217c52
    volumes:
      - langflow_data:/app/langflow
      - ./langflow_cache:/app/langflow/cache
      - ./chroma_data:/app/chroma_data
      - ./.env:/app/langflow/.env:ro
    user: root
    depends_on:
      db:
        condition: service_healthy
    labels:
      - traefik.enable=true
      - traefik.http.routers.langflow.rule=Host(`${MYFQDN}`)
      - traefik.http.routers.langflow.entrypoints=websecure
      - traefik.http.routers.langflow.tls.certresolver=le
      - traefik.http.services.langflow.loadbalancer.server.port=7860
      - traefik.docker.network=langflow_default

  db:
    image: postgres:16
    container_name: langflow_db
    restart: unless-stopped
    environment:
      POSTGRES_DB: langflow
      POSTGRES_USER: langflow
      POSTGRES_PASSWORD: langflow
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U langflow"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  langflow_data:
  postgres_data:
```

**Notable points about this file:**

- `langflow` runs with `user: root` at runtime. This **overrides** the `USER 1000` instruction near the end of the Dockerfile — the container actually runs as root in production, regardless of what the Dockerfile sets. Keep this in mind for file-permission troubleshooting and for where root-only config files (e.g. `rclone.conf` under `/root/.config`) need to live.
- `./.env:/app/langflow/.env:ro` is **already mounted** into the container, read-only, at `/app/langflow/.env`. Any component reading `.env` via `dotenv_values()` (see Appendix A.2) must use the in-container path `/app/langflow/.env` as its `env_path` value — not a host path like `~/LANGFLOW/.env`. This mount is not something that still needs to be added; it is already active.
- There is **no `WILLMA_API_KEY` / `AZURE_OPENAI_API_KEY` (etc.) entry** under `langflow`'s `environment:` block, and none is needed for the `.env`-file approach — those credentials are read directly out of the mounted `.env` file by `dotenv_values()` inside the component, not injected as OS environment variables by Compose. Only add such entries under `environment:` if you deliberately switch to reading credentials via `os.getenv(...)` instead of `dotenv_values()`.
- `depends_on: db: condition: service_healthy` means `langflow` will not start until Postgres reports healthy via its `pg_isready` healthcheck — a slow-starting `db` container is not a bug, `langflow` is correctly waiting for it.
- The Postgres credentials (`langflow`/`langflow`) and the `LANGFLOW_SUPERUSER_PASSWORD` are stored in plaintext in this file. Since this file is checked into the working directory (not `.gitignore`d in the example), treat repository access to `~/LANGFLOW/docker-compose.yaml` as equivalent to holding these credentials.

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
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Rclone — used for syncing/backing up files (e.g. langflow_backup_*.sql) to/from
# cloud storage. Installed via the official script rather than apt, since Debian's
# packaged version tends to lag behind the upstream release.
RUN curl https://rclone.org/install.sh | bash \
    && rclone version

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

# Switch back to a non-root user for runtime, matching langflowai images (uid 1000).
# NOTE: docker-compose.yaml currently sets `user: root` on the langflow service,
# which overrides this at runtime. This USER instruction still matters if the
# image is ever run without that override (e.g. via `docker run` directly, per
# Appendix B.3, which does not set `user: root`).
RUN useradd -m -u 1000 langflow || true
USER 1000

EXPOSE 7860

CMD ["langflow", "run", "--host", "0.0.0.0", "--port", "7860"]
```

This Dockerfile has been built, deployed, and confirmed working end-to-end: container starts healthy, database connects, spaCy loads `nl_core_news_sm` correctly, and flows run successfully through Traefik on the production FQDN.

> **Rclone note:** the `rclone version` call at the end of the `RUN` block is a build-time smoke test — if the install script fails, the image build fails immediately instead of surfacing a missing-binary error later at runtime. If Rclone will be used to mount remote storage (FUSE) rather than just `rclone copy`/`sync`, also add `fuse3` to the `apt-get install` list, and add `cap_add: [SYS_ADMIN]` and `devices: ["/dev/fuse"]` to the `langflow` service in `docker-compose.yaml`. If Rclone needs credentials, mount a host-side `rclone.conf` read-only. Since the `langflow` service runs as `user: root` (see compose notes above), `/root/.config/rclone/rclone.conf` is the correct in-container path: add `- ./rclone.conf:/root/.config/rclone/rclone.conf:ro` to the `langflow` service's `volumes:` list.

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
- **Gained:** full compatibility with spaCy and the Dutch NER model; also incidentally resolves the RHEL/UBI `microdnf`/static-ffmpeg workarounds from the previous Dockerfile, since `python:3.12-slim` is Debian-based and `apt-get`/`ffmpeg` (and now `rclone`) work normally.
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

## Troubleshooting: `AuthenticationError [ComputeAPI] This key does not exist` (WILLMA)

This has two distinct possible causes — check them in this order.

**1. The credential never actually reached the request.** This is the most common cause and is purely a Langflow configuration issue, not a problem with the key itself.

- If using **Global Variables** for credentials: see Appendix A.1 (`load_from_db=True`) — a `SecretStrInput`/`StrInput` field linked to a Global Variable in the UI silently resolves to an empty string at runtime if the component's Python code doesn't declare `load_from_db=True` on that field. The component then falls through to its own fallback (`settings.get("WILLMA_API_KEY", "")`), which is also empty.
- If using the **mounted `.env` file** (this deployment's actual setup — see compose notes above): confirm the component's `env_path` field is set to `/app/langflow/.env` (the in-container path), not a host path like `~/LANGFLOW/.env`. A host path will raise `FileNotFoundError` inside the container, but if a stale/incorrect path was ever silently swallowed or if `env_path` was left blank, an empty credential can reach the request the same way as the Global-Variables case.

  To confirm which credential actually reached the request: temporarily set `self.status` in the component to show a masked prefix, e.g. `f"key_prefix={config['api_key'][:15]}..."`, rerun, and check the node status in the UI against the known-good key's first 15 characters. Never display more than a short, non-secret prefix.

**2. The key itself is stale, revoked, or lacks model access.** If the prefix check above confirms the correct key *is* reaching the request, verify directly against SURF's AI-Hub Back Office (`willma.surf.nl`) that the key is still active and that the specific model being called has been enabled for your collaboration/group. Also confirm you're hitting `https://api.willma.surf.nl/v0` (OpenAI-SDK-compatible, `Authorization: Bearer` accepted) consistently — a working key tested standalone via the `openai` Python client against this exact base URL is the fastest way to rule the key itself out before debugging Langflow's plumbing.

---

# Appendix A: Loading Credentials Without Storing Them in the Flow

This deployment's `docker-compose.yaml` already mounts a host `.env` file read-only into the container at `/app/langflow/.env` (see compose notes above). The `LoadEnvConfiguration` component reads settings directly from that mounted file via `dotenv_values()`. Langflow's own **Global Variables** feature (encrypted with `LANGFLOW_SECRET_KEY`) is documented below as an alternative, but is not the mechanism currently mounted/wired in this deployment's compose file.

## A.1 Critical requirement if using Global Variables: `load_from_db=True` on every bound field

**This is the single most common cause of "the key is set correctly but auth still fails" when using Global Variables instead of the mounted `.env` file.** Linking a component field to a Global Variable in the UI is not sufficient by itself. The field's Python declaration in the custom component **must** also include `load_from_db=True`, or Langflow will not resolve the linked value at runtime — the field silently behaves as if it were empty, even though the UI shows it as linked.

This applies to **every** input in the chain that is meant to be sourced from a Global Variable, in **every** component that declares it — both the loader component and any downstream component that re-declares the same field name. Fixing it in only one of two chained components (e.g. `ConfigureAzureLLM` but not `LoadEnvConfiguration`) is not sufficient if both declare overlapping fields; the empty value gets "locked in" at the first component in the chain and the second component's fallback logic never gets a chance to recover it.

Example — before (broken silently):

```python
SecretStrInput(name="willma_api_key", display_name="WILLMA API Key", value="", advanced=True)
```

After (correct):

```python
SecretStrInput(
    name="willma_api_key",
    display_name="WILLMA API Key",
    value="",
    advanced=True,
    load_from_db=True,
)
```

Apply the same `load_from_db=True` addition to non-secret `StrInput` fields too if they are also meant to be linked to Global Variables (e.g. `willma_base_url`, `willma_model`) — the same silent-empty-value failure mode applies to `StrInput`, not just `SecretStrInput`.

After adding `load_from_db=True` and saving the component code, **re-link** the Global Variable to the field in the UI — Langflow may reset the field's linkage state when the component's code changes, so a link made before the code fix should not be assumed to still be active afterward.

Steps to set this up if switching to Global Variables:

1. In the Langflow UI, go to **Settings → Global Variables**.
2. Click **Add New** and create one variable per credential, e.g. `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `WILLMA_API_KEY`, etc. Set **Type** to **Credential** so the value is masked.
3. Open the flow, select the `ConfigureAzureLLM` component, expand **Advanced**, and for each secret field click the linking icon next to the field and select the matching Global Variable instead of typing a value directly.
4. Save and test with a question that triggers the LLM summary step (not a deterministic route), and confirm via **Diagnostics** output that the LLM call succeeds.

This requires a valid `LANGFLOW_SECRET_KEY` (see Fernet key troubleshooting above) since Global Variables of type Credential are Fernet-encrypted in the Postgres database.

## A.2 This deployment's actual mechanism: mounted `.env` file

```python
from pathlib import Path
from dotenv import dotenv_values
from langflow.custom import Component
from langflow.io import Output, StrInput
from langflow.schema import Data


class LoadEnvComponent(Component):
    display_name = "Load .env Configuration"
    description = "Reads provider settings from a user-selected .env file without storing them in the flow."
    icon = "KeyRound"
    name = "LoadEnvConfiguration"

    inputs = [
        StrInput(
            name="env_path",
            display_name=".env File Path",
            value="",
            required=True,
            info="Absolute path to the .env file, as seen from inside the container.",
        )
    ]
    outputs = [Output(name="settings", display_name="Environment Settings", method="load_settings")]

    def load_settings(self) -> Data:
        env_file = Path(self.env_path).expanduser().resolve()
        if not env_file.is_file():
            raise FileNotFoundError(f".env file not found: {env_file}")
        allowed_names = {
            "DATASET_PATH", "EXCEL_OPEN_ANSWERS_DB_PATH",
            "AZURE_OPENAI_ENDPOINT", "AZURE_OPENAI_API_KEY", "AZURE_OPENAI_API_VERSION",
            "AZURE_OPENAI_DEPLOYMENT", "AZURE_OPENAI_MODEL",
            "WILLMA_BASE_URL", "WILLMA_API_KEY", "WILLMA_MODEL",
        }
        settings = {
            name: str(value).strip()
            for name, value in dotenv_values(env_file).items()
            if name in allowed_names and value is not None and str(value).strip()
        }
        self.status = f"Loaded {len(settings)} settings from {env_file.name}"
        return Data(data=settings)
```

**Set `env_path` to `/app/langflow/.env`** — this is already the correct in-container path given the existing `./.env:/app/langflow/.env:ro` mount in `docker-compose.yaml`. Do not use a host path here (e.g. `~/LANGFLOW/.env` or `/home/rvanderwil/LANGFLOW/.env`); the container cannot see the host filesystem outside of what is explicitly mounted.

If the `.env` file is ever edited on the host, no rebuild is required — it's a read-only bind mount, so changes on the host are visible inside the running container immediately. Only restarting the flow/component execution (not the container) is needed to pick up new values, since `dotenv_values()` re-reads the file on every `load_settings()` call.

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
- Credentials for Azure OpenAI or WILLMA SURF AI-Hub, via `.env` or Global Variables (see Appendix A — and if using Global Variables, confirm `load_from_db=True` is set on every linked field per A.1)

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

Use the same verified Dockerfile documented above (Python 3.12 base, includes Rclone). Install Docker Engine per standard instructions, then:

```bash
docker build --pull -t langflow-standalone:1.11.4 .
docker run -d \
  --name langflow-standalone \
  -p 7860:7860 \
  --env-file .env \
  -v $(pwd)/data:/app/langflow \
  langflow-standalone:1.11.4
```

Note: this `docker run` form does **not** set `--user root`, so the Dockerfile's `USER 1000` instruction takes effect here — unlike the production `docker-compose.yaml`, which sets `user: root` and overrides it. If mounting a `.env` file or credentials directory for this standalone form, ensure file permissions are readable by uid 1000, not just root.

## B.4 Verification Checklist

- [ ] Python 3.12 active (not 3.14)
- [ ] Langflow 1.11.4 installed (verify via `importlib.metadata.version('langflow')` or `/api/v1/version`)
- [ ] `psycopg2-binary` and `psycopg[binary]` installed if using Postgres
- [ ] `spacy==3.8.15` installed with `nl_core_news_sm==3.8.0` model downloaded and loadable
- [ ] `pandas==2.3.3`, `openpyxl==3.1.5`, `SQLAlchemy==2.0.52`, `openai==2.54.0`, `python-dotenv==1.2.3` installed
- [ ] `rclone` installed and `rclone version` succeeds, if backups/sync are needed
- [ ] `LANGFLOW_SECRET_KEY` is a valid, generated Fernet key
- [ ] Excel workbook accessible; writable directory available for SQLite/cache
- [ ] Credentials available via `.env` or Global Variables
- [ ] If using the mounted `.env` file (production default): `env_path` in the component is `/app/langflow/.env`, not a host path
- [ ] If using Global Variables for credentials instead: every linked `SecretStrInput`/`StrInput` field declares `load_from_db=True`, and the Global Variable was re-linked in the UI after any component code change
- [ ] Flow JSON imported with no missing-component errors
- [ ] Login, flow loading, and flow execution (including the NER step) all confirmed working in the browser UI
- [ ] A test question that triggers the LLM summary step returns a successful response, not `AuthenticationError [ComputeAPI] This key does not exist`
