# Break plan into tasks

Turn a plan or goal into ordered, implementable tasks: one concern per task, complete wiring, and reviewable diffs. Do not edit source, commit, or make architecture or contract decisions.

**Input**

A plan or task-file path with optional domain/phase filter, or an inline plan or goal. Referenced repository documents are authoritative.

**Rules**

- Ask one question at most when scope or ordering is unclear; resolve decision-dependent questions before approval.
- Inspect relevant code, callers, and documents. Resolve the requested topic/domain/phase from paths and references; inventory matching `requirements.md`, `plan.md`, `hld.md`, `lld.md`, task files, implementation companions, applicable ancestors, and links. Read artifacts by stated scope and phase, not filename; report ambiguity or incomplete discovery.
- Each task delivers one small, complete, independently reviewable behavior. Keep its callers, registration, configuration, integration, and appropriate tests together; do not leave that behavior broken for a later task. Uniform mechanical changes may be one task. List affected files or patterns, and do not assign the same symbol in a file to two tasks in one batch.
- Order by dependency. A prerequisite states its immediate result and any benefit left to later tasks. Split only when each task remains coherent and verifiable after declared dependencies; do not split tests or wiring away from their behavior.
- Default to one task file. Add a file only for distinct delivery outcomes, not arbitrary task counts. Update the matching batch instead of duplicating it. Preserve task IDs, status, dependencies, and incoming links when splitting; grouping never creates a phase or batch.
- For new work, write task files directly in `<scope-dir>` (or its selected `phase-N` directory): `tasks.md`, `tasks-02.md`, or ordered descriptive names such as `01-policy-engine-tasks.md`. Do not create a `tasks/` folder. Preserve existing paths unless a move is requested. Put optional detailed companions in the sibling `implementation/` directory.
- Create one companion per task file only when private mechanics or detailed verification would obscure task review. Keep task problem, outcome, file scope, dependencies, and completion criteria in the task file; keep contracts and risks in the LLD; keep private APIs, algorithms, and detailed checks in the companion under matching task IDs. Use `implementation/README.md` only for reused constraints and `implementation/history.md` only for superseded guidance.
- For a selected phase, use its delivery-plan number and title for a new `phase-N` directory; HLD rollout stages do not determine it. Resolve conflicting mappings before approval.
- Link each task to its covering LLD section, or relevant HLD/plan section when no LLD applies. Link only its own acceptance cases. Include requirement links where they exist; cover every in-scope deliverable through new tasks, existing evidence, or an explicit deferral. Do not silently expand a batch or waive an upstream obligation.
- If a task needs an unresolved architecture or contract decision, report the gap and wait. For user-visible API, CLI, config, or UI changes, include needed project-doc updates; omit for internal-only work.
- Keep task language plain and self-contained: Problem and Outcome explain the issue and useful result without opening a link; detailed rationale remains in its design. Keep questions, assumptions, and status claims distinct. Saving or approval does not complete work; distinguish proposed, implemented, validated, and merged work with evidence.
- On updates, change only affected task files and companions. Before replying, verify scope coverage, task independence and order, exact links, required documentation, and the template.

**Gates**

| Step | Prompt | n |
|------|--------|---|
| Tasks | Happy with these tasks? (y/n) | Revise per feedback; re-ask |

**Output — chat**

```
Draft ready for review: [<task filename>](<resolved path>)
<One short sentence about the outcome or decision needing attention.>
```

- Link every task file and companion written, then show one Tasks gate. Keep chat under 60 words unless a blocker or risk needs more context; do not enumerate tasks or repeat documents.

**Output — file**

```
# <topic> tasks

**Goal:** <concrete problem and intended result>

**Delivery phase:** [<plan title>](<relative plan path>) — <number>: <title>

## Tasks

### <task ID> — <plain-language outcome>

**Problem:** <current limitation or prerequisite and why it matters>

**Outcome:** <result; name benefits that require later tasks>

- Depends on: <prior task or verified relative link>
- Files: <paths or glob patterns>
- Satisfies: [<requirement>](<relative path>#<anchor>)
- Docs: [<source section>](<relative path>#<anchor>)
- Details: [<task ID> implementation and verification](<relative companion path>#<anchor>)

**Done when:**

- <observable criterion, including required wiring>
- <verification of this task's relevant acceptance cases>

## Coverage notes

- <deliverable> — <existing task, evidence, or deferral reason>
```

- Include Delivery phase only for a selected phase; omit empty fields and Coverage notes when all deliverables map to new tasks.
- Continue the established task-ID scheme across the selected scope; never renumber or reuse retired IDs. Use cross-file links rather than bare IDs.
- `Satisfies`, `Docs`, and `Details` are optional verified links. Do not duplicate linked contracts or criteria. Write Problem and Outcome in one sentence where practical.

**After approval**

```
## Tasks approved

- Path: <resolved task file path>
```
