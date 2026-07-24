# Affiliate Conversion & Commission Reconciliation Lakehouse

A medallion-architecture (Raw → Bronze → Silver → Gold) data lakehouse that reconciles affiliate clicks, conversions, refunds, and commission payments, built with PySpark, Delta Lake, and MinIO.

Full build plan: see [`ROADMAP.md`](./ROADMAP.md).
Architecture: see [`docs/architecture-outline.md`](./docs/architecture-outline.md).

## Status
🚧 In progress — Weekend 1 (environment setup).

## Run this project (GitHub Codespaces)
1. Click **Code → Codespaces → Create codespace on main** on this repo.
2. Wait for the container to build (installs Java, Python, Docker-in-Docker automatically via `.devcontainer/devcontainer.json`).
3. Dependencies install automatically (`requirements.txt`). You're ready to go.

## Tech stack
Python, PySpark, Delta Lake, MinIO (S3-compatible storage), Apache Airflow, FastAPI (mock API), Power BI / Tableau.
