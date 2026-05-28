# qualifier — CHANGELOG

Prompts here are versioned semver-style. The app pins a specific git SHA in `lib/prompts.ts` and writes that SHA into `qualifications.prompt_sha` for every row, so qualification decisions are reproducible months later.

## v1.0.0 — 2026-05-28
Initial qualifier prompt.

- 5-field rubric scored 0–20 each: budget, lot, HOA, timeline, location
- Modifier system: +5 prior contractor experience, −10 spam, −5 vendor pitch
- Three tiers: qualified (≥60), needs_human (40–59 or unknown signals), disqualified (<40 or spam)
- Strict JSON output schema with subscores, modifiers, and a suggested-next-action sentence
- 5 few-shot examples covering: high-intent qualified, small-repair disqualified, HOA-with-pre-approval qualified, spam disqualified, ambiguous needs_human

## Calibration notes
Score thresholds (60 / 40) chosen to be conservative. If post-launch data shows
the `qualified` SMS lift is below the 32% close benchmark for <5min response
(Voiso 2025), drop the threshold to 55 before changing the rubric — moving the
gate is cheaper than re-engineering the signals.
