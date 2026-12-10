# ADR 002: Pub/Sub, not Kafka, for Alpine Outdoor

## Status

Accepted. Date: 2026-12-10

## Context

Customer: SHP01 Alpine Outdoor. Targets: freshness 15 minutes, 55% on time on every lane, budget $20 per month.

I ran both. In Session 5 I ran Kafka (Strimzi) on a GKE node, and in Session 6 I used Pub/Sub with a dead-letter topic.

## Options considered

1. **Kafka on GKE:** a replayable log, with offsets that let me rerun history (I did this in Session 8: replay through Spark, final lag 0). It needs one e2-standard-4 node running all month, plus its disks and the operator.
2. **Pub/Sub:** managed, no servers, a dead-letter topic for events that fail. The first 10 GB per month is free. About 145,000 events is a tiny volume.

## Decision

Alpine Outdoor uses **Pub/Sub**. Replaying history is covered by the raw archive in Cloud Storage (`cc-sandeep-raw`, about 40,000 files), which I reloaded when I needed to.

## Consequences

- **Cost:** about $2 per month for Pub/Sub, against about $115 for the Kafka node.
- **Freshness:** the "oldest unacked message" metric gives me one number to alert on (10-minute alert).
- **What gets harder:** no replay from a log with offsets. A bad run must be repaired from the archive.
- **When I would choose Kafka:** a shipper with many events per second, several readers of the same stream, or a need to replay often. That would be a different shipper with a different budget.
