# Project Guide

Architecture, setup, configuration and operations for the pipeline. For scope and a quick start, see the [main README](../README.md). For the bid rules, see the [bidding strategy](Google_Ads_Bidding_Strategy.md).

> This is a historical portfolio project and will not run as is. Credentials and the dbt layer are not published, so you would need to supply your own. Sections marked **(dbt)** describe the unpublished layer.

## Architecture

```
generate_synthetic_data
   ├─> extract_google_ads ─┐
   └─> extract_trends ─────┴─> load_to_bigquery ─> check_data_quality
                                                          │
          dashboard <── marts <── dbt_run / dbt_test <────┘
```

The DAG is `google_ads_analytics_pipeline` in `dags/google_ads_pipeline.py`. It runs `@daily` with one retry after five minutes, and ends with a `generate_summary` task. Without the dbt layer, `dbt_run` fails and the run is marked failed.

| Dataset | Contents |
|---------|----------|
| `raw_google_ads` | Tables loaded from the extracted JSON |
| `staging_google_ads`, `staging_trends` | Cleaned and typed views (dbt) |
| `intermediate` | Reserved; the intermediate models are ephemeral (dbt) |
| `marts_marketing` | Dimensions and facts, including `fct_keyword_performance` and `fct_bid_recommendations` (dbt) |
| `marts_analytics` | `keyword_roi_summary` and `bid_optimization_candidates` (dbt) |

Terraform creates these six datasets and two Cloud Storage buckets, `<project-id>-raw-data` (objects deleted after 90 days) and `<project-id>-processed-data` (30 days). The loader creates the raw tables.

### Design decisions

- **Local Airflow, not Cloud Composer**: avoids roughly $300-500/month for a small daily job.
- **Application Default Credentials**: no service account keys to store for local work.
- **Synthetic data first**: the extractors expose the interface a real API client would use, so the pipeline can be developed without API access.
- **Validation before transformation**: missing or short tables stop the run before dbt.
- **Materialization (dbt)**: staging as views, intermediate as ephemeral, facts as partitioned and clustered tables, analytics as views. At production volume, `fct_keyword_performance` would become incremental.
- **Dataset naming (dbt)**: a custom `generate_schema_name` macro stops dbt prefixing dataset names with the target schema.

## Setup

You need Python 3.12+, [uv](https://github.com/astral-sh/uv), the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install), Terraform, and a GCP project with billing enabled. Docker is optional.

```bash
uv sync

# Authenticate and enable the APIs
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
gcloud services enable bigquery.googleapis.com storage.googleapis.com

# Configure, then edit the project ID and bucket names
cp .env.example .env
cp terraform/terraform.tfvars.example terraform/terraform.tfvars

# Create the datasets and buckets
cd terraform && terraform init && terraform plan && terraform apply
```

Billing must be linked in the GCP console before the APIs can be enabled. ADC credentials are found automatically, so do not copy them into the project or reference their path in `.env`.

Your account needs BigQuery Data Editor and BigQuery Job User to run the pipeline, plus permission to create datasets and buckets for Terraform.

The README lists the commands for running each stage. To run Airflow:

```bash
# Standalone: prints the admin login on startup
AIRFLOW__CORE__DAGS_FOLDER="$PWD/dags" uv run airflow standalone

# Docker: Airflow plus Postgres
./scripts/docker-up.sh
docker compose logs -f airflow
./scripts/docker-down.sh
```

The UI is at `http://localhost:8080`.

## Configuration

`.env.example` lists every variable, and `scripts/config.py` holds the defaults.

| Variable | Purpose | Default |
|----------|---------|---------|
| `GCP_PROJECT_ID` | Target project (required for cloud stages) | none |
| `GCP_REGION` | Region | `us-central1` |
| `BQ_DATASET_*` | Dataset names | as in the table above |
| `GCS_BUCKET_RAW_DATA`, `GCS_BUCKET_PROCESSED` | Bucket names | none |
| `USE_SYNTHETIC_DATA` | Mode reported by `config.py`; the extractors use `--use-synthetic` | `true` |
| `DATA_START_DATE`, `DATA_END_DATE` | Date range in `config.py`; the extractors use `--start-date` and `--end-date` | last 90 days |
| `GOOGLE_ADS_*` | Credentials for a future real API client | none |

- **Synthetic data**: campaigns, keywords and distributions are set in `scripts/synthetic_data_config.yaml`.
- **Schedule and retries**: edit `schedule` and `default_args` in the DAG.
- **Script options**: run any script in the pipeline with `--help`.

### Real API mode

`--use-synthetic false` is a placeholder and is not implemented. Adding it would mean installing the `google-ads` client (and `pytrends` for trends), supplying the `GOOGLE_ADS_*` credentials, and filling in the marked stubs in `scripts/extract_google_ads.py` and `scripts/extract_trends.py`. The output must keep the synthetic schema so that loading and validation still work.

## Dashboard

`uv run streamlit run dashboards/app.py` serves the dashboard at `http://localhost:8501`. It needs the dbt marts, ADC, and `GCP_PROJECT_ID` in `.env`.

| Tab | Shows |
|-----|-------|
| Overview | KPI cards, ROAS trend, cost vs revenue, campaign breakdown |
| Bid Recommendations | Suggested changes with confidence scores, filters and CSV export |
| Top Keywords | Rankings by ROAS, conversions, revenue or clicks |
| What-If Calculator | Estimated effect of a bid change, using a simple elasticity model |

Query results are cached for five minutes. "Refresh Data" in the sidebar clears the cache.

## Development

```bash
uv run pre-commit install
uv run pytest                        # unit tests
uv run pytest --cov=scripts          # with coverage
uv run ruff check . && uv run black .
uv run mypy scripts/ dags/ dashboards/
```

`tests/verify_all.py` holds the build-phase checks and is not collected by default. Many need live GCP resources or the dbt layer and will fail without them. Select phases with `-k`:

```bash
uv run pytest tests/verify_all.py -k "Phase0 or Phase8"
```

GitHub Actions runs linting, unit tests, pre-commit and Terraform validation. The dbt job skips itself when `dbt_project/` is absent. With the dbt layer present, it needs `GCP_SA_KEY` and `GCP_PROJECT_ID` secrets for a service account with BigQuery Job User and Data Viewer.

## Monitoring and cost

- The Airflow UI shows run status, task duration and logs. Task callbacks log JSON events.
- `email_on_failure` is off. To get alerts, configure SMTP in Airflow and set `email` and `email_on_failure` in `default_args`.
- Watch row counts after each load, and BigQuery bytes billed over time.

This query finds the most expensive recent BigQuery jobs:

```sql
SELECT
  user_email,
  query,
  total_bytes_billed / POW(10, 9) AS gb_billed,
  creation_time
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
  AND state = 'DONE'
ORDER BY total_bytes_billed DESC
LIMIT 20;
```

## Troubleshooting

| Problem | Try |
|---------|-----|
| BigQuery authentication error | `gcloud auth application-default login`, then check `gcloud config get-value project` |
| Permission denied | Check the roles listed under [Setup](#setup) |
| Dataset not found | `cd terraform && terraform apply` |
| Load succeeds but no tables appear | The loader exits successfully without credentials; check its log for client warnings |
| DAG missing from the UI | Check `AIRFLOW__CORE__DAGS_FOLDER`, then `uv run airflow dags list-import-errors` |
| `KeyError: 'execution_date'` in task logs | Known issue: the callbacks use a key removed in Airflow 3; tasks still complete |
| Container will not start | `docker compose logs airflow`, then `./scripts/docker-rebuild.sh` |
| Port 8080 in use | Change the port mapping in `docker-compose.yml` |
| Dashboard shows no data | Confirm the marts exist: `bq ls YOUR_PROJECT_ID:marts_analytics` |
| dbt connection or stale models (dbt) | `./scripts/dbt.sh debug`, or `./scripts/dbt.sh clean` |
| Tables in a prefixed dataset (dbt) | Check the `generate_schema_name` macro, then `./scripts/dbt.sh run --full-refresh` |
