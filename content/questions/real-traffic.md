---
order: 11
question: How much of our traffic is real?
askedBy: A marketing leader after a spike that produced no leads, or a CFO asking what the paid budget bought.
timebox: 45 min
expect: "A range, not one number: sessions and key events with and without suspected automation, and the share that can't be classified."
steps:
  - "Write down every place a bot rule already runs: GA4 data filters, the tag manager, the CDN or firewall, form spam protection, and the CRM's disqualification rules. Note what each one counts (a hit, a session, a form submission or a lead)."
  - In GA4, open **Reports → Acquisition → Traffic acquisition** for the last 90 days. Look for channels where sessions rose but engagement rate and key events didn't.
  - "Open **Explore** and build a free-form table of sessions, engaged sessions and key events by **Hostname**, then by **Screen resolution**, then by **Country** and **Session source / medium**. Flag rows with many sessions, almost no engagement and no key events."
  - Ask whoever runs the CDN or server for a month of requests by user agent. Compare the [AI crawlers](term:ai-crawler) and other bots there with what GA4 shows; most of them never run the GA4 tag.
  - In the CRM, count leads from the period marked as spam, duplicate or invalid, and compare with GA4 key events for the same forms.
  - Label each suspicious segment automated, suspected or unknown, and restate sessions and key events three ways.
read:
  - GA4 removes known bots automatically and doesn't show how many, so the question is what's left, not whether filtering exists.
  - A segment with heavy sessions and no key events is a reason to look closer, not proof. Paid display traffic often looks the same.
  - Missing evidence means unknown. [Don't count a session as human](principle:unknown-is-not-human) because nothing flagged it.
  - If the gap between the two filtered views is narrow, say so and move on. If it's wide, it belongs in the report's integrity notes every month.
beforeYouStart: You need GA4 Explore access, someone who can pull CDN or server logs, and read access to lead status in the CRM.
script: "Of [N] sessions in [period], about [X]% look automated and another [Y]% are suspected. Key events move by [Z]% when both are removed, and [U]% of sessions can't be classified either way."
signals:
  - automated-traffic
  - ai-crawler-access
  - organic-sessions
  - change-log
diagnostics:
  - traffic-spike-no-leads
  - numbers-look-wrong
plays:
  - define-bot-traffic
  - measurement-foundations
related:
  - trust-the-numbers
  - ai-traffic
pages:
  - measurement
---
