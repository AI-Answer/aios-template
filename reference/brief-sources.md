# Brief sources

> What `/brief` pulls every morning, whose messages always matter, and what gets thrown away. Edit this file rather than the command. Say "add X to my brief" and Claude edits it for you.

## Sources

| Source | Status | Notes |
|---|---|---|
| Gmail | live (Gmail connector) | Inbox, last 24h |
| Slack | not connected | One-off: `composio link slack`. Then DMs, mentions, and the channels listed below |
| Stripe | not connected | One-off: `composio link stripe`. Then charges, refunds, failed payments, cancellations |
| Google Calendar | not connected | One-off: `python scripts/google_auth.py`. Then today's meetings |
| GitHub | live (github connector) | Failed workflow runs and review requests on repos the workspace can see |
| bookedin | needs authorising | Connector's in the account but not logged in. Authorise it in claude.ai connector settings |

Add a row when a tool joins the stack. `/brief` reads this table and pulls whatever says "live".

## Always matters

Anything from these people or addresses goes in the brief whatever it says:

- (add clients, your accountant, your co-founder, key suppliers)

## Slack channels worth reading

DMs and direct mentions are always in. Beyond that, only these:

- (add the two or three channels where decisions actually happen)

## Noise

Dropped silently, never mentioned:

- Newsletters and marketing (currently the bulk of the inbox: juliangoldie.com, sophronsolutions.com, benai.co, scalesystems.io, tikscale.net, acquire.com, josemafernandez.com, liamottley.com)
- Realtor.com listing alerts
- Receipts for the company's own subscriptions, unless the payment failed
- Slack channel joins, integration posts, standup bots

## Thresholds

- **Money:** flag any single payment over 500 either way, and every failure, refund or dispute regardless of size
- **Email:** a human waiting more than 24 hours gets flagged as late
- **Repeats:** a broken thing that showed up in yesterday's brief and is still broken gets one line saying how many days it's been running

## Delivery

Weekday mornings at 07:00 UTC, via the `morning_routine` schedule. Lands as a phone notification carrying the whole brief, and gets filed at `outputs/briefs/YYYY-MM-DD.md`.

Quiet morning means no notification. The file still gets written.
