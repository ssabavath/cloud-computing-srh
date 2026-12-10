# ADR 004: One BigQuery dataset per shipper

## Status
Proposed

Date: 2026-12-10

## Context
Launch customer: SHP01 Alpine Outdoor. After the funding round the platform serves 25 shippers, with about four times today's events (today about 145,000 events in one dataset, `freight`). Alpine's budget becomes $15 per shipper per month and its freshness relaxes to 1 hour.

Three requirements in the brief depend on how I keep shippers apart: no shipper may ever see another's shipments, rates or results; a leaving shipper's data must be deleted within 30 days, including the raw archive; and onboarding the 25th shipper must not need a redesign.

## Options considered
1. **One shared set of tables with a `shipper_id` column**, and row-level access policies so each shipper reads only its rows. Cheapest to run: one pipeline, one schema. But isolation depends on every policy and every query being right: one mistake exposes all shippers. Deleting a shipper means deleting rows from big tables, and I could not easily prove to an auditor that nothing is left.
2. **One BigQuery dataset per shipper**, plus one archive folder per shipper and one filtered Pub/Sub subscription per shipper. Isolation is set once, at the dataset, and a leaving shipper's data is removed by dropping one dataset and one folder.
3. **One Google Cloud project per shipper.** The strongest isolation, and cost per shipper is read straight from the bill. But 25 projects each need their own alerts, quotas, service accounts and Terraform state, so onboarding is heavy and the fixed cost per shipper is higher.

## Decision
We chose **option 2, a dataset per shipper**, because it gives isolation and deletion that I can explain and check, without the overhead of a project per shipper. Raw events stay in one shared topic and are split by a `shipper_id` message attribute. Only the shared benchmark dataset holds data from several shippers, and it holds averages only. If one shipper needs stricter separation, such as launch secrecy or a pharma audit, it can be moved to its own project later.

## Consequences
- **Cost:** BigQuery datasets cost nothing by themselves. Per shipper I expect about $3 to $5 per month for subscription traffic, storage and queries (the full table is in `docs/cost-estimate.md`), against a budget of $15. The 26th shipper adds one dataset, one subscription and one folder.
- **Freshness:** unchanged: events reach the shipper's dataset within the hour.
- **Complexity:** one Terraform module "shipper" creates the dataset, subscription, archive folder and labels. There are 25 datasets to monitor, and the reliability query runs once per shipper.
- **What gets harder:** a schema change must be rolled out to all datasets (one module version). The benchmark has to read across every dataset with a service account that can read all of them and write only averages. Analysis across shippers is no longer a single query.