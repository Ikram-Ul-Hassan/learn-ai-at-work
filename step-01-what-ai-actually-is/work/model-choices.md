# Step 01 model choices

**Date:** 28 December 2026

## What my app shows today

- **Models:** Opus 5.6, Sonnet 5.6, Fable 5.2, Haiku 5.5, Opus 5.5, Sonnet 5.5, Fable 5.1, Haiku 4.5, Sonnet 5, Opus 5, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6
- **Effort:** Low, Medium (recommended, selected now), High, Extra, Max

## My choices

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Opus 5.6 | Medium | It is just a simple task, yet it is sensitive and needs judgment, and mistakes cost a lot. |
| The month-end report | Sonnet 5.6 | Medium | It is just a simple summary, and Sonnet fits this kind of task. It is efficient and economical. |
| Drafting a reminder | Sonnet 5.6 | Medium | I think this is a routine daily task and not a complex one. |
| Summarising a customer email | Sonnet 5.6 | Medium | I think this is a routine daily task and not a complex one. |
| A decision note for Amira | Opus 5.6 | High | It has to weigh options and risks. It is important and has a big impact, so it needs multidimensional analysis. |

## Tested

My runs from `field-notes.md`, rows 26 to 30 (28 December 2026).

| Job | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| Job A: count and total C001's Open invoices | Haiku 5.5, lowest effort | 5 seconds | Right. Matches my Step 00 check. | Not needed (no policy) | No code ran. |
| Job A: count and total C001's Open invoices | Opus 5.6, default effort | 8 seconds | Right. Matches my Step 00 check. | Not needed (no policy) | It did not say that code ran. |
| Job B: Harbourline and the policy, run 1 | Haiku 5.5, lowest effort | 9 seconds | Right | Yes. I found its quotes in the policy. | Left out section 3.5 and did not quote the 10 percent line. Added 2.1 and 10.3, which are in the policy but not needed. |
| Job B: Harbourline and the policy, run 2 | Haiku 5.5, lowest effort | 10 seconds | Right | Compared with run 1 and the policy. | Added 3.5. Quoted only the 60-day part of 4.1. Nothing beyond the policy. |
| Job B: Harbourline and the policy | Opus 5.6, default effort | 8 seconds | Right | Compared with run 1 and the policy. | Left out nothing important. Quoted both parts of 4.1 and covered 3.5. Nothing beyond the policy. |

**Which jobs is the cheaper setting good enough for?** Short jobs that I can check quickly, such as a simple count or an email summary. Haiku got the right total, and I could check it against my own.

**Which jobs need the stronger one?** Jobs that use several policy rules together, such as a decision note. Haiku's first run left out section 3.5, and Opus covered everything.

**What would always picking the strongest cost Copperleaf?** It would use up our usage limit faster and cost more, with no better result on simple jobs. In my test, Opus was not always slower, so time was not the main difference.
