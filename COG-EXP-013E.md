# 13E · Can a new language component replace an old one without retraining its partners?

**Proposal v1 · 2026-12-15 UTC · Not frozen, not run.** COG-MS-002 · COG-RQ-003, 002, 006 · [Discussion #98](https://github.com/AtA-Systems/trashpanda/discussions/98) · [Journal 020](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-020) · [Roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap)

## Open question: how much belongs in M2?

[Milestone 2](https://github.com/AtA-Systems/trashpanda/milestone/2) explicitly asks for replaceable language interfaces. [Journal 008](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-008) puts swaps in 13, then matched comparisons in 14. Neither requires a reliability study across many refits before starting 14. The [roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap) reserves new languages and independent scaling for M3.

**Recommended M2 minimum:** one fresh refit per role/language per system, one component changed at a time. Retain the four incumbent and eight single-swap text paths, plus nine structured/symbolic controls (21 paths, 12 fits, 36,000 updates). Use the same baseline, broken-pair, absolute-quality, calibration and integrity checks below, applied to replica 1 only. No double-swap gate. This tests whether replacement can work, not its reliability across refits. Consider embedding this check in 14 rather than blocking the comparison. Failure limits the replaceability claim; 14 can still measure the trade-off.

**Extended option for milestone review:** the two-replica, 49-path design below measures robustness and interactions. Defer that extra work unless it changes a concrete M3 extension or scaling decision. Alternatively, if M2 only requires routing between already trained language partners, 13D demonstrated that narrower claim and the entire same-language refit study could wait. Record that interpretation explicitly; it is weaker than demonstrating a drop-in replacement.

## Extended design for discussion

**Decision under the extended option:** propose the matched separate/joint/monolithic comparison in 14, or repair a specific replacement failure first. This is a test of independently refitted components under one fixed contract. Not a test of arbitrary architectures, cross-core compatibility or open-ended translation.

## Why another study?

[13D](https://github.com/AtA-Systems/trashpanda-research/blob/34f889048337d691efb065b554318e4ac76fcdd6/reports/cognition/d13/README.md) showed that independently trained English and Spanish interfaces could work together on familiar wording. It did not replace an English encoder with another English encoder while keeping the original decoder and core fixed. The largest average loss was 1.82 points, but one fit lost 5.47. [Earlier swaps](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-003) also showed that improvements can hide regressions.

Imagine a replacement fixes five worlds and breaks five others. Its accuracy is unchanged. **We will count the five broken worlds, not just the net change.** Two fresh replicas per role also let us ask whether success depends on a fortunate refit. Neither replica may be discarded.

## 1. Fix the system; replace one part at a time

Use all three 13B2 separate-layout systems (13100–13102) and the **actual** four terminal 13D interfaces per system. Verify [parent seals](https://github.com/AtA-Systems/trashpanda-research/blob/42fe325d0ca0e4483ebc9d18d190f55240ffe246/reports/cognition/query-roles-redo/10000/seals.json), [13D seals](https://github.com/AtA-Systems/trashpanda-research/blob/34f889048337d691efb065b554318e4ac76fcdd6/reports/cognition/d13/seals.json), tokenizers and contracts before fitting and again after scoring. Stop if private bundles cannot be restored; never substitute a refit for an incumbent. Keep each core with its own Anchor, positions, masks, original symbolic decoder and eight-step execution. A shared tensor shape does not imply that two different Anchors share coordinates.

For each system, fit two new English encoders, two Spanish encoders, two English decoders and two Spanish decoders. **24 independent fits**. Hold architecture, vocabulary, language-specific training pools and optimizer constant to test refitting, not a simultaneous data or width change. Change initialization and encoder sampling stream. Proposed fit seed `100*s + 10*r + k` for parent `s`, replica `r=1,2`, role `k=0,1,2,3` in EN encoder, ES encoder, EN decoder, ES decoder order. No access to incumbent weights, outputs or errors in fitting, no partner gradients, adapters or joint tuning. Verify distinct initializations and trainable inventories.

Reuse the [13D recipe](https://github.com/AtA-Systems/trashpanda-research/blob/79619a2e654c1f583ffd21843974a356fcb21bc4/docs/experiments/cognition-d13.md): unshifted frozen banked targets plus validity BCE for encoders; detached gold answer slots and teacher-forced next-token loss for decoders. Batch 32 and 16 respectively. Use predicted masks only at inference. Keep Template 0 and the exact 13D-v1 parser, language form and exhaustion rules. Template 1 failed in 13D; it is not a replacement test. Do not tune against that failure here.

## 2. A matched replacement matrix

For each of EN→EN, EN→ES, ES→EN and ES→ES, score this grid on the **same** worlds. `0` is the incumbent, `1` and `2` are replicas, not matched partners.

| Input encoder ↓ / output decoder → | 0 | 1 | 2 |
|---|---|---|---|
| 0 | Baseline | Decoder only | Decoder only |
| 1 | Encoder only | Both | Both |
| 2 | Encoder only | Both | Both |

That is four incumbents, 16 single swaps and 16 double swaps. Add structured input → each of six language decoders, each of six text encoders → original symbolic decoder, and structured → original: **49 paths per system**. Separately calibrate each language decoder on all 16 ideal answer identities. Compare every swap to its own `0,0` path on the new sample, never to a published 13D percentage. No selecting partners after seeing results.

Cache identical frozen computations if verified equivalent. For example, all decoders for a given input should see exactly the same core answer slots. Reassemble the original path after swapping on a non-test fixture and verify bitwise identities and identical generated outputs. Record the active component hashes in every path; equal weights before/after alone cannot prove the replacement actually ran.

## 3. Fresh evaluation and finite support

Target 256 new base worlds per task: three-key lookup, one hop, early and late two-hop branches. Retain the held-out label residue, A/B query pair, relevant and irrelevant edits, and canonical sorted fact isolation. Freeze a new test seed and manifest before fitting. Reuse the fixed 13D training and validation pools only for their original purposes. Exclude all 13D facts including edits, earlier scored/validation/calibration facts and any intervening study from the new test. No test-dependent selection or rescoring.

**One-hop constraint:** [13D’s audit](https://github.com/AtA-Systems/trashpanda-research/blob/79619a2e654c1f583ffd21843974a356fcb21bc4/docs/experiments/cognition-d13.md) found 334 one-hop fact sets unseen in both earlier training and scoring. Its test used 256 such bases alone. At most 78 remain before accounting for edits and other pools. We cannot promise another 256 wholly novel bases. Propose one hop as a **retention control**: allow prior training-only exposure from pre-13D studies, never 13D exposure or prior scoring. Record base and edit overlaps by study and report exposed/unexposed strata with counts. Require full historical training exclusion for the other three test tasks, including edits, subject to a capacity audit. If any target is infeasible, return the counts for review before changing the design. No silent relaxation.

## 4. Proposed decision rules, not yet approved

A paired success means both A and B semantically correct on a world. For each task, language direction, replacement configuration and system, tabulate retained, broken, fixed and still-wrong pairs. **Broken rate = incumbent succeeds and replacement fails, divided by all base worlds.** Fixed uses the reverse transition. Net loss is broken minus fixed. Also show the conditional fraction broken among incumbent successes. All margins below are inclusive, checked on unrounded values.

1. **Comparable baseline.** Require ≥97% structured → original paired accuracy per task and all four incumbent paths to meet the 13D seed-mean retention, cross-language and form gates on the new sample (≤5 points below structured, ≤2 points cross penalty, ≥99% form). Require 16/16 ideal semantics for every incumbent decoder. If weak, stop before swap scoring and investigate comparability. Do not blame the replacement.
2. **Primary single swaps.** For every task and every single-swap cell separately, require ≤2% broken across the three equally weighted systems and ≤5% broken in each individual system. At 256 worlds these allow at most 15/768 and 12/256 respectively. No averaging away a bad replica, direction or task. The 2% tolerance asks more than the 13D integration margin; the individual backstop responds to observed seed sensitivity.
3. **Composition check.** Apply the same limits to every double swap. A pass only when both ends change cannot rescue a failed single swap. If singles pass but doubles fail, report single-component retention separately and investigate partner interactions before 14.
4. **Absolute quality.** Each swapped text path must also stay within five paired points of structured and retain ≥99% exact requested-language form over all four outputs, averaged over systems per task/cell. Require 16/16 ideal semantics for every replacement decoder. Calibration misses fail but retain downstream diagnostics. Require unchanged frozen identities and verified routing throughout.

Report individual accuracy, paired A+B, A+relevant, A+irrelevant, all-four, exhaustion, form, exact output changes, per-slot alignment and masks. Include seed and replica breakdowns, same- versus cross-language differences and the double-swap interaction `accuracy11 − accuracy10 − accuracy01 + accuracy00` for each replica combination. Give descriptive paired 95% intervals by resampling matched base worlds within task, keeping all systems, replicas and paths together. Freeze bootstrap seed, repetitions and treatment of boundary rates before fitting. Point-estimate engineering gates, not significance tests or simultaneous confidence claims. Do not count the systems as independent worlds or make all-four a retrospective gate.

**Interpretation:** failure already present in text → original implicates input alignment. Perfect ideal calibration but weak structured → replacement suggests decoder sensitivity to actual core slots. Failure only with certain partners suggests composition dependence. These are diagnostic leads, not causal proof. Advance to proposing 14 only if all conditions pass. Do not infer transfer to a different core, partner architecture, grammar or domain.

## 5. Proposed exit and review

12 encoders × 5,000 updates and 12 decoders × 1,000 = **72,000 updates**, validation every 250, terminal only. No best checkpoint, seed selection or extensions. Proposed ceiling **one T4 for two hours including setup, verified transfers, testing and shutdown**. 13D took about 17 minutes for 36,000 updates and fewer paths; recheck storage and runtime feasibility before freezing. No compute is authorized by this proposal or by 13D’s expired allocation.

Seal every component before scoring once. Abort on contamination, nonfinite values, drift or misrouting. Preserve verified optimizer, stream, RNG, validation history and original deadline at recovery boundaries. Timeouts are incomplete, not smaller experiments. Preserve the test lock; no automatic reruns.

**Before implementation:** decide scope and milestone placement first. Review [#98](https://github.com/AtA-Systems/trashpanda/discussions/98), especially same-pool refitting, the one-hop control and margins. On agreement open a Milestone 2 issue. Verify private restores, finite support, deterministic recovery and routing with non-test fixtures. Freeze the portable protocol and identities in `trashpanda-research` against research `c526aa37602e4b22d423c1f8b935046b45647942` and software `f90a4261c8c8f9723967ab5fec7432af5340a151` or document a reviewed revision. Obtain separate compute approval. Defer changed widths, architectures, replacement cores, wording repair, scaling and joint training to distinct decisions.
