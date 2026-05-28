# proposal-draft — CHANGELOG

## v1.0.0 — 2026-05-28
Initial proposal-draft prompt.

- Markdown-only output, ~1.5–2 pages rendered
- Hard rule: never invents a price — every line item must come from the
  `pricing_library` in the user message. Missing items become inline
  `> TODO Marcus:` callouts.
- Fixed structure: Overview, Scope of Work, Investment (table with
  Subtotal / 30% deposit / Balance), Exclusions, Timeline, Photos
  referenced, Acceptance signature line.
- Boilerplate exclusions list standardized so Marcus does not have to
  re-write them every proposal.
- Tone constraint: Marcus's voice, no marketing puff, no emojis, no
  exclamation marks.
- 3 few-shot examples — paver+kitchen+pergola ($30K), pool-deck
  refresh ($14K) with a TODO callout, and a full $65K outdoor
  entertainment build with two TODO callouts.

## Calibration notes
- The 3 examples deliberately include TODO callouts so Marcus sees the
  agent escalating rather than guessing when info is missing. If
  post-launch Marcus reports too many TODOs, tighten by adding more
  defaults to the pricing library rather than loosening this rule.
- Pricing-library lookup is a Markdown-table convention, not a
  programmatic join — Marcus can edit a row in place without breaking
  anything downstream. PDF render in S13 reads the markdown.
