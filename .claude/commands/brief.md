# /brief

Builds the daily brief. Runs automatically at 07:00 UTC via the `morning_routine` schedule, and on demand whenever you ask for it.

Each scheduled run starts in a fresh container with a clean clone of this repo, so this file is the memory. Nothing carries over from yesterday's session except what's committed here.

## What to pull

Cover the last 24 hours from every source that's reachable. Skip the ones that aren't, and say so at the end of the brief rather than failing.

**Gmail** (connected via the Gmail connector). Two searches:
- `in:inbox newer_than:1d` for the full overnight picture
- `is:unread in:inbox newer_than:3d` to catch anything that slipped past

**Slack** (not connected yet). Unread DMs, direct mentions, and anything in the channels that matter.

**Stripe** (not connected yet). Yesterday's charges, refunds, failed payments, new and cancelled subscriptions, and the running MRR.

**Calendar** (not connected yet). Today's meetings, and any gap that's about to be double-booked.

**bookedin** (MCP server present, needs authorising). New bookings, cancellations, no-shows.

To add a missing source, either connect it on claude.ai (Settings, Connectors) and add it to the `morning_routine` schedule, or run `/install` in an interactive session to set up Composio, which reaches Slack, Stripe, Calendar and around a thousand other tools through one login. A headless scheduled run can't do the OAuth click, so this has to happen with a person present.

## How to write it

Follow `reference/writing-style.md`. On top of that:

Lead with what needs a decision or a reply today. If a lead came in with a response clock on it, that's the first line of the brief, with the name and number right there so nobody has to open the email.

Anything broken (a failed pipeline, a declined payment, a bounced send) goes second, with enough detail to act: which repo, which job, which commit, how it failed.

Then the things worth knowing but not acting on. Then a one-paragraph sweep of the noise, counted and grouped by sender, so it's clear nothing was missed. Never list marketing emails one by one.

Close with which sources were dark this run.

Keep the whole thing under a page. If a day is genuinely quiet, say that in two lines and stop.

## Where it goes

Write the brief to `outputs/brief/YYYY-MM-DD.md`, add a ledger row to `ledger/<seat>.md`, then commit and push to the working branch.

Send the brief as a push notification, wrapped in `<routine_summary>` tags. The first sentence becomes the phone banner, so it has to carry the single most important thing. The full text becomes the email. Nobody reads the session transcript, so anything left only in the transcript is lost.

Send nothing on a quiet day. No leads, no failures, nothing waiting on a reply means no notification. Write the file, commit it, stay silent.
