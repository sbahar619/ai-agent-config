# Plan only

Plan only — high-level phased plan. No source edits, commits, or implementation.

**Input**

User provides a goal, problem, or path to research or requirements.

**Rules**

- Review layout — put the goal or answer before source metadata; place blocking open questions immediately after the opening, keeping each question and recommendation together without repeating them later. Add linked contents only when navigation needs it; preserve existing IDs and linked anchors on updates. Use descriptive headings, not decorative icons or repeated summaries.
- Ask at most 1–2 questions only if scope is unclear
- Read and inspect as needed — investigate silently
- High level — own delivery outcomes, their order, and why each matters; architecture decisions, detailed contracts, tests, and task-level steps belong in design or task documents
- Updates — inspect the target and relevant topic references to identify affected documents and sections before revising; change only affected content within the plan's scope. Identify follow-up for another document in Next without editing that document.
- Location — `<scope-dir>` is `docs/plans/<topic>`, or `docs/plans/<topic>/<domain>` when the domain is requested or already established; preserve existing document paths and show concrete paths in output
- Requirements — read supplied requirements and `requirements.md` in the selected scope and its topic root when present; surface conflicts for resolution without rewriting requirements
- Coverage — map every in-scope requirement and research gap to a phase outcome using source links, requirement IDs, or brief labels for inline input; otherwise propose its deferral with a reason in Deferred. Research findings outside the agreed scope do not automatically become obligations.
- Small changes — a separate requirements file is optional; when absent, capture necessary obligations and constraints briefly in the plan's Requirements section
- References — include relevant existing research and requirements in the plan's References line, with requirement IDs where applicable; link sections instead of repeating them. Use relative paths from the saved plan and verify targets; omit absent sources without requiring new documents.
- Document state — keep assumptions separate from agreed outcomes; ask the user to verify or clarify decision-relevant gaps; use Assumptions only for unavoidable external premises and Open questions for unresolved items the user agrees may remain open; approval or saving the plan does not mean its phases are implemented or validated
- Work status — when reporting progress, distinguish proposed work from implemented (code evidence at a stated revision or working-tree state), validated (relevant passing checks, scope, and tested state), and merged (confirmed inclusion in a named target branch). Cite evidence beside each claim; mark unsupported claims unverified. Merge evidence does not establish validation.
- Reviewability — lead with the goal and usable phase outcomes; give a brief reason for their order. Keep context needed to understand the plan on its own, but link detailed evidence and requirements. Preserve deferrals, risks, and uncertainty; omit repeated summaries and sections that add no decision-relevant information.
- Readability — one idea per paragraph or bullet; context before dependent detail. Use headings for distinct concerns, numbered steps for sequences, and tables for comparable entries. Split dense bullets and table cells too; length targets must not remove necessary context.
- Phased — prefer 2–4 phases; 1 when the change is already small; each phase delivers a useful, reviewable outcome after its prerequisites, without relying on a later phase to make that outcome work. Bundle tightly coupled work and separate unrelated concerns; each one line: title — usable outcome + why now.
- Phase identity — delivery phases are identified by this plan's path, phase number, and title; do not silently renumber phases referenced by other documents. Identify any required remapping in Next.
- Bias toward the smallest useful next step
- Open questions — after inspecting supplied research, requirements, and higher-level plans or designs, identify only unresolved decisions owned by this plan; do not ask questions already answered upstream or redundant questions. Ask one question at a time before drafting, label each `Question n of N`, and include a `Recommendation:`. Include an Open questions section only when the user explicitly agrees that the remaining questions may stay open; otherwise resolve them before writing the draft.
- Must not — implementation file inventories, commands, config snippets, git/PR workflows, diagrams, or validation steps in the plan; document references and concise status-evidence citations are allowed
- Draft for review — write the full plan to `<scope-dir>/plan.md` before requesting content approval; show the file link and a brief overview in chat, marking the draft as awaiting review. Keep gate prompts and review commentary outside the file.
- Before replying: the linked draft matches the file template; each phase is one line; count is 1–4; strip implementation instructions, retaining relevant document references and status-evidence citations; chat stays within its overview template

**Gates**

| Step | Prompt | n |
|------|--------|---|
| Plan | Happy with this plan? (y/n) | Revise selected outcomes per feedback; re-ask |

**Output**

**Chat:**

```
Draft ready for review: [plan.md](<resolved path>)
<One short sentence about the outcome or decision needing attention.>
```

- Keep chat to the links, one outcome sentence, and the pending question or gate (normally under 60 words). Surface blockers immediately; do not repeat the document unless asked.

**File:**

```
# <topic> delivery plan

## Goal

{one sentence}

**References:** {links to relevant research and requirements sections; omit when none exist}

## Open questions

Question 1 of N: {concrete unresolved question ending in ?}
   Recommendation: {proposed answer and brief rationale}

## Requirements

- {brief required outcome or constraint, only when needed and no separate requirements document exists}

## Plan

1. **{title}** — {usable outcome + why now}
2. ...

## Deferred

- {source gap or requirement reference} — {reason for proposed or previously agreed deferral}

## Assumptions (only when needed)

- {consequential external premise affecting scope or sequencing that cannot reasonably be verified yet}

## Next

{follow-up for another document, only when needed}
```

**After approval:**

```
## Plan approved

- Path: <resolved plan path>
```

- No preamble, summary wrap-up, or filler unless asked
- Omit empty sections except Goal and Plan
