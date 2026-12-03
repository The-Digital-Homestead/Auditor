# Worked example: how we scored ourselves

We hold ourselves to the same test. This is the free edition run on our own setup, with the person answering live and
an AI following `AUDITOR_PROMPT.md` exactly. Our setup: a small consulting practice in commercial roofing, one person
plus AI sessions and local AI agents on one dedicated workstation. The gaps are left in on purpose.

---

# The Digital Homestead Auditor - my result
Date: 2026-12-02 · Edition: free · Setup: team

## Where I stand
```
Renter  0 |----------------------------------------------| 100  Homesteader
                                               ^ 80
```

**Position: 80 / 100**

## My ten scores
| # | Principle | Score (0-4) | Why this score, in one line |
|---|---|---|---|
| 1 | Ours | 4 | Instructions, memory and outputs are plain Markdown, read daily outside the AI app |
| 2 | Portable | 4 | Runbooks are files, and the same jobs already run on either of two agent tools |
| 3 | System-agnostic | 3 | Workstation jobs run without the frontier model; planning has no tested second platform |
| 4 | Open source | 3 | Open wherever we run it ourselves; a written reason covers the frontier tool, not every closed one |
| 5 | Own hardware | 3 | A dedicated machine runs supporting jobs daily; the core workflow doesn't run there end to end yet |
| 6 | Clean | 2 | Prices have one named home, but copies drift and no check catches a stray one |
| 7 | Transparent | 4 | Every run logs, and a log recently showed why the machine sat idle |
| 8 | Reliable | 4 | Judges check outputs against claims, and we watched them fail on purpose |
| 9 | Lockout resilience | 3 | Everything survives (a second copy, plus a weekly locked backup); no day worked with the account off |
| 10 | Who's wagging | 2 | The records exist (journal, errors, inputs) but haven't been counted |

## The one move that would shift me furthest toward Homesteader
Count who's wagging from the records already kept: take the last 10 sessions, and set the minutes spent directing
and repairing against the work produced. Then add one check that flags a stray copy of the quote prices before a
person has to notice it.

## What this free edition does not show
It takes answers on trust. It does not test memory under stress, run real failure drills, check how several
people or agents share one setup, or measure costs. The paid edition does.

---
The Digital Homestead Auditor by MISC · Own Your Stack · free edition, CC BY 4.0

```yaml
digital_homestead_audit:
  edition: public
  version: "1.0"
  date: 2026-12-02
  stack_size_branch: team
  homestead_position: 80
  scores:
    ours: 4
    portable: 4
    system_agnostic: 3
    open_source: 3
    own_hardware: 3
    clean: 2
    transparent: 4
    reliable: 4
    lockout_resilience: 3
    whos_wagging: 2
```
