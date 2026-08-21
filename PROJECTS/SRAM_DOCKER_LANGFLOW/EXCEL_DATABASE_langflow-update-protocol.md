# Langflow Docker Update Protocol — Deploying the Latest Version

This protocol describes the steps required to safely rebuild and update the Langflow container to the latest available version, while preserving the PostgreSQL database and all persistent data.

**Applies to:** `~/LANGFLOW` deployment (Traefik + Langflow + Postgres via `docker-compose.yaml`)

## Prerequisites

- SSH access to `nseresearch` host
- Working directory: `~/LANGFLOW`
- Docker and Docker Compose installed and running

## Step 1 — Check current running containers

```bash
cd ~/LANGFLOW
docker compose ps
```

Confirm that `langflow`, `traefik`, and `db` are currently running/healthy before proceeding. This gives you a baseline to compare against after the update.

## Step 2 — Back up the database

```bash
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
```

> ⚠️ This step must be run **before** `docker compose down`, since it requires the `db` container to be running.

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

Press `Ctrl+C` to stop following logs once Langflow reports a healthy startup. Then confirm the exact installed version:

```bash
docker compose exec langflow python -c "import langflow; print(langflow.__version__)"
```

Compare this output against the tag retrieved in Step 3.

> ⚠️ If this command raises `AttributeError: module 'langflow' has no attribute '__version__'`, the build most likely failed silently and Compose fell back to an older cached image. Re-check the build log from Step 5 before trusting `docker compose ps`'s "Up" status.

## Step 8 — Clean up old images (optional)

```bash
docker image prune -f
```

Removes unused, dangling image layers left over from previous builds. This does **not** affect volumes or running containers.

## Full Command Sequence

```bash
cd ~/LANGFLOW
docker compose exec db pg_dump -U langflow langflow > langflow_backup_$(date +%Y%m%d_%H%M).sql
docker compose down
docker compose build --pull
docker compose up -d
docker compose ps
docker compose exec langflow python -c "import langflow; print(langflow.__version__)"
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

Red Hat does not distribute `ffmpeg` through its own repositories (UBI BaseOS/AppStream), due to codec licensing restrictions (H.264/MP3). This is the same policy historically applied on RHEL/CentOS/Fedora. EPEL does not carry `ffmpeg` either, for the same reason. The standard third-party source (RPM Fusion) is not practical to wire into a UBI-minimal container without an active Red Hat subscription/entitlement (the build log shows `Found 0 entitlement certificates`, confirming no subscription is attached).

**Resolution:** install a statically linked `ffmpeg` binary instead of relying on a package repository. The base image already includes `curl`, `tar`, and `xz`, confirmed via:

```bash
docker run --rm --user root langflowai/langflow:latest sh -c "command -v curl; command -v tar; command -v xz"
```

```
/usr/bin/curl
/usr/bin/tar
/usr/bin/xz
```

### Correct RHEL/UBI package names

| Debian/Ubuntu name | Alpine name | RHEL/UBI name |
|---|---|---|
| `libgl1` | `mesa-gl` | `mesa-libGL` |
| `libglib2.0-0` | `glib` | `glib2` |
| `ffmpeg` | `ffmpeg` | not available — use static binary |

### Verified Dockerfile

```dockerfile
FROM langflowai/langflow:latest

USER root

# Install system dependencies for Docling via microdnf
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

- Confirm the build server has outbound HTTPS access to `johnvansickle.com` (may be blocked by SURF network/firewall policy).
- Confirm `mesa-libGL` and `glib2` install successfully via `microdnf` (these are expected to be present in the default UBI BaseOS/AppStream repos, unlike `ffmpeg`).
- Watch the `uv pip install 'langflow[docling]'` step for glibc-compatibility issues between RHEL 10.2 and manylinux wheels used by Docling's dependencies (e.g. OpenCV, PDF parsers).
- Since Langflow's base image can change again without notice, re-run the diagnosis steps above after any future `latest` pull that causes a build failure, rather than assuming the OS/package manager is unchanged.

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

Verify the installation:

```powershell
py -3.11 --version
```

### B.2.2 Create and activate a virtual environment

```powershell
cd C:\path\to\project
py -3.11 -m venv venv
venv\Scripts\Activate
```

If PowerShell blocks the activation script with an execution-policy error, run:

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

This installs the version matching your spaCy release (`3.8.0`).

### B.2.5 Prepare working directories and credentials

```powershell
mkdir data
mkdir data\sqlite
mkdir data\cache
```

Create a `.env` file in the project root containing either Azure OpenAI or WILLMA SURF AI-Hub credentials, for example:

```
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=your_deployment_name
```

or, for WILLMA SURF AI-Hub:

```
WILLMA_API_KEY=your_key_here
WILLMA_ENDPOINT=your_endpoint_here
```

Ensure the `data` directory is writable by the account running Langflow, since SQLite, cache metadata, and lock files are stored there.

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

Verify:

```bash
docker --version
docker compose version
```

### B.3.2 Create the project directory and Dockerfile

```bash
mkdir -p ~/langflow-standalone
cd ~/langflow-standalone
```

Create a `Dockerfile` pinned to the required version (recommended for a standalone/reproducible flow, rather than tracking `latest`):

```dockerfile
FROM langflowai/langflow:1.11.4

USER root

RUN apt-get update && apt-get install -y libgl1 libglib2.0-0 && rm -rf /var/lib/apt/lists/*

RUN uv pip install pandas==2.3.3 openpyxl==3.1.5 SQLAlchemy==2.0.52 \
    spacy==3.8.15 openai==2.54.0 python-dotenv==1.2.2

RUN uv run python -m spacy download nl_core_news_sm

USER 1000
```

> ℹ️ This assumes the pinned `1.11.4` tag is still Debian-based. If Langflow backports the RHEL/UBI base to older tags, apply the same `microdnf`/static-`ffmpeg` pattern documented in the Troubleshooting section above.

### B.3.3 Create the `.env` file

```bash
cat > .env << 'EOF'
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT=your_deployment_name
EOF
```

Substitute WILLMA SURF AI-Hub variables instead if that is the chosen provider.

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
docker exec langflow-standalone python -c "import langflow; print(langflow.__version__)"
```

### B.3.7 Import and configure the flow

Access Langflow at `http://<VM-IP>:7860`, import `standaloneAzAIHubExcelOpenAnsInterro-LangV1.11.4V4.json`, and configure it to read the Excel workbook and write to the `data` directory mounted above.

## B.4 Verification Checklist

- [ ] Python 3.11 active (`python --version` or `py -3.11 --version`)
- [ ] Langflow 1.11.4 installed (`langflow --version` or via `import langflow`)
- [ ] `pandas==2.3.3`, `openpyxl==3.1.5`, `SQLAlchemy==2.0.52` installed
- [ ] `spacy==3.8.15` installed with `nl_core_news_sm==3.8.0` model downloaded
- [ ] `openai==2.54.0` and `python-dotenv==1.2.2` installed
- [ ] Excel workbook with survey data accessible to the flow
- [ ] Writable directory available for SQLite database, cache, and lock files
- [ ] `.env` file (or Langflow secret storage) contains valid Azure OpenAI or WILLMA SURF AI-Hub credentials
- [ ] Flow JSON imported successfully with no missing-component errors
