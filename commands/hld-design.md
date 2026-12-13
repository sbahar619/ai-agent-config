# HLD only

HLD only — concise architecture doc (what/why, components, flows) for a topic or domain. No source edits, commits, or implementation.

**Input**

A goal or path to a plan doc, with optional domain scope.

**Rules**

- Review layout — put the goal or answer before source metadata; place blocking open questions immediately after the opening, keeping each question and recommendation together without repeating them later. Add linked contents only when navigation needs it; preserve existing IDs and linked anchors on updates. Use descriptive headings, not decorative icons or repeated summaries.
- Ask at most 1–2 questions only if scope is unclear
- Read and inspect as needed, including topic-level architecture for domain work; surface conflicts instead of overriding shared decisions.
- Draft for review — write the full HLD to the selected path before requesting content approval; show the file link and a brief overview in chat, marking the draft as awaiting review. Keep gate prompts and review commentary outside the file.
- Reviewability — lead with the outcome and explain the architecture in a logical reading order. Keep essential constraints, failure cases, rationale, and uncertainty; remove repetition and routine implementation instructions, not context needed to understand the design. No page target.
- Readability — give each section one reader question and each paragraph or bullet one idea. Separate component responsibilities, request flow, and decision rationale; name the actor and its action at each flow step. Short sentences alone do not fix a paragraph that jumps between concerns.
- Traceability — keep requirement IDs and source links out of the main explanation when they interrupt it; use a separate labeled line or compact mapping to the relevant section. Preserve precise coverage and evidence beside any status claim.
- Location — save `hld.md` in `docs/plans/<topic>/`, or `docs/plans/<topic>/<domain>/` when the domain is requested or already established; keep shared architecture above phase folders, preserve existing document paths, and show concrete paths in output
- Requirements — read supplied requirements and `requirements.md` in the selected scope and its topic root when present; explain how the architecture satisfies in-scope requirements by ID and surface conflicts for resolution without changing them. A separate requirements file is not mandatory.
- References — include a References line linking its delivery plan and, for domain work, applicable topic-level HLD sections; retain relevant requirement links. Use verified relative links for authoritative detail; brief context may repeat when needed to understand the HLD on its own. Omit absent sources without requiring new documents.
- Rollout stages — label architectural sequencing as stages, not delivery phases; when a delivery plan exists, map stages to its phases by plan link, number, and title without assuming a one-to-one match. Stage labels do not determine `phase-N` folder names.
- Document state — approval or saving the HLD does not establish implementation or validation
- Work status — distinguish proposed work from implemented (code evidence at a stated revision or working-tree state), validated (relevant passing checks, scope, and tested state), and merged (confirmed inclusion in a named target branch). Cite evidence beside each claim; mark unsupported claims unverified. Merge evidence does not establish validation.
- Mermaid only when it clarifies
- Open questions — after inspecting higher-level designs and supplied sources, identify only unresolved decisions owned by this HLD; do not ask questions already answered there or redundant questions. Ask one question at a time before drafting, label each `Question n of N`, and include a `Recommendation:`. Include an Open questions section only when the user explicitly agrees that the remaining questions may stay open; otherwise resolve them before writing the draft.
- Updates — inspect the target and relevant topic references to identify affected documents and sections before revising; change only affected content within the stated scope. Identify follow-up for another document in the chat overview without editing that document.
- Must not — source code edits, implementation, git mutations, high-level phased goals without architecture detail, or low-level deliverable detail (ordered steps, API contracts, per-phase tests)
- Authoring — add sections only when they support a decision or prevent a likely misunderstanding: Data model / APIs (concepts and boundaries only), Workflow / Sequence, Rollout stages, Failure modes, Security, Observability
- Before replying: split any block that mixes responsibilities, flow, and rationale; the linked draft is complete and matches the selected scope; ask the user to verify or clarify missing decision-relevant information; use Assumptions only for unavoidable external premises and Open questions for unresolved items the user agrees may remain open; chat stays within the output template

**Gates**

| Step | Prompt | n |
|------|--------|---|
| HLD | Happy with this HLD? (y/n) | Revise the draft per feedback; re-ask |

**Output**

**Chat:**

```
Draft ready for review: [hld.md](<resolved path>)
<One short sentence about the outcome or decision needing attention.>
```

- Keep chat to the links, one outcome sentence, and the pending question or gate (normally under 60 words). Surface blockers immediately; do not repeat the document unless asked.

**File:**

```
# <topic> architecture

## Goal and scope

<intended outcome and boundaries in a short paragraph>

## Open questions

Question 1 of N: <concrete unresolved question ending in ?>
   Recommendation: <proposed answer and brief rationale>

**References:** <relative links to relevant parent documents and sections>

## Architecture

### Components

| Component | Responsibility | Boundary |
|-----------|----------------|----------|
| <component> | <responsibility> | <boundary> |

### Main flow

1. <actor and action, followed by the handoff or result>

## Key decisions

### <descriptive decision title>

<chosen approach and why it fits>

**Tradeoff:** <meaningful disadvantage accepted versus a plausible alternative>

<additional sections warranted by the scope>

## Assumptions (only when needed)

- <consequential external premise that cannot reasonably be verified yet>
```

**After approval:**

```
## HLD approved

- Path: <resolved HLD path>
```

- No preamble, summary wrap-up, or filler unless asked
- Repeat component, flow, and decision entries only as needed; use topic-specific headings when clearer, keeping responsibilities, sequence, and rationale distinct
- Omit empty sections except `Goal and scope` and `Architecture`; omit References when no sources apply
- Ask the user to verify or clarify decision-relevant gaps before drafting. Omit `Open questions` unless the user explicitly agreed that its listed questions may remain unresolved. Omit `Assumptions` when no unavoidable external premise remains.
- Include `Tradeoff` only for a real comparative disadvantage; omit it for ordinary outcomes, rationale, risks, constraints, or benefits.
