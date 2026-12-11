# Impact of the evolution brief

Launch customer: SHP01 Alpine Outdoor (ocean and, newly, rail; today $20 per month, with the redesign $15 per shipper per month and freshness of 1 hour)

## Requirement by requirement

One row for each requirement in the brief: the six for everyone, then your launch customer's two.

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| 1. From one shipper to 25 | BigQuery dataset `freight` (rates, bookings, schedules, reliability), the raw archive `cc-sandeep-raw`, the Pub/Sub topic, the dashboard, Terraform | **Change:** one BigQuery dataset per shipper, so access is set per dataset and deleting a shipper means dropping one dataset. **Change:** raw archive folder per shipper (`events/shipper=SHP01/`). **Change:** one shared topic, one subscription per shipper, filtered on a `shipper_id` message attribute. **Add:** a Terraform module "shipper" that creates all of this. Onboarding the 25th shipper = one module call, one `terraform apply`, about 10 minutes | Now |
| 2. Cost per shipper | Cost estimate, billing report, no labels today | **Add:** a `shipper` label on every resource and dataset, and the billing export, so cost per shipper can be read. **Add:** per-shipper and 26th-shipper numbers to `docs/cost-estimate.md` | Now |
| 3. Staying up | Kafka on one GKE node in one zone, one Dataflow worker, BigQuery and the bucket in one region (europe-west3) | **Remove** Kafka and the Dataflow worker from Alpine's path: Pub/Sub and BigQuery are managed and already span zones, so one zone going down does not stop the platform. **Add:** a copy of the archive and of each dataset in a second EU region every hour, plus Pub/Sub message retention, so a region loss costs at most one hour of data | Zone: now. Region copy: later (it adds cost, to be counted at 25 shippers) |
| 4. A bigger team | Terraform state in files in Cloud Shell folders, one project, CI that only checks formatting, one alert with a short runbook | **Change:** Terraform state in a Cloud Storage bucket. **Add:** a dev project and a prod project from the same Terraform. **Change:** CI runs `terraform plan` on a pull request and `apply` only after merge. **Add:** a runbook for every alert, written so anyone on call can follow it | Now |
| 5. An API for shippers | Nothing exists today | **Add:** a small authenticated service (Cloud Run) that reads one shipper's dataset with that shipper's own service account, and gives each shipper its own request limit, so a heavy shipper cannot slow the others | Later |
| 6. A market benchmark | Nothing exists today | **Add:** a daily scheduled query that builds one shared `benchmark` table with the average per lane and carrier across shippers. It shows a lane only when at least 5 shippers ship on it, and never shows a single shipper's values | Later (it needs several shippers to be safe) |
| Your launch customer: requirement 1 (budget $15, freshness 1 hour) | Dataflow worker (about $130 per month) and the Kafka node (about $115 per month) | **Remove** Dataflow and Kafka for Alpine. Shared across 25 shippers they would fit (about $10 per shipper) but run in one zone; made zone-resilient they cost about $24 per shipper, over $15. **Change:** events go Pub/Sub into BigQuery with a BigQuery subscription, loaded within the hour. **Change:** the freshness alert moves from 10 minutes to 40 minutes. Alpine loses near-real-time data (15 minutes becomes 1 hour), strict event checks in Beam (moved to a SQL view) and replay from Kafka (the archive remains) | Now |
| Your launch customer: requirement 2 (rail lanes CNCKG-DEDUI and CNWUH-DEHAM) | The batch path, the schedules and bookings tables, the lane list | **Add:** a weekly job that fetches the rail operators' CSV by SFTP into Cloud Storage (`rail/`), then loads it into BigQuery with a `mode` column set to "rail". **Change:** add the two lanes to the reliability query. The files are weekly, so the batch path is enough and nothing new streams | Now |

Priority: **now** (in the redesign), **later** (planned, with a reason it can wait), or **push back** (you'd tell the company no, and why).

## Where the requirements pull against each other

At least two, and what you decided.

- **Deleting a shipper's data within 30 days, against a raw archive I have never changed.** I decided on a folder per shipper in the archive and a dataset per shipper in BigQuery. To delete a shipper I remove its archive folder, drop its dataset, and delete its subscription. BigQuery keeps deleted data in time travel and fail-safe for up to 14 days, which is inside 30 days, so I can promise the deadline.
- **The benchmark across shippers, against "no shipper may learn anything about another".** I decided to show a lane only when 5 or more shippers use it, and to show only the average, never a minimum, a maximum or a count. A lane with one or two shippers would give them away, so those lanes are hidden. Benchmark is therefore later, not now.
- **99.5% uptime and a region failure costing at most one hour, against $15 per shipper.** A second region costs money. I decided that managed services give me zone resilience at no extra cost (now), and the hourly cross-region copy comes later, after I have counted its cost at 25 shippers. If it does not fit, I would tell the company that the region promise needs a higher price.

## Assumptions

- The rail operators' CSV files have the same columns as ocean events, plus a movement type. I would ask for a sample file before building.
- Alpine's 99.5% uptime still applies, even though its freshness relaxes to 1 hour.
- The 25 shippers all send events in the same shape (schema version 2 included), so one subscription filter per shipper is enough.