# New Feature Review

Use it twice: **before code** (as questions for the design doc or the task given to an AI) and **at acceptance** (is everything done, with evidence). Design doc template: `design-doc-template`. Levels and marks: `reviews/README.md`.

**Input:** the design doc or task, then the diff or branch.
**Output:** marks with evidence. Facts only.

## 1. Before code: the plan

| # | Question | Good looks like |
|---|---|---|
| ★ NF1 | Is there one owner module for the feature's data and behaviour? | Named; if no module fits, a new module ([new-module](new-module.md)), not a corner of an unrelated one |
| ★ NF2 | Are acceptance scenarios written, including an error case? | Given / When / Then, 3–7 scenarios |
| ★ NF3 | Are quality targets numbers? | Volume, peak, P95/P99, freshness stated, or "system default" with a link to the project's targets file; a hot-path feature says how it is measured. No targets file in the project = a finding |
| ★ NF4 | Is access defined as a permission with an ownership check? | Permission name, who gets it, what another user sees (403/404) |
| NF5 | Is a rate limit decided for each new endpoint? | Global soft limit is enough, or a named policy with numbers; anonymous, upload, export, credential endpoints always have one |
| NF6 | Personal data: new fields, purpose, retention, not logged? | Listed in the design doc |
| NF7 | Which actions go to the audit log? | Listed, or "none" with a reason |
| NF8 | Monthly cost now and at ×10? | Estimated, limits set for paid APIs |
| NF9 | Were at least two options considered; is an ADR needed? | Options in the doc; hard-to-reverse choice → ADR |

## 2. Design

| # | Question | Good looks like |
|---|---|---|
| ★ NF10 | Commands and queries separated; one transaction per command? | As listed |
| ★ NF11 | Is every repeat safe? | Creates that move money, stock, orders or send messages take an idempotency key; handlers dedupe |
| ★ NF12 | Side effects through an outbox, not inside the transaction? | As listed |
| NF13 | Migration backward compatible and run as a separate step? | Expand → migrate → contract |
| NF14 | Existing API consumers keep working? | Contract diff clean, or the break announced |
| NF15 | External calls: timeout, retry policy, behaviour when down? | Written per call |
| NF16 | Shared state (stock, balance, limits) has a named race guard? | Conditional update, row version or lock |

## 3. Acceptance

| # | Question | Good looks like |
|---|---|---|
| ★ NF17 | Every scenario has a test with its name in the PR? | Test names listed |
| ★ NF18 | Access tests exist (no permission → 403; another user's object → 403/404)? | Test names |
| ★ NF19 | Architecture tests, contract and migration checks green? | CI link |
| NF20 | Logs, metrics and an alert for new failure modes? | Names, alert link |
| NF21 | Feature documentation, module map and diagrams updated in the same change? | Links |
| NF22 | Rollout and rollback written; flag has an owner and removal date? | As listed |
| NF23 | Code size and structure rules respected in touched files? | Structure check green |

## Deep checks (Deep level only)

- Re-run the slowest new query with `EXPLAIN ANALYZE` on realistic data.
- Kill the process between save and side effect: nothing is lost or sent twice.
- Fire the same request twice in parallel: one result, no 500.
