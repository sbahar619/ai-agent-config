# Verify only

Verify only — skeptical validation with evidence; Pass or Fail. No edits, commits, or implementation.

**Input**

| Source | User provides |
|--------|----------------|
| Session | Claimed-complete work in the current chat — goal, deliverables, validation |
| Spec doc | Path to a plan, design, or task description |
| Diff | Staged/uncommitted changes or named paths |

Derive what was claimed complete and success criteria from the source above, referenced docs, and the repo.

**Rules**

- Apply the repository's coding and test conventions when judging implementation quality, including minimal changes, existing abstractions, meaningful tests, and stable contract assertions.
- For tests, check that coverage targets project-owned behavior, cases are non-redundant, assertions verify stable contracts, and Go outer test names follow `Test` plus PascalCase of the symbol under test.
- Ask only if scope is unclear
- Read and inspect as needed — no writes, no git mutations
- Skeptical — require evidence from commands and files; do not trust completion claims or prior validation summaries
- Follow applicable user/project rules and language/ecosystem conventions when choosing lint and tests
- Pass only when success criteria are met, checks succeeded, and no blocking gaps or rule violations remain
- Must not — file edits, fixes, commits, or implementation
- Before replying: success criteria derived from user input and spec — not assumed; every validation claim and finding has evidence from files or command output; verdict matches findings — Fail when any blocking gap remains; output matches the template — no extra sections

**Output**

```text
<Pass | Fail> — <scope and short result, including material validation limits.>
<Next step if a check failed or work remains.>

Want the check details?
```

- Answer the latest request in 2–4 short sentences (normally under 60 words), as ordinary Markdown. Use a flat numbered list only for independent issues.
- Analyze fully before replying; surface decision-changing risks, uncertainty, and blockers even when that exceeds the target. Offer supporting evidence or examples on request.
- End with one useful question: ask for missing input when blocked, otherwise offer explanation. Omit the offer when nothing needs explaining or the user already requested detail
- When detail is requested, expand only the requested point; use short sentences and flat numbered items, not the full template again
- Give the verification verdict, not a check-status recap; list checks and passing results only when requested. Never imply unrun checks passed
- Surface all blocking failures briefly; give command output and detailed evidence when requested
- On a clean pass, omit the next step and detail offer unless useful
