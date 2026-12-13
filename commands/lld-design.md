# LLD only

LLD only — concise low-level design (deliverables, contracts, tests) for a topic, domain, or selected phase. No source edits, commits, or implementation.

**Input**

An architecture document path or supplied architecture description, plus optional delivery-phase selection (plan path, number, and title when known).

**Rules**

- Review layout — put the goal or answer before source metadata; place blocking open questions immediately after the opening, keeping each question and recommendation together without repeating them later. Add linked contents only when navigation needs it; preserve existing IDs and linked anchors on updates. Use descriptive headings, not decorative icons or repeated summaries.
- Ask at most 1–2 questions only if scope is unclear
- Read the supplied architecture and applicable topic/domain HLDs when present; surface conflicts instead of overriding shared decisions. Sufficient inline architecture does not require a separate HLD file. Inspect further as needed.
- Draft for review — write the full LLD to the selected path before requesting content approval; show the file link and a brief overview in chat, marking the draft as awaiting review. Keep gate prompts and review commentary outside the file.
- Location — `<scope-dir>` is `docs/plans/<topic>`, or `docs/plans/<topic>/<domain>` when the domain is requested or already established; preserve existing document paths and show concrete paths in output
- Scope — covers all phases of the selected topic or domain by default (`<scope-dir>/lld.md`); for an explicitly selected phase, use `<scope-dir>/phase-N/lld.md`, with the shared HLD above phase folders
- Phase mapping — for a single phase, identify its delivery plan, number, and title; use that number for new `phase-N` folders, never an HLD rollout-stage label. Preserve existing folder names and record their mapping explicitly; resolve missing or conflicting mappings before the gate.
- Updates — inspect the target and relevant topic references to identify affected documents and sections before revising; change only affected content within the selected scope. Identify follow-up for another document in the chat overview without editing that document.
- Reviewability — group exact behavior, consequential contracts, and acceptance cases by deliverable. Use concise bullets or tables for comparable cases; include only detail needed to review or implement correctly. Preserve constraints, failure cases, rationale, and uncertainty; no repeated summary or routine coding instructions.
- Readability — one idea per paragraph or bullet; context before dependent detail. Use headings for distinct concerns, numbered steps for sequences, and tables for comparable entries. Split dense bullets and table cells too; length targets must not remove necessary context.
- Detail ownership — keep observable behavior, API/storage schemas, compatibility, failure cases, security risks, and acceptance criteria in the LLD. Put private APIs, algorithms, and detailed verification in optional implementation notes linked to the owning deliverable; move detail instead of copying it. When task groups exist, use matching companions in the sibling `implementation/` folder, with task files in `tasks/` and the LLD at the scope/phase root; preserve established paths unless migration is requested. Avoid one growing phase-wide file. Without task groups, keep necessary mechanics in clearly titled supporting sections; do not invent tasks to split the LLD. Report companion updates outside the requested scope as follow-up.
- Requirements — read supplied requirements and `requirements.md` in the selected scope and its topic root when present; link deliverables and acceptance criteria to relevant requirement IDs, and surface conflicts for resolution without redefining requirements. A separate requirements file is not mandatory.
- References — include an Architecture line linking source sections, including applicable topic/domain HLDs; identify inline architecture instead of inventing a link. Retain requirement links and IDs. Keep brief context for independent understanding, but link architectural rationale and upstream obligations instead of restating them; verify relative links without requiring missing parent documents.
- Document state — approval or saving the LLD does not establish implementation or passing tests
- Work status — distinguish proposed work from implemented (code evidence at a stated revision or working-tree state), validated (relevant passing checks, scope, and tested state), and merged (confirmed inclusion in a named target branch). Cite evidence beside each claim; mark unsupported claims unverified. Merge evidence does not establish validation.
- Open questions — after inspecting the supplied architecture and higher-level documents, identify only unresolved decisions owned by this LLD; do not ask questions already answered upstream or redundant questions. Ask one question at a time before drafting, label each `Question n of N`, and include a `Recommendation:`. Include an Open questions section only when the user explicitly agrees that the remaining questions may stay open; otherwise resolve them before writing the draft.
- Match repo API names and reconcile patterns
- Before proposing a new function or type, check the repo and framework/library APIs for existing equivalents; prefer reuse per coding-standards. Cite the relevant existing API or consequential limitation, not an inventory of everything inspected.
- Must not — source code edits, implementation, git mutations, architecture-only docs (components and flows without deliverable detail), resolving architecture decisions, or work outside the stated scope
- Authoring — each deliverable owns its contracts and acceptance cases under a linkable heading; use exact types, reasons, messages, resource ownership, and compatibility rules only where they constrain behavior. Task IDs, file inventories, ordering, and completion tracking belong in tasks.
- Before replying: the linked draft is complete and matches the selected scope; ask the user to verify or clarify missing decision-relevant information; use Assumptions only for unavoidable external premises and Open questions for unresolved items the user agrees may remain open; chat stays within the output template

**Gates**

| Step | Prompt | n |
|------|--------|---|
| LLD | Happy with this LLD? (y/n) | Revise the draft per feedback; re-ask |

**Output**

**Chat:**

```
Draft ready for review: [lld.md](<resolved path>)
<One short sentence about the outcome or decision needing attention.>
```

- Keep chat to the links, one outcome sentence, and the pending question or gate (normally under 60 words). Surface blockers immediately; do not repeat the document unless asked.

**File:**

```
# <topic> contracts

## Goal and scope

<intended outcome and boundaries>

**Delivery phase:** [<plan title>](<relative plan path>) — <number>: <title>

## Open questions

Question 1 of N: <concrete unresolved question ending in ?>
   Recommendation: <proposed answer and brief rationale>

## Deliverables

### <deliverable>

<observable behavior>

#### <deliverable> contract

- <one exact obligation; repeat for distinct obligations>

**Rationale:** <brief reason for a non-obvious choice made here, only when needed>

#### <deliverable> acceptance cases

- <verifiable behavior, failure, or compatibility case for this deliverable>

## Assumptions (only when needed)

- <consequential external premise that cannot reasonably be verified yet>
```

**After approval:**

```
## LLD approved

- Path: <resolved LLD path>
```

- No preamble, summary wrap-up, or filler unless asked
- Include Delivery phase only for a single selected phase
- Omit empty sections except `Goal and scope` and `Deliverables`
