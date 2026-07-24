# Affiliate Conversion & Commission Reconciliation Lakehouse — Build Roadmap

Replaces the earlier DataTrust AI plan. Built weekend by weekend, 8 hrs/session.
Real-world scope is "3-4 weeks full-time" — at one 8-hour weekend session per week, that's realistically **12 weekends (~96 hours)**. We'll re-check pace after Weekend 3 and adjust.

No public dataset fits this (affiliate click/commission data isn't published), so Weekend 2 is dedicated to generating our own realistic synthetic data.

---

## Weekend 1 — Environment & Architecture Foundation
- Install/verify: Python, PySpark, Delta Lake (delta-spark), Docker (for MinIO), Git, VS Code
- Docker Compose: MinIO (S3-compatible object storage) running locally
- Verify PySpark can read/write Delta tables on MinIO (a "hello world" table)
- Draw.io v1: medallion architecture (Raw → Bronze → Silver → Gold → BI/Reconciliation)
- GitHub repo init, README skeleton, folder structure

**Deliverable:** PySpark + Delta + MinIO working end-to-end locally; v1 architecture diagram.

## Weekend 2 — Synthetic Data Generation
- Generate: 50 advertisers, 200 publishers, campaigns, commission rules **with effective date ranges** (so mid-month rule changes are real data, not an afterthought)
- Generate clickstream events (start at ~200k-500k locally, scale toward millions once pipeline is proven), orders (50k-100k), refunds/chargebacks, daily currency exchange rates, partner payment files
- Deliberately bake in the edge cases from the spec: late conversions (7-day gap), duplicate order via two channels, partial refunds, missing click ids, timezone mismatches, bot-like click bursts, currency mismatches (EUR order / USD commission)
- Land everything untouched in the **Raw** MinIO bucket

**Deliverable:** full synthetic dataset with edge cases intentionally embedded, sitting in Raw.

## Weekend 3 — API + SFTP Ingestion
- Small FastAPI mock serving click & campaign data (simulates the affiliate network's API)
- Simulated SFTP: a Dockerized SFTP server (or local folder standing in for one) delivering advertiser order files
- Python ingestion scripts pulling from both into Raw, tagged with source + ingestion timestamp

**Deliverable:** two independent ingestion paths (API, SFTP) both landing in Raw with metadata.

## Weekend 4 — Bronze Layer
- PySpark jobs: standardize schemas/column names, normalize timestamps to UTC, add ingestion metadata (source, batch id, load time)
- Write Bronze Delta tables, partitioned by ingestion date
- Basic schema-validation quarantine (wrong types, missing required fields)

**Deliverable:** Bronze Delta tables for clicks, orders, refunds, publishers, campaigns, exchange rates.

## Weekend 5 — Silver: Dedup & Attribution Matching
- Deduplication using business keys + payload hashes (catches the API+SFTP duplicate-order case)
- Click-to-order attribution matching within a defined attribution window (decide: last-click, document why)
- Late-arriving conversion handling via event-time watermark (the 7-day-late click case)
- Quarantine: no valid click id, impossible timestamps, missing publisher

**Deliverable:** deduplicated, attributed Silver click/order tables; quarantine tables populated.

## Weekend 6 — Silver: Currency & Refunds
- Currency conversion via as-of join against dated exchange-rate table (EUR order → USD commission case)
- Refund/chargeback adjustments, including partial refunds
- Effective-dated commission rules applied historically (SCD Type 2 on publisher agreements) — current rules must NOT overwrite historical orders

**Deliverable:** Silver commission calculations correct under currency conversion, refunds, and historical rule versions.

## Weekend 7 — Gold: Dimensional Model
- Star schema: `fact_commission`, `fact_clicks`, `dim_publisher` (SCD2), `dim_advertiser`, `dim_campaign`, `dim_date`, `dim_currency`
- Daily commission aggregates by advertiser / publisher / campaign
- SQL optimization pass: partitioning strategy, file compaction, query performance checks

**Deliverable:** query-ready Gold star schema with daily commission datasets.

## Weekend 8 — Airflow Orchestration
- DAG: ingest (API + SFTP) → Bronze → Silver → Gold → reconciliation → done
- Incremental processing keyed on event-time + ingestion-time watermarks
- Retries, pipeline monitoring, SLA checks (freshness targets)
- Reprocessing strategy decided and implemented: does a late refund rebuild the whole partition, or patch just the affected records? (document the tradeoff)

**Deliverable:** full pipeline orchestrated end-to-end in Airflow, incremental + reprocessing both working.

## Weekend 9 — Reconciliation & Data Quality
- Reconciliation report: calculated vs. submitted commissions, discrepancy rate
- Data-quality test suite across all layers (missing publisher, negative commission, impossible timestamps, orphaned orders)
- Metrics captured: match rate, duplicate rate, quarantine counts, freshness, reprocessing time

**Deliverable:** automated reconciliation report + data quality test suite with results.

## Weekend 10 — BI Layer
- Connect Power BI or Tableau Public to the Gold layer
- Dashboards: partner performance, commission discrepancies, pipeline freshness/health
- Pull the measured metrics (match %, discrepancy rate, etc.) into a summary view

**Deliverable:** working BI dashboard on real pipeline output.

## Weekend 11 — CI/CD & Documentation
- GitHub Actions: run PySpark/unit tests + linting on push
- Docs: architecture.md, table schemas/data dictionary, DAG diagram, decisions log (attribution model choice, watermark tradeoff, exactly-once vs. idempotent upserts, reprocessing strategy)
- README polish

**Deliverable:** CI pipeline green, full documentation set, professional README.

## Weekend 12 — Portfolio Walkthrough
- Trace and document one hard transaction start to finish: original click → delayed order → duplicate feed → currency conversion → partial refund → correct final commission → full lineage
- Record a short demo (screenshots or screen recording)
- Finalize resume bullets with real numbers from this build (records processed, match %, duplicates caught, freshness SLA)

**Deliverable:** portfolio-ready walkthrough + finished resume bullet with real measured results.

---

### Working Agreement
- One 8-hour weekend session at a time; small commits throughout, not one giant commit at the end
- Every new concept (medallion architecture, watermark, SCD2, exactly-once, etc.) gets explained in plain English before we use it, and we build in small, explained steps — no unexplained walls of code
- We'll revisit this timeline after Weekend 3 once we know our real pace
