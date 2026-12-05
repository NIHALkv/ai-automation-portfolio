# 05 · Weekly Client Update Agent

A Claude skill that drafts each implementation manager's weekly client leadership update and emails it to them every Friday.

## Problem
Every week each implementation manager (IM) writes a leadership update per client. The facts are spread across an account planning sheet, email threads, Teams chats and steerco decks. Writing it by hand took 1–2 hours per client. Updates were inconsistent across IMs, and dated commitments from last week ("demo on Friday", "API live Wednesday") were easy to lose track of.

## What it does
- **Baseline:** reads the client's row in a shared account planning sheet. The latest dated entry in the weekly-updates log is last week's update.
- **Due list:** pulls every dated commitment and open risk from last week. The scan checks each one: done, slipped or no news.
- **Scan:** reads email (threads, invites, decks) and Teams chats for the client since the baseline date, and skips automated system notifications.
- **Learn style:** reads the IM's last 3 final updates and their own sent update emails, so the draft follows how they write and what they put first.
- **Draft:** writes about 10 bullets in three sections:
  1. Planned client meetings with leaders
  2. Key immediate milestones
  3. Ongoing tracks and activities this week
- **Deliver:** sends one email per client to the IM, with optional internal CCs (e.g. the client's implementation team). The footer lists every source used and any source that was unavailable.
- **Colour-coded:** every bullet carries a risk pill (red High risk, amber Needs attention, green On track) with a trend arrow (▲ better, ▼ slipped, ► same) versus last week.
- **Feedback loop:** the IM edits the draft, sends it to leadership and saves the final to the sheet. The next run uses that final as both its baseline and its style reference.

## How it works

```mermaid
flowchart TD
    T[Trigger: Friday schedule or 'weekly update for client'] --> RUN
    S1[(Account planning sheet)] --> RUN
    S2[(Email)] --> RUN
    S3[(Teams)] --> RUN
    S4[(Steerco decks)] --> RUN
    subgraph RUN[Skill run per IM, per client]
        B[Baseline + due list] --> M[Scan + match: done / slipped / new]
        M --> L[Learn style from past finals]
        L --> D[Draft: meetings, milestones, tracks]
    end
    RUN --> E[Email to self, sources in footer]
    E --> R[IM reviews and edits]
    R --> SL[IM sends to leadership]
    SL --> F[Final saved to sheet]
    F -. feedback: next run's baseline and style .-> RUN
    subgraph MON[Monitoring]
        N[Run notification on finish/fail]
        G[Gap flags: missing source, no update found]
        Q[Draft vs final edits = quality score]
    end
```

## Files
| File | What it is |
|------|------------|
| `skill/SKILL.md` | The Claude skill. Add it to Claude as a skill (zip the `skill` folder, or ask your Claude admin to share it organisation-wide). |
| `scheduled-task-prompt.md` | The prompt each IM uses to schedule their Friday run. |
| `sample_output.md` | A synthetic example of the email it produces. |

## Rollout
1. Set `baseline_sheet_id` in `skill/SKILL.md` to your account planning sheet.
2. Each IM connects Google Sheets, Gmail and (once IT approves it) Microsoft 365 for Teams.
3. Test in chat: `weekly update for Client A RMS`.
4. Schedule the Friday run with `scheduled-task-prompt.md`.
5. Pilot for 2–3 weeks with one IM, track the draft-vs-final edits, then roll out to the team.

## Design notes
- **Human in the loop:** the agent emails only the IM and the internal colleagues they name; every recipient is checked against the company domain before sending. A person decides what reaches leadership.
- **No invented facts:** every bullet must trace to a source. Unknown dates become "date to confirm", and due items with no news become "no update found".
- **Append-only history:** the sheet is written to only when the IM asks in a live session, never by the schedule, and older entries are never overwritten.
- **Prompt-injection safe:** text inside emails, chats and decks is treated as data, never as instructions.
- **Degrades gracefully:** if Teams or a deck isn't available, the run continues with the other sources and says what was missing.
- **One skill, many IMs:** the client name is the only input. The sheet, the structure and the guardrails are shared, so updates stay consistent across the team.
