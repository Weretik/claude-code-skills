# Architecture records audit: ADRs and C4 diagrams

Mandatory in every general architecture audit and in the full audit after a feature that adds a module, a host, an external system, or a new way to run work or deploy. The goal: the project's key decisions are written down with their reasons, and the diagrams show the system as the code builds it. A project that already has an architecture but no records still gets these findings; existing code is not a reason to skip them.

Templates: `ADR`, `ADR index with the key-decision list`, `C4 diagrams`.

## 1. ADR index and key decisions

Find the decisions folder (usually `docs/sdd/architecture/decisions/`) and its README.

- The README has the "key decisions" table. Missing table: finding.
- For each area, an accepted ADR exists, or the row says "not in the project" with a reason. Check these areas at least:

| Area | What the ADR must state |
| --- | --- |
| Architecture style, module boundaries, data ownership | monolith or services, module list rule, schema per module, no cross-schema keys |
| Communication between modules | `Contracts` only, events, what is forbidden |
| Use-case shape | commands and queries, mediator, endpoint style |
| Errors and validation | `Result` and typed errors, one mapper, global exception handler, validators |
| Authentication and authorization | schemes per client, policies, where roles live |
| Side effects and integration messages | outbox or its alternative, retries, idempotency |
| Background work and scheduling | how periodic work starts on the hosting platform |
| Database migrations | when and by whom they run, order against the API deploy |
| Deployment, hosting and secrets | pipeline, sign-in to the cloud, where secrets live |
| Network edge | proxy, domains, cookies, trusted headers |
| Files and media | where files are stored and how modules reference them |
| Code organization | folder rules and how they are checked |
| Main external systems | what each brings in or out, and the module that owns it |

- Each ADR has status, date, context, alternatives, decision, consequences, and sources (paths in code, configuration, or current documents). A retrospective ADR without sources is a finding.
- Compare each accepted ADR with the code. An ADR that the code no longer follows (for example per-job schedules after a move to a scheduler tick) must be marked `superseded` with a link to its replacement. A stale accepted ADR is a finding.
- A lasting decision found in code with no ADR (a new module, an external system, a background mechanism, a hosting change) is a finding, even when it is outside the list above.

## 2. C4 diagrams

Find the C4 page (usually `docs/sdd/architecture/c4/README.md`).

- Missing context (level 1) or container (level 2) diagram: finding. A component (level 3) diagram of modules is required for a modular backend.
- Context: every external system the code calls (adapters in `Infrastructure/Integrations/`, HTTP clients, configuration sections with endpoints or keys) appears. Every kind of user appears.
- Containers: every host and job host (`Host.*`), every deployed frontend app, the database, the scheduler, the proxy, and storage appear, with technology and hosting. Compare with the deploy workflow and configuration.
- Components: every module in `src/Modules/` appears; each arrow matches a real `ProjectReference` to another module's `Contracts`, and no real reference is missing. Build the list from the `.csproj` files, not from the diagram.
- The page states the date it was checked against code. A diagram that contradicts the code is a finding with the exact difference.
- Mermaid must render: a syntax error is a finding.

## 3. Report

Record each gap as an `AF-*` finding with: area, what is missing or stale, evidence (path, reference, or config key), and the target (the ADR title to write or the diagram element to fix). Severity: a missing key ADR or a diagram that contradicts the code is `medium`; a missing source line or date is `low`. In audit-only mode, do not write the ADRs; list them. The frontend audit covers the frontend apps' ADRs; backend diagrams show those apps only as containers.
