# Modular cognition — current research roadmap

[Research journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Experiment reports](https://github.com/AtA-Systems/trashpanda-research/blob/eb7ffa5c9b31063518f3450f521741f605ad8fd7/reports/cognition/README.md) · [V1 epic #69 (closed)](https://github.com/AtA-Systems/trashpanda/issues/69)

**Working hypothesis.** Can independently trained language encoders, a shared
reasoning core and independently trained decoders exchange latent tensors, so
that we can replace, extend or scale one component without retraining the rest?
What capabilities survive that separation, and what does it cost?

[12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012), [12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B), [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A), [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B), [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) and [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) are complete. **Proposed next: 13C3, a bounded training-duration and data-coverage check.** [Journal 015](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-015) explains why.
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
| 13C3–D · M2 | Can the assembled system understand and generate language across tasks? | Provisional: 13C3 training sufficiency; 13C4 query-conditioned recurrence if warranted; 13C5 multi-task controls. Return to independent language interfaces in 13D. [Decision](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-015). |
| 14 · M2 | What changes relative to joint training and a monolithic transformer? | Same tasks and data; compare models with equivalent tool access. Separate parameter-matched and compute-matched comparisons. Account for intermediate supervision and all component training. |
| 15 · M3 | Can a new language inherit existing capabilities? | Freeze the core. Withhold target-language task demonstrations from the new interfaces. Test transfer and original-language retention; compare incremental work with monolithic adaptation. |
| 16 · M3 | Can individual components scale independently? | Vary one component at a time. Map effects on task quality, latency, memory, data needs and retraining scope. |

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
