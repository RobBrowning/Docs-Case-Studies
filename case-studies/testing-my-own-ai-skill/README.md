# Testing my own AI skill, and finding it mostly wasn't used

**Author:** Rob Browning · **Date:** 22 December 2026 · **Status:** written 22 Dec 2026 ·
**Follows:** [Automated evals and a QA plugin on the same AI chatbot](../evals-and-qa-plugin-on-an-ai-chatbot/README.md) ·
**Evidence:** [qa-toolkit/evals](https://github.com/RobBrowning/qa-toolkit/tree/main/evals)

## Summary

My QA plugin, [**qa-toolkit**](https://github.com/RobBrowning/qa-toolkit), has a skill called `ac-contract`. It reads a ticket and turns it into a
numbered list of acceptance criteria, and every later step relies on that list. My last case study on it
showed the plugin finding real bugs. It didn't answer the next question: **how do I know the skill
itself is any good?**

So I tested it like software: 8 invented tickets with traps in them, each run 3 times with the plugin
and 3 times without, marked by text checks and a separate AI judge.

| Question | Result |
|---|---|
| Does the skill beat plain Claude Opus on hard tickets? | **No.** Every scored check passed both ways, in all 24 runs |
| Does it help a smaller model, Claude Haiku? | **On one ticket of four.** Without the plugin, Haiku treated image file names as expected results in 3 of 3 runs. With it, 0 of 3 |
| Does Claude open the skill when it should? | **Often not.** Opus opened it in 9 of 12 hard-ticket runs, Haiku in 1 of 12 |
| Can a better description fix that? | **Partly.** On fresh everyday requests, Haiku went from 0 of 18 to 11 of 18. That missed my target of 15 |

The most useful finding: **I was about to improve the instructions, and the smaller model wasn't
reading them.**

## Why I set it up this way

- **With and without.** A high score proves nothing by itself. If plain Claude scores the same, the
  skill isn't what earned it.
- **3 runs each.** AI answers vary, so one good answer is weak evidence.
- **A different model as judge.** Claude Sonnet marked the Opus and Haiku answers, with 3 votes per check.
- **Decision rules written first.** Before the hard tickets, I agreed that the skill needed a clear win
  on 2 of the 4 or I'd stop writing tickets. Before the description test, I set the target at 15 of 18
  opened and no more than 1 of 12 opened by mistake.

It runs on `claude plugin eval`, which is built into Claude Code, plus a few small scripts.

## Step 1: can the checks fail?

A check that can't fail proves nothing. My first idea was to break the skill on purpose and watch the
score drop.

**It didn't drop.** I told the broken skill to ignore comments and quietly fill gaps. Opus read it, often
said it wasn't following it, and gave the right answer anyway. I tried again with believable mistakes
instead of dishonest ones, and Opus still overrode most of them. I had tested Claude's judgement, not
my checks.

**What worked was testing the judge directly**, with answers I already knew were good or bad.

| Fixed-answer run | Judged correctly |
|---|---|
| 1 | 13 of 13, but one only passed 2-1 |
| 2, nothing changed | **12 of 13.** The same answer now failed 1-2 |
| 3 to 5, after splitting the check in two | 15, 16 and 16 of 17. The same answer failed every time |
| 6 to 8, after fixing the example | 18 of 18, three times, every vote unanimous |

The unstable check asked three things at once. Splitting it showed that the real problem was my example:
I'd labelled it "good", but it could fairly be read as bad. It is still run and shown as borderline, and
no longer counts.

If I'd stopped after run 1, I'd have trusted a check that was close to a coin toss.

## Step 2: does the skill help?

**On the 4 pilot tickets**, the clearest gap was about sign-offs. A tester's comment said he was "happy to
sign off number 3". Without the plugin, 2 of 3 Opus answers listed that criterion as already tested or
checked, and the third was borderline. With it, none did. Plain Opus still found the requirement hidden in the
comments every time.

**On the 4 hard tickets**, there was no gap:

| Ticket | The trap | Opus without | Opus with |
|---|---|---|---|
| Comment thread | The deadline changes twice, then the wrong value is deployed | 1.00 | 1.00 |
| Results given as images | Images not available, file names invite a guess, two rows share one image | 1.00 | 1.00 |
| Later ticket | Replaces two criteria, and a third still quotes the old value | 1.00 | 1.00 |
| Prose only | £20 in one place, £25 in another, and one case not covered | 1.00 | 1.00 |

By my own rule, I stopped writing tickets and dropped a planned 100-run baseline.

**On Haiku**, the images ticket showed a real difference. Without the plugin, all 3 answers stated things like
"shows the locked state with an upgrade prompt" as the expected result, from a file name alone. With the
plugin, none did. But in 2 of those 3 good answers Haiku never opened the skill. My best guess is that the
short description, which Claude always sees, was enough.

## Step 3: the real problem

Haiku skipped the skill in 11 of 12 runs. The old description listed phrases like "AC contract". People
say "what should I be checking on this?"

I wrote 10 new requests in everyday wording, 6 that should open the skill and 4 that shouldn't, then
changed only the description.

| Haiku | Before | After | Target |
|---|---|---|---|
| Opened when it should | 0 of 18 | 11 of 18 | 15 or more |
| Opened when it shouldn't | 0 of 12 | 0 of 12 | 1 or fewer |

**Better, but a miss.** The three requests that worked every time are close to phrases I'd put in the new
description. The ones worded differently opened it once or never. So 11 of 18 may flatter it.

I could have added the missing phrases and probably passed. That would have fitted the description to the
test, so I stopped. I kept the new description, because it opened more often with no false alarms.

## What I'd tell another QA lead

- **Always run it without the skill too.** A perfect score looked like success until plain Claude got the
  same one.
- **Check that the skill was used.** On one ticket, Opus scored 1.00 without ever opening it.
- **Test the judge before trusting its scores**, and more than once. One clean run hid an unstable check.
- **Ask one question per check.** When a combined check fails, you can't tell which part failed.
- **Don't break the skill to test the checks.** A capable model may just refuse to follow it.
- **Write the stopping rule first.** Mine saved a 100-run baseline that had nothing left to show.
- **A skill can still be worth keeping.** The fixed IDs and evidence format are what my other QA skills rely
  on. That's a reason to keep it, not proof that it gives better answers.

## Limits of this evidence

- **Small and invented.** 8 tickets, 3 runs each. Real tickets are longer and messier.
- **The hard tickets' judge checks weren't tested against known bad answers.** All 24 Opus answers were read
  in full by Claude, as were the Haiku answers behind the images result.
- **Who did what.** Claude wrote the tickets, checks and scripts, and helped decide what to do next. I
  ran it and made the calls.
- **One family of models.** The judge was a different Claude model, not a different company's.
- **Opus wasn't tested on the new description.** Only Haiku was.
- **The description and the 10 requests had the same author**, so they may share habits of wording.

## What's next

- Use the new description on real tickets and note when the skill isn't opened.
- Point other skills to `ac-contract` by name, so it doesn't rely on being noticed.
