---
name: commit-batching
description: Use whenever you write a commit message, a PR title, or a squash merge title (Conventional Commits, no AI attribution), and when the user asks to split current changes into small logical commits or propose a commit plan. Does not push or open PRs.
---

# Commit batching

Split the authorized changes into small, reviewable, independently revertible commits. The full procedure and message rules are in the [commit batching rules](references/git-commit-batching.md). The message format below is the same in every repository and is not replaced by an older free style in `git log`; the target repository's `AGENTS.md` and Git rules add to it.

## Modes

| Request | What to do |
| --- | --- |
| "Propose a split" | Show the plan only. Commit nothing. |
| "Commit all current changes" | Use only when every uncommitted change belongs to the task. |
| "Commit this scope: <paths or description>" | Commit only that scope; leave other working-tree changes untouched. |

If the request does not say which mode, propose the split first.

## Procedure

1. Read `git status --short`, staged and unstaged diffs, diff stat, and recent `git log`. Separate the user's unrelated changes from the scope.
2. Propose ordered groups with one purpose each, for example: specification, domain model, application use case, persistence or migration, API contract, UI, tests, documentation. Skip empty groups and merge groups that cannot be reviewed or reverted separately. Keep a model, its mapping, and its migration together when splitting them would break the build.
3. Stage only the files of the current group. When one file mixes in-scope and unrelated edits, clarify the boundary before staging it.
4. Write every message as Conventional Commits `<type>(<scope>): <concrete result>` with `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci`, or `build`: English, optional lowercase scope, the description starting with a lowercase letter, at most 72 characters, no trailing period. The same format is used in every repository, not a free style taken from `git log`; PR titles follow it too, because the squash merge takes the PR title as the commit message. Add a body for multi-layer, API, database, security, or breaking changes; mark breaking changes with `BREAKING CHANGE`.
5. After the last commit, check `git status --short`, `git diff --check`, and the resulting history. Name remaining changes and checks that were not run.

When the user does authorize a branch, name it by Conventional Branch: `<type>/<short-kebab-description>` from the default branch, English, 3-6 words, types `feat`, `fix`, `hotfix`, `refactor`, `perf`, `docs`, `test`, `chore` (for example `feat/order-history-export`), the same name in every repository of one feature, no `claude`, random suffixes, hashes, or dates. The CI workflow for this check is in the [commit batching rules](references/git-commit-batching.md).

No AI attribution in git: commits, merge and squash commits, and PR descriptions carry no `Co-Authored-By`, `Claude-Session`, or "Generated with Claude Code" line, and the author and committer is the user only.

Never push, create a branch, or open a PR without a separate direct instruction; for review handoff use the stack's `*-pr-handoff` skill. Do not put secrets, tokens, connection strings, or raw logs in messages, and do not claim checks that were not run.
