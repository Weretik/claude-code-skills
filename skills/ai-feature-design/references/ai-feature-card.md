# AI feature card template

Copy to the project next to the feature card, for example `docs/sdd/features/<module>/<feature>-ai.md` (backend) or `docs/features/<app>/<feature>-ai.md` (frontend), and link it from the feature card and the feature map. Add one line to the root `AGENTS.md`: `AI features: cards in <path>; read the card before changing prompts, tools, models or limits.`

Purpose: a coding agent or a new developer finds every AI part of the feature in one minute. Write facts that are in the code, with paths. Change this card in the same PR as any change to a prompt, model, tool, knowledge source, eval set or limit. A section that does not apply says `N/A — <reason>`.

Checked by section 14 (A66–A68) of `ai-feature-review`.

---

```markdown
# <Feature name>: AI card

Feature card: <link> · SDD: <link> · ADR (model and provider): <link> · Last checked against code: <YYYY-MM-DD>

## 1. Purpose and boundary

- What the model does here, in one sentence: <...>
- What it never does (decided by code or a person): <...>
- Pattern: <single call | structured output | tool calling | RAG | workflow | agent | MCP server> (decision D44/D46: <link>)
- Owner module: <module>; entry points: <endpoint, job, UI action>

## 2. Models and configuration

| Use | Provider / model | Where configured | Fallback | Max output tokens | Timeout |
|---|---|---|---|---|---|
| <answer> | <provider / model id> | <appsettings key or file> | <model or "feature off"> | <n> | <s> |

Client registration (DI, keyed clients, middleware pipeline): <file path>

## 3. Prompts

| Prompt | File | Version | Used by |
|---|---|---|---|
| <system prompt> | <path> | <v3> | <class or endpoint> |

Rule: prompt version is logged with each call; untrusted text is wrapped as data (<tag used>).

## 4. Tools

| Tool | Does | Reads / writes | Needs confirmation | Permission check | Code |
|---|---|---|---|---|---|
| <FindProducts> | <...> | read | no | <where user and tenant come from> | <path> |

Loop limit: <max iterations>; tool errors are returned as results.

## 5. Knowledge sources (RAG)

| Source | Table or index | Chunking | Embedding model and size | Refresh trigger | Access filter |
|---|---|---|---|---|---|
| <documents> | <schema.table> | <500–1000 chars by paragraph> | <model, dims> | <event or job> | <SQL filter> |

Search: <vector | full-text | hybrid with RRF>; top-K <n>; distance threshold <x>; citations <yes/no>.

## 6. Agent or workflow (if any)

Sessions: <where stored, owner, lifetime>. Steps or graph: <file>. Approvals: <which tools or ports>. Budget per task: <iterations, tokens, time>.

## 7. MCP (if any)

Server: <host project, URL>, transport <Streamable HTTP | stdio>, auth <OAuth | key>, rate limit policy <name>. External servers used: <list with pinned source>.

## 8. Quality (evals)

| Eval set | Path | Size | Check | Baseline | Threshold | Runs when |
|---|---|---|---|---|---|---|
| <answers> | <tests/...> | <30> | <code / judge with criterion> | <27/30> | <25/30> | <prompt, model or tool change; CI job name> |

## 9. Limits and cost

- Rate limit policy: <name and numbers>; per user or tenant daily cap: <...>; provider monthly limit: <...>
- Cost per call: <$>; per month now and at ×10: <$ / $> (prices dated <YYYY-MM-DD>)

## 10. Security

- OWASP LLM / Agentic risks that apply and how each is closed: <list or link to threat model>
- Data sent to the provider: <fields>; personal data masked: <yes/how>; provider region and retention: <...>
- Model output rendered as: <text | safe Markdown>; never executed.

## 11. Observability

Logged per call: <model, prompt version, tokens, cost, latency, tool calls, validation result>. Dashboard or query: <link>. Alerts: <spend, error rate>.

## 12. Code and tests

| Part | Path |
|---|---|
| Interface (Application) | <...> |
| Implementation (Infrastructure) | <...> |
| Prompts | <...> |
| Tools | <...> |
| Unit tests with fake model | <...> |
| Eval tests | <...> |
```
