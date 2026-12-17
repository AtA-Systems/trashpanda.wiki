# Modular cognition — current research roadmap

[Research journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Experiment reports](https://github.com/AtA-Systems/trashpanda-research/blob/294ea57bf02eac8c28ed1210bcb13bc440013d0d/reports/cognition/README.md) · [V1 epic #69 (closed)](https://github.com/AtA-Systems/trashpanda/issues/69)

**Working hypothesis.** Can independently trained language encoders, a shared
reasoning core and independently trained decoders exchange latent tensors, so
that we can replace, extend or scale one component without retraining the rest?
What capabilities survive that separation, and what does it cost?

[12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012), [12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B), [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A), [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B), [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) and [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) are complete. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) supplies a structured reference at a fixed budget, not convergence evidence. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) passed on familiar wording but failed to generalize to the alternate template. **M2 complete within scope.** [MS2 results](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-002-Results) · [Journal 032](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-032). [Journal 031](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-031) records the resource trade-off and failed replacement criterion. Full [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) moves to M3 ([Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021)).
The scope decision does not authorize compute or set a release schedule.

## Milestones

| Milestone | Status | Evidence or question |
|---|---|---|
| [COG-MS-001 · Functioning prototype](https://github.com/AtA-Systems/trashpanda/milestone/1) | Complete | [Bilingual prototype](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Results) and [causal-LM comparison](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-001-Comparison). A working pipeline, not a general performance claim. |
| [COG-MS-002 · Integrated language proof of concept](https://github.com/AtA-Systems/trashpanda/milestone/2) | Complete | [MS2 results](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-002-Results): integrated bilingual generation and successful single replacements, not reliable first-attempt manufacture.  |
| COG-MS-003 · Independent extension and scaling | Proposed, not started | How robust are replacements across partners, and which capabilities transfer to a new interface? How do quality and resource use change when one component grows or shrinks? |

[Experiments 1–11 and the 10B–10D follow-ups](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Experiments)
are supporting studies. Their controlled results do not substitute for M2.

## Experiment sequence

| ID | Question | What would inform the next decision? |
|---|---|---|
| 13D · M2 · complete | Can independently trained English and Spanish interfaces preserve a frozen core’s paired scores? | Primary gates passed; reordered wording failed. [Results](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D). |
| 14E–H · M2 review complete | What explains failed swaps? | [Journal 032](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-032): localized payload failures, no qualifying short repair. Extended training was promising but failed exact replay. |
| [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) · M2 · study complete | How do separate, joint and monolithic training compare? Can one component be replaced without partner retraining? | [Journal 031](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-031) · Comparative decisions inconclusive; S passed compute, not exposure, engineering gates. Two Spanish encoder refits failed. |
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
