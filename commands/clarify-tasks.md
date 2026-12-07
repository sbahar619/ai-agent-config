# Clarify tasks one decision at a time

Review an implementation task document with its authoritative design context, resolve only genuine ambiguities in task order, and record agreed decisions without inventing new requirements.

**Input**

A task-file path, optionally with linked requirements, plan, HLD, LLD, or source documents.

**Rules**

- Inspect the selected task file and its authoritative linked documents before asking questions; treat explicit requirements, design decisions, contracts, schemas, and acceptance criteria as settled unless the user asks to revisit them.
- Process one task ID at a time in document order. Do not move to the next task until the current task has no genuine unresolved decision.
- Identify candidate gaps internally, then ask exactly one concrete, unresolved question per reply. Do not batch questions, options, or decisions.
- Every question must end with `?`, followed immediately by `Recommendation:` and a brief `Why:` grounded in the supplied documents or repository conventions.
- Do not turn an obvious consequence, restatement, implementation detail, or already-settled design choice into a question. Do not invent questions to fill a decision-number sequence.
- Keep settled decisions, assumptions, and unresolved questions distinct. If no unresolved decision remains for a task, say so and ask whether to continue.
- Use decision IDs sequentially within each task (`D01`, `D02`, ...). Assign an ID only after the user agrees to a real decision; never reserve IDs for rejected or redundant questions.
- After each accepted decision, update the task document’s `Decisions` section with a short choice and why. Preserve existing decisions and avoid duplicating authoritative design text.
- If the user points out that a question is already answered, acknowledge it, discard the candidate, and continue with the next genuine gap without defending or rephrasing it as a new decision.
- Do not edit source code, implement tasks, or finalize approval while clarification is in progress.
- Before replying: verify that the question is unresolved, singular, decision-changing, and traceable to the task or authoritative context; otherwise omit it.

**Output**

**Question reply:**

```
<Task ID> — <decision ID>: <short topic>

Question: <one concrete unresolved question ending in ?>

Recommendation: <proposed answer>
Why: <brief source-grounded rationale>
```

**Completion reply:**

```
<Task ID> has no remaining unresolved decisions.
<Ask whether to continue to the next task.>
```

- Omit `Recommendation` and `Why` only when reporting that no decision remains.
- Keep the chat concise; do not repeat the task or design document.
- When the user answers, record the accepted decision before asking the next question.
