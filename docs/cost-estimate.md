# Cost estimate

Launch customer: SHP01 Alpine Outdoor (budget €50 per month; my billing account is in euros)

## What I've spent so far

From Billing → Reports for project cc-sandeep, 16 Nov to 10 Dec 2026, grouped by Service, with promotional (free trial) credits switched off.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €6.16 | The VMs behind the GKE node that runs Kafka, and the Dataproc Spark cluster |
| Kubernetes Engine | €0.00 (€33.12 before the free-tier discount) | Management fee of the zonal `freight` cluster, covered by the GKE free tier |
| Dataflow | €4.04 | The streaming pipeline from Pub/Sub into BigQuery (Session 7) |
| Dataproc | €0.00 | No separate line; the cluster VMs are billed under Compute Engine |
| BigQuery | €0.02 | Rates, bookings, schedules and the reliability tables |
| Cloud Storage | €0.67 | The raw archive of about 40,000 small event files |
| Pub/Sub | €0.00 | The `air-events` topic and its subscription |
| App Engine | €0.00 | Not used |
| Cloud Monitoring | €0.36 | Alert, dashboard and metrics (not in the template) |
| Networking | €0.00 (€3.47 before discount) | Traffic, discounted (not in the template) |
| **Total** | **€11.25** | |

The total is small because the workshops switch the platform off after each session, not because the platform is cheap to run all month.

## What it would cost for a month in production

The workshops switch things off at the end of each session. Alpine Outdoor's platform doesn't stop, so this estimates every part running all 730 hours of a 30-day month. Prices are approximate list prices for europe-west3 (US dollars); I checked the order of magnitude against the pricing calculator.

| Part of my platform | What runs | Per month |
|---|---|---|
| Kafka on GKE | 1 node, e2-standard-4 (4 vCPU, 16 GB), plus its disks | about $115 |
| Dataflow streaming job | 1 worker, e2-standard-2, Pub/Sub into BigQuery, plus its worker disk | about $130 |
| GKE cluster fee | one zonal cluster, covered by the GKE free tier | $0 |
| Pub/Sub, BigQuery, Cloud Storage, Monitoring | about 145,000 events in total, small tables, small archive | about $2 |
| **Total** | | **about $250** |

The workshop bill (€11.25) is small only because the node and the jobs were off most of the time.

## Against the budget

- **Total per month against the budget:** about $250 against $20, so I am over by about $230, roughly 12 times the budget.
- **The most expensive part, and why I need it:** the Dataflow worker and the Kafka node, each above $100. Kafka gave me the replayable log (Kappa) and Dataflow validated events with Beam. Alpine Outdoor does not need either to meet its freshness target of 15 minutes.
- **What I'd change first:** switch off the Kafka node and the Dataflow worker, and let Pub/Sub write straight into BigQuery with a BigQuery subscription, which needs no workers. Validation moves into a SQL view (it would also handle the schema version 2 events I found in Session 9). I expect about $3 to $5 per month, well inside $20, and still well within the 15-minute freshness target.
- **What Alpine Outdoor would lose:** replaying history from Kafka (the raw archive in Cloud Storage can still be reloaded) and the strict checks in Beam. Neither affects their ocean freight targets. I would keep Kafka and Dataflow in the design for the air-freight shippers that need them.
- **Note on currency:** the budget is in US dollars in the brief, but my billing account is in euros, so the alert in Cloud Billing is set to €20.
