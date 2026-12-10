# Migration plan

From today's platform to the redesign, without losing data. Launch customer: SHP01 Alpine Outdoor first; the other shippers come after.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 1. Foundation (no change for Alpine) | Terraform state moves from Cloud Shell folders to a bucket. A dev project is created from the same Terraform. CI runs `plan` on pull requests and `apply` after merge. Labels and a runbook for every alert are added. | The whole current platform, untouched | `terraform plan` shows no changes after the state move. The pipeline applies to dev and CI is green. | Copy the saved state files back. Delete the dev project. |
| 2. Alpine on the new structure, side by side | The `shipper` module creates dataset `shp01`, archive folder `events/shipper=SHP01/`, and a filtered Pub/Sub subscription that writes straight into BigQuery. The reliability query runs on `shp01`. The archive is copied into the new folder and the tables are rebuilt from it. | The old dataset `freight`, the Kafka node and the Dataflow job, for 2 weeks, so both results can be compared | Counts match between old and new: files in the archive, events per day, and the 18 carrier-date rows of the reliability result (the check I already ran with `compare.sql`). | Delete dataset `shp01`, its subscription and its folder. The old path was never switched off. |
| 3. Cutover and clean-up | The dashboard and the freshness alert (40 minutes) point at `shp01`. The rail lanes and the weekly SFTP fetch are switched on. After the comparison period, Dataflow is stopped and the Kafka node is removed. | The new path serves Alpine. The old `freight` dataset stays read-only for 30 days. | The dashboard and the alert show the same numbers as before for a full week, and the alert still fires in a test. | Point the dashboard back at `freight` and restart the Dataflow job, which stays in Terraform until the old dataset is deleted. |
| 4. Later | Shippers 2 to 25 are onboarded with the same module. Then the API, the daily benchmark and the hourly cross-region copy, in that order. | Everything above | Each new shipper: its own dataset exists, and no query as another shipper returns its rows. | Remove that shipper's module call. |

## The data

- **What moves, and how:** the raw archive is the source of truth, about 40,000 small files in `cc-sandeep-raw`. They are copied into the shipper folder in small batches with a timeout and retries (the same way I recovered the export in session 9, where one big copy hung twice). BigQuery tables for Alpine are rebuilt from that archive, with the schema version 2 field names read in the SQL view. Nothing is moved by hand in the console.
- **How you check nothing was lost:** I compare, between old and new, the number of files in the archive (40,141), the number of events per day, the total arrivals (18,365) and the 18 carrier-date rows of the reliability result. A mismatch stops the phase.
- **What you delete, and when:** the old dataset `freight` is deleted 30 days after cutover, and the old archive folder only after the copy is verified. A departing shipper's data is deleted within 30 days: drop its dataset, delete its archive folder and its subscription. BigQuery keeps dropped data for up to 14 days (time travel and fail-safe), so the whole deletion is done well inside the 30 days.

## Cost while you migrate

Running old and new side by side costs both at once. The old live path (Kafka node and Dataflow worker) costs about $245 a month, so two weeks of overlap is about **$115 once**. The new path adds about $2 for Alpine in that period. I would keep the overlap to two weeks, because that is long enough to see a full cycle, including the weekly rail file.