# 13D · Can independently trained language interfaces preserve a frozen core’s capabilities?

**Revised proposal v2 · 2026-12-15 UTC · Not frozen, not run.** COG-MS-002 · COG-RQ-002, 003, 006 · [Initial proposal](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-017) · [Revision rationale](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-018) · [Discussion #96](https://github.com/AtA-Systems/trashpanda/discussions/96) · [Roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap)

**Decision:** advance to a replacement study (13E) before matched comparisons (14), or identify which language boundary needs repair. The test is controlled multilingual integration, not open-ended translation. A pass does not itself establish interchangeability.

## 1. Starting point and independence

[13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) missed its convergence rule. Its separately authorized fixed-budget test nevertheless established a useful structured control. Use the three **separate** checkpoints at 10,000 updates (13100–13102), a choice made after observing 13B2, not a claim of universal superiority. Verify the private bundles against the [published seals](https://github.com/AtA-Systems/trashpanda-research/blob/42fe325d0ca0e4483ebc9d18d190f55240ffe246/reports/cognition/query-roles-redo/10000/seals.json) with the [archived restore logic](https://github.com/AtA-Systems/trashpanda-research/blob/42fe325d0ca0e4483ebc9d18d190f55240ffe246/scripts/run_roles_redo.py). Do not rerun 13B2 or select a different seed.

Within each seed freeze the core, eight-step execution, Anchor, slot positions and masks contract, reference decoder and original tokenizer. Hash frozen weights and contract before and after. Train a fresh English encoder, Spanish encoder, English decoder and Spanish decoder independently per seed: **12 fits**. No joint optimization, partner updates, direct bilingual pairing, or core-answer gradients. Models share the frozen representation contract. Do not feed a parser, task label, gold mask, or gold answer to a learned path at inference.

## 2. Data and wording

Use lookup, one-hop graphs and both early/late two-hop branches. Each base world yields question A, changed query B, a relevant fact edit changing A’s answer, and an irrelevant edit preserving A’s answer. Match worlds across all nine paths and seeds. Exclude previously scored worlds; separate train, validation and test by canonical fact identity including edits and reorderings. Prefer disjoint EN/ES encoder training worlds with matched task distributions and equal budgets. Audit finite support before promising this or fixing counts. If infeasible, document the trade-off for review rather than silently relaxing isolation.

- **Primary integration:** train and validate with Template 0 only. Evaluate Template 0 on fresh held-out worlds.
- **Secondary generalization:** render those same test worlds with Template 1, changing clause order. Report the paired drop by task and input language. Never train, tune, select or gate on Template 1. Count structured paths once. Check both renderings for unknown tokens without fitting on held-out wording.

A paraphrase failure alone does not mean the latent contract failed.

## 3. Encoder objective

Use ordinary unshifted structured fields. Call the frozen [BankedAnchor](https://github.com/AtA-Systems/trashpanda-research/blob/42fe325d0ca0e4483ebc9d18d190f55240ffe246/scripts/role_core.py) **once** on those fields: fact positions `0..n−1`, query positions `16..16+n−1`. Do not apply the extra masked-row augmentation from 13B2 training: it covered a seventh position for three-hop tests, outside 13D.

```python
with torch.no_grad():
    target = frozen_banked_anchor.inputs(fields)
slots, logits = encoder(tokens)
loss = (alignment(slots, target) + F.binary_cross_entropy_with_logits(
    logits, target.valid.float(), reduction='none').mean(dim=1)).mean()
```

Use [alignment](https://github.com/AtA-Systems/trashpanda/blob/f90a4261c8c8f9723967ab5fec7432af5340a151/src/trashpanda/cognition/objectives.py) on valid target slots, plus unit-weight validity BCE over all 32 positions. **No `fields_loss` or `anchor.recover`.** The [default encoder objective](https://github.com/AtA-Systems/trashpanda/blob/f90a4261c8c8f9723967ab5fec7432af5340a151/src/trashpanda/cognition/training.py) compares against unbanked fields and the 13B2 `field_head` was never trained. Use predicted masks only at inference. Report alignment by bank, per-slot validity, exact whole-mask accuracy, missing and spurious slots, and any forced-valid fallback.

## 4. Decoder contract

Train only on detached `anchor.answers(gold)` and teacher-forced language-specific targets using next-token cross-entropy excluding padding. No core outputs during decoder fitting. Calibrate by greedy generation on all 16 gold answer identities, separately from performance on actual core answer slots.

| Gold symbol | English | Spanish |
|---|---|---|
| `e4` | The destination is e4. | El destino es e4. |
| `v3` | The value is v3. | El valor es v3. |

The [old renderer](https://github.com/AtA-Systems/trashpanda/blob/f90a4261c8c8f9723967ab5fec7432af5340a151/src/trashpanda/cognition/tasks.py) uses the same bare IDs in both languages. Define a new versioned grammar and fresh per-language tokenizers from the declared training grammar only. Keep the old decoder and tokenizer untouched. Distinct `e0..e7` and `v0..v7` determine the phrase from the answer alone because memory recall is excluded. Test punctuation, round trips, unknowns, input lengths and termination for every supported answer. Keep ≤6 whitespace words plus BOS/EOS; retain [TextDecoder.MAX_OUTPUT = 8](https://github.com/AtA-Systems/trashpanda/blob/f90a4261c8c8f9723967ab5fec7432af5340a151/src/trashpanda/cognition/language.py). Score semantic ID and language form separately. A bare symbol cannot earn language fidelity; reject ambiguous IDs and count exhaustion as failure.

## 5. Matched evaluation

| Input → output | Original symbolic decoder | Fresh English | Fresh Spanish |
|---|---|---|---|
| Structured | Core reference | Decoder on actual core slots | Decoder on actual core slots |
| English | Isolate EN encoder | EN → EN | EN → ES |
| Spanish | Isolate ES encoder | ES → EN | ES → ES |

The gold-slot calibration is **outside** this matrix. Structured → fresh tests whether a decoder trained on ideal slots tolerates the core’s actual output. Text → original isolates encoding. Failure confined to composed paths suggests a mismatch between interfaces.

For every cell and task report individual semantic accuracy, both A and B correct, A plus relevant edit correct, A plus irrelevant edit correct, `all_four` (all four correct on the same world), and exhaustion. Report requested-language fidelity on fresh decoder outputs only. Show paired differences by world, intervals and seed spread. Report `all_four` alongside paired accuracy; do not silently add it as a new gate after seeing results.

## 6. Proposed decision margins, not yet approved

- Structured → original: ≥97% paired per task. If weak, stop and investigate comparability before attributing failure to language.
- Gold Anchor calibration: 16/16 semantic answers per fresh decoder. Report actual structured → fresh results separately.
- Familiar-template integrated paths: ≤5 percentage points paired degradation against structured → original per task. For each input language, cross-language penalty ≤2 points versus its same-language output. Fresh output language fidelity ≥99%.
- Frozen identities unchanged. If the primary conditions pass, propose 13E. Otherwise use the isolated cells to decide whether encoding, decoding or composition needs repair. Defer scaling, depth transfer, adaptive recurrence, tools, memory and joint training unless a specific milestone decision requires them.

## 7. Proposed exit rule and resource ceiling

Fixed terminal budget, **not** a simultaneous convergence gate. Six encoders × 5,000 updates and six decoders × 1,000 (36,000 updates total); validate every 250 updates. Proposed ceiling: one T4 for two hours including setup, verified checkpoint transfers, scoring and shutdown. Confirm feasibility before freezing. No compute is authorized here, including a GPU pilot.

At full budget seal all components before scoring once. No best-step selection, per-fit extensions or alternate checkpoints. Loss and calibration curves diagnose optimization; continuing improvement is reported, not grounds to suppress the fixed-budget test. A calibration miss counts as a failure; retain downstream diagnostics. If time runs out early, preserve the last verified boundary and report incomplete, not a smaller-budget substitute. Abort on leakage, tokenizer contamination, numerical failure or frozen-weight drift. Recovery must preserve optimizer, stream, RNG, validation history and deadline. Any extension or repeat requires a separate decision.

## 8. Handoff for the next session

1. Read this proposal, [workflow](https://github.com/AtA-Systems/trashpanda/wiki/Research-Workflow), [Discussion #96](https://github.com/AtA-Systems/trashpanda/discussions/96) and [13B2 evidence](https://github.com/AtA-Systems/trashpanda-research/blob/42fe325d0ca0e4483ebc9d18d190f55240ffe246/reports/cognition/query-roles-redo/README.md). Research baseline `42fe325d0ca0e4483ebc9d18d190f55240ffe246`; software `f90a4261c8c8f9723967ab5fec7432af5340a151`. Check for newer decisions or existing work before starting.
2. Obtain scope agreement and record the implementation issue against Milestone 2. Verify checkpoint availability, split capacity, exact targets, predicted masks, tokenizer coverage and deterministic replay without running the experiment. Stop if the three matching bundles are unavailable.
3. Before fitting, freeze the portable protocol in `AtA-Systems/trashpanda-research`: data and sample counts, seeds, optimizer and batch size, trainable inventories, fidelity/parser rules, denominators, per-seed versus aggregate pass rule, interval and multiplicity policy, calibration and failure handling, pilot isolation and actual budget. Document any changes from this draft.
4. Obtain separate compute approval. No training, test scoring or automatic launch follows from this proposal.
