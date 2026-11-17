---
order: 10
title: Traffic spiked, nothing else moved
inTheField: Sessions jump by a third in a week. Leads, demo requests and pipeline are flat. Someone wants to celebrate the spike in the monthly report, and someone else wants to block a country. Both are premature.
steps:
  - title: Check the change log first
    detail: A new tag, a consent banner change or a campaign launch explains more spikes than bots do. If something shipped the day the spike began, start there.
  - title: Find where the spike sits
    detail: In GA4's Traffic acquisition report, break the spike down by channel, source, landing page and country. Real demand rarely arrives through one source, on one page, from one place.
  - title: Compare engagement and key events for that segment
    detail: Near-zero engagement time and no key events across thousands of sessions points to automation. Normal engagement with no key events points to the page or the offer instead.
  - title: Look at hostname and screen resolution
    detail: Sessions on a hostname that isn't the client's mean someone is sending hits straight to the GA4 property. One unusual screen size across a whole segment is a common mark of an automated browser.
  - title: Rule out AI assistants landing in Direct
    detail: Some AI apps strip the referrer, so their visitors arrive as Direct. Visits that land on deep pages already cited in AI answers, and that engage, are more likely people than bots.
  - title: Ask for the CDN or server logs for the same days
    detail: If requests to the site didn't rise, the spike never reached it and was sent to GA4 directly. If they did, the user agents and networks behind them usually settle the question.
  - title: Label it, don't delete it
    detail: Mark the segment automated, suspected or unknown, report the month with and without it, and add a GA4 annotation and a change log entry.
  - title: Decide on blocking last
    detail: A country block removes real buyers along with the spam. A challenge shown only to suspected sessions costs real visitors less. Either way it's the client's decision, in writing.
plays:
  - define-bot-traffic
  - measurement-foundations
signals:
  - automated-traffic
  - organic-sessions
  - change-log
  - ai-referrals
questions:
  - real-traffic
  - trust-the-numbers
---
