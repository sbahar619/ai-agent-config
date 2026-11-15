# Break plan into tasks

Break a plan into ordered, implementable tasks in one or more files — one concern per task, complete wiring, reviewable diffs.

**Input**

| Source | Description |
|--------|-------------|
| Doc | Path to a plan or existing task files + optional domain and phase filter |
| Inline | Pasted plan or brief goal description in chat |

Read referenced docs from the repo; treat as the source of truth.

**Rules**

- Review layout — put the goal or answer before source metadata; place blocking open questions immediately after the opening, keeping each question and recommendation together without repeating them later. Add linked contents only when navigation needs it; preserve existing IDs and linked anchors on updates. Use descriptive headings, not decorative icons or repeated summaries.
- Ask at most 1 question if scope or ordering is unclear; resolve questions requiring user input before requesting approval
- Read relevant source files to understand current state — identify symbols, call sites, and boundaries before splitting
- One concern per task — a task should answer one review question; keep the supporting edits needed for that outcome together, including caller updates for a rename, and separate unrelated cleanup
- Complete wiring — include all callers, registration, configuration, and integration needed for the task's stated behavior, plus appropriate tests; a task must not leave that behavior broken or unreachable until a later task. If required wiring falls outside the authorized scope, report the scope conflict before approval.
- Consumer inventory — each task lists the files/patterns it touches; within a batch, no file appears in two tasks for the same symbol
- Order by dependency — later tasks may depend on earlier ones; never the reverse
- Bias small — choose the smallest complete, reviewable change that fits one `/implement` invocation; split only where each task leaves a coherent, verifiable result after its declared dependencies
- Explain the purpose — each file opens with the concrete problem and intended result; each task names the problem or prerequisite it addresses and the behavior it delivers. Derive these from the supplied scope and inspected code; do not invent defects or performance claims.
- Reviewability — use plain-language outcome titles; keep Problem and Outcome to one sentence each where possible, explaining the issue and useful result without opening another document. Brief context may repeat; detailed contracts and rationale stay in their owning design. Omit a separate Why field when Problem already explains the value.
- Readability — one idea per paragraph or bullet; context before dependent detail. Use headings for distinct concerns, numbered steps for sequences, and tables for comparable entries. Split dense bullets and table cells too; length targets must not remove necessary context.
- Scope of benefit — when a task prepares later work, state its useful result now and which benefit still depends on named later tasks; do not attribute the whole phase's outcome to a prerequisite
- Horizontal tasks allowed — uniform mechanical changes across many files (e.g. add nil guard everywhere) may be one task when the concern is single
- Location — `<scope-dir>` is `docs/plans/<topic>`, or `docs/plans/<topic>/<domain>` when the domain is requested or already established; for new layouts, place task files in `<scope-dir>/tasks/` and companions in `<scope-dir>/implementation/`, or beneath `<scope-dir>/phase-N/` for a selected phase. Keep the LLD at the scope/phase root. Preserve existing paths unless a split or folder migration is requested; show concrete paths in output
- Discovery — before choosing a destination or splitting work, resolve the selected topic/domain/phase from the input and document references. Recursively inventory its directory for `requirements.md`, `plan.md`, `hld.md`, `lld.md`, `tasks*.md`, `*-tasks.md`, `implementation*.md`, and `*-implementation.md`, including `tasks/` and all Markdown in `implementation/` (especially `README.md` and `history.md`), nested domains, and phases; also inspect applicable ancestor documents up to the topic root and explicitly linked sources.
- Artifact matching — read candidates whose stated scope and phase mapping cover the requested work; do not select by basename or folder number alone. Resolve ambiguous ownership before approval; report incomplete discovery instead of treating uninspected documents as absent.
- Task batches — revise the matching batch rather than duplicate its tasks; use a separate batch only for distinct follow-up work
- File grouping — default to one file; use multiple files when distinct delivery outcomes make the scope easier to review and execute. Each file states its outcome and groups complete tasks in dependency order; a file may contain several PR-sized tasks and need not represent one PR. Do not split by arbitrary task counts or separate wiring and tests from their task.
- Implementation companions — when meaningful coding mechanics or detailed verification would obscure task review, create one companion per task file, not per task or phase: `tasks/04-discovery-tasks.md` → `implementation/04-discovery-implementation.md`, `tasks/tasks.md` → `implementation/implementation.md`, `tasks/tasks-02.md` → `implementation/implementation-02.md`. Preserve established paths. Keep problem/outcome, brief file scope, dependencies, phase mapping, and observable completion criteria in tasks; keep contracts and risks in the LLD. Move private APIs, algorithms, and detailed checks into the companion under the same task IDs, linking both ways to exact sections. Do not duplicate design or invent unresolved contracts.
- Shared and historical notes — use a short `implementation/README.md` as the index and home for constraints reused across companions; link it from relevant companions. Keep superseded instructions in `implementation/history.md`, clearly labeled and linked from historical status, never as current execution guidance. Do not add companions or archives without content that warrants them.
- Document splits — when splitting an existing task document, preserve each task's content, ID, status, and dependencies unless task changes are also requested. Preserve obligations across task/companion splits, checking relocated details as well as links; retain historical status without making new completion claims. Grouping files does not create new tasks, batches, or delivery phases; link cross-file dependencies and update relative links within every moved task/companion, including design and source paths. Inspect incoming references; update them within authorized scope and report any remaining follow-up. Folder moves do not reset task IDs or batch numbering.
- Phase mapping — for a single phase, identify its delivery plan, number, and title; use that number for new `phase-N` folders, never an HLD rollout-stage label. Preserve existing folder names and record their mapping explicitly; resolve missing or conflicting mappings before the gate.
- Source links — in each task's `Docs:`, link the covering LLD sections discovered for its scope; use relevant HLD or plan sections when no LLD covers the task. Omit when none applies; do not require a missing document layer.
- Completion — state a short, observable result for this task, then link only its relevant acceptance cases. Avoid a blanket "all LLD tests pass" when the LLD covers other tasks. Keep detailed checks in the design or optional companion; when no design covers the task, include the necessary criteria directly.
- Coverage — account for every required deliverable in the selected scope, including specified tests and integration work, through new tasks, existing coverage, or a proposed deferral with a reason. Use task concerns, `Satisfies:`, and `Docs:` links for new-task mappings; record existing task links or implementation evidence and deferrals in Coverage notes. Multiple tasks may contribute to one requirement; claim full planned coverage only when their combined completion criteria cover it. Do not expand a selected batch to the whole phase or silently waive upstream requirements; resolve scope conflicts before approval.
- Must not — produce source edits, commits, or implementation; introduce architecture or contract decisions, or duplicate detailed design rationale
- Design gaps — if a task needs an unresolved architecture or contract decision, report the gap and wait for its resolution; do not invent the decision in the task list or require a separate design document when the supplied scope is already sufficient
- Updates — inspect the target and relevant topic references to identify affected documents and sections before revising; change only tasks and their implementation companions affected by agreed scope or design changes. Identify follow-up for another document in the chat overview without editing that document.
- Documentation task — if the scope adds or changes user-visible behavior (API, CLI, config, UI), scan for project docs (README, API docs, CLI docs, guides, CLAUDE.md) and include a documentation task when updates are needed; omit when the change is purely internal. User-facing content and source comments must explain behavior without internal delivery-phase/task IDs or planning-document references.
- Document state — approval or saving the task list does not complete its tasks; completion claims require implementation and validation evidence
- Work status — when reporting progress, distinguish proposed work from implemented (code evidence at a stated revision or working-tree state), validated (relevant passing checks, scope, and tested state), and merged (confirmed inclusion in a named target branch). Cite evidence beside each claim; mark unsupported claims unverified. Merge evidence does not establish validation.
- Before replying: each task explains its issue, useful result, and observable completion without opening linked docs; acceptance links cover only that task's cases; no task mixes concerns; dependencies are ordered; every in-scope task appears once; links resolve; user-visible changes include needed documentation; output matches template

**Gates**

| Step | Prompt | n |
|------|--------|---|
| Tasks | Happy with these tasks? (y/n) | Revise per feedback; re-ask |

**Output — chat**

```
Draft ready for review: [<task filename>](<resolved path>)
<One short sentence about the outcome or decision needing attention.>
```

- Keep chat to the draft links, one short outcome sentence, and the necessary question or existing gate; usually under 60 words. No sectioned recap or rationale unless requested
- Surface blockers and decision-changing risks immediately; the length target must not hide them
- Follow-ups answer only the latest request; offer explanation only when no question or gate is already pending
- Repeat the draft link for every task file, implementation companion, and shared/history file written, including its grouped outcome when split; one Tasks gate covers the full set
- Request answers when user input is needed; otherwise show the Tasks gate
- Do not enumerate every task or repeat the full document in chat unless asked

**Output — file**

```
# {topic} tasks

**Goal:** {concrete problem this file's tasks address and intended result — one or two plain-language sentences}

**Delivery phase:** [{plan title}]({relative plan path}) — {number}: {title}

## Tasks

### {task ID} — {plain-language outcome}

**Problem:** {current limitation or prerequisite and why it matters}

**Outcome:** {what will change after this task; identify any intended benefit that requires later tasks}

- Depends on: {task ID, or relative link to a task in another file}
- Files: {paths or glob patterns}
- Satisfies: [{requirement ID or section name}]({relative path to requirement source}#{anchor})
- Docs: [{section name}]({relative path to doc}#{anchor})
- Details: [{task ID} implementation and verification]({relative companion path}#{task-anchor})

**Done when:**

- {observable acceptance criterion, including required wiring}
- {verification of this task's relevant acceptance cases, linked to exact sections when available}

…

## Coverage notes

- {deliverable reference} — {existing task link, implementation evidence, or reason for proposed/approved deferral}
```

- Include Delivery phase only for a single selected phase
- Repeat the task block for each task; keep acceptance criteria as short, independently checkable bullets
- Omit Coverage notes when all deliverables map to new tasks
- Task IDs — for new tasks, continue the existing ID scheme above the highest allocated ID across all task files and batches in the selected scope/phase, including legacy root files and `tasks/` (`T01`, `T02`, ... for a fresh list); never renumber existing tasks or reuse retired IDs
- Include `Depends on:` only when a task requires a prior task's output; for another file, use a relative file-and-heading link, not a bare task ID, and verify the target exists
- Include `Satisfies:` when applicable requirements have existing IDs or sections to link; identify the required outcomes, while `Docs:` links their design. Use verified relative links to requirements or plan sections; multiple links allowed. Omit when none applies; do not invent IDs or require a new requirements document. Preserve these links when splitting files.
- Include `Docs:` only when a relevant source section exists; link rather than copy its contents; use relative paths from the tasks file and verify targets; multiple links allowed (comma-separated)
- Include `Details:` only when a companion section exists; write companions with their task-file backlink, applicable design/shared-note links, and task-ID sections for mechanics and verification. Link required details without duplicating task outcomes or contracts; a missing companion is not a gap when the task and design are sufficient.
- Omit empty fields; keep Problem and Outcome to one sentence each where possible. Add Implementation bullets only for necessary execution constraints not already clear from the outcome, criteria, or linked design; avoid dense paragraphs and repeated criteria.
- Draft for review — write every task file and companion before requesting content approval, marking the set as awaiting review in chat. Use the `tasks/` and `implementation/` folders under the selected scope/phase root for new layouts; keep gate prompts and review commentary outside the files.
- Filenames — preserve existing paths unless splitting is needed or requested. Within `tasks/`, for a fresh single file use `tasks.md`; for grouped files use ordered, descriptive names such as `01-policy-engine-tasks.md`, `02-api-enforcement-tasks.md`. For a distinct follow-up batch use the next unused batch number (`tasks-02.md`, `tasks-03.md`, ...), treating the initial set as batch 1; if split, use `tasks-02-01-<outcome>.md`, etc. Group order, batch numbers, and phase numbers are independent.
- No preamble, summary wrap-up, or filler unless asked

**After approval:**

```
## Tasks approved

- Path: <resolved task file path>
```

- Repeat Path for every approved task file, implementation companion, and shared/history file
