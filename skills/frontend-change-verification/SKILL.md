---
name: frontend-change-verification
description: Use when frontend code, tests, contracts, documentation, or configuration changes need fresh verification evidence before completion. Also decides which test levels a change needs.
---

# Frontend change verification

Choose checks based on affected risks and actual targets in the current project. A package in `package.json` does not prove a test target exists.

## Scope and check selection

Run only automated tests for the changed feature after implementing code and documentation.
Compare theme, locale, and responsiveness against the code. Do not open a browser or perform manual, visual, or browser checks without asking separately and receiving the user's direct authorization for the specific check.

1. Review `git status`, diff, and diff stat. Separate current task changes from unrelated working tree changes.
2. Read `AGENTS.md`, applicable testing rules, client architecture, and scripts/config. Identify affected apps and modules through `project.json`, the Nx graph/`nx show project`, or the current workspace equivalent.
3. Run one narrowest automated unit/component/integration test that proves the changed feature; add another test only for a distinct uncovered risk in it. Run lint/typecheck or contract checks only for a specific necessary boundary of this feature. Do not run all available targets as a bundle or repeat them unless the conclusion changes. Run full suites for the whole app/repository, coverage, production build, E2E, and a full audit only at the user's direct request. Use commands from the current repository; do not copy command sets from another project.
4. For changed behavior, compare Red → Green → Refactor → Regression evidence with the specification. For generated artifacts, check that generation is repeatable and creates no unexpected diff. For documentation-only changes, do not invent runtime tests when the change does not require them.

## Which tests a change needs

Decide the levels before running anything, then pick the narrowest test per level. The repository's testing rules override this table.

| Change | Test level |
| --- | --- |
| Pure logic, mapper, selector, validator | Unit test, including edge and invalid input |
| Component rendering and states | Component test for loading, empty, error, and data states |
| User interaction, form, navigation | Interaction/integration test of the feature |
| Data access or API client | Test against the contract or a mocked HTTP boundary |
| Generated contract types | Regeneration check with no unexpected diff |
| Whole user journey | E2E only at the user's direct request |

When a change adds a library or a test target, check that a CI test script selects it (by pattern or tag); CI on a pull request runs test, lint, and typecheck only for affected projects, so a project outside every script never runs.

Cover business-critical paths, error handling, permissions, and accessibility-relevant behavior first. Do not write tests for trivial wrappers or framework code. When a needed test does not exist, add it for the changed behavior instead of widening to the whole suite; name any level you could not cover as residual risk.

## Self-review of the diff

Before reporting, read the task-scoped diff once as a reviewer and record what you checked:

- **Security:** XSS through raw HTML or unsafe bindings, tokens or personal data in local storage or logs, missing route guards, secrets in client config.
- **Performance:** unnecessary re-renders or change detection, requests in loops or without cancellation, unbounded lists without virtualization or paging, large imports in the main bundle.
- **Correctness:** loading, empty, and error states, null and long data, race conditions between requests, form validation matching the API (server validation stays the source of truth; the form shows server field errors from the one error parser), theme and locale coverage.

A finding here is fixed within scope or reported as residual risk; it does not replace a test.

## Report

Provide exact commands, exit codes, test counts when available, affected targets, and verification limits. Distinguish new failures, known flaky results, and platform limitations. A full run not performed absent a direct request is not a failure or blocker; do not claim it was performed. Do not fix unrelated failures outside scope without a separate assignment.
