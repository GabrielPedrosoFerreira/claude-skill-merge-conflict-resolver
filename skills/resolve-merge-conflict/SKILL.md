---
name: resolve-merge-conflict
description: >
  Resolves an in-progress merge, rebase or cherry-pick conflict all the way to the final commit:
  understands the intent of both sides (git history plus the linked pull request and issue), resolves
  hunk by hunk, runs the quality gates of the affected module and completes the operation. Use ALWAYS
  when `git merge`, `git rebase`, `git pull` or `git cherry-pick` stops with a conflict and someone must
  decide what stays. Trigger on "merge conflict", "resolve conflict", "rebase stuck",
  "CONFLICT (content): Merge conflict in", "unmerged paths", "both modified", "git rebase --continue",
  "update my branch with main", or when a file shows <<<<<<< / >>>>>>> markers. Do NOT use to choose
  between merge and rebase before starting, to open or merge a pull request, or to debug a bug that
  appeared after the merge was completed.
---

# Resolve Merge Conflict — from an interrupted merge to the final commit

After this skill runs, the merge or rebase is **completed and committed**. Every hunk was resolved from
the real intent of both sides (not from whichever looked newer), the quality gates of the affected
module are green, and no behavior was invented along the way.

- **Input:** a repository with a merge, rebase or cherry-pick **interrupted by a conflict**
  (`MERGE_HEAD`, `REBASE_HEAD` or `CHERRY_PICK_HEAD` present). Read access to the pull requests and
  issues of the hosting platform (GitHub, Azure DevOps, GitLab, Jira) is optional but recommended.
- **Output:** a working tree with no conflict markers, green module gates, and the merge or rebase
  concluded in a commit on the feature branch.
- **Next step:** open or update the pull request for the integrated branch.

## Core principle — resolving means rebuilding intent, not picking a side

Each side of the conflict was written by someone to solve a problem. Until both intents are named with
their source (`[CODE] file:line`, `[PR]`, `[ISSUE]`), there is no resolution, only a guess.
**Always resolve; never `--abort`.**

## Phase 0 — Gather inputs

Use what is already in the conversation and ask only for what is missing. Offer 2 to 4 easy options plus
"other / let me explain".

1. **What is the stated goal of this merge?** (bring the main branch into the feature branch · integrate
   the feature into the main branch · port a specific commit · other)
2. **Is there an agreed preferred side?** (no, decide hunk by hunk · the feature branch wins · the main
   branch wins)
3. **Which modules do the conflicting files touch?** (infer from the paths; ask only if ambiguous)

**Checkpoint:** the merge goal written in one sentence before opening any file.

## Phase 1 — Read the real state

- **Goal:** know exactly which operation is in progress, which files are `unmerged`, and who is `ours`
  and `theirs` in this operation.
- **Commands:** `git status`, `git diff --name-only --diff-filter=U`, `git log --oneline -5 HEAD`,
  `git log --oneline -5 MERGE_HEAD` (or `REBASE_HEAD` / `CHERRY_PICK_HEAD`).
- **Watch the inversion:** during a **rebase**, `ours` is the upstream (the target) and `theirs` is your
  own commits, the opposite of a merge. State which is which for this operation before resolving.
- **Good answer:** "rebase of `feature/order-pagination` onto `main`; 3 unmerged files; `ours` = `main`,
  `theirs` = my 4 feature commits."
- **Weak answer:** "there are conflicts in some files" → insist: list the files and name both sides, or
  Phase 3 becomes a lottery.
- **Checkpoint:** a closed list of conflicting files and both sides correctly named.

## Phase 2 — Trace the intent of both sides

- **Goal:** for each conflicting file, the intent of each side **with its source marked**.
- **How:** `git log -L <start>,<end>:<file>` or `git log --oneline -- <file>` on both sides, and
  `git blame` on the hunk. From each commit, extract the issue or work item reference in the message and
  read the issue and the pull request that introduced it.
- **Hosting platform:** use whatever read access is available (the `gh` CLI, an MCP server for GitHub or
  Azure DevOps, or the web UI pasted by the user). **Read only**: never comment on, vote on or change a
  pull request or issue here.
- **Mandatory source tags:**
  - `[CODE] file:line` — what the code does, with an anchor
  - `[PR #123]` / `[ISSUE #456]` — intent stated in the pull request or issue
  - `[ASSUMPTION]` — inferred; **never** resolve a relevant hunk based on an assumption alone: ask
- **Good answer:** "`ours`: page size clamped to 20 `[PR #90]` `[ISSUE #71]`; `theirs`: optional
  `pageSize` parameter on the endpoint `[CODE] OrderQuery.cs:48` `[ISSUE #104]`. They are compatible: the
  clamp stays and the parameter is added."
- **Weak answer:** "the main side is newer, so I keep it" → recency is not intent; insist on the source
  of each side.
- **Checkpoint:** every conflicting file with both intents written down and tagged.

## Phase 3 — Resolve hunk by hunk

- **Goal:** a working tree with no markers, preserving both intents wherever they can coexist.
- **Rules:**
  - Preserve **both** intents when possible.
  - Incompatible → keep the one that serves the **goal stated in Phase 0**, and record the trade-off in
    one line for the final summary.
  - **Do not invent new behavior.** No line in the result may be something that exists on neither side,
    except the minimal glue (an import, a brace, a comma) needed for both sides to compile together.
  - **Never `git checkout --ours/--theirs`** on a whole file without reading its hunks: it silently
    discards the other side.
  - **Sensitive configuration file in conflict** (`appsettings.*.json`, `.env*`, `secrets.json`,
    `*.pem` / `*.key` / `*.pfx`, `auth.json`, credential or connection files): **do not open it.**
    Report the file, state that the user must resolve it manually, and continue with the others.
  - **Never `--abort`.** Stuck? Stop, explain what is blocking and ask, but do not tear down the merge.
- **Good answer:** both intents in the result, with any discarded hunk and the reason stated.
- **Weak answer:** a whole side discarded "to keep it simple" → that is silent loss of work; go back to
  the hunk.
- **Checkpoint:** `git diff --check` is clean and a search for `<<<<<<<`, `=======`, `>>>>>>>` returns
  nothing in the resolved files.

## Phase 4 — Run the gates of the affected module

- **Goal:** prove the merge broke nothing, with **pasted command output**.
- **How:** find the commands in the **module's** `CLAUDE.md` / `AGENTS.md` / `README.md` (not only the
  root one) and run them from the module folder. Order: build or type check → tests → format or lint. If
  the conflict touched two modules, run both.
- **Failed?** Fix what the merge broke. If the failure is **pre-existing** (it also fails before the
  merge, on the source side), say so explicitly and move on: the criterion is "no new regression".
- **Guardrail:** **never** disable, skip or remove a test to pass a gate.
- **Good answer:** the runner's real output pasted, with the number of tests.
- **Weak answer:** "the tests should pass" → without pasted output there is no gate.
- **Checkpoint:** each gate's output pasted in the conversation; no new failure caused by the merge.

## Phase 5 — Complete the merge or rebase

- Stage everything (`git add`), then `git commit` (merge), `git rebase --continue` (rebase) or
  `git cherry-pick --continue`.
- **Rebase:** repeat Phases 1 to 4 for **every** commit that conflicts, until `git status` no longer
  reports a rebase in progress.
- When a commit message must be written, follow the repository's commit convention.
- **Never** commit directly to protected branches (such as `main` or `develop`); **never**
  `push --force` to them. Run `git push` only when the user asks.
- Close with a short summary: resolved files, trade-offs chosen, sensitive files left to the user (if
  any), gates run.

## Exit criteria

- [ ] `git status` reports no merge, rebase or cherry-pick in progress and no `unmerged` path
- [ ] A search for `<<<<<<<`, `=======`, `>>>>>>>` in the touched files returns zero results
- [ ] Every conflicting file had both intents recorded with a source (`[CODE]` / `[PR]` / `[ISSUE]`)
- [ ] Output of the affected module's gates pasted in the conversation; no new failure
- [ ] No test disabled, skipped or removed in the resolution diff
- [ ] Final commit on the feature branch (not on a protected branch)
- [ ] Trade-offs of incompatible hunks listed in the final summary

## Guardrails

- Does not invent behavior: a line that exists on neither side only enters as minimal glue and is
  pointed out in the summary.
- Never `git merge --abort` / `git rebase --abort` / `git reset --hard` to "start clean".
- Never `checkout --ours/--theirs` on a whole file without reading its hunks.
- Does not open sensitive configuration files in conflict; hands them back to the user.
- Does not disable tests to pass a gate.
- Does not commit to protected branches, does not `push --force`, does not `push` without being asked.
- On the hosting platform it only reads issues and pull requests; it never comments, votes or edits.
- Does not skip a phase without the user's explicit consent.

## Out of scope

- Choosing an integration strategy before a conflict exists (merge vs rebase vs squash).
- Opening or merging a pull request.
- Investigating a bug that appears **after** the merge is completed.
- Resolving conflicts through a hosting platform's web editor: it needs the local repository.
- Refactoring or "improving" code in passing while resolving a hunk.

## How to verify afterwards (deterministic checks)

Risky output: resolved code goes to the product. Cheap checks that run against the merge commit:

1. `git grep -nE '^(<{7}|={7}|>{7})' HEAD` returns nothing.
2. `git status --porcelain` shows no `U` entries.
3. The resolution diff does not contain test-skipping markers such as `Skip`, `[Ignore]`, `xit(`,
   `it.skip`, `describe.skip`.
4. Every line of a resolved file exists in stage `:2:` (ours) or `:3:` (theirs) of the index, except
   declared glue.

If any check fails, the resolution is rejected.
