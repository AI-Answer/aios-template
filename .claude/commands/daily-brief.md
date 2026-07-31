# Daily Brief

Pull one short brief of everything that moved overnight, across every tool this workspace can reach. Runs on a schedule each morning, and on demand whenever you ask for it.

## What it covers

Sources are checked in this order. Skip any that aren't connected and say so at the bottom of the brief, don't fail the run.

1. **Gmail** (`mcp__Gmail__search_threads`, already authorised)
   - `in:inbox newer_than:1d -category:promotions -category:social -category:updates -category:forums` for real mail
   - `newer_than:2d is:important -category:promotions` for anything Gmail flagged
   - `newer_than:2d (from:stripe.com OR subject:(payment OR invoice OR payout OR refund OR failed))` for money and system alerts
   - Anything from a client domain, a team address, or a lead form gets read properly. Newsletters get counted, not summarised.
2. **Slack** via the composio skill (`composio search slack`). Unreads and @-mentions in the last 24h.
3. **Stripe** via composio (`composio search stripe`). Yesterday's charges, failed payments, refunds, disputes, and any subscription that cancelled.
4. **Calendar** via `scripts/calendar_tool.py today`, or the Gmail invites if the OAuth token isn't on this machine.
5. **Bookings** via the bookedin MCP server, if it's authorised.

## Shape of the output

Write it to `outputs/daily-brief/YYYY-MM-DD.md` and keep it under a screen. Four sections, in this order:

- **Needs you today.** Things with a deadline, an SLA, or a person waiting. Name, number, and what the next move is. If there's nothing, say nothing here.
- **Money.** Stripe in, Stripe out, failures, cancellations. Compare to the day before when the numbers are there.
- **Noise, cleared.** One line counting what got ignored, so you know it was looked at.
- **Couldn't reach.** Every source that wasn't connected, and the one step that would fix it.

Then write the ledger row (`ledger/<seat>.md`, type `note`, area `ops`) and send the push notification. Lead the notification with the single most urgent item, not with "your brief is ready".

## Rules

- Prose follows `reference/writing-style.md`.
- Leads and client escalations always outrank product news, funding news, and anything from a newsletter.
- Never mark the run successful when a source was unreachable. The gap is the most useful thing in the brief.
- Read-only. The brief reports, it doesn't reply to anyone, archive anything, or move money.
