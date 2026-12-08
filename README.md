# Claude Code skills for spec-driven .NET + React development

A small, curated set of the [Claude Code skills](https://code.claude.com/docs/en/skills) I use to build
.NET backends, React frontends and AI features with an AI coding agent. The idea behind them: **the AI writes the
code, the specification and the tests in CI prove that it works.**

> These skills are here to show how I organize AI-assisted development. My full working set (architecture reviews,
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
