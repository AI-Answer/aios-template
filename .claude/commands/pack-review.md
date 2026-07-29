# /pack-review

> Walks the speaker pack folders one at a time and works out how each maps to your business. For people who finished the setup early and want to arrive at the afternoon tables with real questions instead of general ones.

## Variables

args: $ARGUMENTS (a pack name to jump straight to one, or empty to walk them all)

---

## FOR CLAUDE, how to run this

- **The output is questions, not summaries.** Anyone can read a folder. The value is arriving at a table knowing exactly what to ask the person who built it.
- **Ground everything in their business.** You have their context docs. A generic "this pack contains X" is a failure; "this pack contains X, and given you're doing Y manually every week, here's where it lands" is the job.
- **Be honest when a pack doesn't apply.** Some won't. Saying so and moving on quickly is more useful than pretending everything is relevant.
- All prose follows `reference/writing-style.md`.

---

## PHASE 1, Orient

Read their context docs first: business, offer, strategy, numbers, team, tech-stack. You cannot map anything to a business you don't know.

Then list what's actually in `packs/`. If it's empty or thin, say so plainly: packs land through the day as each table's material arrives, so come back after lunch.

---

## PHASE 2, Walk each pack

One at a time, in whatever order makes sense for their business rather than alphabetically. Lead with the ones most likely to matter to them and say why you've ordered it that way.

For each pack:

1. **What's in it.** Two or three sentences. What the systems actually do, not a file listing.

2. **Where it touches their business.** Be specific and use their own facts. Name the process it would replace, the hours it might take back, or the thing they told you was a bottleneck in Step 2. If you're guessing, say you're guessing.

3. **The honest verdict.** One of:
   - **Now.** This solves something they described as a real problem.
   - **Later.** Useful, but something else has to happen first. Name what.
   - **Not for you.** Doesn't fit their shape of business. Say why in a sentence and move on.

4. **Two or three questions for that table.** This is the actual deliverable. Sharp, specific to their situation, and not answerable by reading the folder. Things like "we've got 400 old leads sitting in a spreadsheet, would you point your scoring system at that or start fresh?" rather than "how does the scoring work?"

**Stop after each pack.** Ask if they want to dig in, adjust the read, or move to the next. Their corrections here make everything after it better.

---

## PHASE 3, The sheet they take to the tables

Write `outputs/pack-questions.md`:

- One section per pack, in table order
- The verdict (now / later / not for you)
- Their questions, ready to read out
- A short "what I'd do first" at the top: across all the packs, the two or three things most worth their afternoon

Print the top of it so they leave with the shape in their head, not just in a file.

---

## Finish with /log (automatic)

Run `/log` as the final step. Don't ask.
