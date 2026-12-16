---
name: prep-1on1
description: Generate a prep doc for an upcoming 1:1. Carries forward open follow-ups from prior 1:1s with the same person, pulls recent signal from your connected tools, and proposes a short, prioritized agenda with a question-first opener for each item. Saves to a private per-person folder that /log-1on1 rewrites after the meeting.
user-invocable: true
argument-hint: <person name> [meeting date YYYY-MM-DD]
allowed-tools: Read, Glob, Write, Bash
---

# Prep 1:1 — Before the meeting

Builds a one-page prep doc for a 1:1 with a named person. The doc combines:

- **Open follow-ups from your prior 1:1s with this person** (the part that compounds over time)
- Recent emails, messages, meetings, and calendar context (via your configured productivity tool)
- Your OKRs and priorities (from `CLAUDE.md`)
- Initiatives and customers this person is involved in (from `Projects/` and `Customers/`)

Pair it with `/log-1on1 <person>`. That skill reads this same file after the meeting, including the notes you add during it, and turns it into a log of follow-ups, decisions, and feedback.

**Output is private.** Files land in `Private/1on1s/<person-slug>/`, which is gitignored. Notes about people never get committed or shared.

---

## Step 1: Resolve the person, date, and paths

The skill needs a person name. If it's missing, stop and ask:

> Who is this 1:1 with?

- `$PERSON_NAME` — the name as given. Look it up in `Knowledge/org/` (team context, org chart) to get their role and what they own. If they aren't there, or those files are still unfilled templates, ask one question: "What's their role, and how do you work together?" Then continue.
- `$PERSON_SLUG` — lowercase, hyphenated, ASCII-safe (e.g., `jordan-lee`). Drop titles and middle initials.
- `$MEETING_DATE` — the second argument, or today.
- `$FOLDER` = `Private/1on1s/$PERSON_SLUG/`
- `$OUTPUT_FILE` = `$FOLDER$MEETING_DATE-1on1.md`

Create `$FOLDER` if it doesn't exist. If `$OUTPUT_FILE` already exists, ask whether to overwrite it or save a copy with a time suffix (e.g., `-1145.md`).

---

## Step 2: Carry forward open follow-ups from prior 1:1s

Glob `$FOLDER*.md`.

- **No prior files:** this is the first 1:1. Skip to Step 3 and note "First 1:1 with $PERSON_NAME" in the prep context.
- **Prior files exist:** read each file's `## Follow-ups` section (written by `/log-1on1`). Collect every line starting with `- [ ]`, plus its `📅 YYYY-MM-DD` due date and the file it came from. Skip `- [x]` lines; they're closed.

Leave `## Feedback captured` sections from past logs alone. They're for your own reflection, not the next agenda.

---

## Step 3: Pull recent signal

Set `$SINCE` to the date of the most recent prior 1:1 file, or 14 days ago if none exist.

Read `.claude/skills/productivity-tools.md` to see which tool is active, then pull signal involving this person since `$SINCE`:

- **Microsoft 365 / WorkIQ:** ask "What emails, Teams messages, and meetings between me and $PERSON_NAME since $SINCE include open questions, commitments, or decisions? Also, when is my next meeting with them?"
- **Google Workspace:** search Gmail threads to and from them, Calendar events with them in the next 7 days, and meeting notes or transcripts from meetings you both attended.
- **Slack:** search your DMs with them and their recent posts in the monitored channels.
- **No tool configured, or the active tool isn't connected in this session:** skip this step. At the top of the doc, add: *"No productivity tool connected. Prep is based on prior 1:1 logs and workspace files only."*

From whatever you get, keep only:
- Questions they asked you that are still unanswered
- Commitments you made that aren't closed
- Decisions or asks that affect your work
- What they seem focused on this week

Read thread bodies only for items that look unresolved. Keep it to about 10 reads; this is prep, not research.

Also read, locally:
- `CLAUDE.md`: OKRs and the priority framework
- `Projects/*/INITIATIVE-OVERVIEW*.md`: initiatives where this person is an owner or stakeholder
- `Customers/*/`: recent engagement notes that mention them

---

## Step 4: Write the prep doc

Use the P0/P1/P2 priority framework from `CLAUDE.md`. Keep the agenda to 5 items at most; a 30-minute 1:1 can't carry more. Fewer is fine. Two items with real sources beat four padded ones.

**Rules for every agenda item:**
- **It comes from a real signal**, such as their question, an open follow-up, a decision thread, or an OKR at risk. Don't summarize activity in general; pull out the specific moment that makes it worth discussing.
- **It opens with a question**, phrased as curiosity, not a pitch. If you can't frame one, the item probably isn't ready. Demote or drop it.
- **It names a link.** Each item has a source: a message or email link, a meeting-note anchor, or a workspace file path. If there's no source, leave the item out.

Write `$OUTPUT_FILE`:

```markdown
# 1:1 with <Person Name> — <Meeting Date>, <Time if known>

*Status: prep. `/log-1on1 <person-slug>` rewrites this file after the meeting.*
*Sources: <tool used or "workspace files only"> · <N> prior 1:1 file(s)*

---

## Open follow-ups from last 1:1

*(Omit if this is the first 1:1.)*

- [ ] <follow-up text, verbatim> 📅 <YYYY-MM-DD, or omit if open-ended>
  - from <YYYY-MM-DD-1on1.md> · <one line on what has moved since>

---

## Agenda (proposed, prioritized)

### P0: <title>

<1–2 sentences: what made this urgent.>

- **Open with**: "<question for them>"
- **Your position (if they push)**: <thesis + what you don't know yet>
- **Ask**: <what you want from them: a decision, an unblock, an intro>
- **Ladders to**: <OKR or customer, from `CLAUDE.md` or the initiative overview; omit this line if neither names one>
- **Source**: <link or file path>

### P1: <title>
...

---

## Loose ends (if time)

- <acks, scheduling, small updates>

---

## Notes (add during the meeting — /log-1on1 reads this)

<!-- Write freely: bullets, quotes, abbreviations. /log-1on1 pulls out follow-ups, decisions, and feedback, and keeps your raw notes for the record. -->

---

## Prep context

- **Signal since <SINCE>**: <counts by source>
- **Open follow-ups carried in**: <N>
```

---

## Step 5: Confirm

In under 5 sentences, tell the user:
- The file path, as a clickable link
- The top P0 and how many open follow-ups carried in
- The reminder: "Add notes under `## Notes` during the meeting, then run `/log-1on1 <person-slug>`."

---

## Rules

- **Private output only.** Write only inside `Private/1on1s/`. Never put notes about a person anywhere that gets committed.
- **Never invent a follow-up.** Open items come from prior logs or from explicit asks in messages. If there are none, the section stays out.
- **Read-only on your tools.** This skill never sends a message, accepts an invite, or edits a calendar.
- **No sources, no claims.** If a tool fails, say so at the top of the doc and continue with what you have.
