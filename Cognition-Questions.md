# Cognition research question register

**At the M1 → M2 review:** start with interface fidelity. Keep 10E and memory on record rather than making them prerequisites. These are questions, not assigned work. Search by permanent ID and link any new evidence or counterargument in [Discussions](https://github.com/AtA-Systems/trashpanda/discussions/85).

## Matched-resource comparison · unresolved

| ID | Question | Evidence and next test |
|---|---|---|
| COG-RQ-013 | How do separate training, joint training and a monolithic model compare on generated multi-task answers? | The [original comparison](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-002) mixed tasks and memory access. [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) v2 adds a supervised monolith to the answer-only controls. [14A complete · Journal 029](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-029) · [Confirmation preflight #101](https://github.com/AtA-Systems/trashpanda/issues/101). [Journal 031](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-031): observed ordering reversed by budget. Neither endpoint resolved non-inferiority. Revisit with a prospective precision design only if needed. [Journal 023](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-023). [Journal 022](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-022). Deferred follow-up: COG-RQ-016. |

## Partially answered

| ID | Question | What remains unresolved? |
|---|---|---|
| COG-RQ-001 | Can independently trained components communicate through tensors? | [1–6](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-004) support shared contracts. Revisit alignment if new partners fail despite matching shapes. |
| COG-RQ-002 | Can the core reason independently of the language? | [7–9](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-005) isolate processing on supplied structures. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) retained paired accuracy across languages on familiar wording, not on the alternate template. Separate task-noun removal from order changes before claiming transfer. |
| COG-RQ-003 | Can we replace modules without retraining their partners? | [Earlier swaps](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-003) used simpler tasks. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) demonstrated integration. [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) [Journal 031](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-031): 14D failed on two Spanish encoder replacements; English encoder and decoder swaps stayed within the observed limits. Revisit repeated refits and double swaps in M3 via [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) ([Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021)). |
| COG-RQ-004 | Can the core decide how long to run? | [10B–10C](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-006) demonstrated stopping on bounded tasks. Reprioritize [#82](https://github.com/AtA-Systems/trashpanda/issues/82) as a priority if extra steps help integrated quality. |
| COG-RQ-006 | How much meaning is lost at each language boundary? | [12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012) found an input gap. [12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B) found broken facts and weak query sensitivity even with structured input. [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A) improved structured lookup but not reliable traversal. [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B) found separate slots alone did not help graph choices. [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) did not resolve branching by widening the wire. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) supplies a reliable structured control at 10,000 updates. [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) lost ≤1.82 points on familiar composed paths; reordered wording broke encoding even with the original decoder. [Discussion](https://github.com/AtA-Systems/trashpanda/discussions/96). |

## Deferred — review at the next milestone transition

| ID | Question | Why wait? What would reopen it? |
|---|---|---|
| COG-RQ-005 | Can the core learn when to simulate an action and how far ahead to look? | [10D](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-007) supplied the filtering rule. **10E** waits until inference cost or loops constrain the integrated POC. |
| COG-RQ-012 | Does predictive control transfer to unfamiliar tools? | [10D](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-007) reused the 10C benchmark. Revisit with new tools, uncertain outcomes and useful state revisits before claiming transfer. |
| COG-RQ-014 | Can the core decide when to retrieve evidence and use it correctly? | [M1](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-002) made no memory reads. Persistent memory is outside M2; revisit [#80](https://github.com/AtA-Systems/trashpanda/issues/80) if a use case requires durable updates rather than stateless tools. |
| COG-RQ-015 | Does a learned traversal operation transfer beyond training depth? | [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) showed a three-hop drop, but graph size and prefix changed too. Defer until longer reasoning is a milestone requirement or integration fails by depth. Then isolate size, occupied positions, depth and supervision before changing recurrence. [016](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-016) |
| COG-RQ-016 | Does separately trained S need more distinct training examples than M+, or more passes over the same examples? | [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) (COG-RQ-013) matches presentations or compute, not data diversity. Not needed for the M2 integration decision. Revisit at M2 review if the trade-off persists and would affect resource choices. Vary distinct worlds and repetitions, control schedule effects and measure compute to common quality across seeds. [Discussion #103](https://github.com/AtA-Systems/trashpanda/discussions/103) |

## Unexplored — candidates, not commitments

| ID | Question | When would it become testable? |
|---|---|---|
| COG-RQ-007 | Can a new language inherit a task never demonstrated in that language? | After the integrated core solves it reliably, test with frozen partners in 15. [Discussion](https://github.com/AtA-Systems/trashpanda/discussions/87) |
| COG-RQ-008 | Can individual components scale independently? | [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) exchanged 1.70M and 6.03M cores behind identical endpoints. One-hop gains at equal updates did not carry through to reliable traversal. [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) found no consistent benefit from wider interfaces. Keep broad scaling in 16. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) weakens the case for scaling now. Reopen the coverage comparison only if matched structured controls prove unreliable. |
| COG-RQ-009 | Can a shared core support independently developed domain interfaces? | When two domains can supply comparable tasks, measure both specialization and interference. |
| COG-RQ-010 | Can unrelated organizations implement compatible components from a specification alone? | After a versioned contract exists, run a blind exchange with no shared training code. [Connections](https://github.com/AtA-Systems/trashpanda/wiki/Research-Connections) |
| COG-RQ-011 | Can low-resource languages require fewer task examples? | With a data partner and credible multilingual baselines, vary data volume separately from model size. [Use case](https://github.com/AtA-Systems/trashpanda/discussions/87) |

[Journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap) · [Registration conventions](https://github.com/AtA-Systems/trashpanda/wiki/Research-Workflow)
