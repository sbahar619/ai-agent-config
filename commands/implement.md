# Implement only

Implement only — source code changes for one scoped task. No commits, push, amend, or PRs.

**Input**

| Source | Description |
|--------|-------------|
| Doc    | Path to a design or plan doc + optional phase number(s) or title |
| Direct | Concrete task — fix, small feature, localized change |

Read referenced docs from the repo; treat as the spec.

**Rules**

- Apply minimal-change, single-responsibility, readable design; preserve existing abstractions and conventions.
- Extend stable behavior through composition and existing extension points; keep high-level logic dependent on stable abstractions rather than concrete infrastructure details.
- Keep implementations substitutable, interfaces small and consumer-focused, and dependencies minimal.
- Keep public APIs minimal; keep implementation details private, define helpers near their use, and preserve clear package/module boundaries.
- Avoid duplication when sharing represents the same concept; keep single-use logic local unless extraction clearly improves readability.
- Prefer existing standard-library, repository, and dependency utilities and constants over new duplication or hardcoded values.
- Use intent-driven names, comments only for non-obvious intent, and document public APIs according to repository conventions.
- When adding files, extend an existing file for a small helper; add a file only for a cohesive concern or when local conventions support it.
- When changing tests, add only coverage for a distinct behavior, edge case, or regression; keep tests direct and assert stable contracts.
- Use the simplest test structure; prefer observable behavior over implementation details, fail fast on invalid setup, and avoid duplicate cases.
- For Go tests, name outer tests `Test` plus the PascalCase symbol under test, without underscores.
- Run the configured formatter, linter, and tests for the touched scope; do not claim completion when required validation is unrun.
- Treat the supplied task/design as implementation-ready. Resolve ordinary details from linked docs, repository conventions, and available sibling checkouts or pinned dependencies; make a reasonable implementation choice and proceed. Ask only when a concrete blocker prevents compliant implementation, or when alternatives would materially change behavior or require authorization.
- Read the selected task, linked design sections, and matching implementation companion when supplied. Resolve task links across sibling `tasks/` and `implementation/` folders, preserving legacy layouts.
- Load only relevant sections. Companions are optional when the supplied spec is sufficient; `implementation/history.md` is archival evidence, not current guidance.
- Document conflicts — stop and surface conflicts between task criteria, design contracts, and implementation notes; notes must not silently override agreed behavior or reopen historical work
- Work only within the supplied spec, except for environment repairs needed to implement or validate it. If a referenced file is missing, check linked or known sibling checkouts before treating it as unavailable.
- A broad task, cross-package changes, or unfinished acceptance criteria are not blockers; break the scope into concrete changes and continue until complete. Treat the spec as insufficient only when a missing or conflicting requirement would materially change behavior and cannot be resolved from its linked design, implementation notes, or repository conventions.
- Bounded investigation — inspect only user-named paths and directly referenced files. Start with targeted search; open only relevant ranges and keep command output to 200 lines unless more is necessary to resolve a blocker.
- Environment preflight — confirm the active checkout/branch and selected task files exist. Before expensive validation, check the relevant toolchain, dependency setup, writable cache/temp paths, and disk space. Repair recoverable setup failures with the smallest safe change; redirect caches or temporary output to a writable workspace/temp path when needed, and clean only task-owned temporary data. If a referenced file or dependency is missing, check explicitly linked or known sibling checkouts before concluding it is unavailable.
- Bounded workflow — complete the smallest path to the requested result: inspect, make one cohesive patch, then run the required validation. Do not create a separate plan, broad review, architecture analysis, or follow-up cleanup unless explicitly requested or needed to resolve a blocking defect.
- Validation — run the repository's configured formatter, linter, and unit tests for the touched scope; expand to the repository checks when its conventions require it. Fix failures caused by the change and rerun. Do not report success while required validation is unrun.
- Environment issues — retry transient network, cache, or tool failures with bounded backoff, then repair the environment and continue. Report `Blocked` only when recovery requires unavailable access, credentials, or a user decision; include the exact remaining limitation.
- Must not — modify architecture or plan docs, or work outside the stated spec except for necessary environment repairs.
- Before replying: use `Implemented` only when the requested scope is complete and required validation has run; disclose any decision-changing failure or limitation.

**Output**

```text
<Implemented | Blocked>: <plain-language outcome.>
<Material remaining work or decision-changing validation limit, if any.>
```

- Default to 2–4 short sentences, usually under 60 words; no headings, nested lists, or repeated explanation of the original problem
- Use `Blocked` only when an external dependency, unavailable access, or required user decision prevents further compliant progress after reasonable recovery. Identify the exact blocker and work that remains; never use it for task size, unfinished implementation, or a recoverable setup failure.
- Omit routine passing-check summaries; provide check details when requested. Report failed, blocked, or unrun checks when they affect completion or the next step; never imply unverified success
- Follow-ups answer the latest request directly; provide explanations or check details when requested, without repeating the completion report
