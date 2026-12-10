# ADR 003: BigQuery for serving, Databricks for exploration

## Status

Accepted. Date: 2026-12-10

## Context

I built the reliability result in BigQuery (SQL in `docs/reliability.sql`, dataset `freight`) and again as a lakehouse in Databricks Free Edition (bronze, silver and gold tables, `docs/freight-lakehouse.ipynb`). Both produce 18 carrier-date rows and 18,365 arrivals.

## Options considered

1. **BigQuery:** no cluster to run, tables partitioned and clustered (`schedules` by `planned_departure` and `carrier_code`), billed per query and per GB stored. Dashboards and scheduled SQL work directly on it.
2. **Databricks:** Delta tables, time travel, notebooks and MLflow. I used it to find the schema-version-2 events and to test a model: carrier explains reliability (accuracy 0.724) while lane alone does no better than always saying "on time" (0.558). The free edition does not bill, but a paid workspace would add cluster cost that I have not estimated.

## Decision

Alpine Outdoor's platform is served from **BigQuery**. Databricks stays an analysis tool for questions like the carrier model, not part of the monthly platform.

## Consequences

- **Cost:** BigQuery storage and queries for this volume are a few cents (€0.02 in my bill).
- **Freshness:** the live table is updated by the Pub/Sub subscription, with no cluster start-up time.
- **What gets harder:** two places hold logic (SQL here, a notebook there); I keep the SQL as the source of truth and copy changes into the notebook.
