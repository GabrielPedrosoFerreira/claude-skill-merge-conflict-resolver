# CLAUDE.md

## Project overview
`claude-skill-merge-conflict-resolver` contains a single Claude Code skill, `resolve-merge-conflict`.
The skill takes an interrupted merge, rebase or cherry-pick to the final commit by reconstructing the
intent of both sides, resolving hunk by hunk, running the affected module's gates and summarizing the
trade-offs. The repository has no application code: the product is the Markdown in `SKILL.md`.

## Tech stack
- Markdown with YAML front matter (Claude Code skill format)
- Git

## Architecture
```
skills/<skill-name>/SKILL.md   # one folder per skill; the folder name matches the `name` field
README.md                      # user-facing documentation
CLAUDE.md                      # this file
```
Keep it simple: add supporting files inside a skill folder only when `SKILL.md` references them.

## Commands
- Install the skill locally for manual testing: `cp -r skills/resolve-merge-conflict ~/.claude/skills/`
- Secret scan before committing: `pre-commit run --all-files` (runs gitleaks)

## Skill authoring rules
- The `name` field is kebab-case and equals the folder name.
- The `description` says what the skill does, when to trigger it (with the literal phrases and Git
  messages users see) and when NOT to use it. Keep it under 1024 characters.
- Every phase has a goal, the commands to run, a good answer, a weak answer and a checkpoint.
- Guardrails are absolute ("never"), never soft suggestions.
- The skill must stay generic: no employer, client, product, internal system, ticket number or person's
  name. Examples use fictional names (`OrderQuery.cs`, `feature/order-pagination`, `#123`).
- The skill must not depend on other skills or plugins to work.

## Testing
There is no automated test suite. Before merging a change to `SKILL.md`, try it on a scratch repository
with a real conflict (a merge and a rebase) and confirm every exit criterion in the skill passes.

## Git workflow
- Default branch: `main`.
- Branches: `feature/<short-description>`, `fix/<short-description>`, `docs/<short-description>`.
- Commits: `TYPE: short imperative description` with types FEAT, FIX, REFACTOR, DOCS, TEST, CHORE,
  BUILD, CI. Example: `FEAT: add cherry-pick guidance to phase 5`.

## Security rules
- Never commit secrets, API keys, tokens, passwords or connection strings.
- Never add real company, client or personal data (LGPD/GDPR), including in examples.
- Personal notes go in `CLAUDE.local.md`, which is ignored by Git.

## Language rule
All repository content (skill text, docs, commits, branches, issues, PRs) is written in English.
