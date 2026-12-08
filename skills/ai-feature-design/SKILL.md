---
name: ai-feature-design
description: Use when a feature will use a language model (assistant, document parsing, classification, semantic search, tool calling, RAG, agent, workflow, MCP server or a connector for ChatGPT or Claude) to ask the right questions, choose the simplest pattern, model and provider with prices, and write the AI part of the spec, the ADR draft and the AI feature card.
---

# AI feature design

Design the AI part of a feature before code. The project's own architecture rules (modules, layers, contracts, outbox, rate limits, idempotency) still apply and stay with `backend-feature-spec` / `frontend-feature-spec`; this skill adds only what is specific to the model.

1. **Read the project first:** `AGENTS.md`, the quality targets, the feature map, the module that owns the data, and existing ADRs about AI providers. Step 0: targets in numbers (answer time P95, quality score, cost per call and per month, calls per day). Missing targets are the first open question.
2. **Ask before designing** with [ai-discovery-questions](references/ai-discovery-questions.md): every ★ question that applies, in plain business language, with why it matters and the assumption if nobody answers. Without three real input and output examples (AQ1) the feature is not ready; stop and send the questions.
3. **Choose the simplest pattern** with [ai-guides](references/ai-guides.md): plain endpoint → one model call → tool calling → workflow → agent. Write why each simpler step is not enough. MCP only when a second host uses the tools; for "the owner manages the business from ChatGPT or Claude" use the guide's owner-connector row: remote MCP server, read-only first, writes only as drafts confirmed in the admin app, OAuth with the user's own permissions, audit log, a thin layer over module contracts.
4. **Choose model, provider and access** from the guide's defaults and triggers; take every price from [prices](references/prices.md) and say its check date. Compute cost per call and per month now and at ×10. Customer data goes only to a paid tier or an enterprise platform with no training on it.
5. **Write the AI section of the SDD** next to the normal design: pattern and reason, model and settings (`MaxOutputTokens`, temperature), prompts and their paths, tools with permissions (reads free; writes only draft or need approval), knowledge sources and their owner and refresh, failure behaviour (timeout, fallback, validated schema), limits (input length, iterations, tokens, rate-limit policy, provider monthly limit), what data leaves the system, logs without personal data, and the eval plan (hand it to `ai-evals`). Plan tasks and tests in the spec's usual format.
6. **ADR draft** for the provider, region and data retention, and for any agent, MCP server or managed RAG choice, with the project's ADR template (or `architecture-decision`). Plan the C4 update when an external AI service is added.
7. **AI feature card:** plan a card from [ai-feature-card](references/ai-feature-card.md) next to the feature card, linked from the feature map and one line in `AGENTS.md`, so coding agents find prompts, tools, models and limits in one place.

Do not invent prices, limits or provider terms: check the official pages when the price file is older than three months and update it. Do not write runtime code here; implementation follows the project's delivery skill, and the check after it is `ai-feature-review`.
