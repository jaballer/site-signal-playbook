---
title: Automated traffic share
layer: integrity
phases:
  - baseline
  - report
question: How much of the traffic we report is people?
definition: The share of sessions in each of four states (automated, suspected, unknown and likely human), under one written definition the client has agreed.
source: GA4 explorations, CDN or server logs, and the CRM's spam and disqualification fields
capture: "Record the agreed definition in the measurement setup record. Each month, report sessions and key events three ways: all traffic, without automated, and without automated or suspected."
read: The unknown share is shown and stable, and no report quotes one filtered number alone
---

GA4 removes known bots before the data reaches any report, and it doesn't say how many. A clean-looking GA4 number has already been filtered once, by a rule nobody on the account chose. Say so in the integrity notes.
