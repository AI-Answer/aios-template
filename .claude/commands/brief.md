# Brief

> Daily catch-up across the tools the business runs on. Pulls the last 24 hours from every connected source, separates what needs the founder from what doesn't, writes it down, and pushes a notification only when something actually needs them.
>
> Runs unattended at 07:00 UTC via the `morning_routine` schedule. Also runs on demand: say "run my brief".

## The rule that makes this useful

**Most of what lands in a day needs nothing.** A brief that lists 37 newsletters is worse than no brief, because it trains the founder to stop reading it. Every item that reaches the output has to survive one question: *would they do something differently if they knew this?* If not, it gets counted, not listed.

Noise gets a number. Signal gets a line.

## Phase 1: See what's actually connected

Never assume a source is there. Check each one, and carry on with whatever answers.

| Source | How to check | If it's missing |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads` responds | Note it, skip the section |
| Slack | Slack tools present in the tool list | Mark "not connected" in the output |
| Stripe | Stripe tools present in the tool list | Mark "not connected" in the output |
| Calendar | `scripts/calendar_tool.py` runs and `.env` holds Google OAuth | Mark "not set up" |
| bookedin | `mcp__bookedin__*` tools respond without an auth error | Mark "needs authorising" |
| Anything else | `ListConnectors`, look for `connected: true` and `enabledInChat: true` | Ignore |

A source that's connected but returns nothing is a real answer ("no payments yesterday"). A source that isn't connected is a gap. Those two are different and the brief says which is which.

## Phase 2: Pull the last 24 hours

### Gmail

Three passes, because one query can't tell a client from a mailing list.

1. **Needs a reply.** `in:inbox newer_than:1d category:primary -from:me` plus anything where the founder is in `to:` rather than `bcc:`. Real people, addressed directly.
2. **Threads they started.** `in:sent newer_than:7d` cross-checked for replies. Someone answering a pitch or an invoice matters more than anything cold.
3. **Everything else.** Count it, bucket it (newsletters, cold outreach, platform notifications), don't list it.

Read full bodies only for pass 1 and 2, and only when the snippet doesn't settle it. Pulling 30 full emails wastes the run.

Watch for the things a snippet hides: an invoice, a cancellation, a failed payment, a contract, a deadline with a date on it, anything from a bank, a tax authority, or a platform threatening to suspend an account. Those go to the top no matter which pass found them.

### Slack (when connected)

Direct messages first, then @-mentions, then channels where the founder is the one being asked. Skip channels that are pure bot traffic. Anything unanswered for more than a day gets flagged, because that's usually someone waiting.

### Stripe (when connected)

Yesterday's numbers against the day before, and the same weekday last week. Two comparisons, because one day means nothing on its own.

Report: payments taken, refunds, disputes, failed charges, new subscriptions, cancellations. **Failed charges and disputes lead**, even when the totals look fine, because those are the only lines with a deadline attached.

### Calendar (when set up)

Today's events with times, and anything tomorrow that needs preparing tonight.

## Phase 3: Write it

Save to `outputs/brief/YYYY-MM-DD.md`. Structure:

```
# Brief, <day> <date>

## Needs you
<Only items where they'd act. Each one: what it is, who it's from, what's the move. Empty is a fine answer, say "nothing".>

## Worth knowing
<Happened, no action. Two or three lines at most.>

## The numbers
<Stripe, or "not connected".>

## Today
<Calendar, or "not set up".>

## Noise
<Counts only. "31 newsletters, 4 cold pitches, 2 platform notifications.">

## Sources
<Which ones answered, which ones aren't connected.>
```

Follow `reference/writing-style.md`. No em dashes, use contractions, lead with the fact. Write it the way you'd tell someone over coffee, not the way a dashboard would.

## Phase 4: Tell them, but only when it's worth it

**Send a `PushNotification` when any of these is true:**

- Something sits under "Needs you"
- A payment failed, a dispute opened, or revenue moved more than 30% against both comparisons
- Someone's been waiting on a reply for more than a day
- A source that worked yesterday is broken today
- The run couldn't finish

**Stay silent when the answer is "nothing happened".** A quiet day earns no notification. This is the part that keeps the brief worth reading: it only ever interrupts when interrupting is right.

The message goes inside `<routine_summary>` tags. Lead with the single sentence they'd act on, because that becomes the phone banner. Everything after it becomes the email, so put enough there that they don't need to open the session.

## Phase 5: Record it

Write the ledger row (standing rule, no permission needed):

```
- YYYY-MM-DD HH:MM · <seat> · ops/note · Daily brief: <one line of what it found>
```

Then commit `outputs/brief/` and the ledger row.

## When a source breaks

Say which one and what it did, in one line, in the brief and in the notification. Don't retry more than twice, don't dump the error, and don't let a dead source stop the rest of the run. A brief covering three sources out of four still beats no brief.
