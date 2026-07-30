# Brief

> The daily read on the business. Fires unattended at 07:00 via the `morning_routine` schedule, and runs on demand any time you type `/brief`. Pulls from whatever's connected, says plainly what isn't, and pushes the result to your phone.

## What this is for

One screen that answers "what needs me today, and did anything break overnight." Not a digest of everything that arrived. Five items at most in the section that matters.

## Step 1: See what's actually connected

Never assume a source is live. Check each one, then work with what answered.

| Source | How to check | If it's dark |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads` | Say so. Without email there's almost no brief; flag it loudly. |
| Slack | look for `mcp__*slack*` tools, else `composio search "slack"` | Note it under Not connected. Don't fake it from Slack notification emails without labelling them as such. |
| Stripe | look for `mcp__*stripe*` tools, else `composio search "stripe"` | Note it. Revenue lines get omitted, not estimated. |
| Calendar | `mcp__*calendar*`, else `python scripts/calendar_tool.py` | Skip the schedule section. |
| bookedin | `mcp__bookedin__*` | Needs OAuth; note it once, don't retry every run. |
| GitHub | `mcp__github__*` | Only reaches repos in this session's scope. Deploy failures for out-of-scope repos still show up as Gmail notifications; report those from the email and say the detail wasn't reachable. |

`composio` isn't installed in the scheduled environment and `composio login` needs a browser, so on an unattended run treat any Composio-only source as dark. Don't burn the run trying to install it.

## Step 2: Pull

**Gmail.** Two searches, not one. The wide one gets the volume count; the narrow one gets the signal.

```
in:inbox newer_than:1d                                                          # volume
in:inbox newer_than:2d -category:promotions -category:updates -category:social -category:forums   # signal
```

The narrow query is what matters. Marketing lands in the excluded categories, so what survives is usually real people and real alerts. Also worth a pass for things that shout:

```
in:inbox newer_than:3d (subject:"action required" OR subject:restricted OR subject:suspended OR subject:failed OR subject:declined OR subject:"past due")
```

Open a thread with `get_thread` before it earns a line. A snippet is enough to spot a candidate, never enough to describe it.

**Slack** (when live): mentions and DMs from the last two days that end in a question you haven't answered. A channel-wide @here anyone could take isn't yours.

**Stripe** (when live): yesterday's charges, refunds, failed payments, and any subscription that went past due or cancelled. Compare against the day before, and say which direction it moved.

**Calendar** (when live): today's events, plus tomorrow's if anything needs prep tonight.

## Step 3: Sort

Three buckets. Most things get dropped, and that's the job.

**Needs you.** It costs something to leave until tomorrow. Someone's blocked on your reply, a window closes, money stopped moving, or something's down. Every line carries a real detail: an ID, an amount, a name, a timestamp. Cap it at five. If you have eight candidates, the three you cut weren't urgent.

**Moving.** Closed on its own, or someone else picked it up. One line each, glance-and-forget.

**Not connected.** The sources that were dark this run, and the one action that fixes each. Keep it to a line per source. Drop this section entirely once everything's live.

Anything still unread after 24 hours that says "action required" or names a restriction, suspension, or failure goes at the top of Needs you, with how long it's been sitting. That's the class of thing a daily brief exists to catch.

## Step 4: Write it

`reference/writing-style.md` applies. No em dashes, no "delve", no throat-clearing before the first fact. The first line of the brief is the most important thing that happened, stated flatly.

Save to `outputs/briefs/YYYY-MM-DD.md`. Then push it.

## Step 5: Push it to the phone

Unattended runs reach the founder through `PushNotification` and nowhere else. Text written only into the session is text nobody reads.

Send one when Needs you has anything in it, or when a source went dark that was live yesterday, or when the run itself broke. Lead with the single most important sentence, because that becomes the phone banner. Then enough detail underneath to act without opening the workspace.

```
<routine_summary>
[most important thing, one sentence]

[the rest of Needs you, one line each]
</routine_summary>
```

Stay quiet when Needs you is empty and every source answered. A brief that pings every morning regardless gets muted inside a week, and then it's worth nothing on the morning it matters.

## Step 6: Log it

One ledger row, per the standing rule in CLAUDE.md:

```
- YYYY-MM-DD HH:MM · <seat> · ops/note · daily brief: <the headline, compressed>
```

Commit the brief and the row together.

## Wiring

The schedule is trigger `morning_routine`, `0 7 * * *`, push notifications on, email off. It carries its own MCP connections, so connecting Slack or Stripe to your account isn't enough on its own; the trigger has to carry them too. Check with `mcp__Claude_Code_Remote__list_triggers` and read `mcp_connections`.
