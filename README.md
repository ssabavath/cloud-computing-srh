# Cloud Computing and Data Architectures — SRH Hamburg, Winter 2026

Over five weeks you build a freight-analytics data platform on Google Cloud, layer by layer, then redesign it and defend it at an architecture board.

Sessions run 16:30–19:00 in seminar room 1.4.

## Start here
1. Read the [course overview](COURSE_OVERVIEW.md)
2. [Set up Google Cloud](setup/gcp.md)
3. [Set up Databricks Free Edition](setup/databricks.md)
4. Fork this repo in session 3: your fork holds your own project, and it's what you hand in.

## Schedule
| # | Date | Session |
|---|---|---|
| 01 | 2026-11-16 | [Cloud architecture and GCP fundamentals](sessions/01-cloud-architecture-and-gcp-fundamentals) |
| 02 | 2026-11-18 | [Storing data in the cloud](sessions/02-storing-data-in-the-cloud) |
| 03 | 2026-11-20 | [Batch, streams and architecture patterns](sessions/03-batch-streams-and-architecture-patterns) |
| 04 | 2026-11-23 | [Docker and Kubernetes on GKE](sessions/04-docker-and-kubernetes-on-gke) |
| 05 | 2026-11-25 | [Kafka on GKE](sessions/05-kafka-on-gke) |
| 06 | 2026-11-30 | [Pub/Sub and App Engine](sessions/06-pub-sub-and-app-engine) |
| 07 | 2026-12-02 | [Dataflow](sessions/07-dataflow) |
| 08 | 2026-12-03 | [Spark on Dataproc](sessions/08-spark-on-dataproc) |
| 09 | 2026-12-04 | [Databricks](sessions/09-databricks) |
| 10 | 2026-12-09 | [Production readiness and project lab](sessions/10-production-readiness-and-project-lab) |
| 11 | 2026-12-10 | [Evolution brief](sessions/11-evolution-brief) |
| 12 | 2026-12-11 | [Redesign lab](sessions/12-redesign-lab) |
| 13 | 2026-12-14 | [Architecture board: shippers 1-3](sessions/13-architecture-board-shippers-1-3) |
| 14 | 2026-12-16 | [Architecture board: shippers 4-6](sessions/14-architecture-board-shippers-4-6) |
| 15 | 2026-12-18 | [Architecture board: shipper 7, then recap and AI foundations](sessions/15-recap-and-ai-foundations) |

## Repo layout
- `setup/` — account setup guides
- `sessions/` — one folder per session: slides, workshop, starter code, notes
- `project/` — brief, report template, marking criteria
- `architecture/` — reference architecture
- `event-generator/` — the shipment event generator used from session 2

---

# My platform: Alpine Outdoor (SHP01)

A freight-analytics platform for **Alpine Outdoor**, an outdoor-gear seller that ships seasonal stock by sea. Targets: data no older than **15 minutes**, **55% on time on every lane**, and a budget of **$20 per month**.

## What it does for Alpine

- Takes shipment events (Pub/Sub, live path) and carrier rate and schedule files (Cloud Storage, batch path) and puts them in BigQuery dataset `freight`.
- Calculates on-time rates per lane and carrier (`docs/reliability.sql`, `docs/metrics.md`). Two lanes miss the 55% target: Asia-North Europe (51.2%) and Transpacific (52.8%). The carriers behind them are ATL (11.8% on time) and ORS (0%).
- Raises an alert when events wait too long to be read, so Alpine's operations view never goes stale without anyone knowing.

## Architecture

Diagram and design decisions: [docs/architecture/alpine-outdoor-platform.md](docs/architecture/alpine-outdoor-platform.md).
Decisions and their evidence: [ADR 001 (Lambda vs Kappa)](docs/adr/001-processing-pattern.md), [ADR 002 (Kafka vs Pub/Sub)](docs/adr/002-kafka-vs-pubsub.md), [ADR 003 (BigQuery vs Databricks)](docs/adr/003-bigquery-vs-databricks.md).
Cost: [docs/cost-estimate.md](docs/cost-estimate.md). Results: [docs/metrics.md](docs/metrics.md).

## Deploy from scratch

Project `cc-sandeep`, region `europe-west3`. Run `gcloud config set project cc-sandeep` first. In each folder run `terraform init && terraform apply`:

1. `sessions/02-storing-data-in-the-cloud/starter`: BigQuery dataset and tables, Cloud Storage; then `./load.sh` loads the rates, bookings and schedules.
2. `sessions/06-pub-sub-and-app-engine/starter`: Pub/Sub topics (with a dead-letter topic) and subscriptions, App Engine.
3. `sessions/07-dataflow/starter`: Dataflow service accounts and bucket; then `pipeline/run-on-dataflow.sh` starts the streaming job.
4. `sessions/10-production-readiness-and-project-lab/starter`: alert, dashboard and budget (copy `terraform.tfvars.example` to `terraform.tfvars` first).

The Kafka (sessions 04 and 05) and Spark (session 08) parts were used to compare patterns; they are not needed for Alpine's launch platform (see ADR 002 and the cost estimate).

## Switch it off

```bash
gcloud dataflow jobs list --region europe-west3 --status=active     # drain any job listed
gcloud dataproc clusters list --region europe-west3                  # delete any cluster listed
cd sessions/04-docker-and-kubernetes-on-gke/starter && terraform apply -var node_count=0   # Kafka node
```

## How I would hear that freshness broke

Alert **"Air events are waiting too long"** (Cloud Monitoring): it fires when the oldest unread message on the `air-events-dataflow` subscription is older than **10 minutes**, below Alpine's 15-minute target. It emails me and links to a runbook (is the Dataflow job running, what does its system lag show). I tested it on 10 Dec 2026 by publishing a message with nothing reading it: the email arrived about 10 minutes later. The dashboard "Freight platform" shows the same numbers.

## CI

GitHub Actions (`.github/workflows/ci.yml`) runs `terraform fmt -check` and `terraform validate`, and the pipeline's Python tests, on every push and pull request. I checked that it fails on a badly formatted file and passes after the fix (pull request #1 in my fork).

## Created by hand, not in code

- The Dataflow job itself is started with `run-on-dataflow.sh`, not by Terraform.
- Kafka topics and the producers are applied with `kubectl` from YAML in the repo.
- The Databricks Free Edition workspace and notebook (outside Google Cloud).
- GitHub: the fork, the access token and enabling Actions.
- The "€50 Monthly Budget Alert" in Cloud Billing: a safety alert (50%, 90%, 100%, 150%) that I made in the console in Workshop 1. It only sends emails and does not stop anything.
