# Splitting changes into logical commits

Use this procedure only after the user explicitly asks to create commits. It fits any repository: take into account the actual changes, the project's local rules and the style of its history.

## Boundaries

- Commit only changes inside the scope the user authorized. Do not include unrelated working-tree files.
- Do not change file contents for the sake of grouping, except to fix an obvious formatting error.
- Separate independent changes to configuration, documentation, infrastructure and functionality. Do not split tightly related changes by file or method.
- A backend feature can have separate logical boundaries: specification, domain model and invariants, application commands and queries, persistence or migration, HTTP contract, tests and the final verification evidence. These are examples, not a required list of commits: skip missing stages and merge changes that cannot be separated.
- Keep a model change, its ORM configuration and the required migration together when splitting them would leave an intermediate commit that does not build or cannot run the migration. Every commit must leave the branch buildable, easy to review and safe to revert on its own.
- Do not create a branch or a PR and do not push without a separate direct instruction.
- Branch name (when creating one is authorized): `<type>/<short-kebab-case-description>` in English, 3-6 words; types `feat`, `fix`, `hotfix`, `refactor`, `perf`, `docs`, `test`, `chore`; no `claude`, hashes or dates; the same name in every repository of one feature; `dependabot/*` and `renovate/*` branches are allowed. A CI workflow (`branch-name.yml`) checks it on every pull request.
- No AI attribution: commits, merge and squash commits and PR descriptions carry no `Co-Authored-By`, `Claude-Session` or "Generated with Claude Code" line; the author and committer is the user only.

## Grouping and execution

1. Show `git status --short`, the staged and unstaged diff, and the recent commits. Separate the user's changes that are outside the scope.
2. Propose groups with one clear purpose per commit; explain an unusually large or small group. Every commit is a complete logical change that can be reviewed and reverted on its own. Do not break coherent work into dozens of micro-commits.
3. Run the available focused checks for the affected areas. Stage only the files of the current group and commit only if the user authorized it.
4. After grouping, check `git status --short`, `git diff --check` and the resulting history. Name the remaining changes and the checks that were not run.

For an incompatible change, add `BREAKING CHANGE` to the commit body with a link to the migration plan in the repository. The final documentation commit records the checks actually run and the known limits; never claim commands were run without the evidence.

### Example sequence for a backend feature

These are possible logical packages, not a required number of commits:

1. `docs(<module>): add <feature> specification`
2. `feat(<module>): add domain model and invariants`
3. `feat(<module>): add application use case and validation`
4. `feat(<module>): add infrastructure adapter or migration`
5. `feat(<module>): expose API contract`
6. `test(<module>): cover <feature> scenarios`
7. `docs(<module>): record <feature> verification`

Skip a package with no changes. For a small coherent change, merge neighbouring packages when they cannot be reviewed, tested or reverted independently. Do not turn a feature into dozens of micro-commits just to keep them small. When a commit touches several layers, the API, the database or security, or makes a non-obvious trade-off, add a meaningful body after a blank line: what changed and why, the compatibility impact, the migration and the checks actually run. Never put secrets, tokens, connection strings or raw logs in it.

## Commit messages

The format is the same in every repository (not a free style taken from `git log`): Conventional Commits `<type>(<scope>): <concrete result>` in English, the description starting with a lowercase letter; types `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `ci` or `build`. A PR title uses the same format, because the squash merge takes it as the commit message; a CI workflow (`pr-title.yml`) checks it. Add a `scope` when it helps tell apps or modules apart. Describe the result, not the action on files; avoid `update`, `changes`, `wip` and similar vague titles. Name a partial result honestly. Keep the title short, about 72 characters, with no trailing period; for a large commit add a meaningful body after a blank line.

Examples:

```text
feat(admin): add responsive application shell
fix(admin): keep top-bar icons visible in dark mode
docs(admin): document dashboard migration phase
```
