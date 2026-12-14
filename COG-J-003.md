# 003 — What survives a component swap?

Recorded: 2026-12-14 UTC · Retrospective reconstruction · Experiments 1–4

Strip away bilingual generation and memory. Give separately trained components a common representation, then change a partner without letting the others adapt. Would the assembly still work?

- **[1 · Individual replacements](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/interchangeable-bits/RESULTS.md).** All 25 encoder–decoder pairings scored 95.21–99.98% comparing noisy pairs. One encoder swap fixed 95 mistakes but introduced four. Width and training seed changed together, so we couldn't credit width alone.
- **[2 · Different architectures](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/swaps/architecture/RESULTS.md).** Nine pairings scored 96.17–100%. The partners could differ internally, but they only had to agree on eight familiar values.
- **[3 · Different core](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/swaps/core/RESULTS.md).** Replacing the supervised comparison core moved mean accuracy from 99.21% to 99.06%. Whether it helped depended on the partners and seed.
- **[4 · New combinations](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/swaps/composition/RESULTS.md).** Four pairings scored 97.59–98.91% on unfamiliar combinations of familiar attributes. The task supplied separate slots for the attributes, and only one partition was tested.

These were separate tests, not a single benchmark. They showed that compatible parts could work together without retraining, not that an upgrade would help every partner. One assumption ran through all four: someone had already decided how to represent meaning. Could the components learn that agreement instead?

[Previous](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-002) · [Journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Next: sharing meaning](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-004)
