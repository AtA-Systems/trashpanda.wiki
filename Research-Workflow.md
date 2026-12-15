# How we conduct research

The Wiki is the curated record. [Discussions](https://github.com/AtA-Systems/trashpanda/discussions/85) are for debate; [issues](https://github.com/AtA-Systems/trashpanda/issues) are for work someone has decided to pursue. The [software project](https://github.com/AtA-Systems/trashpanda) holds reusable components and engineering tests. The [research repository](https://github.com/AtA-Systems/trashpanda-research) holds protocols, experimental code, run identities, measurements and reproducibility tests. Pin the software revision used by each study. Keep issues, milestones and Discussions in the software project. An engineering issue can close while the scientific question stays open.

1. **Look back first.** Read the programme hypothesis, current roadmap, journal and question register. Search by ID, including deferred and rejected approaches. Check for connected questions in other programmes.
2. **Explore.** Describe the observation, competing explanations and the result that would change your mind. Start a Discussion and link earlier work. Give a durable question its own ID even if there is no implementation commitment.
3. **Decide.** When work is agreed, create or reuse an issue and link the milestone, question and proposal. Before any training, review a versioned protocol and freeze inputs, splits, metrics, controls, resource limits and selection rules. Obtain separate compute approval.
4. **Run and publish.** Keep code, evidence, deviations and reproducible commands together in `trashpanda-research`. Publish human-readable findings on the Wiki with links to the underlying data. Include null results and failures. Link to commit permalinks, not a moving branch. Do not publish credentials, private conversations or personal infrastructure.
5. **Interpret and revisit.** Append a journal entry with the observation, limits and alternative explanations. In the same Wiki commit, update the question register and current roadmap. Reply to the issue with evidence and close only completed work. At every milestone transition revisit deferred questions: what changed, what still blocks them, and which ones now deserve a test?

## Milestone decision required before commitment

Before opening an implementation issue, tie each proposed experiment to an actual decision. If its result cannot change the milestone plan, put the question in the deferred register with a reason and a concrete revisit trigger. An unexpected finding is not an automatic scope change. At review, check the following six fields:

- **Milestone:** programme and milestone ID, and the capability under test.
- **Decision:** which next action changes depending on the result?
- **Success:** what evidence would justify advancing?
- **Failure:** what specific diagnostic would be warranted? Separate failure from an inconclusive result.
- **Non-goals:** which adjacent questions are deferred, and until when?
- **Exit condition:** when do we stop? Specify budget, validation, selection, recovery and what happens to any untouched test if the gate is missed.

Preserve the original decision rule. A later extension or a separate evaluation needs its own dated authorization and limits. State which evidence was already visible and never relabel the original outcome. This policy applies prospectively; it does not change historical protocols.

## Keep the record navigable

Use a stable programme prefix and identifiers such as `COG-RQ-006` (question), `COG-J-008` (entry), `COG-EXP-010D` (study) and `COG-MS-001` (milestone). Never recycle IDs. Link related records in both directions. A question may need many experiments; a study may address multiple questions.

Journal entries are append-only in substance. Correct an interpretation in a linked successor rather than making the original prediction look right. Label retrospective reconstructions. Record decisions and public reasons, not transcripts. For a proposed investigation, omit results until a separate outcome entry exists.

### Journal entry template

```markdown
# PROGRAMME-J-NNN — Question or decision
Recorded: YYYY-MM-DD UTC · Type: proposal / result / decision / correction
Follows or supersedes: … · Question IDs: … · Discussion or issue: …

- What motivated this, and what alternatives did we consider?
- What did we expect? What evidence would distinguish the alternatives?
- What ran? Link the frozen protocol, revision, report and deviations.
- What was observed? What could also explain it?
- What changes next? Which questions did we defer, why, and when should we return?
```

### Register entry template

`ID · Question · Status · Origin/evidence · Why not now? · Revisit trigger or next test · Links`

Choose **unexplored**, **proposed**, **active**, **partially answered**, **deferred**, **answered within scope** or **retired**. Keep the ID and explanation even for a rejected direction. A closed issue is not an answer by itself.

The Wiki has a [separate Git history](https://github.com/AtA-Systems/trashpanda/wiki/_history). Clone it with `git clone https://github.com/AtA-Systems/trashpanda.wiki.git`. Key decisions made in Discussions should be summarized here: a Wiki clone does not contain Discussion threads.

[Project contribution guidelines](https://github.com/AtA-Systems/trashpanda/blob/main/CONTRIBUTING.md) · [Research issue template](https://github.com/AtA-Systems/trashpanda/issues/new?template=research.md)
