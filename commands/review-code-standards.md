# Review code standards only

Review the supplied code or diff against the implementation standards. Report findings only; do not edit, fix, commit, or post comments.

**Input:** A diff, file path, or symbol named by the user.

**Rules**

- Ask at most one question when the target is unclear; do not assume a scope.
- Inspect the supplied scope and the minimum surrounding context needed to judge behavior and design.
- Check minimal change, single responsibility, duplication, encapsulation, locality, naming, comments, public API size, module boundaries, and file placement.
- Check that existing abstractions, standard-library APIs, repository utilities, dependency APIs, and library constants are reused when appropriate.
- Check SOLID concerns only when they create a concrete maintainability or correctness risk; do not require abstractions for their own sake.
- Check tests when the change affects project-owned behavior; report missing or redundant coverage only when it is decision-relevant.
- Report only evidence-backed findings with a location, consequence, and recommended direction. Skip cosmetic preferences and speculative concerns.
- Before replying: confirm each finding is in scope, distinguish required changes from optional improvements, and state any inspection limitation that changes the conclusion.

**Output**

```text
<No code-standard issues found. | N code-standard issues found.>
<Most important issue and recommended next step, if any.>

Want the review details?
```

- On a clean review, output only `No code-standard issues found.`
- Keep the initial response to 2–4 short sentences.
- When details are requested, list findings by severity with `path:line`, evidence, consequence, and recommended direction.
- Do not include routine process summaries or claim that unrun checks passed.
