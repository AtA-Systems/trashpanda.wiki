# 005 — Where is the reasoning?

Recorded: 2026-12-14 UTC · Retrospective reconstruction · Experiments 7–9 and 11

Following a route gives us a way to separate reading the question from doing the work. Each hop depends on the destination of the previous one. Could a core trained on short routes follow longer ones through different interfaces?

In [7 · Isolation](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-007), a reader trained on one to three hops got every route right through six. Breaking the links between keys and destinations reduced accuracy to 6.89%. But a fixed equality matcher also scored 100%. The experiment supplied the loop and told it how many times to run. The reader had learned a useful step; it didn't have to discover traversal.

[8 · Interface swaps](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-008) kept one reader per seed and got every answer right across nine combinations of symbols, four-letter names and digit stencils. These were segmented inputs and ten output choices, not free-form generation. In [9 · Core upgrade](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-009), replacing a flat network with repeated attention took unchanged endpoints from 11.36% to 100%. Repeated matching particularly suits this task.

**Was separate training necessary?** [11 · Joint training](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-011), run alongside 7–10, gave 10.73% with the identical graph trained end to end. But a continuous joint variant with a residual query matched separate training at 100%. Supervision and compute differed, and the variant changed two things at once. There was no general winner.

The supplied loop left a question open: could the core control a sequence of actions itself?

[Previous](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-004) · [Journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Next: tool use](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-006)
