# 006 — From following instructions to pursuing a goal

Recorded: 2026-12-14 UTC · Retrospective reconstruction · Experiments 10, 10B and 10C

**Can the core use a real result?** In one [experiment 10](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/reasoning/tools/RESULTS.md) case, the core looked up 2 in a private table, got 7, then added 8 modulo 10 to return 5. Across 12,288 cases, every second call used the first live return correctly. The direct model couldn't see the private table, so the comparison partly measured information access. And the program prescribed two calls.

**Can it stop on its own?** In [10B](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/reasoning/autonomy/RESULTS.md), the core received no requested length. It matched every expert trace, including cases needing five to eight calls after training on zero to four. But the current digit selected a local instruction that indicated an operation or signaled a stop. The core learned to follow those cues.

**What if we supply only a destination instead of instructions?** [10C](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/reports/cognition/reasoning/planning/RESULTS.md) let the core choose coordinate changes, swaps and when to finish. On longer starting problems, reward alone achieved 98.58% success without expert actions, imitation 99.17% and imitation followed by reward 99.70%. The hybrid didn't win every seed. The inputs still indicated how each coordinate compared with the goal; a reactive strategy could work.

Looking back at every clean failure revealed the same pattern: the core swapped equal coordinates or swapped back and forth until time ran out. Could it anticipate the loop before acting?

[Previous](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-005) · [Journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Next: predicting consequences](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-007)
