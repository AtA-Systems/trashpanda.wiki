# Cognition journal

Can we change the language a system speaks without retraining the part that solves the problem? This journal follows how the evidence changed that question.

The first eight entries were recorded **2026-12-14 UTC**. Entries 001–007 reconstruct the investigation from saved evidence, not contemporaneous predictions. Entry 008 records a proposed direction. Journal numbers follow the argument; experiment numbers identify studies. In particular, 11 ran alongside 7–10, before 10B–10D.

| Entry | Turning point |
|---|---|
| [001 · The original hypothesis](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-001) | What would count as independent training? |
| [002 · The bilingual prototype](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-002) | The comparison changed when retrieval entered the picture. |
| [003 · Replacing parts · 1–4](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-003) | A compatible replacement can still introduce errors. |
| [004 · Sharing meaning · 5–6](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-004) | How much of a dictionary must partners share? |
| [005 · Where is the reasoning? · 7–9 and 11](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-005) | What did the core learn, and what did the loop supply? |
| [006 · From instructions to goals · 10–10C](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-006) | Calling a tool, stopping and choosing a plan are different tests. |
| [007 · Predicting consequences · 10D](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-007) | Looking ahead prevented loops but sometimes blocked good moves. |
| [008 · Return to the integrated proof of concept](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-008) | Why propose 12–16 and defer 10E? |
| [009 · Depth and wording](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-009) | How can we test interface fidelity on genuinely new worlds? |
| [010 · What survived the language boundary?](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-010) | Why better masks alone did not close the gap in 12. |
| [011 · The right destination for the wrong question](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-011) | Why 13 needs paired questions as well as accurate facts. |
| [012 · Lookup is not traversal](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-012) | What better training examples solved, and why test the query representation next. |
| [013 · Is the core too small?](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-013) | Separating query roles, state readout, training duration and capacity. |
| [014 · What can a wider interface actually change?](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-014) | What changed with core width and how to separate the two interface boundaries. |
| [015 · More coordinates did not fix branching](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-015) | Why keep 256/256 provisionally and separate training duration from coverage. |
| [016 · A useful control without a convergence claim](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-016) | What the 13B redo changes about capacity and readiness for language integration. |
| [017 · Language interfaces for a frozen core](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-017) | 13D proposal: what must survive independent training before we test replacement? |
| [018 · Integration versus wording generalization](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-018) | [Revised 13D design](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D): banked targets, independent decoder calibration and a fixed-budget endpoint. |
| [019 · Familiar grammar is not wording transfer](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-019) | [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) passed its integration gates but failed on reordered text. Why propose replacement next? |
| [020 · Count what a replacement breaks](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-020) | [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) proposal: can independently refitted partners preserve the same correct answers? |
| [021 · Demonstration versus reliability](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021) | Single swaps join [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) in M2. Full [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) moves to M3. |
| [022 · Match exposure and compute separately](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-022) | [14 design](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014): why add a modular answer-only control and charge every training stage? |
| [023 · Give the monolith intermediate supervision too](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-023) | [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) v2: five arms, symmetric tuning, counterfactuals, precision planning and replacement on the new systems. |
| [024 · Lookup runs out of compatible edits](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-024) | The 14A offline audit bounds disjoint lookup quartets at 106 of 384 required. |
| [025 · Lookup bases and edit exposure](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-025) | All 384 lookup bases remain unseen. Almost every quartet includes a previously trained edit. |
| [026 · Budget for generated validation answers](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-026) | T4 synthetic profiling passed. Update time alone cannot set the full budget. |
| [027 · Batch scaling and validation cost](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-027) | P2 found large throughput gains before training batch 128. Quality remains untested. |
| [028 · Reuse inference work](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-028) | P3 validated faster synthetic generation and off-device restart. Batch screen in progress. |
| [029 · Calibration and seed variation](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-029) | Batch 64 selected; 30 trials complete. Confirmation awaits precision and budget review. |
| [030 · Confirmation freeze](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-030) | Five paired blocks, explicit precision limits and a separate replacement budget. |
| [Journal 031](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-031) · Matched resources and replacement | S passed C engineering floors only. Comparisons inconclusive; two Spanish encoder swaps failed. |
| [Journal 032](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-032) · MS2 decision | Bilingual integration and individual replacements demonstrated. 14F failed; 14H replay invalid. [MS2 results](https://github.com/AtA-Systems/trashpanda/wiki/COG-MS-002-Results). |

[Question register](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Questions) · [V1 epic #69 (closed)](https://github.com/AtA-Systems/trashpanda/issues/69) · [Evidence index](https://github.com/AtA-Systems/trashpanda-research/blob/eb7ffa5c9b31063518f3450f521741f605ad8fd7/reports/cognition/README.md)
