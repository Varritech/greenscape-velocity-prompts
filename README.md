# greenscape-velocity-prompts

Versioned Claude prompts for the Greenscape Velocity Agent.

Separate repo so prompt diffs are reviewable on their own — Marcus or Jenna can PR copy changes without touching app code, and prompt version history shows up cleanly in audits.

## Layout
```
prompts/
  qualifier/        # Inbound lead → qualification score + suggested next action
  proposal-draft/   # Site walk notes + photos → draft proposal markdown
  sms-reply/        # Outbound SMS templates (qualified, disqualify, escalate)
```

Each prompt directory holds:
- `system.md` — system prompt (cached on Claude side)
- `user.template.md` — user-message template with `{{placeholders}}`
- `examples.jsonl` — few-shot examples
- `CHANGELOG.md` — version history with reasoning per change

## Companion repos
- [`greenscape-velocity-infra`](../greenscape-velocity-infra) — schema, IaC, strategy doc
- [`greenscape-velocity-agent`](../greenscape-velocity-agent) — Next.js app

## Versioning
Prompts are pinned by git commit SHA in the app repo's `lib/prompts.ts`. Bumping a prompt = new commit here + bumped SHA in the app = clean rollback story.
