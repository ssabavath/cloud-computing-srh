# Prompts for the redesign (Session 11 and 12)

## Prompt 1: impact table
**What I asked:** I asked Claude to help me work out how the new brief (25 shippers, $15 budget, rail lanes) changes my platform.

**What I changed in the output:** I re-created impact.md in the Editor, because a long paste in the terminal broke the file.

## Prompt 2: cost at 25 shippers
**What I asked:** I asked Claude to estimate the cost for 25 shippers and for the 26th shipper.

**What I changed in the output:** I changed the ADR 004 cost line from "$3 to $5" to "about $1.50 per month". I also fixed the budget in cost-estimate.md from 50 euro to $20, because the 50 euro was a different alert.

## Prompt 3: ADR 005 and 006
**What I asked:** I asked Claude to write ADRs for removing Kafka and Dataflow, and for staying up.

**What I changed in the output:** I changed nothing in the text, but I checked the numbers against cost-estimate.md and I marked ADR 001 as replaced by ADR 005.

## Prompt 4: why one subscription per shipper
**What I asked:** I asked Claude why my design uses one Pub/Sub subscription for each shipper, and how to answer the professor's two questions from the board. Claude drafted a paragraph for section 5 of my report.

**What I changed in the output:** I changed nothing in the text. I checked the cost of $0.10 per shipper against cost-estimate.md and against ADR 004. I did not add Claude's idea of a catch-all subscription, because it is not in my design, so the report says the missing shipper_id risk has no fix yet.
