# ADR 005: Replace Kafka and Dataflow with Pub/Sub into BigQuery

## Status
Accepted

Date: 2026-12-11

## Context
Launch customer: SHP01 Alpine Outdoor. After the Session 11 brief its redesign budget is $15 per shipper per month (its own platform budget is now $40, it was $20), and its freshness target relaxes from 15 minutes to 1 hour. The platform will serve 25 shippers.

Left running, my live path costs about $250 a month: Kafka on GKE about $115 and a Dataflow worker about $130 (docs/cost-estimate.md). Alpine now needs data within the hour, so it does not need streaming.

## Options considered
1. **Keep Kafka and Dataflow.** Shared across 25 shippers they would cost about $10 per shipper and fit the budget, but they run in one zone, so a zone failure breaks the 99.5% availability requirement.
2. **Make Kafka and Dataflow zone-resilient.** Three Kafka nodes (about $345) and two Dataflow workers (about $260) is about $605 a month, or about $24 per shipper. That is over $15.
3. **Pub/Sub writes straight into BigQuery with a BigQuery subscription.** No workers to run. Pub/Sub and BigQuery are managed services that survive a zone failure.

## Decision
We chose **option 3**, because it meets the 1-hour freshness target at a cost far below $15 per shipper, and managed services give zone resilience without extra nodes.

## Consequences
- **Cost:** about $1.52 per shipper per month at 25 shippers, against a budget of $15.
- **Freshness:** within the hour, against the 1-hour target.
- **Complexity:** much less to run. No Kafka node or Dataflow worker to monitor. Validation moves into a SQL view.
- **What gets harder:** no replay from a Kafka log (the Cloud Storage archive can still be reloaded), and no strict Beam checks. If a shipper later needs seconds-level freshness, this decision has to be revisited.