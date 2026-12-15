# Modular cognition

**Original question.** Can we separate the language a system understands and speaks from the capability that solves a task? The [original architecture](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-001) included external memory and adaptive depth. The [current investigation](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-008) focuses on replaceability and capability transfer without requiring persistent memory.

```text
Text → language encoder → latent input slots → shared recurrent core
     → latent answer slots → language decoder → text
```

Tokenization belongs inside the language components. Slots are numeric tensors with masks. Interchangeability requires shared meaning, not just matching shapes. Replacing a component means keeping its partners fixed and measuring what changes. See the [wire specification](https://github.com/AtA-Systems/trashpanda/blob/32d2e84a354509e7e927a7038fe764b5eb3d11b0/docs/implementation/cognition.md). This is distinct from the monolithic Qwen3 recipe called `cognitive-core`.

**Working hypothesis.** We can train components against agreed interfaces, swap or scale them separately, and characterize the capability that survives. Quality, data requirements, operating cost and extensibility carry different weight in different deployments. No single score settles the question.

- [Milestone 1](https://github.com/AtA-Systems/trashpanda/milestone/1) **complete**: bilingual prototype and comparative evidence, not a declaration of superiority. [Integration PR #79](https://github.com/AtA-Systems/trashpanda/pull/79) merged into `main` after the research milestone closed.
- [Milestone 2](https://github.com/AtA-Systems/trashpanda/milestone/2) **open**: integrated language proof of concept. [Experiment 12](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012) is complete. [Experiment 12B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-012B) is complete. [13A](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013A) tested data; [13B](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B) tested query roles. [13C](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C) compared capacity. [13C2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013C2) tested interface width. [13B2](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013B2) established a structured control at the terminal budget. [Journal 016](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-016) explains the return to [13D language integration](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013D). It passed on familiar wording only; [Journal 019](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-019) proposed testing replacement. [Experiment 14](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-014) now includes single swaps. Full [13E](https://github.com/AtA-Systems/trashpanda/wiki/COG-EXP-013E) moves to M3 ([Journal 021](https://github.com/AtA-Systems/trashpanda/wiki/COG-J-021)).

[Roadmap](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Roadmap) · [Journal](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Journal) · [Questions](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Questions) · [Experiments](https://github.com/AtA-Systems/trashpanda/wiki/Cognition-Experiments) · [Epic #69](https://github.com/AtA-Systems/trashpanda/issues/69)
