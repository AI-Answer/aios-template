# Brief

> The daily read of what happened across the business while you weren't looking. Runs every morning on a schedule, and any time you type `/brief`. Pulls from every source that's connected, skips the ones that aren't, and never blocks on a missing one.

## What this produces

One file at `outputs/briefs/YYYY-MM-DD.md`, plus a short push notification with the two or three things that actually need the person. The file is the record. The notification is the point: if a brief runs and nobody hears about the thing that needed them, the run failed.

## The sources

Each row is independent. A source that isn't set up gets one line in the "Not connected" section and the brief carries on. Never stop the whole run because one tool is missing.

| Source | How to reach it | Looks for |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads`, or `python3 scripts/gmail_tool.py` if the MCP connector isn't attached | Mail that needs a human reply |
| Calendar | `python3 scripts/calendar_tool.py today` | Today's meetings, and anything in the next 24 hours |
| Slack | `composio execute SLACK_...` | DMs and @-mentions since the last brief |
| Stripe | `composio execute STRIPE_...` | Yesterday's charges, refunds, failed payments, churn |
| Bookedin | `mcp__bookedin__*` | New and cancelled bookings |

To add a source later: connect it (`composio search "<the thing>"`, then `composio link <toolkit>`), add a row to this table, done. No other file needs touching.

## How to run it

**1. Work out the window.** Read the most recent file in `outputs/briefs/`. The window runs from that brief's timestamp to now. No previous brief means the last 24 hours.

**2. Pull every source in parallel.** One call per source, all in the same message. Give each one about 30 seconds; a source that hangs or errors is "not connected" for today, not a reason to stop.

**3. Sort what came back into four buckets.**

- **Needs you** — someone's waiting on a reply, a payment failed, a lead came in, a deadline is today. Name the person, say what they want, say what happens if it waits.
- **Money** — yesterday's revenue, refunds, failed charges, new and cancelled subscriptions. Numbers, with the comparison to the day before.
- **Worth knowing** — happened, doesn't need a decision. Two lines each, maximum.
- **Noise** — counted, not listed. "41 newsletters and notifications" is the whole entry.

The bar for "needs you" is whether a real person is blocked or money is moving. A newsletter with an urgent subject line is noise. A three-day-old thread from a co-founder is not.

**4. Write the file** to `outputs/briefs/YYYY-MM-DD.md` using the shape below.

**5. Write the ledger row** to `ledger/<seat>.md`:
`- YYYY-MM-DD HH:MM · <seat> · ops/note · Daily brief: <the one-line headline>`

**6. Send the notification.** `PushNotification`, with the summary wrapped in `<routine_summary>` tags. First sentence is the phone banner, so it carries the single most important thing. The rest becomes the email, so it should be enough to act on without opening anything.

Skip the notification only when the brief is genuinely empty: nothing needing a reply, no money movement, nothing new. Silence is the right call on a quiet day, and it's what keeps the notification meaningful on a loud one.

## The shape of the file

```markdown
# Brief, <weekday> <D Month YYYY>

<One sentence. The thing they'd want to know first.>

## Needs you
- **<Who or what>** — <what they want, and by when>

## Money
- <Yesterday's revenue, vs the day before>
- <Failed charges, refunds, cancellations>

## Worth knowing
- <thing>

## Quiet
<N newsletters, N notifications, N automated alerts.>

---
Sources: <the ones that ran>. Not connected: <the ones that didn't, and what would fix each>.
```

## Rules

`reference/writing-style.md` applies here like everywhere else. No em dashes, contractions throughout, no "In today's fast-paced" openers.

Write for someone reading on a phone at 7am who has thirty seconds. If a section has nothing in it, cut the heading rather than writing "nothing to report."

Never invent a number. A source that didn't return goes in "Not connected", not into the money section as a zero. A zero and a missing reading are different facts, and the difference matters when the reading is revenue.

## Adding this to the schedule

The routine already exists (`morning_routine`, 07:00 UTC daily, one fresh session per firing). To change the time, update the trigger's cron rather than making a second one. Two briefs a day is two notifications a day, which is how a useful routine turns into one that gets muted.
