# Markdown Prompt Formatting

Best practices for authoring rules and slash commands in this repo.

For documentation command semantics, use [Documentation Command Conventions](documentation-conventions.md)
while authoring; keep each command's applicable instructions inline so it runs independently.

## Structure

- Open with a single direct description line — sets the task frame, highest model weight
- Use bold headers (`**Section**`) to separate major concerns — prevents the model from blurring Rules into Output
- Keep sections flat — avoid nested headers for small sections; they fragment context that should be read together

## Rules & constraints

- One bullet per constraint — one idea per line reduces ambiguity
- Bold within bullets (`**must not**`) adds little — skip it
- Merge small related sections rather than giving each its own header (e.g. "Check for" inside Rules)
- Fold pre-reply checks into Rules — one `Before replying:` bullet (or `Before each gate reply:` when gates exist); do not use a separate Self-verify section

## Gates

- Use a separate `**Gates**` section when the command has approve / retry workflow — not flat bullets in Rules
- Table columns: Step · Prompt · `n` (what happens on no / retry)
- One intro line when needed (e.g. "Skip when the user already approved that step")
- Gates are workflow state, not constraints — keep the table scannable; do not fold into Rules prose

## Output templates

- Always wrap in a code block — without it the model may treat the template as instructions rather than a format to reproduce
- Trailing format rules (omit empty sections, numbering logic) go as plain bullets after the code block, not inside it
- Default chat replies lead with the answer or issue, then one recommended next step or a focused question. Usually 2–4 short sentences and under 60 words; use everyday language, not compressed clauses.
- Omit routine process summaries and compliance statements such as tools used, passing tests, or "no writes," including in verification and implementation replies. Give the requested verdict or outcome; report verification gaps only when they change the conclusion or next step, tied to the concrete risk. Provide check details when requested.
- Analyze thoroughly internally; do not print mandatory rationale, examples, benefits, costs, or source inventories. Surface decision-changing risks, uncertainty, and blockers immediately; offer supporting explanation on request.
- Use a flat numbered list only for independent issues or choices; avoid headings and nested lists in routine chat. Do not hide blocking findings to meet the length target.
- End with at most one useful question: missing input or an existing gate takes priority; otherwise offer explanation when useful. Do not add an offer to a clean result, copy-ready artifact, or already detailed answer.
- Follow-ups answer the latest request directly rather than restarting the command's report. When detail is requested, expand only that point; use a concrete source-grounded example when helpful, labeling illustrative or unrun scenarios.
- Keep requested guides, examples, copy-ready text, and saved artifacts as detailed as their purpose requires. Chat previews should link the artifact and identify the decision needed; do not repeat its contents.
- Make readability explicit in prose-producing commands: one idea per paragraph or bullet, context before dependent detail, and a visible break when the concern changes. Use numbered steps for sequences; do not merely turn a dense paragraph into a dense bullet or table cell. Length targets must not encourage compressed clauses or missing context.
- Saved document templates should model that structure: separate responsibilities, sequence, and rationale instead of combining them in one placeholder. Keep interrupting requirement-ID/link clusters in labeled lines or mappings with their associations preserved.
- Saved document templates should put the goal or answer before source metadata, with blocking open questions and their recommendations immediately after the opening. Add linked contents only when navigation needs it; preserve existing IDs and linked anchors on updates.
- Saved document templates should lead with the actual topic and outcome, not generic purpose disclaimers. Keep one authoritative home for detailed specifications; allow brief context for independent understanding, omit repeated summaries, and make optional sections conditional. Brevity must preserve evidence, constraints, risks, and unresolved questions.
- Include applicable output guidance inline in each command so it remains independent; align Rules and pre-reply checks with the short default instead of retaining mandatory explanation requirements.

## Open questions

- Each numbered item must ask a concrete, unresolved question ending in `?`, followed by `Recommendation:` with a proposed answer and brief rationale
- Keep settled decisions and assumptions separate from open questions; never present statements as questions or invent questions to fill the section
- Omit the section when nothing remains unresolved; when user input is required, wait for answers before requesting approval

## Input

- One line is enough if the input is unambiguous — tables only when the input forms are genuinely non-obvious
- Behavioral rules about input (ask 1 question, don't proceed blindly) belong in Rules, not the Input section

## Impact (when editing)

- First line framing: high impact
- Section boundaries: high impact
- Code blocks for templates: essential
- Bold for inline emphasis: low impact, use sparingly
