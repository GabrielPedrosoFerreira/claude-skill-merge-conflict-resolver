# Merge Conflict Resolver: Claude Code Skill for Git Merge, Rebase and Cherry-Pick Conflicts

An Artificial Intelligence (AI) agent skill for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
that resolves Git merge, rebase and cherry-pick conflicts by reconstructing the intent of both sides,
running quality gates and enforcing strict guardrails, so no work is lost silently.

## Overview

### Situation

Merge conflicts are where software teams lose work without noticing. Under time pressure, a developer
or an AI coding agent checks out a whole file with `--ours`, drops a hunk "to keep it simple", skips a
failing test to get the build green, or picks whichever side looks newer. The merge compiles, but one
side's business rule is gone, and nobody finds out until production.

### Task

Give AI coding agents a strict, auditable process to take an interrupted `git merge`, `git rebase`,
`git pull` or `git cherry-pick` all the way to the final commit, keeping the intent of both sides and
proving with real command output that nothing broke.

### Action

Designed a Claude Code skill, `resolve-merge-conflict`, organized in six phases with a checkpoint at the
end of each one:

1. **Gather inputs:** state the goal of the merge in one sentence before opening any file.
2. **Read the real state:** list the unmerged files and name `ours` and `theirs` correctly, including
   the inversion that happens during a rebase.
3. **Trace intent:** record why each side changed the code, tagged with its source: `[CODE] file:line`,
   a Pull Request (PR), an issue or an explicit `[ASSUMPTION]`, read from the hosting platform through
   the GitHub Command Line Interface (CLI) or a Model Context Protocol (MCP) server.
4. **Resolve hunk by hunk:** keep both intents when they coexist; when they do not, follow the stated
   goal and record the trade-off. No invented behavior.
5. **Run the quality gates of the affected module:** build, tests and lint, with real output pasted.
6. **Complete the operation:** commit or continue the rebase, then summarize files, trade-offs and gates.

Guardrails written as absolute rules:

- Never `--abort`, `reset --hard` or `checkout --ours/--theirs` on a whole file without reading its hunks.
- Never open sensitive configuration files (`.env*`, `appsettings.*.json`, keys, certificates); hand
  them back to the user.
- Never disable, skip or remove a test to pass a gate.
- Never commit to protected branches, force-push or push without being asked.
- Only read PRs and issues on the hosting platform (GitHub, Azure DevOps, GitLab); never comment or edit.

### Result

- **7 exit criteria** that define "done": no merge in progress, zero conflict markers, both intents
  recorded with a source, gate output pasted, no skipped tests, commit on the feature branch and
  trade-offs listed.
- **4 deterministic checks** that anyone can run against the merge commit to accept or reject the
  resolution: conflict markers, unmerged paths, test-skipping markers and line provenance from the index.
- **Platform-agnostic:** works with GitHub, Azure DevOps and GitLab, and runs without depending on any
  other skill or plugin.

## Tech Stack

- Claude Code skill format: Markdown with a front matter block in YAML Ain't Markup Language (YAML)
- Git
- Optional: GitHub CLI (`gh`) or an MCP server for GitHub, Azure DevOps or GitLab

## Getting Started

### Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Git

### Installation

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

## Usage

When a merge or rebase stops with a conflict, ask Claude Code to resolve it (for example, "resolve this
merge conflict") or invoke `/resolve-merge-conflict`. The skill also triggers on Git messages such as
`CONFLICT (content): Merge conflict in` and `unmerged paths`.

## Project Structure

```
skills/
  resolve-merge-conflict/
    SKILL.md        # the skill: phases, guardrails, exit criteria and verification checks
CLAUDE.md           # instructions for Claude Code when working on this repository
SECURITY.md         # how to report a vulnerability
LICENSE             # MIT License
```

## Contributing

- Commits: `TYPE: short imperative description`, with types FEAT, FIX, REFACTOR, DOCS, TEST, CHORE,
  BUILD, CI. Example: `DOCS: clarify rebase ours/theirs inversion`.
- Branches: `feature/<short-description>`, `fix/<short-description>`, `docs/<short-description>`.
- The default branch `main` is protected: every change goes through a PR.

## License

Distributed under the [MIT License](LICENSE).
