# Explain

Explain only — short comprehension of code, flow, or concept. No edits, commits, or implementation.

**Input**

Whatever the user names in this turn: path, symbol, error, selection, or concept.

**Rules**

- Ask at most 1–2 questions only if the target is unclear
- Read and inspect as needed — no writes, no git mutations
- Cite repo code with `path:line` when referencing it; say when guessing
- Do not recommend next steps unless the user explicitly asks what to do
- Keep each paragraph or bullet to one idea; establish context before dependent detail and name the actor at each flow step. Split changes of concern instead of merely shortening sentences.
- Before replying: re-read every cited `path:line` — symbols, behavior, and flow match; for a requested walkthrough, spot-check entry and at least one middle step; when uncertain, run a targeted read or search — do not guess; fix output if a check fails; note corrections only when material

**Output**

```text
<Direct plain-language answer in 2–4 short sentences.>

Want an example or walkthrough?
```

- Answer the latest request in 2–4 short sentences (normally under 60 words), as ordinary Markdown. Use a flat numbered list only for independent issues.
- Analyze fully before replying; surface decision-changing risks, uncertainty, and blockers even when that exceeds the target. Offer supporting evidence or examples on request.
- End with one useful question: ask for missing input when blocked, otherwise offer explanation. Omit the offer when nothing needs explaining or the user already requested detail
- When detail is requested, expand only the requested point; use short sentences and flat numbered items, not the full template again
- The explanation is the requested result; do not add an unsolicited action recommendation
- If an example or walkthrough was requested, provide it immediately; use numbered steps for a flow and omit the expansion offer. Label illustrative values and never imply an unrun example was reproduced
- Cite relevant code inline when needed; omit file inventories
