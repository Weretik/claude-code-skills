# Claude Code skills for spec-driven .NET + React development

A small, curated set of the [Claude Code skills](https://code.claude.com/docs/en/skills) I use to build
.NET backends, React frontends and AI features with an AI coding agent. The idea behind them: **the AI writes the
code, the specification and the tests in CI prove that it works.**

> These skills are here to show how I organize AI-assisted development. My full working set ([listed below](#full-plugin-set-not-published): architecture reviews,
> database changes, API contract sync, debugging, PR handoff, React Native, SEO and more) is packaged as Claude Code
> plugins and is not published here.

## The loop

```text
spec  ──►  delivery  ──►  verification  ──►  audit  ──►  commits
 SDD       code + tests    fresh evidence    against the    Conventional
 first     from the spec   from CI checks    repo's rules   Commits
```

Every feature goes through the same steps. The agent writes a specification before any code, implements only what
the spec authorizes, proves the change with the right level of tests, audits the result against the repository's own
architecture rules, and splits the work into small, reviewable commits.

## Skills

| Area | Skill | What it does |
| --- | --- | --- |
| Backend (.NET) | [backend-feature-spec](skills/backend-feature-spec/SKILL.md) | Feature specification (SDD) before code, including idempotency and the transactional outbox for side effects |
| | [backend-feature-delivery](skills/backend-feature-delivery/SKILL.md) | Implements an accepted spec within an authorized scope, with tests in the same change |
| | [backend-change-verification](skills/backend-change-verification/SKILL.md) | Chooses the test levels a change needs and collects fresh evidence (unit, integration, architecture, contract) |
| | [backend-code-audit](skills/backend-code-audit/SKILL.md) | Audits a feature against the repository's rules: modules, layers, database, idempotency, ADRs. Facts only, no auto-fixes |
| Frontend (React) | [frontend-feature-spec](skills/frontend-feature-spec/SKILL.md) | Scenario-first frontend specification for React, React Native or a Next.js site |
| | [frontend-feature-delivery](skills/frontend-feature-delivery/SKILL.md) | Implements the spec task by task, with evidence for each scenario |
| | [frontend-change-verification](skills/frontend-change-verification/SKILL.md) | Picks the smallest sufficient checks (typecheck, lint, tests, structure rules) and runs them |
| AI integration | [ai-feature-design](skills/ai-feature-design/SKILL.md) | Questions before design, the simplest pattern that works, model and price, the AI part of the spec |
| | [ai-evals](skills/ai-evals/SKILL.md) | Eval set from real cases, a prompt-injection set, a baseline and a CI gate for prompt and model changes |
| Git | [commit-batching](skills/commit-batching/SKILL.md) | Small logical commits with Conventional Commits messages and no AI attribution |

## Full plugin set (not published)

Day to day I use these skills as part of nine Claude Code plugins. The skills in **bold** are published here; the rest
stay private. Some plugins also bundle third-party skills, which are marked as such.

| Plugin | What it is for | Skills |
| --- | --- | --- |
| `architecture` | Questions before a feature is built, architecture reviews (system, module, frontend, AI-assisted development, performance peak, service extraction), decisions with cost and ADRs | architecture-discovery, architecture-review, module-review, architecture-decision, **backend-code-audit**, frontend-code-audit, backend-remediation-plan, frontend-remediation-plan |
| `dotnet-backend` | Spec-driven .NET backend: spec, delivery, API contract (OpenAPI), database changes and migrations, debugging, verification, docs sync, PR handoff | **backend-feature-spec**, **backend-feature-delivery**, **backend-change-verification**, backend-feature-orchestrator, backend-api-contract-sync, backend-database-change, backend-debug, backend-docs-sync, backend-pr-handoff; third-party: ASP.NET Core, .NET performance, PostgreSQL |
| `web-frontend` | Spec-driven React frontend: spec, delivery, contract sync with the backend, debugging, verification, PR handoff, one feature across backend and frontend | **frontend-feature-spec**, **frontend-feature-delivery**, **frontend-change-verification**, frontend-feature-orchestrator, frontend-api-contract-sync, frontend-debug, frontend-docs-sync, frontend-pr-handoff, full-stack-feature-orchestrator, mui-admin-ui; third-party: Angular, React performance |
| `ai-integration` | AI features inside a product: design, code patterns (tool calling, agents, MCP server, RAG on pgvector, streaming UI), evals and a full review with OWASP LLM risks | **ai-feature-design**, **ai-evals**, ai-integration-patterns, ai-feature-review |
| `expo-mobile` | React Native and Expo apps: routing, native UI, design system, animation, SDK upgrades | react-native-paper-ui; third-party: Expo skills |
| `nextjs-seo-site` | Public Next.js sites and catalogs that must rank in search: architecture, SEO baseline, structured data, catalog URLs, languages, SEO audit | nextjs-site-architecture, seo-setup, seo-structured-data, seo-catalog-urls, seo-i18n, seo-audit |
| `ui-design` | UX review of screens and flows, visual refinement, web interface guidelines | ux-review; third-party: visual design, web interface guidelines |
| `project-docs` | Documentation standards: scaffold docs for a new project or audit existing docs | docs-templates, docs-scaffold, docs-audit |
| `git-workflow` | Small logical commits and Conventional Commits | **commit-batching** |

## How verification works in practice

The skills never trust the agent's own "done". A change is finished when the checks in CI pass: unit and integration
tests, architecture tests that fail the build when a module reaches into another module's internals, a generated
OpenAPI contract that must match the code, and folder and file size rules for the frontend. The skills tell the agent
which of these checks a change needs and to report the exact commands and results.

A real project that runs on this workflow: [home-app](https://github.com/Weretik/home-app), a .NET 10 modular
monolith with a React 19 frontend. Its `AGENTS.md` routes every kind of task to one of these skills.

## Install

Copy any skill folder into your project's `.claude/skills/` or into `~/.claude/skills/` for all projects:

```bash
git clone https://github.com/Weretik/claude-code-skills.git
cp -r claude-code-skills/skills/backend-feature-spec ~/.claude/skills/
```

The skills are generic: commands, module names and rules come from the target repository (`AGENTS.md`, `docs/`),
not from the skill. The specification templates they mention ship with the full plugin set and are not included here.

## Author

Vitaliy Tsiupin, full-stack .NET + React developer, AI integration in business systems.
[tsiupin.dev](https://tsiupin.dev) · [GitHub](https://github.com/Weretik)

## License

[MIT](LICENSE)
