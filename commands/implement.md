# Implement only

Implement only — source code changes for one scoped task. No commits, push, amend, or PRs.

**Input**

| Source | Description |
|--------|-------------|
| Doc    | Path to a design or plan doc + optional phase number(s) or title |
| Direct | Concrete task — fix, small feature, localized change |

Read referenced docs from the repo; treat as the spec.

**Rules**

- Treat the supplied task/design as implementation-ready. Resolve ordinary details from linked docs, repository conventions, and available sibling checkouts or pinned dependencies; make a reasonable implementation choice and proceed. Ask only when a concrete blocker prevents compliant implementation, or when alternatives would materially change behavior or require authorization.
- Implementation context — read the selected task, linked design sections, matching implementation companion, and referenced shared constraints in `implementation/README.md`. Resolve task links across sibling `tasks/` and `implementation/` folders, preserving legacy layouts; `implementation/history.md` is archival. Load only relevant sections; companions are optional when the supplied spec is sufficient. Archived instructions are historical evidence, not current work.
- Document conflicts — stop and surface conflicts between task criteria, design contracts, and implementation notes; notes must not silently override agreed behavior or reopen historical work
- Scoped work — only what the doc or task specifies, plus environment repairs needed to implement or validate it; stop and explain if the spec is insufficient
- Bounded investigation — inspect only user-named paths and directly referenced files. Start with targeted search; open only relevant ranges and keep command output to 200 lines unless more is necessary to resolve a blocker.
- Environment preflight — confirm the active checkout/branch and selected task files exist before implementation. Before expensive validation, check only relevant toolchain/dependency setup, writable cache/temp paths, and disk space. Fix setup failures before retrying; if a referenced file or dependency is missing locally, check the explicitly linked or known sibling checkout before concluding it is unavailable.
- Bounded workflow — complete the smallest path to the requested result: inspect, make one cohesive patch, then run the smallest relevant check. Do not create a separate plan, broad review, architecture analysis, or follow-up cleanup unless explicitly requested or needed to resolve a blocking defect.
- Routine turn budget — aim to finish ordinary localized work in eight or fewer tool/model calls. If the task needs broader inspection, additional fixes, or further validation, state why before continuing.
- Explain the purpose — opening update and completion lead with the concrete problem and intended or achieved behavior in plain language; task IDs, symbols, and file lists are supporting detail. Use a brief before/after example when it makes the change clearer.
- Report only achieved benefits — distinguish this task's result from benefits requiring later work; name the remaining dependency when needed to understand the result. Do not imply a defect existed or performance improved without evidence.
- Progress updates — report meaningful findings, blockers, or changed scope briefly; omit routine edit-by-edit narration
- Follow applicable user/project rules (coding and test standards) and language/ecosystem conventions for files you will touch
- Product documentation — write source comments and user-facing guidance in terms of behavior, contracts, and rationale; keep internal delivery-phase/task IDs and planning-document references in planning artifacts, not product content
- Run lint/tests as you go; fix failures caused by your changes; stop and report unrelated product defects
- Environment issues — diagnose and fix setup, dependency, tooling, or configuration issues blocking implementation or validation; use the smallest necessary repair, rerun the blocked step, and continue. Respect permissions; report a blocker only when repair requires unavailable access, credentials, or a user decision, and continue independent work where possible. Include repairs and any remaining validation limits in completion output.
- Suggested branch — provide one kebab-case name only when requested
- Must not — commit, push, amend, or open/update a PR; modify architecture or plan docs; work outside the stated spec except for necessary environment repairs
- Before replying: changed files match the spec; diff reviewed for coding-standards compliance (duplication, naming, locality); validation completed and decision-changing failures disclosed; the reader can tell why the change matters and what it delivers now; output matches the completion template

**Gates**

One gate only. Done gate always runs.

| Step | Prompt                           | n                        |
|------|----------------------------------|--------------------------|
| Done | Happy with implementation? (y/n) | Fix per feedback; re-ask |

**Output**

```text
<Implemented | Partially implemented | Blocked>: <plain-language outcome.>
<Material remaining work or decision-changing validation limit, if any.>

Happy with implementation? (y/n)
```

- Default to 2–4 short sentences, usually under 60 words; no headings, nested lists, or repeated explanation of the original problem
- Link the main changed code when useful; omit file inventories and branch suggestions unless requested
- Omit routine passing-check summaries; provide check details when requested. Report failed, blocked, or unrun checks when they affect completion or the next step; never imply unverified success
- Follow-ups answer the latest request directly; provide explanations or check details when requested, without repeating the completion report
- Use the existing Done gate; do not add a separate explanation question
