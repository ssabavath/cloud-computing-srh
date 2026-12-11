# Cost estimate

Launch customer: SHP01 Alpine Outdoor (budget $40 per month, raised from $20 on 11 December; then $15 per shipper after the Session 11 brief; my billing account is in euros)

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

- **Total per month against the budget:** about $250 against $40, so I am over by about $210, roughly 6 times the budget (the budget was $20 until 11 December, when it was raised to $40).
- **The most expensive part, and why I need it:** the Dataflow worker and the Kafka node, each above $100. Kafka gave me the replayable log (Kappa) and Dataflow validated events with Beam. Alpine Outdoor does not need either to meet its freshness target of 15 minutes.
- **What I'd change first:** switch off the Kafka node and the Dataflow worker, and let Pub/Sub write straight into BigQuery with a BigQuery subscription, which needs no workers. Validation moves into a SQL view (it would also handle the schema version 2 events I found in Session 9). I expect about $3 to $5 per month, well inside $40, and still well within the 15-minute freshness target.
- **What Alpine Outdoor would lose:** replaying history from Kafka (the raw archive in Cloud Storage can still be reloaded) and the strict checks in Beam. Neither affects their ocean freight targets. I would keep Kafka and Dataflow in the design for the air-freight shippers that need them.
- **Note on currency:** the budget is in US dollars in the brief, but my billing account is in euros, so the alert in Cloud Billing is set to €40.


## Cost at 25 shippers (session 11)

Assumptions: the platform grows to about four times today's events, roughly 580,000 events a month in total (about 1 GB). That is inside the free tiers for Pub/Sub (10 GiB) and BigQuery (10 GB storage, 1 TiB queries), so these figures are rounded up on purpose. Prices are approximate US dollars for europe-west3.

| Part | Shared or per shipper | Per month, all 25 | Per shipper |
|---|---|---|---|
| Pub/Sub subscription traffic | Per shipper | $2.50 | $0.10 |
| BigQuery dataset, storage, hourly loads and queries | Per shipper | $6.25 | $0.25 |
| Cloud Storage archive (files and storage) | Per shipper | $12.50 | $0.50 |
| Scheduled jobs per shipper (loads, weekly rail fetch for Alpine) | Per shipper | $3.75 | $0.15 |
| Cloud Run API with a request limit per shipper | Shared | $3.00 | $0.12 |
| Monitoring, logging, dashboards and alerts | Shared | $2.00 | $0.08 |
| Dev project (a small copy of the platform) | Shared | $4.00 | $0.16 |
| Hourly copy to a second EU region (later) | Shared | $4.00 | $0.16 |
| Terraform state bucket and CI | Shared | $0.00 | $0.00 |
| **Total** | | **$38.00** | **$1.52** |

**Against the budget.** Alpine's budget is now $15 per shipper, the average across all 25. At about $1.52 per shipper I am $13.48 under it.

**The 26th shipper.** It adds only its own parts: a dataset, a subscription, an archive folder and its scheduled jobs, about **$1.00 per month**. The shared parts stay the same.

**Why I removed Kafka and Dataflow, if the budget is shared.** Shared across 25 shippers, my old design (one Kafka node and one Dataflow worker, about $245 a month) would be about $10 per shipper and fit. But it runs in one zone, so it breaks the 99.5% requirement. Making it survive a zone failure needs three Kafka nodes (about $345) and two Dataflow workers (about $260): $605 a month, or about $24 per shipper, which is over $15. Alpine's freshness also relaxes to 1 hour, so it does not need streaming at all.

**If I were over budget,** I would cut in this order: the cross-region copy ($4), then the dev project ($4), then the API ($3). The first two cost resilience and safety, which I would tell the company.
## Does the redesign fit the new budget? (11 December update)

Alpine's launch budget is now $40 a month, and its cut of the redesign is still $15 per shipper ($375 for 25).

| Design | Cost per month | Against the $40 budget |
|---|---|---|
| Version 1 (Kafka and Dataflow) | about $250 | Over by about $210 |
| Version 2 (Pub/Sub into BigQuery) | about $3 to $5 | Under by about $35 |

The redesign needs no change. 25 shippers cost about $38 in total, which is $1.52 each.
I did not add Dataflow back with the extra room. One worker costs about $130 a month, which is over $40 by itself.
Alpine's freshness target is 1 hour, so it does not need streaming.
