---
term: Bot traffic
aliases:
  - Automated traffic
  - Non-human traffic
definition: Visits made by software rather than by a person acting on their own intent. It ranges from search crawlers and uptime monitors to scrapers and fake form submissions, so one number rarely describes it.
signals:
  - automated-traffic
questions:
  - real-traffic
related:
  - ai-crawler
  - ai-agent
  - invalid-traffic
  - ga4
---

GA4 removes the bots on an industry list and nothing else, and every other tool has its own rule. We agree one definition with the client and [report a range](principle:flag-dont-filter) rather than one filtered number.
