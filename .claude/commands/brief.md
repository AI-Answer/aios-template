# Brief

> The daily catch-up. Reads every business tool that's connected, sorts what happened into what needs you and what doesn't, and writes it to `outputs/briefs/`. Built to run on a schedule, so it never asks questions and never blocks.

## The one rule

**Never fail because a source is missing.** Check each source, use the ones that answer, and list the ones that didn't at the bottom. A brief covering two sources beats no brief at all. The founder should never open this and find an error message.

## Phase 1: Check what's live

Work out which sources can actually answer right now. Don't ask, just probe:

| Source | How to reach it | Probe |
|---|---|---|
| Gmail | `mcp__Gmail__search_threads` (connector), else `python scripts/gmail_tool.py inbox` | search `newer_than:1d in:inbox` |
| Calendar | `python scripts/google_calendar_tool.py today`, else Composio | today's events |
| Slack | `composio execute SLACK_...` | unreads and mentions |
| Stripe | `composio execute STRIPE_...` | charges since yesterday |
| GitHub | `mcp__github__*` | failed runs on repos in scope |
| Anything else | `composio search "<tool>"` | whatever the business runs on |

For Composio-backed sources, one `composio search` tells you the slug and one `composio execute` tells you whether auth is linked. An auth error means not connected, so note it and move on. Don't run `composio link` here, because nobody's watching to click the OAuth screen.

Repo scope matters on GitHub. Only query repos this session is actually allowed to read.

## Phase 2: Pull the last 24 hours

Window is the last 24 hours, or since the previous brief in `outputs/briefs/` if that's longer (a missed run shouldn't leave a gap).

Pull metadata first, not full bodies. Subject, sender, timestamp and snippet decide the sort for most items. Open the full message only for the handful that land in "needs you", where the detail is the point (a phone number to call, an amount, a deadline).

## Phase 3: Sort it

Three buckets. Getting this right is the whole job, because an unsorted list of 34 emails is just the inbox again.

**Needs you.** Something is lost, blocked or expiring if it's ignored today:
- Money moving, or failing to move (failed payments, chargebacks, refunds, unexpected charges)
- Accounts restricted, suspended, over limit, or about to be
- Inbound leads and customer replies, especially any with a response clock on them
- Security warnings on live systems
- Anything with a stated deadline inside two weeks
- Builds or pipelines failing on a repo that matters

**Worth knowing.** True, useful, no action today: submissions pending review, routine recharges that already went through, product news from tools actually in use, a teammate shipping something.

**Noise.** Newsletters, social notifications, marketing, re-engagement nudges, listing alerts. Count it, name the loudest senders, don't list it.

When something's ambiguous, put it a bucket higher. Missing a real lead costs more than one extra line to read.

## Phase 4: Write it

Save to `outputs/briefs/YYYY-MM-DD-brief.md`. Structure:

1. One line up top: the date, the window covered, and the single most important thing.
2. **Needs you**, most urgent first. Each item gets what happened, why it matters, and the specific next step. Include real details (names, numbers, amounts, IDs) so the item can be acted on without hunting for the original.
3. **Worth knowing**, one line each.
4. **Noise**, one line with the count and the repeat offenders.
5. **Not connected**, listing any source that couldn't answer and the one step that would fix it. Drop this section entirely once everything's live.

`reference/writing-style.md` applies. No em dashes, contractions throughout, specifics over adjectives. Write it like a sharp assistant who read everything and respects the reader's time, not like a report.

**Truncate anything credential-shaped.** Briefs get committed to git, so account SIDs, API keys, tokens and card numbers go in as last six characters only (`SID ending 0ddf77`). GitHub push protection blocks a full Twilio SID and it's right to. Names, phone numbers of inbound leads and project IDs are fine, because those are the point of the item.

## Phase 5: Send it

Write the ledger row (`ops/note`, one line on what the brief surfaced).

When this runs on a schedule with nobody watching, the brief only counts if it reaches them. Send the "needs you" section as a notification. If there's nothing in that bucket, send nothing and let them have a quiet morning.

## Notes

Reading email is read-only. This command never replies, archives, labels or deletes anything, because a scheduled run acting on the inbox unsupervised is how you lose a client. It reads and reports. Acting is a separate, asked-for job.
