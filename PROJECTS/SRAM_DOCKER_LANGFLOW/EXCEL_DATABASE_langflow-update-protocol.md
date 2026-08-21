# Langflow Docker Update Protocol — Deploying the Latest Version

This protocol describes the steps required to safely rebuild and update the Langflow container to the latest available version, while preserving the PostgreSQL database and all persistent data.

**Applies to:** `~/LANGFLOW` deployment (Traefik + Langflow + Postgres via `docker-compose.yaml`), FQDN `nseresearch.analysisnsedata.src.surf-hosted.nl`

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

`docker compose exec langflow curl -s http://localhost:7860/api/v1/version` also works, since that tests the app from inside the container, bypassing Traefik.

## Step 1 — Check current running containers

```bash
cd ~/LANGFLOW
docker compose ps
```

Confirm that `langflow`, `traefik`, and `db` are currently running/healthy before proceeding. This gives you a baseline to compare against after the update.

## Step 2 — Back up the database

```bash
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
ls -la langflow_backup_*.sql
```

> ⚠️ This step must be run **before** `docker compose down`, since it requires the `db` container to be running. If you see `service "db" is not running`, the dump silently produced an empty (0-byte) file — always check the file size with `ls -la` immediately after, and re-run the backup once the containers are back up if it failed.

This creates a timestamped SQL dump as a safety net in case anything breaks after the upgrade.

## Step 3 — Check the latest available Langflow release (optional)

```bash
curl -s https://api.github.com/repos/langflow-ai/langflow/releases/latest | grep '"tag_name"'
```

Note the returned version tag so you can verify against it later in Step 7.

## Step 4 — Stop running containers

```bash
docker compose down
```

This stops and removes containers but **preserves** named volumes (`langflow_data`, `postgres_data`) and bind mounts (`chroma_data`, `langflow_cache`, `acme.json`).

> 🚫 Never append `-v` to this command — it deletes named volumes, including your database.

## Step 5 — Rebuild the image with a forced pull

```bash
docker compose build --pull
```

The `--pull` flag forces Docker to fetch the latest `langflowai/langflow:latest` base image from Docker Hub instead of reusing a locally cached copy, then rebuilds your custom layer on top of it.

> ℹ️ See the **Troubleshooting** section below if this step fails with a package-manager error such as `apt-get: command not found`.
>
> ⚠️ If you use `create-langflow.sh` instead of these manual steps, note that it runs `docker compose up -d --build` **without** `--pull`. This means it can silently reuse a cached `langflow:latest` layer instead of actually fetching the newest version. Add `--pull`, or run `docker compose build --pull` manually first.

## Step 6 — Start all services

```bash
docker compose up -d
```

Because the `langflow` service has `depends_on: db: condition: service_healthy`, it will automatically wait for Postgres to report healthy before starting.

## Step 7 — Verify the new version is running

```bash
docker compose ps
docker compose logs -f langflow
```

Press `Ctrl+C` to stop following logs once Langflow reports a healthy startup (look for the "Welcome to Langflow" banner). Then confirm the exact installed version using **one** of the following methods:

**Method A — via the Langflow REST API through Traefik (recommended, matches real access path):**

```bash
curl -skL https://<value-of-MYFQDN>/api/v1/version; echo
```

**Method B — via `importlib.metadata` inside the container:**

```bash
docker compose exec langflow python -c "from importlib.metadata import version; print(version('langflow'))"
```

Expected output: `{"version":"1.11.4","main_version":"1.11.4","package":"Langflow"}` (Method A) or `1.11.4` (Method B).

> ⚠️ Do **not** use `python -c "import langflow; print(langflow.__version__)"`. Recent Langflow releases no longer expose a top-level `__version__` attribute on the package, so this raises `AttributeError` even when the build and installation succeeded correctly.
>
> ⚠️ Do **not** test with `curl http://localhost:7860/...` from the host shell. Since no host port is published for `langflow`, this returns an empty response — it is not a sign of a broken deployment, just the wrong URL.
>
> ⚠️ When testing `/api/v1/folders/` or similar routes, use `curl -L` (follow redirects). Without `-L`, a trailing-slash route may return `307` with an empty body, which looks like a failure but is not one. After following the redirect, an unauthenticated request correctly returns `403` — that confirms the API, routing, and auth layer are all working, not that something is broken.

Compare the returned version against the tag retrieved in Step 3.

## Step 8 — Sanity-check the UI itself

Automated endpoint checks are useful but don't fully substitute for confirming the actual application works. Log in through the browser at `https://<value-of-MYFQDN>` and confirm:

- Login succeeds.
- Existing flows load and open correctly.
- A flow can be run end-to-end without errors.

This is the most reliable signal that the upgrade succeeded, since some errors (e.g. transient database warnings during startup) can appear in the logs without actually affecting normal usage.

## Step 9 — Clean up old images (optional)

```bash
docker image prune -f
```

Removes unused, dangling image layers left over from previous builds. This does **not** affect volumes or running containers.

## Full Command Sequence

```bash
cd ~/LANGFLOW
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
ls -la langflow_backup_*.sql
docker compose down
docker compose build --pull
docker compose up -d
docker compose ps
curl -skL https://$(grep MYFQDN .env | cut -d= -f2)/api/v1/version; echo
```

## Notes

- **Data safety:** `postgres_data`, `langflow_data`, `chroma_data`, and `langflow_cache` are all preserved across rebuilds as long as `docker compose down -v` is never used.
- **Reproducibility trade-off:** Using the `latest` tag always pulls the newest Langflow release but makes builds non-deterministic. For production stability, consider pinning an explicit version in the Dockerfile:

  ```dockerfile
  ARG LANGFLOW_VERSION=1.11.4
  FROM langflowai/langflow:${LANGFLOW_VERSION}
  ```

- **Rollback:** If the new version causes issues, restore the database with:

  ```bash
  cat langflow_backup_YYYYMMDD_HHMM.sql | docker compose exec -T db psql -U langflow -d langflow
  ```

---

## Troubleshooting: Base Image Changed to Red Hat UBI

As of August 2026, the `langflowai/langflow:latest` image switched its base OS from a Debian/Ubuntu-based image to a **Red Hat Enterprise Linux 10.2 (UBI-minimal-style)** image. This breaks any Dockerfile that installs system packages with `apt-get`, since that command no longer exists in the image.

### Diagnosis steps

Confirm the base OS:

```bash
docker run --rm langflowai/langflow:latest cat /etc/os-release
```

Expected relevant output:

```
NAME="Red Hat Enterprise Linux"
VERSION="10.2 (Coughlan)"
ID="rhel"
```

Confirm which package manager is available (note: `which` is not installed on this minimal image — use the `command -v` shell builtin instead):

```bash
docker run --rm langflowai/langflow:latest sh -c "command -v microdnf; command -v dnf; command -v rpm"
```

Expected output on this image:

```
/usr/bin/microdnf
/usr/bin/rpm
```

Only `microdnf` is available — this confirms a UBI-minimal-style image, not a full UBI/RHEL image.

### Key finding: `ffmpeg` is not available in the default UBI repositories

Testing package installation as root:

```bash
docker run --rm --user root langflowai/langflow:latest sh -c "microdnf install -y ffmpeg 2>&1 | tail -30"
```

Result:

```
error: No package matches 'ffmpeg'
```

> ⚠️ Always pass `--user root` when testing `microdnf` commands manually. Without it, the container runs as the default Langflow user (uid 1000), which lacks write access to `/var/cache/yum/metadata` and fails with `error: Failed to create: /var/cache/yum/metadata` — a permissions error, not a missing-package error.

Red Hat does not distribute `ffmpeg` through its own repositories (UBI BaseOS/AppStream), due to codec licensing restrictions (H.264/MP3). EPEL does not carry `ffmpeg` either, for the same reason. The standard third-party source (RPM Fusion) is not practical to wire into a UBI-minimal container without an active Red Hat subscription/entitlement (the build log shows `Found 0 entitlement certificates`, confirming no subscription is attached).

**Resolution:** install a statically linked `ffmpeg` binary instead of relying on a package repository. The base image already includes `curl`, `tar`, and `xz`.

### Correct RHEL/UBI package names

| Debian/Ubuntu name | Alpine name | RHEL/UBI name |
|---|---|---|
| `libgl1` | `mesa-gl` | `mesa-libGL` |
| `libglib2.0-0` | `glib` | `glib2` |
| `ffmpeg` | `ffmpeg` | not available — use static binary |

### Verified Dockerfile

This Dockerfile has been built and tested successfully end-to-end (`docker build --pull`, all layers completed, image exported without errors, deployed and confirmed running version `1.11.4` in production, with flows loading and running correctly):

```dockerfile
FROM langflowai/langflow:latest

USER root

# Install system dependencies for Docling via microdnf (RHEL/UBI base image)
RUN microdnf install -y \
    mesa-libGL \
    glib2 \
    --setopt=install_weak_deps=0 && \
    microdnf clean all

# Install static ffmpeg build (not available in UBI repos due to codec licensing)
RUN curl -L https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz -o /tmp/ffmpeg.tar.xz && \
    tar -xf /tmp/ffmpeg.tar.xz -C /tmp && \
    mv /tmp/ffmpeg-*-static/ffmpeg /usr/local/bin/ffmpeg && \
    mv /tmp/ffmpeg-*-static/ffprobe /usr/local/bin/ffprobe && \
    rm -rf /tmp/ffmpeg*

# Install Langflow with pymysql extra
RUN uv pip install pymysql

# Install Langflow with Docling extra
RUN uv pip install 'langflow[docling]' lfx-docling

# Switch back to Langflow's default user
USER 1000
```

### Things to verify before trusting this in production

- Confirm the build server has outbound HTTPS access to `johnvansickle.com` (may be blocked by SURF network/firewall policy). Confirmed working in this deployment.
- Confirm `mesa-libGL` and `glib2` install successfully via `microdnf`. Confirmed working.
- Watch the `uv pip install 'langflow[docling]'` step for glibc-compatibility issues between RHEL 10.2 and manylinux wheels used by Docling's dependencies. No issues observed in this build.
- Since Langflow's base image can change again without notice, re-run the diagnosis steps above after any future `latest` pull that causes a build failure.

## Troubleshooting: `AttributeError: module 'langflow' has no attribute '__version__'`

This does **not** indicate a failed build. Recent Langflow releases dropped the top-level `__version__` attribute. Use `importlib.metadata.version('langflow')` or `curl .../api/v1/version` instead (see Step 7).

## Troubleshooting: No response from `curl http://localhost:7860/...`

The `langflow` service has no `ports:` entry — only Traefik publishes `80`/`443`/`8080` to the host. `curl http://localhost:7860/...` on the host **always returns empty**, regardless of app health. Always test through the Traefik-routed FQDN, or run curl inside the container with `docker compose exec langflow curl ...`.

## Troubleshooting: `307` / `403` on API endpoints — this is normal

Endpoints like `/api/v1/folders/` redirect (`307`) when called without a trailing slash mismatch, and correctly return `403 Forbidden` for unauthenticated requests. Both are expected behavior confirming the API, Traefik routing, and auth layer are functioning — not signs of a broken deployment. Use `curl -L` to follow the redirect, and authenticate (or test via the browser UI) to get past the `403`.

## Troubleshooting: `MissingGreenlet: greenlet_spawn has not been called`

This can appear transiently in the `langflow` logs during a database query shortly after a rebuild/restart (e.g., while fetching folder metadata). In this deployment, it did **not** recur once the app was fully up, and flows loaded and ran normally afterward — treat it as a possible one-off startup race condition rather than a structural failure, unless it recurs consistently during normal use. If it does recur, make the async driver explicit:

```yaml
environment:
  - LANGFLOW_DATABASE_URL=postgresql+psycopg://langflow:langflow@db:5432/langflow
```

## Troubleshooting: `ValueError: Fernet key must be 32 url-safe base64-encoded bytes`

### Root cause

The default `docker-compose.yaml` ships with a placeholder value that is **not a valid Fernet key**:

```yaml
- LANGFLOW_SECRET_KEY=a_long_random_string_here_for_security
```

`LANGFLOW_SECRET_KEY` is used for two separate purposes in Langflow: (1) Fernet-encrypting sensitive fields such as API keys stored in Global Variables, and (2) signing JWT access/refresh tokens for user sessions (HMAC-SHA256). A non-Fernet-compliant string fails the moment the app actually tries to encrypt/decrypt a secret value, raising this `ValueError`. It does **not** affect login, general database content, folder names, or flow definitions — those don't use Fernet. It only breaks operations touching encrypted secret fields (e.g., stored credentials in Global Variables).

### Fix

Generate a valid key and set it explicitly:

```bash
docker compose exec langflow python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Update `docker-compose.yaml`:

```yaml
environment:
  - LANGFLOW_DATABASE_URL=postgresql://langflow:langflow@db:5432/langflow
  - LANGFLOW_AUTO_LOGIN=false
  - LANGFLOW_NEW_USER_SIGNUP=true
  - LANGFLOW_LANGFLOW_USER_DEFAULT=false
  - LANGFLOW_CACHE_DIR=/app/langflow/cache
  - DO_NOT_TRACK=true
  - LANGFLOW_SUPERUSER=admin
  - LANGFLOW_SUPERUSER_PASSWORD=<your-superuser-password>
  - LANGFLOW_SECRET_KEY=<your-generated-fernet-key>
```

> ⚠️ **Do not leave the old placeholder line in the file alongside the new one.** Defining `LANGFLOW_SECRET_KEY` twice in the same `environment:` list is fragile, ambiguous YAML — remove the placeholder entirely rather than appending the real key below it.

```bash
cd ~/LANGFLOW
docker compose down
docker compose up -d
docker compose logs -f langflow
```

### Expected side effect: `InvalidSignatureError: Signature verification failed` on first restart

After rotating `LANGFLOW_SECRET_KEY`, any JWT refresh token issued **before** the change (signed with the old key) will fail signature verification against the new key. This is expected, correct security behavior — a key rotation is supposed to invalidate old sessions — not a new bug.

**Resolution:** simply log in again through the browser. A fresh login issues a new token signed with the new key, and the error does not recur for that session. If other integrations hold a stored refresh token (e.g. API scripts), they will need to re-authenticate as well.

### If secrets were stored before the key fix

If Global Variables containing API keys or credentials were created while the app was running (potentially under a different internal fallback key), check **Settings → Global Variables** in the UI before rotating the key. If those values become unreadable after the fix, they must be re-entered manually — this is unavoidable, since a value encrypted with one key cannot be decrypted with a different one.

## Troubleshooting: `create-langflow.sh` bootstrap script

The repository includes a `create-langflow.sh` bootstrap script that automates initial server setup. Known issues:

- **FQDN parsing bug:** the line
  ```python
  print(f'{parts}.{parts}.{parts}.{parts}-{parts}.{parts}')[1][2][3][4][5]
  ```
  is invalid Python — `print()` returns `None`, so indexing after it raises `TypeError` whenever the hostname splits into exactly 6 `-`-separated parts. The intended fix is to index **inside** the f-string:
  ```python
  print(f'{parts[0]}.{parts[1]}.{parts[2]}.{parts[3]}-{parts[4]}.{parts[5]}')
  ```
  On this host the hostname did not split into exactly 6 parts, so execution fell through to the `else` branch (`print(raw)`) and produced a correct FQDN by accident. Do not rely on this for hostnames that do split into 6 parts.

- **No forced pull:** the script runs `docker compose up -d --build` without `--pull`, so it can silently reuse a cached image layer. Add `--pull`, or run `docker compose build --pull` manually before invoking the script. This script is intended for **initial server bootstrap**, not routine version updates — use the manual protocol (Steps 1–9 above) for updates.

---

# Appendix B: What Needs to Be Installed

This appendix provides a standalone installation checklist for running `standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json`. Two supported setups are described: a native Windows 11 environment and Docker inside an Ubuntu 24.04 virtual machine.

## B.1 Common Requirements

Both setups require:

- Langflow 1.11.4
- Python 3.11
- `pandas==2.3.3`
- `openpyxl==3.1.5`
- `SQLAlchemy==2.0.52`
- `spacy==3.8.15`
- the Dutch spaCy model `nl_core_news_sm==3.8.0`
- `openai==2.54.0`
- `python-dotenv==1.2.2`
- an Excel workbook containing the survey data
- a writable directory for the SQLite database, cache metadata, and lock files
- credentials for either Azure OpenAI or WILLMA SURF AI-Hub, stored in `.env` or Langflow's secret storage

> ℹ️ SQLite is included with Python and does not require a separate database server. The standalone flow does not require the local `survey_core` package because its runtime code is embedded in the exported JSON.

## B.2 Setup A — Native Windows 11 Installation

### B.2.1 Install Python 3.11

Download the Python 3.11 installer from [python.org](https://www.python.org/downloads/) and run it. Check **Add python.exe to PATH** during installation.

```powershell
py -3.11 --version
```

### B.2.2 Create and activate a virtual environment

```powershell
cd C:\path\to\project
py -3.11 -m venv venv
venv\Scripts\Activate
```

If PowerShell blocks the activation script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### B.2.3 Install Langflow and required packages

```powershell
pip install --upgrade pip setuptools wheel
pip install langflow==1.11.4
pip install pandas==2.3.3 openpyxl==3.1.5 SQLAlchemy==2.0.52
pip install spacy==3.8.15
pip install openai==2.54.0 python-dotenv==1.2.2
```

### B.2.4 Download the Dutch spaCy model

```powershell
python -m spacy download nl_core_news_sm
```

### B.2.5 Prepare working directories and credentials

```powershell
mkdir data
mkdir data\sqlite
mkdir data\cache
```

Create a `.env` file with either Azure OpenAI or WILLMA SURF AI-Hub credentials:

```
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=your_deployment_name
```

or:

```
WILLMA_API_KEY=your_key_here
WILLMA_ENDPOINT=your_endpoint_here
```

### B.2.6 Launch Langflow

```powershell
langflow run
```

Import `standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json` through the Langflow UI, then point the flow to the Excel workbook and the writable data directory created above.

## B.3 Setup B — Docker Inside an Ubuntu 24.04 VM

### B.3.1 Install Docker Engine on Ubuntu 24.04

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

```bash
docker --version
docker compose version
```

### B.3.2 Create the project directory and Dockerfile

```bash
mkdir -p ~/langflow-standalone
cd ~/langflow-standalone
```

```dockerfile
FROM langflowai/langflow:1.11.4

USER root

RUN apt-get update && apt-get install -y libgl1 libglib2.0-0 && rm -rf /var/lib/apt/lists/*

RUN uv pip install pandas==2.3.3 openpyxl==3.1.5 SQLAlchemy==2.0.52 \
    spacy==3.8.15 openai==2.54.0 python-dotenv==1.2.2

RUN uv run python -m spacy download nl_core_news_sm

USER 1000
```

> ℹ️ This assumes the pinned `1.11.4` tag is still Debian-based. If Langflow backports the RHEL/UBI base to older tags, apply the `microdnf`/static-`ffmpeg` pattern from the Troubleshooting section above.

### B.3.3 Create the `.env` file

```bash
cat > .env << 'EOF'
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=your_deployment_name
EOF
```

### B.3.4 Create writable data directories

```bash
mkdir -p data/sqlite data/cache
chmod -R 777 data
```

### B.3.5 Build and run the container

```bash
docker build --pull -t langflow-standalone:1.11.4 .
docker run -d \
  --name langflow-standalone \
  -p 7860:7860 \
  --env-file .env \
  -v $(pwd)/data:/app/langflow \
  langflow-standalone:1.11.4
```

### B.3.6 Verify the deployment

```bash
docker logs -f langflow-standalone
docker exec langflow-standalone python -c "from importlib.metadata import version; print(version('langflow'))"
```

### B.3.7 Import and configure the flow

Access Langflow at `http://<VM-IP>:7860`, import `standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json`, and configure it to read the Excel workbook and write to the `data` directory mounted above.

## B.4 Verification Checklist

- [ ] Python 3.11 active
- [ ] Langflow 1.11.4 installed (verify via `importlib.metadata.version('langflow')` or `/api/v1/version`)
- [ ] `pandas==2.3.3`, `openpyxl==3.1.5`, `SQLAlchemy==2.0.52` installed
- [ ] `spacy==3.8.15` installed with `nl_core_news_sm==3.8.0` model downloaded
- [ ] `openai==2.54.0` and `python-dotenv==1.2.2` installed
- [ ] Excel workbook with survey data accessible to the flow
- [ ] Writable directory available for SQLite database, cache, and lock files
- [ ] `.env` file (or Langflow secret storage) contains valid Azure OpenAI or WILLMA SURF AI-Hub credentials
- [ ] `LANGFLOW_SECRET_KEY` is a valid, generated Fernet key (not a placeholder string)
- [ ] Flow JSON imported successfully with no missing-component errors
- [ ] Login, flow loading, and flow execution all confirmed working in the browser UI
