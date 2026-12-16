---
name: log-1on1
description: After a 1:1, rewrite the prep file into a log. Reads the notes you took during the meeting, extracts follow-ups with due dates, decisions, and feedback, closes follow-ups that were resolved, and puts open follow-ups at the top so the next /prep-1on1 carries them forward.
user-invocable: true
argument-hint: <person name or slug> [meeting date YYYY-MM-DD]
allowed-tools: Read, Glob, Write, Edit
---

# Log 1:1 — After the meeting

Rewrites the file `/prep-1on1` created, after the meeting has happened. It reads your in-meeting notes and turns them into:

- **Follow-ups**: checkboxes with owners and due dates, at the top of the file
- **Decisions made**
- **Feedback captured**, quoted exactly or marked as paraphrased
- **New context**: anything that changed how you see a topic

Your raw notes and the original prep stay at the bottom for the record. The next `/prep-1on1` with the same person reads the open follow-ups from this file. That's how the loop builds from one meeting to the next.

---

## Step 1: Find the file

The skill needs a person name or slug. If it's missing, stop and ask:

> Which 1:1 should I log?

- `$PERSON_SLUG` — lowercase, hyphenated (e.g., `jordan-lee`)
- `$MEETING_DATE` — the second argument, or today
- `$INPUT_FILE` = `Private/1on1s/$PERSON_SLUG/$MEETING_DATE-1on1.md`

If the file doesn't exist, stop:

> No prep file at `$INPUT_FILE`. Run `/prep-1on1 <person>` first, or check the date.

If several files match the date (e.g., one with a `-1145.md` suffix), list them and ask which one to log.

---

## Step 2: Check the file is ready

Read `$INPUT_FILE` in full.

- **Already logged?** If a `## Follow-ups` heading sits near the top, the file was processed before. Ask before re-processing, since it rewrites the file.
- **No notes?** If `## Notes` only contains the placeholder comment, stop:
  > No meeting notes found. Add them under `## Notes` and run `/log-1on1` again.

---

## Step 3: Pull structure out of the notes

Read everything under `## Notes` up to the next `##` heading. Notes may be bullets, fragments, quotes, or shorthand. Extract four things.

**Follow-ups:** anything phrased as a task or a promise ("I'll…", "need to…", "by Friday"). For each one:
- Rewrite it as a short imperative ("Send Jordan the pricing draft").
- **Due date:** resolve explicit dates ("by Friday" → that Friday's date). Be conservative with vague ones: "next week" becomes the following Monday. If there's no time signal at all, leave it open-ended. Ask the user only when a guess would mislead (e.g., "soon" with nothing to anchor it).
- **Priority:** P0 if urgent or blocking, P1 if it's due this week or someone is waiting on it now, otherwise P2.
- **Owner:** you, unless the notes say someone else owns it ("Jordan to intro me…"). For someone else's item, write it from their side: "Jordan: intro me to the payments lead".

**Decisions:** anything closed in the meeting: a go-ahead, a scope call, a "not that direction." Note which open follow-ups a decision resolves.

**Feedback:** coaching or direct observations about how you work. A request from them ("I need X by Friday") is a follow-up, not feedback. Quote exactly when the notes have the words. If the notes paraphrase, mark the item `(paraphrased)` so it's never quoted back as exact.

**New context:** 1–3 bullets on anything that reframed a topic. Leave this out if nothing did.

---

## Step 4: Reconcile the follow-ups that came in

For each item under `## Open follow-ups from last 1:1`:
- **Closed:** the notes show it was done, was decided, or no longer matters. If the notes only imply it (they react to something you sent), close it and say so in the reason. If you can't tell, keep it open. Change it to `- [x]`, add `✅ <meeting date>`, and add `— closed: <reason>`.
- **Discussed, not resolved:** keep `- [ ]` and keep its due date, or update the date if the meeting set a new one.
- **Not mentioned:** keep it unchanged as `- [ ]`.

Never turn a `- [x]` back into `- [ ]`. Items closed in earlier meetings stay in their own logs; don't copy them forward.

---

## Step 5: Rewrite the file

Overwrite `$INPUT_FILE`. Follow-ups come first because they're what you act on.

```markdown
# 1:1 with <Person Name> — <Meeting Date>

*Status: logged <today>.*

---

## Follow-ups

- [ ] <action> — owner: <you | name>, P<0|1|2> 📅 <YYYY-MM-DD, or omit if open-ended>
  - <optional one line of context>
- [x] <prior follow-up> ✅ <meeting date> — closed: <reason>

---

## Decisions made

- <decision>

---

## Feedback captured

- *"<exact quote>"* — <person>, <meeting date>
- <paraphrased point> *(paraphrased)* — <person>, <meeting date>

---

## New context

- <what changed in how you see a topic>

---

## Meeting notes (verbatim)

<your original notes, unedited>

---

## Prep (as it went into the meeting)

<the original agenda, carried-in follow-ups, and prep context, copied unchanged; leave out the Notes section, which is already above>
```

Leave out any section with nothing in it. Don't write placeholders.

The checkbox format (`- [ ]`, `📅`, `✅`) is plain Markdown. It also works with task plugins such as Obsidian Tasks if you keep `Private/` in a notes vault.

---

## Step 6: Confirm

In under 5 sentences, tell the user:
- The file path, as a clickable link
- How many follow-ups are open, how many closed in this meeting, and the earliest due date
- How many decisions and feedback items were captured
- The reminder: "The next `/prep-1on1 <person>` carries these forward. Check items off by changing `- [ ]` to `- [x]`."

---

## Rules

- **Private output only.** Write only inside `Private/1on1s/`. Never put notes about a person anywhere that gets committed.
- **Don't invent follow-ups.** If the notes only hold decisions, the follow-up list holds only the reconciled prior items. A made-up task pollutes every prep after it.
- **Exact means exact.** Feedback quotes must match the notes word for word. Anything else is marked `(paraphrased)`.
- **Same notes, same output.** Running it twice on unchanged notes gives the same result, apart from the logged date.
