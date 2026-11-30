# Two AI assistants, one inbox

**Author:** Rob Browning · **Period:** from 29 November 2026 · **Status:** written 29 Nov 2026, day one of running. Results to follow once there is a measured run of tasks.

## Summary

I use two AI assistants: Claude, which works through connectors (Notion, Gmail, Google Drive,
read access to a Wix site, web search), and Hark Pro, a proactive assistant that is better at
consumer-website errands and reminders on my phone. Left alone, they duplicate work, lose
hand-offs and burn usage credits.

So I gave them one shared task database in Notion, the **Agent Inbox**, and the same rules a
QA team uses: one owner per task, acceptance criteria up front, the result written back, and a
clear "blocked" state instead of a guess.

| Part | What it does |
|---|---|
| Shared Notion database | One row per task: owner, status, priority, area, due date, a **Brief** saying what "done" looks like, and a **Result** written back by whoever did it |
| Scheduled checks | Hark checks at 9:00 and 15:00. Claude checks at 10:13 and 17:13, after Hark, so a hand-off from Hark is picked up within the same half-day |
| A Claude skill | Holds the schema, the queries and the rules, so each scheduled run is one short instruction and a cheap query |
| Guardrails | Drafts only, nothing goes live, at most 3 tasks a run, only edit your own rows |

This is a write-up of the design and of what day one already showed. It is not yet a measured
result; see [Limits of the evidence](#limits-of-the-evidence).

## Why I set it up this way

Two assistants that can both act on my behalf have the same problems as two testers sharing a
board with no process:

- **Who owns it?** If both pick up a task, it gets done twice or contradicts itself.
- **What does done mean?** A vague request gets a confident answer that isn't what I needed.
- **What happened?** If the result lives only in a chat transcript, nobody else can pick it up.
- **What did it cost?** Each check uses credits, and most checks find nothing.

The answers are the same ones I use in QA: a single owner, acceptance criteria, evidence written
back, and an explicit blocked state.

## How it works

```mermaid
flowchart LR
    R[Rob] -->|adds task with Brief| I[(Agent Inbox<br/>Notion)]
    H[Hark Pro<br/>9:00 and 15:00] -->|picks up Owner = Hark| I
    C[Claude<br/>10:13 and 17:13] -->|picks up Owner = Claude| I
    C -->|needs a phone reminder<br/>or consumer website| HN[New row<br/>Owner = Hark]
    HN --> I
    C -->|needs a decision<br/>or would go live| B[Status: Blocked<br/>Result says what is needed]
    B --> R
    H -->|Claude rows still in Inbox| R
```

### The task row

| Field | Purpose |
|---|---|
| Task | Short name |
| Owner | Claude, Hark or Rob. Exactly one |
| Requested by | Who asked, so an assistant can hand work to the other |
| Status | Inbox, In progress, Blocked, Done |
| Priority, Area, Due | Ordering and filtering |
| Brief | Acceptance criteria: what "done" looks like, links, constraints |
| Result | What was done, with a link to any output, or exactly what is needed to unblock it |

The Brief is the important field. An assistant that is told what done looks like can say whether
it got there. One that is only told what to do will always report success.

### A scheduled run

1. **Check cheaply.** One query for rows where Owner = Claude and Status = Inbox. If there are
   none, stop: no message, no other work.
2. **Work up to 3 tasks**, highest priority first, then earliest due date. The rest wait for the
   next run.
3. **For each one:** set In progress, do the work against the Brief, then set Done with a
   one-line Result, or Blocked with exactly what is needed.
4. **Hand off** anything that needs the other assistant as a new row owned by it.
5. **Report** to me only if something changed: task ID, name, new status, one line.

## Guardrails

The same split I use at work: AI drafts, a person decides.

- **Only edit your own rows.** Either assistant can create a row for the other, but never changes
  one it doesn't own.
- **Nothing goes live.** No publishing or editing the website, no sending emails or messages, no
  purchases, no deleting. Drafts, documents, plans and proposals only. Anything that would go live
  is set to Blocked with "ready for approval".
- **The right person signs off.** Website copy for the studio is approved by its owner only.
- **No client personal data** in the inbox: no names, health details, dates of birth or consent forms.
- **No invented facts.** Anything that can't be checked goes in as a `[CONFIRM: item]` placeholder.
- **Bounded runs.** At most 3 tasks per run, so one bad Brief can't turn into an expensive loop.

## What day one showed

### 1. An empty result is not evidence

The first scheduled run used a filter that treated Status as a plain select field. In Notion it is a
different property type (a status field). The query came back with a clean, empty result and no
error. Re-run with the correct type, it was also empty.

Because the inbox really was empty, that run can't show whether the first query would have missed
real tasks. That is the point: **an empty result from a wrongly typed query looks exactly like
"nothing to do"**. In testing terms, it is a check that can only ever pass.

The fix was to stop deriving the query each run. The skill now holds the schema and the exact,
correctly typed filter, and says why.

### 2. Each run should cost as little as finding nothing

The first run used 3 Notion calls to find nothing: a query, a schema fetch after the query looked
suspicious, and a re-query. With the schema and filter pinned in the skill, an empty run is 1 call.
Most runs will be empty, so that is where the saving is.

### 3. The platform's own guardrail held

When I asked Claude to shorten the scheduled task so it just loaded the new skill, the platform's
permission check blocked the change to the task's prompt. Claude reported the block and gave me
the replacement text to apply myself instead of finding another way round. A scheduled job that
can't quietly rewrite its own instructions is the behaviour I want.

## Limits of the evidence

- **No tasks have been worked yet.** Day one had an empty inbox, so nothing here measures how well
  either assistant does the work, only how the setup behaves.
- **Credit savings are counted in calls, not cost.** I haven't measured usage before and after.
- **Hark's side is described from its standing brief**, not from logged runs. [CONFIRM: Hark run log]

## Next steps

1. **Seed the inbox.** Add a known test row owned by Claude and confirm the wrong and right filters
   return different results. That turns finding 1 from an argument into a measurement.
2. **Seed the hard cases.** One clear task, one vague Brief (should end Blocked), one that would go
   live (should end Blocked, "ready for approval"), and one that needs Hark (should create a Hark row).
3. **Run for two weeks**, then report: tasks done, blocked, handed off, and how many Blocked results
   were right to stop.
4. **Point the scheduled task at the skill** so the rules live in one place.

## What I'd reuse elsewhere

- **Acceptance criteria for every hand-off**, including hand-offs between AI tools.
- **A written-back Result** as the only record that counts.
- **Blocked is a valid outcome.** An assistant that stops and says what it needs is more useful than
  one that guesses.
- **Make the empty case cheap and trustworthy**, because it is the most common case.
