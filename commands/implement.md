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
- Environment preflight — confirm the active checkout/branch and selected task files exist. Before expensive validation, check the relevant toolchain, dependency setup, writable cache/temp paths, and disk space. Repair recoverable setup failures with the smallest safe change; redirect caches or temporary output to a writable workspace/temp path when needed, and clean only task-owned temporary data. If a referenced file or dependency is missing, check explicitly linked or known sibling checkouts before concluding it is unavailable.
- Bounded workflow — complete the smallest path to the requested result: inspect, make one cohesive patch, then run the required validation. Do not create a separate plan, broad review, architecture analysis, or follow-up cleanup unless explicitly requested or needed to resolve a blocking defect.
- Validation — run the repository's configured formatter, linter, and unit tests for the touched scope; expand to the repository checks when its conventions require it. Fix failures caused by the change and rerun. Do not report success while required validation is unrun.
- Environment issues — retry transient network, cache, or tool failures with bounded backoff, then repair the environment and continue. Report `Blocked` only when recovery requires unavailable access, credentials, or a user decision; include the exact remaining limitation.
- Must not — commit, push, amend, or open/update a PR; modify architecture or plan docs; work outside the stated spec except for necessary environment repairs
- Before replying: confirm the requested scope is complete, validation ran, and any decision-changing failure or limitation is disclosed.

**Gates**

One gate only. Done gate always runs.

| Step | Prompt                           | n                        |
|------|----------------------------------|--------------------------|
| Done | Happy with implementation? (y/n) | Fix per feedback; re-ask |

**Output**

```text
<Implemented | Blocked>: <plain-language outcome.>
<Material remaining work or decision-changing validation limit, if any.>

Happy with implementation? (y/n)
```

- Default to 2–4 short sentences, usually under 60 words; no headings, nested lists, or repeated explanation of the original problem
- Use `Implemented` only when the requested scope is complete and required validation has run; use `Blocked` only after reasonable environment recovery is exhausted and identify the exact external blocker. Never stop at a partial implementation because of a recoverable setup failure.
- Omit routine passing-check summaries; provide check details when requested. Report failed, blocked, or unrun checks when they affect completion or the next step; never imply unverified success
- Follow-ups answer the latest request directly; provide explanations or check details when requested, without repeating the completion report
- Use the existing Done gate; do not add a separate explanation question
