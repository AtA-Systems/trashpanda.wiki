# 14 · Matched training comparisons and a single-component replacement check

**COG-MS-002 · Scope agreed 2026-12-15 UTC · Protocol not frozen, not run.** COG-RQ-013, 003 · [Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021) · [Roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap) · [Discussion #98](https://github.com/AtA-Systems/trashpanda/discussions/98)

## Main comparison

Compare separately trained modular, jointly trained modular and monolithic systems on the same tasks and data with equivalent information and tool access. Separate parameter-matched and compute-matched comparisons. Account for intermediate supervision and all training stages. Report task-specific quality and cost trade-offs, not a universal verdict.

## Replacement check within 14

Can one newly trained component take the place of an installed one while its partners stay unchanged? [13D](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D) established integration, not replacement. This check belongs **inside 14**, not before it. A failure limits the replacement claim; it does not cancel or suppress the comparison.

- For each of the three frozen 13D systems, independently refit one English encoder, Spanish encoder, English decoder and Spanish decoder. Keep the recipe, language-specific pools and contract fixed; change initialization and sampling seeds. Never train on incumbent outputs. Restore and verify the actual incumbents, core, Anchor and tokenizers. Verify active routing and unchanged partner hashes.
- Use familiar Template 0 and fresh matched worlds. For each EN/ES input–output direction, compare the incumbent path with encoder-only and decoder-only replacements. **Never change both at once.** Four incumbent paths + eight swaps + nine controls = **21 paths per system**. Controls: structured → four language decoders, four text encoders → original decoder, structured → original. Calibrate each decoder separately on the 16 ideal answer slots.
- Score generated answers on the same A/B query pairs and fact edits. Count newly broken and newly fixed pairs separately, alongside absolute paired accuracy, form fidelity, exhaustion and per-system spread. Use the baseline, single-swap, calibration, absolute-quality and integrity checks in the [original proposal](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E/42122377548a57b3fe91392c33be36a55783a38d) as candidates, not approved thresholds. Do not claim robustness across refits or unfamiliar wording.
- Under the 13D recipe, six encoders × 5,000 and six decoders × 1,000 = **12 fits and 36,000 updates for this check only**. Report this incremental cost separately from the matched comparison. Do not use replacement fits to select the comparison model.

## Before execution

Freeze the comparison arms, cost accounting, data and contrasts, replacement margins, recovery and exit rules in the research repository. Audit the finite one-hop support and historical exposure before choosing sample sizes; never reuse previously scored worlds or silently relax isolation. Obtain separate compute approval. No inherited 13D budget.

Repeated refits, double swaps and partner interactions belong to [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) in M3. They are not prerequisites for 14 or M2 completion.
