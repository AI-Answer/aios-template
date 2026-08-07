# Brief

> The daily read of the business. Pulls the last 24 hours out of every tool the company runs on, throws away the noise, and hands back the short list of things that actually want a human. Runs on a schedule every morning, and by hand any time you want a fresh read.

Read `reference/brief-sources.md` first. That file decides which tools get pulled, whose messages always matter, and what counts as noise. If it's missing, fall back to the defaults in the table below and say so in one line at the end.

## Phase 1: Pull everything at once

Fire every source in the same batch. A brief that takes four minutes because it queried one tool at a time is a brief nobody reads.

| Source | How to reach it | Window | What to bring back |
|---|---|---|---|
| Gmail | Gmail connector, or `python scripts/gmail_tool.py inbox` | 24h | Anything from a human, anything asking a question, money, contracts, anything from the always-matters list |
| Calendar | `python scripts/calendar_tool.py today` | today | Every meeting, with times and who's on it |
| Slack | `composio execute SLACK_...` (search `composio search "slack unread mentions"`) | 24h | DMs, direct mentions, anything in the channels the config names |
| Stripe | `composio execute STRIPE_...` (search `composio search "stripe recent charges"`) | 24h vs the day before | Money in, refunds, failed payments, cancelled subscriptions, disputes |
| Anything else in the config | Composio first, then whatever skill covers it | 24h | Per the config |

**One dead source never kills the brief.** If a tool isn't connected, times out, or needs a login, note it in a single line under "Couldn't reach" and carry on with the rest. Never stop to ask which tools to connect, and never dump the error.

## Phase 2: Cut it down

Most of what comes back is noise. The brief is what's left after you're ruthless.

Keep:
- A real person waiting on an answer
- Money that moved, in either direction, and anything that failed
- A deadline, a meeting, a commitment made in writing
- Something broken: a failed job, a bounced payment, a service down
- A first from a customer: new signup, new booking, first payment, cancellation

Drop, without mentioning it:
- Newsletters, marketing, cold outreach, product announcements
- Receipts for things the business bought unless something failed
- Automated notifications that repeat daily and always say the same thing
- Anything already covered in yesterday's brief and unchanged

The test for every line: could the person do something about this today? If not, it's noise, whatever tool it came from.

## Phase 3: Write it

Save to `outputs/briefs/YYYY-MM-DD.md`. Shape:

```
# Brief, <weekday> <D Month YYYY>

**<One sentence on the state of things. The single most important fact of the morning.>**

## Needs you today
- <thing> · <where it came from> · <what doing something about it looks like>

## Money
<In, out, failures, against yesterday. One or two lines. Say "no movement" if there wasn't any.>

## Calendar
- <HH:MM> <what> <who>

## Worth knowing
- <things that matter but don't need action today>

## Couldn't reach
- <source> · <one line on why, and the one-off fix>
```

Rules for the writing: `reference/writing-style.md` applies, same as everything else here. Specifics over adjectives, so "3 failed payments, $840" and not "some payment issues". Names and numbers, never "several stakeholders". If a section has nothing in it, cut the whole heading rather than writing "nothing to report".

**Length.** Under 300 words. If it's longer than a phone screen, the filter in Phase 2 wasn't ruthless enough.

**Quiet mornings are allowed.** No action items and no money movement means a three-line brief, and that's the correct output. Padding a quiet day is how a daily brief dies.

## Phase 4: Get it to the person

If this ran on a schedule with nobody watching, send a push notification carrying the whole brief, not a pointer to it. A notification that says "your brief is ready" wastes the only channel that reaches them.

Skip the notification entirely when the brief is genuinely empty: nothing needing action, no money movement, no dead sources. The file still gets written. Their attention is worth more than the confirmation that all's well.

If someone's in the chat, print the brief and skip the notification.

## Phase 5: Log it

One ledger row in `ledger/<seat>.md`, per the standing rule:

```
- YYYY-MM-DD HH:MM · <seat> · ops/note · brief: <the headline in six words>
```

Commit the brief and the row together. Push.

## When a source isn't connected yet

Say it once, in "Couldn't reach", with the exact one-off fix and nothing more:

- Slack: `composio link slack`, one OAuth screen
- Stripe: `composio link stripe`
- Gmail: `composio link gmail`, or the Gmail connector in claude.ai settings
- Calendar: `python scripts/google_auth.py` to authorise Google once

Repeat it in every brief until it's fixed. It's a thirty-second job that makes the next brief better, and a quiet gap is worse than a repeated line.
