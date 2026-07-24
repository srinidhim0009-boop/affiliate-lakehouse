# Architecture Outline (for Draw.io)

Blueprint for the Weekend 1 diagram. Six swimlanes, left to right.

## 1. Sources
- Affiliate API (clicks, campaigns) — mocked with FastAPI
- Simulated SFTP (advertiser orders)
- Reference files: publisher/campaign master data, commission rules, currency exchange rates, partner payment files

## 2. Raw Layer (MinIO)
- Files landed exactly as received, no transformation, partitioned by ingestion date + source
- Purpose: replay/audit — if anything downstream is ever wrong, Raw is the ground truth to rebuild from

## 3. Bronze Layer (Delta on MinIO)
- Schema standardized, timestamps normalized to UTC, source + batch metadata attached
- Still close to 1:1 with source shape; light validation quarantine only (malformed rows)

## 4. Silver Layer (Delta on MinIO)
- Deduplication (business key + payload hash)
- Click-to-order attribution matching within attribution window, late-arriving event handling via watermark
- Currency conversion (as-of join to dated FX rates)
- Refund/chargeback adjustment
- Effective-dated commission rules (SCD2) applied per order's actual date
- Quarantine tables: missing publisher, negative commission, impossible timestamp, no valid click id

## 5. Gold Layer (Delta on MinIO)
- Star schema: `fact_commission`, `fact_clicks`, `dim_publisher` (SCD2), `dim_advertiser`, `dim_campaign`, `dim_date`, `dim_currency`
- Daily commission aggregates per advertiser/publisher/campaign
- Reconciliation report table: calculated vs. submitted commission, discrepancy rate

## 6. Consumption
- Power BI / Tableau: partner performance, discrepancy dashboards, pipeline health
- Reconciliation report surfaced to finance team

## Orchestration (spans layers 2-5)
Airflow DAG: `ingest_api >> ingest_sftp >> bronze >> silver_dedup_attribute >> silver_currency_refund_rules >> gold_build >> reconciliation >> quality_checks >> sla_check`

Incremental processing keyed on event-time + ingestion-time watermarks; reprocessing strategy (full partition rebuild vs. targeted upsert) decided in Weekend 8 and documented in the decisions log.

## Infra
Docker Compose: MinIO, (simulated) SFTP server, Airflow (webserver + scheduler), and local PySpark/Delta — one `docker-compose up`.

---
Suggested Draw.io layout: one vertical swimlane per numbered layer above, arrows flowing left→right through Raw→Bronze→Silver→Gold→Consumption, Airflow drawn as an orchestration bar underneath layers 2-5, quarantine tables as side-branches off Bronze and Silver, MinIO/Docker as an outer dashed boundary.
