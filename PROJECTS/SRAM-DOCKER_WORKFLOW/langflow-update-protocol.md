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

The `--pull` flag forces Docker to fetch the latest `langflowai/langflow:latest` base image from Docker Hub instead of reusing a locally cached copy, then rebuilds your custom layer (Docling, ffmpeg, pymysql) on top of it.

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
