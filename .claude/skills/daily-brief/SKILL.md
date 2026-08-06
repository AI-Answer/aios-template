---
name: daily-brief
description: >
  Produce the morning brief across the business's own tools. Reads Gmail, Slack, Stripe and
  Calendar, separates real signal from newsletter noise, and writes a dated brief to
  outputs/daily-brief/. Runs unattended on a schedule and pushes a notification when something
  needs a human. Triggers on - daily brief, morning brief, what happened overnight, catch me up,
  what needs me today, my brief, run the brief, inbox summary, what did I miss.
user-invocable: true
---

# Daily brief

One job: tell the person what actually needs them today, and stay silent about everything else.

The brief runs unattended. Nobody is reading the session while it works, so the notification is the
deliverable and the written file is the record. A brief that finds a problem but doesn't notify has
failed.

## Sources

Read every source that's connected. Skip the ones that aren't and say so at the bottom of the brief
rather than quietly leaving them out.

| Source | How to reach it | Status as of 2026-08-06 |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads` (connector), or `scripts/gmail_tool.py` | Working |
| Slack | `composio execute SLACK_*` | Not connected, needs `composio link slack` |
| Stripe | `composio execute STRIPE_*` | Not connected, needs `composio link stripe` |
| Calendar | `scripts/calendar_tool.py` | Not connected, needs `python3 scripts/setup_google_oauth.py` |

Update that table whenever a source comes online. A stale table is worse than none, because the
brief starts claiming coverage it doesn't have.

None of the connection steps can be done by this skill. They all need a browser and someone clicking
approve. When a source is missing, name it, give the exact command that fixes it, and move on.

## Queries that earn their keep

Gmail, in rough order of value:

```
in:inbox newer_than:1d                                          # the raw overnight window
in:inbox newer_than:3d -category:promotions -category:social -category:updates -category:forums
newer_than:7d {invoice "payment failed" chargeback refund receipt subscription}
newer_than:7d from:*@<own-domain>                               # internal asks that went quiet
```

The `-category:` filter is the single most useful line here. It cuts the newsletter wall and leaves
leads, vendor alerts and real people.

Do not trust `is:important`. Gmail's importance flag is trained by open behaviour and one aggressive
marketing sender can capture it completely. Verify against the sender before believing it.

## What counts as signal

Promote anything in these shapes to the top of the brief:

- Something broke and is still broken. Failed CI runs, failed syncs, misconfigured domains, expired
  certs. A job that fails in under five seconds is almost always auth or config, not real work,
  and that's worth saying out loud.
- Money moved or is about to. Failed charges, refunds, chargebacks, auto-recharges, tax threshold
  notices, renewals.
- A person asked for something and got no reply. Especially internal. Check the age.
- Inbound leads, with how long they've been waiting. If the source promises a response time, quote
  it back.

Everything else is noise. Newsletters, listing alerts, social digests, product announcements and
marketing sequences get one summary line at the bottom, never their own section.

## Rules that keep it honest

**Report what you saw, not what you infer.** "Unread in your inbox" is a fact. "Nobody called this
lead" is a guess, and it's wrong whenever the mail went to a shared alias. Check the recipient list
before implying neglect, and say when work may have happened somewhere you can't see.

**Say when you couldn't check.** If a failing repo isn't in this session's scope, or an email
doesn't state the amount, write that down instead of leaving a confident-looking gap.

**Count things.** Nine leads, four days old, 28 threads, six from one sender. Numbers are what make
a brief scannable at 7am.

**No dumping.** Never paste raw tool output or a wall of subject lines into the brief. If it doesn't
need a decision, it gets a clause, not a bullet.

**Follow `reference/writing-style.md`.** No em dashes, no banned vocabulary, contractions on.

## Output

Write to `outputs/daily-brief/YYYY-MM-DD.md`. Sections, in order:

1. **Needs you today**, ranked by consequence, each with enough detail to act without opening anything
2. **Money and compliance**
3. **Small stuff**
4. **Noise report**, including any recurring sender worth filtering
5. **What this brief can't see**, the source table and the commands that fix it

Then write the ledger row, per the standing rule in `CLAUDE.md`:

```
- YYYY-MM-DD HH:MM · <seat> · ops/research · Daily brief: <the one-line headline>
```

## The notification

Send one when the run turns up something the person would want to know now: something broken, money
at risk, a lead going cold, an ask gone stale, or the brief itself being unable to run.

Stay silent on a quiet day. Nothing broken, no leads waiting, no unanswered asks means no
notification. Their attention isn't worth spending on "all's well".

Lead with the single most consequential sentence, because that one becomes the phone banner. Put
enough after it that they could act without opening the session.

```
<routine_summary>
[headline sentence: the thing that matters most, with a number in it]
[2 to 4 more sentences: the rest of what needs them, and any source that couldn't be read]
</routine_summary>
```

## Scheduling

Runs as a scheduled task. Weekday mornings in the person's timezone is the sane default (see `.env`
for the zone, and remember cron is UTC). One firing per day, and the firing produces the brief. It
does not set up another schedule.
