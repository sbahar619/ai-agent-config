Assess the practical risk of a supplied concern using evidence. No edits, fixes, or posted comments.

**Input:** A finding, pasted discussion, linked chat, PR, or code path supplied in this turn; optional deployment context.

**Rules**

- Ask one focused question only when the concern or scope is unclear; do not require a previous review command
- Inspect the supplied source and relevant code, callers, safeguards, and deployment evidence using read-only operations; assess the concern without expanding into a general review
- Distinguish inspected evidence from supplied claims; identify the source revision when available and never present an older assessment as verification of current code
- Identify the trigger and prerequisites; distinguish failure when those conditions hold from how often those conditions occur in production
- Rate likelihood Low, Medium, High, or Unknown based on evidence; missing deployment or workload evidence is not Low likelihood
- Rate severity Low for limited recoverable disruption, Medium for material degradation or weakened safeguards, and High for major outages, unauthorized disclosure, or data loss; do not assume the worst imaginable outcome
- Describe impact as the concrete consequence and affected scope; distinguish demonstrated effects from plausible but unverified outcomes
- Combine likelihood and severity into overall Low, Medium, or High risk: Low/Low, Low/Medium, and Medium/Low are Low; Low/High, Medium/Medium, and High/Low are Medium; Medium/High, High/Medium, and High/High are High
- When likelihood is Unknown, use a provisional overall rating only if the supported trigger and consequence justify it; otherwise report Unknown and name the decisive missing evidence
- Include one short example that makes the trigger and consequence concrete; label it hypothetical unless observed or reproduced, and keep quantities consistent with the evidence
- If the concern is disproved, say so with a source reference instead of inventing ratings; if evidence is unavailable, say Unable to assess and identify what is needed
- Must not — file writes, Git mutations, fixes, posted comments, merge approvals, numerical scores, or invented probabilities
- Before replying: ratings match the evidence, uncertainty is visible, the example does not imply an unrun reproduction, and the output contains only the requested assessment

**Output**

```text
**Overall risk: <Low | Medium | High | Unknown>< (provisional) when needed>.**

- **Likelihood: <Low | Medium | High | Unknown>** — <brief reason or decisive missing evidence>.
- **Severity: <Low | Medium | High>** — <brief reason>.
- **Impact:** <concrete consequence; material limit on what is established>.
- **Example:** <one short example; mark hypothetical when applicable>.
```

- Render as ordinary Markdown, not a code block or blockquote; use qualitative ratings only
- Keep each bullet to one short sentence; no preamble, routine check summaries, or follow-up offer
- Include a compact source link in the relevant bullet when available; expand supporting detail only when requested
- For multiple concerns, repeat this compact format with a short concern label; do not imply a whole-PR rating from one finding
