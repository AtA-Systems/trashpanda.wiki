# Modular cognition — current research roadmap

[Research journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Experiment reports](https://github.com/AtA-Systems/trashpanda-research/blob/eb7ffa5c9b31063518f3450f521741f605ad8fd7/reports/cognition/README.md) · [V1 epic #69 (closed)](https://github.com/AtA-Systems/trashpanda/issues/69)

**Working hypothesis.** Can independently trained language encoders, a shared
reasoning core and independently trained decoders exchange latent tensors, so
that we can replace, extend or scale one component without retraining the rest?
What capabilities survive that separation, and what does it cost?

[12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012), [12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B), [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A), [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B), [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) and [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) are complete. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) supplies a structured reference at a fixed budget, not convergence evidence. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) passed on familiar wording but failed to generalize to the alternate template. **Next: [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) with a single-component replacement check.** Full [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) moves to M3 ([Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021)).
The scope decision does not authorize compute or set a release schedule.

## Milestones

| Milestone | Status | Evidence or question |
|---|---|---|
| [COG-MS-001 · Functioning prototype](https://github.com/AtA-Systems/trashpanda/milestone/1) | Complete | [Bilingual prototype](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Results) and [causal-LM comparison](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Comparison). A working pipeline, not a general performance claim. |
| [COG-MS-002 · Integrated language proof of concept](https://github.com/AtA-Systems/trashpanda/milestone/2) | Open | Can one shared core solve multiple tasks through learned language interfaces and retain its capabilities after component swaps? |
| COG-MS-003 · Independent extension and scaling | Proposed, contingent on M2 | How robust are replacements across partners, and which capabilities transfer to a new interface? How do quality and resource use change when one component grows or shrinks? |

[Experiments 1–11 and the 10B–10D follow-ups](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Experiments)
are supporting studies. Their controlled results do not substitute for M2.

## Experiment sequence

| ID | Question | What would inform the next decision? |
|---|---|---|
| 13D · M2 · complete | Can independently trained English and Spanish interfaces preserve a frozen core’s paired scores? | Primary gates passed; reordered wording failed. [Results](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D). |
| [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) · M2 · next | How do separate, joint and monolithic training compare? Can one component be replaced without partner retraining? | [14A complete · Journal 029](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-029) · [Confirmation preflight #101](https://github.com/AtA-Systems/trashpanda/issues/101). Precision and time constraints unresolved; no test scoring. Compare five arms at matched exposure and matched compute; report 14D single swaps on new S systems separately. [Journal 023](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-023). [Discussion #99](https://github.com/AtA-Systems/trashpanda/discussions/99). |
| [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) · M3 · deferred | How reliably do refits work with different partners? | Revisit the full two-replica matrix, double swaps and partner interactions at M3 planning using 14’s results. [Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021). |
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
