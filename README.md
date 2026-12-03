<p align="center"><img src="digital_homestead_square_1024.png" alt="The Digital Homestead - Own Your Stack - by MISC" width="420"></p>

# The Digital Homestead Auditor
**Own Your Stack.** A free, 15-minute check of how much of your AI setup you actually own.

Every firm is building its AI setup right now, and most will rebuild it within a year as the tools change.
What survives a rebuild is what you own: your processes and records, in plain files, portable to any app.
This audit shows you how much of yours would survive.

## How to use it
1. Download [`AUDITOR_PROMPT.md`](AUDITOR_PROMPT.md).
2. Paste it into your AI assistant: ChatGPT, Claude, Gemini, Copilot, a local model, anything that takes text.
3. Answer ten questions, one at a time. Your AI scores each one and writes you a one-page report.

At the end you land somewhere on a line:

```
Renter  0 |--------------------------------------------| 100  Homesteader
```

A **Renter** works on someone else's land: the platform owns the tools, the records and the terms.
A **Homesteader** owns the land, the tools and the records, and could move them tomorrow.

**See how we scored ourselves, gaps included:** [`OUR_RESULT_2026-12-02.md`](OUR_RESULT_2026-12-02.md) (73 / 100).

## What we measure
Eight principles and two hard questions:

| | Principle | The question behind it |
|---|---|---|
| 1 | Ours | Are your instructions, memory and outputs files you control? |
| 2 | Portable | What comes with you if you switch apps? |
| 3 | System-agnostic | How many steps only work inside one product? |
| 4 | Open source | Can you look inside your tools? |
| 5 | Own hardware | What runs on a machine you own? |
| 6 | Clean | Does each fact have one home? |
| 7 | Transparent | Can you see and check every step? |
| 8 | Reliable | Is "done" really done? |
| 9 | Lockout resilience | What's left if your AI account vanishes tonight? |
| 10 | Who's wagging | Is the AI working for you, or are you working for it? |

Each answer is scored 0 to 4 by **evidence**, not confidence: 0 absent · 1 by habit · 2 written ·
3 followed · 4 proven by a real failure caught in normal work (a failure planted to test it scores 3).
These are ideals; everyone is somewhere in between.

## Read the score as a map of holes, not a grade
Even a well-built setup has holes in its process, and good teams find them and patch them. That is what this audit
is for. A low score on a question is not a failing mark; it shows you where a hole is, which is the useful part.
The total is not a measure of how well you or your AI perform. Ours is 73, and its gaps are listed below.

## What it never does
- **Nothing leaves your machine.** The report stays with you, and nothing is sent to us or anyone else.
- **Read only.** Your AI is told to ask before looking at anything, and never to change, run, install or send anything.
- **No value calls.** It shows where you stand, not whether that is good or bad.
- Every instruction is in one plain-text file you can read first. Please do.

## Want to go deeper?
The free edition takes your answers on trust. The **paid edition** is a battery of questions built from
months of running our own local AI stack: memory stress tests, real failure drills, multi-agent and
multi-user checks, and evidence for every answer.

We also help firms build their own local stack: **The Digital Homestead Raising**.

**[Book a call with MISC](https://bookings.cloud.microsoft/bookwithme/user/7ff2f9ffa46d4c2695b8743bd8d55027@misc.construction?anonymous&ismsaljsauthenabled&ep=plink)**

## License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share it and adapt it, with credit to
**MISC, The Digital Homestead**. See [`LICENSE.md`](LICENSE.md).

## Version history
- **1.3 (2026-12-03):** the score is now presented as a map of holes in the process, not a grade: every setup has holes, and finding them is the point. The report says that 75 is the ceiling for a new setup, because a 4 needs a real failure caught over time (3 is the top on day one). The report's edition line reads "public (free)", matching its machine-readable block. Why: an outside critique, weighed point by point, and our own read of what the number is for. Scores unchanged; our example is still 73.
- **1.2 (2026-12-03):** question 10, "Who's wagging", asks a better question. It no longer weighs time spent fixing against time saved. It asks whether you reach the outcome you meant to when you start a task, and whether the same problems keep coming back after they were fixed or explained. Why: going round in circles shows who's working for whom better than a stopwatch does. Our worked example's question 10 was re-read under the new wording (score unchanged at 2, total still 73).
- **1.1 (2026-12-03):** a score of 4 now needs a real failure, caught in normal work. A test or drill set up on purpose scores 3. Every question's "4 looks like" line was rewritten to match, and our own worked example was re-scored under the new rule (80 to 73). Why: the stricter rule is the honest one.
- **1.0 (2026-12-02):** first public release.

---
The Digital Homestead Auditor by MISC · Own Your Stack · drafted with our local AI stack, reviewed by a person.
