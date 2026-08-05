---
description: The daily brief. Sweeps every connected business tool and reports what actually needs the founder today.
---

# /brief

Runs every morning at 07:00 UTC from the `morning_routine` schedule, and on demand whenever
someone types `/brief`. The output goes out as a push notification, because a scheduled run
happens in a session nobody is watching.

The job is triage, not summary. Most of what arrives overnight is noise. The brief exists to
pull out the handful of things that would cost real money or time if they sat unread until
lunch.

## Sources

Sweep every one of these that's connected. Skip the rest quietly, then list what was skipped
at the bottom so the gap stays visible.

| Source | How to reach it | Status |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads` | connected |
| Slack | Composio (`composio link slack`) | not connected |
| Stripe | Composio (`composio link stripe`) | not connected |
| bookedin | `bookedin` MCP server | needs authorization |
| Calendar | `scripts/setup_google_oauth.py`, then the google-calendar skill | not set up |
| GitHub | `mcp__github__*` | connected, repo scope limited |

When a source moves from missing to connected, update this table in the same session.

## The Gmail sweep

Two searches cover it:

- `in:inbox newer_than:1d` for everything that landed overnight
- `in:inbox is:unread newer_than:7d` to catch anything important that slipped through

Then sort what comes back into the buckets below. Read the full thread body only for items
landing in "Needs you" or "Broken", never for newsletters.

## The buckets

**Needs you.** Something breaks, costs money, or expires if the founder doesn't act today.
Inbound leads with a response clock on them. Security alerts. Service cancellations and
releases. Breaking changes to an API something here depends on. Client replies waiting.

**Broken.** Failed CI runs, failed pipelines, downed services, error alerts. Name the repo or
service, the job that failed, and when.

**Money.** Payments, refunds, disputes, failed charges, subscription changes, tax and
compliance notices. Once Stripe is connected this bucket carries yesterday's revenue and any
failed charges.

**Fine.** Good news worth one line each. Approvals that came through, deploys that worked.

**Noise.** One line with a count. Never list newsletters individually.

**Not covered.** Every source that was skipped, and the one thing that would fix it.

Drop any bucket that's empty. A brief with two buckets is a good brief.

## Rules

Lead names, phone numbers, client contact details and revenue figures go in
`private/briefs/YYYY-MM-DD.md`, which git ignores. They never go into a committed file. The
push notification carries the full detail, because it reaches the founder's phone and inbox
and nowhere else.

Write it the way `reference/writing-style.md` says. Specific over vague, no throat-clearing,
lead with the thing that matters most.

Send the notification whenever anything lands in "Needs you", "Broken" or "Money", or when
the routine itself couldn't run. When every bucket comes back empty, send nothing. A quiet
morning shouldn't cost anyone their attention.

Write a ledger row either way.
