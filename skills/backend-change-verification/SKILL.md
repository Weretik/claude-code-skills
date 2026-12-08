---
name: backend-change-verification
description: Use when backend code, tests, contracts, migrations, documentation, or configuration changes need fresh verification evidence. Also decides which test levels a change needs.
---

# Backend change verification

Choose the smallest set of checks sufficient for the change risk. Get the exact solution, projects, commands, tests, and environment constraints from the current repository.

1. Review `git status`, the task-scoped diff, and diff stat; separate unrelated changes.
2. Match the risk to project testing rules: Unit, Integration, Architecture, API/contract, and operational checks as needed.
3. Run the narrowest focused test and only the required regression for changed parts once after the last change. Run a full restore/build/test of the entire solution or workspace, coverage, E2E, and comprehensive regression only at the user's direct request; do not repeat already fresh evidence unless the conclusion could change.
4. For changes to project references, cross-module access, folders, namespaces, or hosts, run the architecture tests; if the change adds a module, layer, or rule that they do not check yet, add that check (it must fail before the fix) as the project's module rules require; for databases, APIs, and jobs, gather relevant integration and operational evidence. Verify migrations and seeds in an approved one-off environment, accounting for reruns and rollback.
4a. When the change touches prompts, model settings, tools given to a model, or retrieval settings, run the feature's eval set and compare with its baseline (skill `ai-evals`, plugin `ai-integration`); report the score and the cost of the run, or name it as residual risk if no key or set is available.
5. For documentation-only changes, check links, paths, skill names, and `git diff --check`; do not claim runtime tests were run unless they were.
6. Report exact commands, exit codes, test counts, warnings, verification limits, and remaining risk. A full run not performed absent a direct request is not a failure or blocker.

## Which tests a change needs

Decide the levels before running anything, then pick the narrowest test per level. The repository's testing rules override this table.

| Change | Test level |
| --- | --- |
| Domain rule, invariant, calculation | Unit test for the rule, including edge and invalid cases |
| Use case, command, query, validation | Application test with fakes for its ports |
| Mapping, query, migration, transaction | Integration test against a real database in the approved environment |
| HTTP endpoint or contract | API/contract test for status codes, payload shape, and errors |
| Module or layer dependency | Architecture test |
| Job, integration, configuration | Operational check named in the project's operations docs |

Cover business-critical paths, error handling, security boundaries, and data integrity first. Do not write tests for trivial accessors, framework code, or one-off scripts. When a needed test does not exist, add it for the changed behavior instead of widening to the whole suite; name any level you could not cover as residual risk.

CI on a pull request runs only the affected modules' tests (the project's module rules, «Test structure»); a push to the main branch runs everything. When a change touches a module that others reference, expect their tests to run too, and keep new tests in `tests/<Project>/<Module>/` so the selection finds them.

## Self-review of the diff

Before reporting, read the task-scoped diff once as a reviewer and record what you checked:

- **Security:** SQL or command injection, missing authorization or tenant checks, secrets or connection strings in code or logs, unsafe deserialization, path traversal, SSRF in outbound calls.
- **Performance:** N+1 queries, queries without pagination or limits, missing indexes for new filters, tracking queries for reads, large allocations in hot paths (see `analyzing-dotnet-performance` for a deep pass).
- **Correctness:** null and empty input, boundaries and off-by-one, concurrency and idempotency of writes, transaction scope, error mapping to the API contract.

A finding here is fixed within scope or reported as residual risk; it does not replace a test.

Do not call the work verified without fresh evidence from the required checks. A skipped integration test does not prove database behavior. Do not fix unrelated failures outside the task scope.
