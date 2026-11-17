---
order: 19
title: Define and flag bot traffic
when: Nobody can say how much traffic is automated, teams quote different bot numbers, or a spike or a country block is about to change the report.
effort: M
firstSignal: weeks
owner: analytics
timing: The written definition takes a week or two. The first three-view report follows a full month of data.
steps:
  - List every bot rule already running, with what it counts, what evidence it uses and who owns it
  - "Agree one written definition with the client: the unit (the session), four states (automated, suspected, unknown and likely human), and one named owner"
  - "Decide what each use does with the label: traffic reports, conversion reports, ad platform conversions and experiments"
  - Keep internal, staging and customer traffic as separate labels, and treat AI assistants and [AI agents](term:ai-agent) as their own segment
  - "Flag rather than delete: report all traffic, without automated, and without automated or suspected, and show the unknown share"
  - Stop sending flagged conversions to ad platforms
  - Record the definition and every rule change in the change log, and mirror them as GA4 annotations
moves:
  - automated-traffic
  - change-log
dependsOn:
  - measurement-foundations
related:
  - ai-crawler-policy
watchOut: Don't block on a new rule straight away. Run it as a label for a month first, because a wrong rule removes real buyers. Country and screen-size rules are filters for a report, never proof that a visitor is a bot.
---
