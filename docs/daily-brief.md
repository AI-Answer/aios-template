# Daily brief

What runs every morning at 07:00 UTC, where it puts things, and how to add a source.

## The parts

**The command:** `.claude/commands/brief.md`. It defines the sources, the four buckets, the file shape and the notification rule. Everything about what the brief says lives there.

**The schedule:** a trigger named `morning_routine`, cron `0 7 * * *`, one fresh session per firing. It was created before this doc existed and it fires the prompt that asks for the brief. To move the time, update that trigger's cron. Making a second daily trigger gives the founder two notifications a morning, which is how a useful routine gets muted.

**The output:** `outputs/briefs/YYYY-MM-DD.md`, one file per day, committed. The newest file also sets the window for the next run: the brief covers everything since the last one.

**The ledger row:** each run writes `ops/note` into `ledger/<seat>.md` with the day's headline.

## Source status, as of 2 August 2026

| Source | State | What's needed |
|---|---|---|
| Gmail | Working | Nothing. The Gmail MCP connector is attached and reading. |
| Stripe | Not connected | Install the Composio CLI, then `composio link stripe`. |
| Slack | Not connected | Same CLI, then `composio link slack`. |
| Google Calendar | Not connected | An OAuth client JSON at `credentials/google-client.json`, then `python3 scripts/setup_google_oauth.py`. |
| Bookedin | Attached, not authorized | Authorize the connector from claude.ai connector settings. |

All four gaps need a browser and a person, so a scheduled run can't close them on its own. Until they're closed the brief says so in its footer rather than reporting a zero, because a missing revenue reading and a revenue of zero are different facts.

## Adding a source

1. `composio search "<the thing you want>"` to find the action slug.
2. `composio link <toolkit>` for the one OAuth screen.
3. Add a row to the source table in `.claude/commands/brief.md`.
4. Update the table above.

Nothing else needs changing. The command pulls every row in its table in parallel and drops anything that doesn't answer.

## Why it degrades instead of failing

A brief that stops because Slack is down is a brief that stops. Each source is pulled independently, given about thirty seconds, and written off for the day if it doesn't come back. The footer names what was missing so the founder can tell the difference between a quiet day and a broken pipe.
