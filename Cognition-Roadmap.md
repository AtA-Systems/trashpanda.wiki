# Modular cognition — current research roadmap

[Research journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Experiment reports](https://github.com/AtA-Systems/trashpanda-research/blob/eb7ffa5c9b31063518f3450f521741f605ad8fd7/reports/cognition/README.md) · [V1 epic #69 (closed)](https://github.com/AtA-Systems/trashpanda/issues/69)

**Working hypothesis.** Can independently trained language encoders, a shared
reasoning core and independently trained decoders exchange latent tensors, so
that we can replace, extend or scale one component without retraining the rest?
What capabilities survive that separation, and what does it cost?

[12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012), [12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B), [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A), [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B), [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) and [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) are complete. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) supplies a structured reference at a fixed budget, not convergence evidence. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) passed on familiar wording but failed to generalize to the alternate template. **Scope under review: [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E), independent replacement** ([Journal 019](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-019)). [Journal 016](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-016) revises the earlier sequence. [Discussion](https://github.com/AtA-Systems/trashpanda/discussions/96).
The sequence below is a proposal, not a compute authorization or a release schedule.

## Milestones

| Milestone | Status | Evidence or question |
|---|---|---|
| [COG-MS-001 · Functioning prototype](https://github.com/AtA-Systems/trashpanda/milestone/1) | Complete | [Bilingual prototype](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Results) and [causal-LM comparison](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Comparison). A working pipeline, not a general performance claim. |
| [COG-MS-002 · Integrated language proof of concept](https://github.com/AtA-Systems/trashpanda/milestone/2) | Open | Can one shared core solve multiple tasks through learned language interfaces and retain its capabilities after component swaps? |
| COG-MS-003 · Independent extension and scaling | Proposed, contingent on M2 | Which capabilities transfer to a new interface? How do quality and resource use change when one component grows or shrinks? |

[Experiments 1–11 and the 10B–10D follow-ups](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Experiments)
are supporting studies. Their controlled results do not substitute for M2.

## Proposed experiments

| ID | Question | What would inform the next decision? |
|---|---|---|
| 13D · M2 · complete | Can independently trained English and Spanish interfaces preserve a frozen core’s paired scores? | Primary gates passed; reordered wording failed. [Results](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D). |
| 13E · scope under review | Can independently trained replacements work without changing their partners? | [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E): consider single swaps alongside 14; defer repeated refits and double swaps unless needed for the next milestone. [Journal 020](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-020). |
| 14 · M2 | What changes relative to joint training and a monolithic transformer? | Same tasks and data; compare models with equivalent tool access. Separate parameter-matched and compute-matched comparisons. Account for intermediate supervision and all component training. |
| 15 · M3 | Can a new language inherit existing capabilities? | Freeze the core. Withhold target-language task demonstrations from the new interfaces. Test transfer and original-language retention; compare incremental work with monolithic adaptation. |
| 16 · M3 | Can individual components scale independently? | Vary one component at a time. Map effects on task quality, latency, memory, data needs and retraining scope. |

**Deferred after 13B2:** 13C3’s duration/coverage comparison and 13C4’s recurrence mechanism are not prerequisites for language integration. 13D included the multi-task controls proposed for 13C5. Reopen only if controls or length requirements block the milestone. [Register](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Questions).

**Deferred, not rejected:** 10E (learning when and how far to deliberate).
Revisit if the integrated comparison identifies computation control as a limiting
factor. Persistent memory is outside this POC. Stateless calculator and lookup
tools are in scope where the task warrants them.

## How to interpret “competitive”

Test architectural claims directly: unchanged partner weights, interface
compatibility and retained task performance. Report capability and resource
measurements separately. Set any task-specific acceptance margins **before**
seeing test results and explain whose constraints motivate them. Do not combine
quality, cost and flexibility into a universal score or assume a particular
alternative deployment. [Decision record](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-008).
