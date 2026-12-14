Review changes only — identify meaningful gaps in test coverage and recommend focused tests. No edits, commits, or fixes.

**Input:** The staged changes, branch diff, or paths named in the message.

**Rules**

- Recommend tests only for distinct project-owned behavior, edge cases, or regressions; do not test standard-library, framework, or third-party behavior.
- Prefer minimal direct tests with stable contract assertions and the simplest suitable structure; avoid redundant cases and assertions.
- Ask at most 1 question if the change scope is unclear — do not proceed blindly
- Read the changed code and relevant existing tests; inspect nearby callers or contracts when needed
- Compare each changed behavior, branch, error path, and boundary condition with existing test coverage
- Focus on project-owned behavior introduced or changed by the diff; do not recommend tests for trivial wiring or third-party behavior
- Do not guess — state when missing context prevents a coverage judgment
- Recommend the smallest useful test set, naming the behavior or scenario it should verify
- Must not — edit files, add tests, refactor, or run broad unrelated test work
- Before replying: confirm each reported gap is caused by the reviewed changes and is not already covered; if no meaningful gap remains, report that directly

**Output**

```text
<No meaningful test-coverage gap found. | Test coverage gaps found: recommend adding <N> tests.>
<Want details on which tests to add? (y/n)>
```

- If coverage is good, output only: `No meaningful test-coverage gap found.`
- If tests are needed, keep the initial response to 2 short lines: the recommended test count and a question offering details
- Do not list individual tests until the user asks for details
- When the user asks for details, list each recommended test briefly and explain the uncovered behavior it verifies
- Mention a verification or inspection limit only when it changes the conclusion
- Do not include routine process summaries, file inventories, test commands, or a test-status footer
