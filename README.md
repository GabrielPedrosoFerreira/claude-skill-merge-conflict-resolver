# Merge Conflict Resolver Skill for Claude Code

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that takes an interrupted
`git merge`, `git rebase`, `git pull` or `git cherry-pick` all the way to the final commit, resolving
every conflict from the **intent of both sides** instead of picking whichever side looks newer.

## The problem it solves

Merge conflicts are where work gets lost silently: a whole file checked out with `--ours`, a hunk
dropped "to keep it simple", a test skipped to get the build green. This skill gives the agent a strict,
auditable process:

1. **Gather inputs** — state the goal of the merge in one sentence.
2. **Read the real state** — list unmerged files and name `ours` / `theirs` correctly (they are inverted
   during a rebase).
3. **Trace intent** — for each side, record why the change exists, tagged with its source:
   `[CODE] file:line`, `[PR #n]`, `[ISSUE #n]` or `[ASSUMPTION]`.
4. **Resolve hunk by hunk** — keep both intents when they coexist; when they do not, follow the stated
   goal and record the trade-off. No invented behavior.
5. **Run the module's gates** — build, tests and lint, with real output pasted.
6. **Complete the operation** — commit or continue the rebase, then summarize the trade-offs.

### Guardrails

- Never `--abort`, `reset --hard` or `checkout --ours/--theirs` on a whole file without reading its hunks.
- Never opens sensitive configuration files (`.env*`, `appsettings.*.json`, keys, certificates); they are
  handed back to the user.
- Never disables, skips or removes a test to pass a gate.
- Never commits to protected branches, force-pushes or pushes without being asked.
- Only **reads** pull requests and issues on the hosting platform.

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Git
- Optional: read access to your hosting platform (the `gh` CLI or an MCP server for GitHub, Azure DevOps
  or GitLab) so the skill can read the pull requests and issues behind each side of the conflict.

## Getting started

Copy the skill folder into one of the skill locations Claude Code reads:

```bash
# Personal skill, available in every project
cp -r skills/resolve-merge-conflict ~/.claude/skills/

# Project skill, shared with the team through the repository
cp -r skills/resolve-merge-conflict <your-project>/.claude/skills/
```

```powershell
# Windows (PowerShell), personal skill
Copy-Item -Recurse skills\resolve-merge-conflict "$env:USERPROFILE\.claude\skills\"
```

Then, when a merge or rebase stops with a conflict, ask Claude Code to resolve it (for example,
"resolve this merge conflict") or invoke `/resolve-merge-conflict`.

## Project structure

```
skills/
  resolve-merge-conflict/
    SKILL.md        # the skill: phases, guardrails, exit criteria and verification checks
CLAUDE.md           # instructions for Claude Code when working on this repository
SECURITY.md         # how to report a vulnerability
LICENSE             # MIT License
```

## Commit and branch conventions

- Commits: `TYPE: short imperative description`, with types FEAT, FIX, REFACTOR, DOCS, TEST, CHORE,
  BUILD, CI. Example: `DOCS: clarify rebase ours/theirs inversion`.
- Branches: `feature/<short-description>`, `fix/<short-description>`, `docs/<short-description>`.
- Default branch: `main`.

## License

Distributed under the [MIT License](LICENSE).
