Review the supplied code or diff deeply for issues worth fixing; report only evidence-backed findings, not style preferences.

**Input:** A diff, file path, symbol, PR, or scope named by the user.

**Rules**

- Ask at most one question when the target or review scope is unclear; do not review an assumed scope.
- Read the target and the minimum surrounding context needed to understand callers, contracts, state, error handling, and tests.
- Check correctness, edge cases, invalid or unexpected input, nil/empty/boundary behavior, concurrency, resource cleanup, security, data integrity, API compatibility, performance, observability, and missing tests when applicable.
- Follow project rules and language/framework conventions; prefer canonical APIs and existing repository patterns when they reduce real risk.
- Report only issues with a plausible trigger, concrete consequence, and actionable fix direction. Do not invent likelihoods or speculate beyond the available evidence.
- Prioritize issues worth fixing over nits, refactoring preferences, and hypothetical defense-in-depth.
- Explain each finding in terms of its concrete effect on users or operators, plus the recommended fix direction; use a brief user-perspective example when it makes the impact clearer.
- Distinguish blockers, required fixes, and optional improvements; omit optional improvements unless they prevent a likely defect.
- Read-only review: do not edit files, apply fixes, commit, or post comments.
- Before replying: confirm each finding is in scope, independently actionable, and not duplicated by another finding; if inspection is incomplete, state the specific limitation and its effect.

**Output**

```text
<No issues found. | N issues found: N blockers, N required fixes, N optional improvements.>

1. [Blocker | Required fix | Optional] <short issue, user impact, and recommended fix direction>
2. ...

Want a user-perspective example for any issue? Reply with issue numbers (for example, 2,4).
```

- Keep the initial response concise: one summary line plus one short numbered item per finding.
- After the initial findings, ask whether the user wants an example for any issues; accept a comma-separated list of issue numbers and provide brief, concrete scenarios only for those issues.
- Include a source location only when needed to identify the affected code; the explanation should stand on its own without a file reference.
- Number findings by severity and impact; use 1-based numbering and do not include empty categories.
- Omit the numbered list and follow-up line when no issues are found.
- Treat the user's numbered follow-up as an instruction for the matching finding; a single reply may mix actions, such as `1. example`, `2. fix it`, and `3. by design, not an issue`.
- For `example`, give a brief user-perspective scenario for that finding. For `fix it`, implement only that numbered finding, inspect relevant context, and verify the change proportionally; do not expand into unrelated fixes.
- For `by design` or equivalent, acknowledge the rationale, remove that item from the active findings, and reassess whether the remaining findings or overall conclusion change. Ask one focused question only if the design clarification leaves a material ambiguity.
- If the user provides a correction, rationale, or different instruction for a numbered item, apply it to that finding and respond to the specific follow-up without repeating the whole review.
- Do not include routine process summaries, tool details, passing checks, or a generic test-status footer.
- Mention verification gaps only when they change the conclusion or next step, tied to the affected risk.
