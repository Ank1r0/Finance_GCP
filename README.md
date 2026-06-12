# Finance_GCP — FinTech Transaction Processing Platform (replica)

A small, end-to-end data platform on **GCP** that imitates a real fintech transaction-processing pipeline: multi-source ingestion → raw landing → transform → warehouse → governance, with CI/CD.

## Architecture (target)

| Layer | Tooling |
|---|---|
| **Sources** | Bank transactions (MoneyVis open dataset) + synthetic customers/accounts |
| **Ingestion** | Python service (API) → Kafka; Airbyte CDC from PostgreSQL |
| **Raw / Landing** | Google Cloud Storage, MongoDB |
| **Processing** | Apache Spark / PySpark (Cloud Dataproc) |
| **Transform** | dbt → BigQuery (incremental models + tests) |
| **Serving** | BigQuery (partitioned + clustered) |
| **Governance** | Cloud Functions (PII masking), ledger reconciliation |
| **Orchestration** | Cloud Composer / Airflow (run locally in Docker Compose to save credits) |
| **CI/CD** | GitHub Actions → GCP via Workload Identity Federation |

## GitHub ↔ GCP link (keyless)

Authentication uses **Workload Identity Federation** — GitHub Actions exchanges a short-lived OIDC token for GCP access. **No service-account keys are stored.**

| Item | Value |
|---|---|
| GCP project | `financegcp` (`675340859672`) |
| Deploy SA | `gh-deployer@financegcp.iam.gserviceaccount.com` |
| Identity pool | `github-pool` |
| OIDC provider | `github-provider` (restricted to `Ank1r0/Finance_GCP`) |

Connection details are stored as GitHub repo **variables** (`GCP_PROJECT_ID`, `GCP_SA_EMAIL`, `GCP_WIF_PROVIDER`) and consumed by [`.github/workflows/gcp-connect.yml`](.github/workflows/gcp-connect.yml).

## Dataset

MoneyVis: Open Bank Transaction Data — Elif E. Firat, Dharmateja Vytia, Navya Vasudeva, Zhuoqun Jiang, Robert S. Laramee, *EuroVis Short Papers 2023*, https://doi.org/10.2312/evs.20231052 (educational use; customer identities are synthetic).

## Status

- [x] GCP project + billing
- [x] Workload Identity Federation (GitHub ↔ GCP, keyless)
- [x] Connection smoke-test workflow
- [ ] Dataset split (fact_transaction + dimensions)
- [ ] Local stack (Docker Compose: Kafka, Airbyte, Postgres, Mongo, Airflow)
- [ ] dbt project + reconciliation tests
- [ ] CI: lint + pytest + dbt tests (merge gate)
