# Quality Attributes and Targets

Most architecture decisions are trade-offs between quality attributes. Write the targets as numbers **before** judging a design; a review without targets can only say "looks fine". Put the agreed targets in the project's architecture overview and refer to them from design docs and ADRs.

## Step 0: targets before any review, audit or design (mandatory)

Every architecture review, code audit, decision and feature design starts here. Skipping it is the most common reason a review says "looks fine" while the system is slow, loses data or costs too much.

1. **Find the project's targets file** (for example `docs/architecture/quality-targets.md`; [template below](#quality-targets-file)). Read the scale, every target with its status, and its current value.
2. **Check the minimum set.** A complete file has a number for each of: latency **P95 and P99** per kind of request (reads, writes, heavy operations), **peak** throughput, **data volume** now and growth, **availability** per month and which journeys count, **RPO** and **RTO**, **freshness** of data from other systems, **monthly cost** budget, and, when the system has them, public page speed (Core Web Vitals) and mobile crash-free sessions. Each row also says how it is measured and which alert watches it.
3. **Record the result in the report** (the "Quality targets" section of the review report): the table of targets with status (confirmed / proposed / missing) and current value (measured, with date and source / not measured).
4. **Missing targets are always the first finding, severity High or above.** Critical when the system already holds money, orders or personal data and has no RPO/RTO. Missing current values (targets exist, nobody measured them) and alerts that are named but not verified are findings too.
5. **When targets are missing, propose them.** Write proposed numbers from what the project shows (hosting, schedules, user count, business promises), marked **"proposed, to confirm"**, with how to measure each. Never invent a current value: write "not measured" and the measurement step.
6. **No verdict without numbers.** Speed, scaling, reliability or cost questions are answered ❓ ("no target / no measurement") instead of ✅. Structural questions (boundaries, layers, tests) do not depend on targets and are answered as usual.
7. **In the decision step**, "write or confirm the targets and measure the current values" is the first row, decided **now**. Every decision that depends on load, speed or availability (cache, queue, more instances, extracting a service) is provisional until the targets exist.

Questions to get the numbers from the business: Q11–Q15 in `discovery-questions`.

## Targets worth writing down

| Attribute | Target to write | Example (not a norm) | How it is measured |
|---|---|---|---|
| Latency | P95 and P99 per kind of request | Reads P95 < 300 ms, P99 < 1 s; writes P95 < 500 ms | Request metrics, traces |
| Throughput | Peak requests per second or business events per minute | 50 orders/min on sale day | Load test, production metrics |
| Data volume | Rows or items now, growth per year, design horizon | 20 000 products, +30 %/year; design for ×10 | Database statistics, row counts |
| Availability | Percent per month, and which journeys count | 99.5 % (≈ 3.6 h downtime) for checkout | Uptime checks, SLO dashboard |
| Durability | RPO: how much data may be lost | ≤ 15 min | Backup schedule, restore test |
| Recoverability | RTO: how long recovery may take | ≤ 1–4 h | Timed restore drill |
| Freshness | Maximum age of data from other systems | Prices from ERP not older than 15 min | Sync job metrics |
| Security | Required standard and data classes | OWASP ASVS level 1; personal data listed | Review, scans, tests |
| Cost | Monthly budget now and at ×10 | Under 200 USD/month | Billing, budget alerts |
| Maintainability | Rules enforced by CI | Layer and module tests, size limits | Fitness functions |
| Accessibility | Standard and level | WCAG 2.2 AA | Automated checks + manual pass |
| Public page speed | Core Web Vitals at the 75th percentile of real visits | LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 | Search Console / RUM; lab tool while field data is small |
| Mobile stability | Crash-free sessions | ≥ 99 % | App store vitals, crash reporting |

**Percentiles in plain words.** P95 = 300 ms means 95 requests out of 100 are faster than 300 ms. The average hides slow outliers, so targets use P95 and P99; P99 shows how the unluckiest users fare.

## SLO and error budget

An SLO is a target for a user-visible quality over a period (e.g. 99.5 % of checkout requests succeed in 30 days). The error budget is what is left (0.5 %). When the budget is spent, reliability work goes before new features until it recovers.

## Quality attribute scenarios

When a target is vague, write it as a scenario: **source → stimulus → environment → response → measure**.

> A customer (source) places an order (stimulus) during the sale peak with one instance down (environment); the order is accepted and confirmed (response) within 1 s for 95 % of requests (measure).

## Typical trade-offs

| Improving | Usually costs |
|---|---|
| Availability (more instances, regions) | Money, consistency, operational complexity |
| Latency (caches, read models) | Freshness, invalidation bugs |
| Consistency (one transaction) | Coupling, scalability across services |
| Security (more checks) | Latency, developer time |
| Flexibility (plugins, generic models) | Readability, performance |

Name the trade-off in the design doc and the ADR; "we chose X and accept Y" is the core of a good decision.

## Quality targets file

Keep one file per system in the architecture overview, next to the system map. Copy and fill:

```markdown
# Quality targets

Status: confirmed (by <who>, <date>) / proposed (to confirm). Change a confirmed number only together with its alert.
Every architecture review, audit and feature design starts from this file.

## Scale
| What | Value | Source |
|---|---|---|
| Users (who, how many) | | |
| Data volume now, growth per year | | row counts, database size |
| Peak requests per minute / business events per day | | logs or metrics, date |
| Hosting (instances, regions, database) | | deploy config |
| Design horizon | ×10 of today without a change of architecture | |

## Targets
| Target | Value | Status | Current (date) | Measured by | Alert |
|---|---|---|---|---|---|
| Reads P95 / P99 | | | | | |
| Writes P95 / P99 | | | | | |
| Heavy operations (reports, imports, PDFs) | | | | | |
| Peak capacity | | | | | |
| Availability per month (which journeys) | | | | | |
| Error share | | | | | |
| Background work noticed when it fails | | | | | |
| Freshness of data from other systems | | | | | |
| RPO / RTO | | | | | |
| Monthly cost and budget alert | | | | | |
| Public page speed (Core Web Vitals) | | | | | |
| Mobile crash-free sessions | | | | | |

## Gaps in measurement
Numbered list: no baseline, unverified alerts, no dashboard, untested restore, no budget alert.

## Measurement plan
Read-only steps that fill "Current": where each number comes from and who runs it.

## How they are used
Reviews start here; a hot-path feature checks P95/P99; monthly compare; a target missed twice becomes a task, not a new number.
```

## Measuring the current values

Read-only sources, cheapest first:

| Number | Where it comes from |
|---|---|
| P95 / P99, error share, peak per minute | Request logs of the API (latency and status of each request) or the platform's request metrics; compute percentiles per method over 30 days |
| Availability | Uptime check on a readiness endpoint that checks the database; share of minutes without error bursts |
| Data volume and growth | Database statistics (`pg_stat_user_tables`, database size) and rows created per day |
| Freshness | Last successful run of each sync job |
| RPO / RTO | Backup schedule and retention from the provider; a timed restore into a new database |
| Cost | Billing reports for three months; a budget alert at 50 / 90 / 100 % |
| Public page speed, mobile crashes | Search console field data, app store vitals |

An agent that only has log access can still compute P95/P99 from request logs. Reading metrics, dashboards and alert policies needs a read-only monitoring role; give one instead of guessing.
