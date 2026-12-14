# Modular cognition — current research roadmap

[Research journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Experiment reports](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/README.md) · [Tracking issue #69](https://github.com/AtA-Systems/trashpanda/issues/69)

**Working hypothesis.** Can independently trained language encoders, a shared
reasoning core and independently trained decoders exchange latent tensors, so
that we can replace, extend or scale one component without retraining the rest?
What capabilities survive that separation, and what does it cost?

**Next proposed study: [12, interface fidelity](https://github.com/AtA-Systems/trashpanda/discussions/86).** [Why this comes before 10E](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-008).
The sequence below is a proposal, not a compute authorization or a release schedule.

## Milestones

| Milestone | Status | Evidence or question |
|---|---|---|
| [COG-MS-001 · Functioning prototype](https://github.com/AtA-Systems/trashpanda/milestone/1) | Complete | [Bilingual prototype](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/milestone-1/README.md) and [causal-LM comparison](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/comparison/RESULTS.md). A working pipeline, not a general performance claim. |
| [COG-MS-002 · Integrated language proof of concept](https://github.com/AtA-Systems/trashpanda/milestone/2) | Open | Can one shared core solve multiple tasks through learned language interfaces and retain its capabilities after component swaps? |
| COG-MS-003 · Independent extension and scaling | Proposed, contingent on M2 | Which capabilities transfer to a new interface? How do quality and resource use change when one component grows or shrinks? |

[Experiments 1–11 and the 10B–10D follow-ups](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Experiments)
are supporting studies. Their controlled results do not substitute for M2.

## Proposed experiments

| ID | Question | What would inform the next decision? |
|---|---|---|
| 12 · M2 | Where does the language pipeline lose information? | Compare structured and learned inputs with the **same** core and decoder. Vary output interfaces separately. Balance task, depth and paraphrase on fresh worlds. [Related diagnostic #81](https://github.com/AtA-Systems/trashpanda/issues/81). |
| 13 · M2 | Can the assembled system understand and generate language across tasks? | One shared core, actual generated answers and independently swapped modules. Evaluate unfamiliar wording and combinations, not just familiar labels. |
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
