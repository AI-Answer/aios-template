# Getting your keys

> Every platform this workspace connects to, with the exact route. Claude walks you through these one at a time, so you never need to read this cover to cover. It's here for the day you add something later.
>
> **All links and tests verified live: 2026-07-28.**

## For Claude: how to run any block below

**Two stages, always. Never hand over both links at once.**

1. **Send the sign-up link first, on its own.** Then stop and wait for them to say they're signed in. Don't give them the key page yet, don't explain the next step, just wait. The sign-up link is the one that has to be clicked first.
2. **Once they confirm, give the key page.** Most consoles make it obvious from there. The direct link is in each block for anyone who gets lost.
3. **They paste the key straight into the chat.** That's fine, that's the fastest way, and you write it into `.env` for them. `.env` is git-ignored, so it never reaches GitHub or a teammate's machine no matter what.
4. **Then test it.** Every block has a verified test. Run it, and only call the step done when it comes back clean. A key that was mistyped or copied half-way is the single most common thing that breaks a workspace a week later, and thirty seconds here saves that.

## For Claude: keep this file true

Console UIs move. Before walking anyone through a block, check the page still matches. If it doesn't:

1. Search for the current route, use it, finish the setup.
2. Update the block with the new path and a fresh `verified` date.
3. Add a line to the Changelog at the bottom.

Never delete a Changelog entry. A `verified` date more than a couple of months old is itself a reason to check first.

Two real examples of why, both found on 2026-07-28: Anthropic renamed its whole console from `console.anthropic.com` to `platform.claude.com`, and this file's own Supadata path was wrong before anyone used it.

---

## The one thing you can't skip

**Claude Pro or Max.** Claude Code runs on your Claude subscription. Without a paid plan it won't start. `claude.ai/upgrade`.

No API key involved. If you're reading this inside Claude Code, you already have it.

---

## One rule that saves you an hour later: sign in with GitHub

You set up a GitHub account early in the install, before any of the sign-ups below. **Wherever a developer tool offers "Continue with GitHub", take it.** Supabase, Apify, Firecrawl and most of the others do.

- One identity instead of eight passwords, so no reset spiral six weeks from now.
- Turn on two-factor once, on GitHub, and it covers everything behind it.
- Your teammates already go through GitHub for repository access, so the pattern carries.

The exception is the model consoles. Anthropic, OpenAI and Gemini want an email or a Google account, and Gemini needs Google specifically. GitHub for developer tools, Google for the model consoles. Two identities, not eight.

---

## Integrations: one account, a thousand tools

### Composio
*Connects your business tools. Gmail, Slack, Notion, HubSpot, Stripe, Sheets and around a thousand more, without building an integration for each one.*

**1. Sign up:** https://composio.dev
Wait until they're in.

**2. Install the CLI and log in:**
```
curl -fsSL https://composio.dev/install | bash
composio login
```
No key to copy. The CLI holds the credentials.

**3. Connect a tool:** `composio link gmail` (swap for whatever they need). One OAuth click each.

**Test:** `composio whoami`, then something real: `composio search "recent emails"` and execute it.

Free tier is 20,000 tool calls a month with unlimited connected accounts, far more than a founder gets through.

**Windows:** the installer is written for Mac and Linux. Try it inside Git Bash, which comes with Git for Windows. If `composio` isn't found afterwards, don't fight it: use `/new-capability` for their most important tool instead and say so plainly.

**Git itself on Windows:** `winget install --id Git.Git -e --source winget` installs it silently, no dialog. If winget isn't recognised, use https://git-scm.com/download/win and accept every default. Close and reopen PowerShell afterwards or `git` still won't be found.

`verified: 2026-07-28`

---

## Research: pick the one that fits

One of these, not both.

### Firecrawl
*Reads any website properly. JavaScript-heavy pages, bot-protected sites, PDFs, and far cleaner content than basic tools.*

**1. Sign up:** https://firecrawl.link/worklessai
Wait until they're in.

**2. Get the key:** Dashboard → API Keys → create one.

**3. They paste it.** Write to `.env` as `FIRECRAWL_API_KEY`.

**Test:**
```
curl -s "https://api.firecrawl.dev/v2/team/credit-usage" -H "Authorization: Bearer $FIRECRAWL_API_KEY"
```
Returns their remaining credits. Then do a real one: scrape a competitor's pricing page and show them the content.

`verified: 2026-07-28`

### Supadata
*Turns video into text. YouTube, TikTok, Instagram, X. Also searches YouTube, so every video in your market becomes readable.*

**1. Sign up:** https://supadata.ai/?ref=worklessai
Wait until they're in.

**2. Get the key:** Dashboard at https://dash.supadata.ai → API Keys.

**3. They paste it.** Write to `.env` as `SUPADATA_API_KEY`.

**Test:**
```
curl -s "https://api.supadata.ai/v1/youtube/video?id=dQw4w9WgXcQ" -H "x-api-key: $SUPADATA_API_KEY"
```
Then do a real one: pull the transcript of a video in their niche.

`verified: 2026-07-28`

---

## Model keys: for what you build

Not for the workspace itself. These power the apps, scripts and agents built inside it. Get one the day it's needed.

### Anthropic
*The strong models. Behind anything that has to reason well, and what agents run on.*

**1. Sign up:** https://platform.claude.com
Wait until they're in. (The console used to be `console.anthropic.com`, which now redirects here.)

**2. Get the key:** https://platform.claude.com/settings/keys → Create Key.

**3. They paste it.** Write to `.env` as `ANTHROPIC_API_KEY`. Starts with `sk-ant-`.

**Test:**
```
curl -s -o /dev/null -w "%{http_code}\n" https://api.anthropic.com/v1/models \
  -H "x-api-key: $ANTHROPIC_API_KEY" -H "anthropic-version: 2023-06-01"
```
`200` means the key is live.

`verified: 2026-07-28`

### OpenAI
*Mainly Whisper, for turning audio into text. Call recordings, voice notes, dictation.*

**1. Sign up:** https://platform.openai.com
Wait until they're in.

**2. Get the key:** https://platform.openai.com/api-keys → Create new secret key.

**3. They paste it.** Write to `.env` as `OPENAI_API_KEY`. Starts with `sk-`, and it's shown once, so it has to be copied before the dialog closes.

**Test:**
```
curl -s -o /dev/null -w "%{http_code}\n" https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```
`200` means the key is valid. Worth knowing this one still returns `200` when the account has no credit left, so if a real call later fails with a quota error, the key is fine and the billing isn't.

`verified: 2026-07-28`

### Gemini
*Cheap and multimodal. Good for volume, and for reading images, audio and video directly.*

**1. Sign up:** https://aistudio.google.com
Wait until they're in.

**2. Get the key:** https://aistudio.google.com/apikey → Create API key.

**3. They paste it.** Write to `.env` as `GEMINI_API_KEY`.

**Test:**
```
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY"
```

`verified: 2026-07-28`

---

## Your data

### Supabase
*A real database instead of fifteen spreadsheets. Once the data is here, you can ask it things a spreadsheet can't answer.*

**1. Sign up:** https://supabase.com → Start your project. Sign in with GitHub, set up earlier in the install.

**2. Create an organisation, then a project.** Provisioning takes a couple of minutes.

**Test:** ask it to list the tables. Empty is the right answer on a fresh project, and it proves the connection.

Two projects free, no card. They won't touch Supabase again after this. Claude builds the tables and moves the data in.

`verified: 2026-07-28`

### GitHub
*Backup, version history, and where teammates connect later.*

**1. Sign up:** https://github.com
**2. Claude signs itself in** with a short code pasted into the browser.

**Test:** push, then open the repo in a browser. Files there, `private/` absent.

Free plan covers unlimited private repositories and collaborators.

`verified: 2026-07-28`

---

## Talk instead of type

### Glaido
*Voice dictation. Around three times faster than typing, and this workspace is built around talking to it.*

**1. Sign up and install:** https://get.glaido.com/worklessai
**2. On a Mac,** say yes to the microphone and accessibility prompts.

**Test:** have them dictate their next answer instead of typing it.

`verified: 2026-07-28`

---

## Everything else, when you want it

### Apify
*Scrapes what nothing else reaches. Instagram, TikTok, LinkedIn, Google Maps, marketplaces, review sites.*

**1. Sign up:** https://apify.com?fpr=8txghh&fp_sid=workless
Wait until they're in.

**2. Get the token:** https://console.apify.com/settings/integrations → API tokens.

**3. They paste it.** Write to `.env` as `APIFY_API_TOKEN`.

**Test:**
```
curl -s -o /dev/null -w "%{http_code}\n" "https://api.apify.com/v2/users/me?token=$APIFY_API_TOKEN"
```

Sets itself up the first time someone asks to scrape one of those platforms.

`verified: 2026-07-28`

### xAI, for searching X
*What's being said in your market on X, right now.*

**1. Sign up:** https://console.x.ai
**2. Get the key:** API Keys. Write to `.env` as `XAI_API_KEY`.

Paid, no free tier. There's an optional `X_BEARER_TOKEN` from `developer.x.com` that adds engagement numbers, but it needs a developer account and an app, so skip it unless likes and impressions are the point.

`verified: 2026-07-28`

### Gmail and Calendar
Through **Composio**, not a Google Cloud project. `composio link gmail` and `composio link googlecalendar`, one OAuth click each.

The old route (a Cloud project, two APIs enabled, a downloaded OAuth JSON, a setup script) still works and the scripts are in `scripts/`. It takes about twenty minutes instead of twenty seconds, so only reach for it if Composio can't cover what's needed.

`verified: 2026-07-28`

---

## Changelog

- **2026-07-28.** File created, every link and test verified live. Two-stage flow added (sign-up link first, wait for confirmation, then the key page). A tested check added to every block. Corrected Supadata's dashboard to `dash.supadata.ai` (was `supadata.ai/dashboard`). Recorded Anthropic's console move to `platform.claude.com`. Routed Gmail and Calendar through Composio instead of Google Cloud.
