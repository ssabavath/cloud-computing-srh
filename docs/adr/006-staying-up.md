# ADR 006: Stay up with managed services in one region, copy to a second region later

## Status
Accepted

Date: 2026-12-11

## Context
The Session 11 brief asks the platform to stay up when parts fail: 99.5% availability, and a region loss may cost at most one hour of data. Alpine's budget is $15 per shipper per month. Today Kafka runs on one GKE node in one zone and Dataflow on one worker, so a zone failure stops the live path.

## Options considered
1. **Make my own parts zone-resilient.** Three Kafka nodes and two Dataflow workers cost about $605 a month, or about $24 per shipper at 25 shippers. That is over $15.
2. **Use managed services that already span zones.** Pub/Sub and BigQuery keep running if one zone goes down, and cost nothing extra for that.
3. **Run a full second region at all times.** Strongest protection, but it roughly doubles the platform cost and the budget cannot cover it.

## Decision
We chose **option 2 now**, and an **hourly copy of the archive and each dataset to a second EU region later** (about $4 a month for all 25 shippers), plus Pub/Sub message retention. A region loss then costs at most one hour of data. The copy comes later because it needs to be counted at 25 shippers first, and a zone failure is much more likely than a region failure.

## Consequences
- **Cost:** about $1.52 per shipper per month in total, including the $0.16 per shipper for the later region copy, against a budget of $15.
- **Freshness:** unchanged: within the hour.
- **Complexity:** fewer parts to run than before. The region copy adds one scheduled job to monitor.
- **What gets harder:** until the region copy exists, a full region loss could lose more than one hour of data. If the cost does not fit later, I would tell the company that the region promise needs a higher price.