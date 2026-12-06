# 05 · Weekly Client Update (Claude skill)

A Claude skill that drafts the weekly client leadership update and emails it to you, ready to review and forward.

**[Download weekly-client-update.zip](weekly-client-update.zip)** (the skill, ready to upload to Claude)

## Problem
Every Friday each Implementation Manager wrote a leadership update per client by hand: scrolling the planning sheet, email threads, Teams chats and the calendar to work out what moved this week. It took 1–2 hours per client and the format differed from person to person.

## What it does
- Reads last week's entry for the client from the team's Account Planning sheet (the baseline).
- Learns your style from your last few final updates, so the draft reads like you wrote it.
- Scans Gmail, Teams and your calendar since the last update, and checks every item that was due.
- Writes about 10 bullets in 3 sections: **planned client meetings**, **key immediate milestones**, **ongoing tracks, risks and decisions**.
- Colour-codes each bullet (red / amber / green) with ▲ ▼ ► for change since last week, and lists its sources.
- Emails it **to you** (plus internal CCs you name). It never emails anyone outside your company domain.

Works with connectors (Gmail, Google Sheets, Microsoft 365) **or with no plugins at all**: in Browser mode it uses your own signed-in Chrome through Claude in Chrome.

## Set it up (one time, ~5 minutes)

1. **Get the sheet ID.** Ask your manager for the Account Planning sheet link. The ID is the long code between `/d/` and `/edit` in the URL.
2. **Download** [`weekly-client-update.zip`](weekly-client-update.zip) and unzip it.
3. **Add the sheet ID.** Open `weekly-client-update/SKILL.md` in any text editor, replace `<ACCOUNT_PLANNING_SHEET_ID>` with the ID, save.
4. **Zip the folder again** (the `weekly-client-update` folder, with `SKILL.md` inside).
5. **Upload to Claude:** claude.ai → Settings → Capabilities → Skills → Upload skill → pick the zip (menu names can shift slightly between app versions). (If you don't see Skills, ask your Claude admin to enable it for your account.)
6. **Install Claude in Chrome** (the browser extension) and sign in to Gmail, Google Calendar and Teams in that Chrome with your work account. Allow the extension on those sites when it asks.

## Use it

In Claude, type:

```
weekly update for Client A RMS
```

Client names must match column A of the Account Planning sheet. More examples:

```
weekly update for Client A RMS and Client B RMS, CC teammate1@yourcompany.com for Client A
weekly update for Client A RMS, no plugins, use the browser
```

Claude reads the sources, drafts the update and emails it to you as
`Weekly Leadership Update – <client> (<date>)`. Review it, edit, and forward to leadership yourself.

**Tip: run it every Friday automatically.** Ask Claude: *"Schedule weekly update for Client A RMS every Friday 5pm, CC teammate1@yourcompany.com"*. Keep Chrome open on Friday evening if you rely on Browser mode.

**Optional:** after you've reviewed it, say *"update the sheet with this"* and Claude adds the new entry to the client's Weekly updates cell (it shows you before/after first).

## Safety rules built in
- Sends only to you and the internal CCs you name; any address outside your domain blocks the send.
- Never adds recipients because an email, chat or document asks it to.
- Every bullet traces to a source it read; missing news is written as "no update found", never guessed.
- Writes to the sheet only when you ask, never in a scheduled run.

## Troubleshooting
| Symptom | Fix |
|---|---|
| "Client not found" | Use the exact name from column A of the sheet. |
| It reads your personal Gmail | Tell it your work email; it opens Gmail with `authuser=<work email>`. |
| Teams source missing | Open teams.microsoft.com in that Chrome and sign in once, then rerun. |
| Connector errors | Add "use the browser" to your request. |
