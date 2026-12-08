# Change Gates

Short gates for one change or one PR. Open the gate **before** the work (what to plan or tell the AI) and **at review** (is it done). Quick = ★ only; Standard = all lines whose condition holds; Deep = all lines with evidence. Marks: `reviews/README.md`.

## Endpoint (new or changed)

- ★ Permission declared; closed by default; ownership checked, with a 403/404 test.
- ★ Request type separate from the command; response is a DTO; errors as Problem Details from one mapper.
- ★ Input validated; the client cannot set values the server decides (price, status, owner).
- Contract generated from code and committed; consumers keep working or the break is announced.
- Rate limit decided: global soft limit enough, or a named policy.
- Lists: max page size; deep pages fast (keyset on large tables).
- Creates that matter take an idempotency key.

## Database migration

- ★ Backward compatible with the release still running (expand → migrate → contract); no drop-then-add for a rename.
- ★ Runs as a separate step before deploy, never at app start on several instances.
- Large tables changed without long locks (concurrent index, batched backfill).
- Data rollback described, or the migration is forward-only by decision.

## Slow query or list screen

- ★ Measured first: query, `EXPLAIN ANALYZE`, row counts.
- Projection to DTO, no tracking, paging in SQL, no N+1.
- Index matches the filter and sort (equality columns first); no redundant index added.
- Cache only after the query is optimised, with a written invalidation rule.

## Integration with an external API

- ★ Timeout on every call; retries only for idempotent calls, with backoff.
- ★ Behaviour when the provider is down is written (degrade, queue, fail fast).
- Provider code in Infrastructure behind a port; secrets in the secret store.
- Only the needed data leaves; personal data reviewed.
- Calls logged with correlation id; provider errors mapped to typed errors.

## Incoming webhook

- ★ Signature or secret verified; replayed requests rejected (timestamp window).
- ★ Idempotent: the event id is stored under a unique index; a repeat is a no-op.
- Answer fast; heavy work moved to a background step.
- Unknown event types logged and ignored, not 500.

## Background job

- ★ Safe with several instances (lease, lock, or a single scheduler).
- ★ Repeat-safe: checks state or dedupes before acting.
- Visible: last run, result, duration; failures alert.
- On serverless or scale-to-zero hosting: started by an external scheduler, not an in-process loop.

## Event between modules

- ★ Written through the outbox in the same transaction as the change.
- ★ Handlers idempotent; failures retried and then parked, never lost.
- Event carries ids and what consumers need, not entities; versioned when changed.

## Shared resource (stock, balance, limits, promo codes)

- ★ Named race guard: conditional `UPDATE … WHERE`, row version, or lock.
- ★ Test with parallel requests proves no oversell or negative balance.
- Idempotency key on the operation; the ledger or history explains every change.

## Architecture decision

- ★ ADR written: context, at least two real options, decision, consequences, cost.
- Enforcement named (test, CI rule, instruction); measurable review trigger.

## Release and deploy

- ★ Same versioned artifact as tested; migrations applied first and compatible.
- ★ Rollback is one action and was tried; smoke test runs after deploy.
- Risky behaviour behind a flag with an owner and a removal date.
- Someone watches errors and latency for a set time after release.

## Telemetry

- ★ Structured logs with trace id; no personal data or secrets in logs.
- Traces across HTTP, database and outbound calls; sampling set.
- Metrics for rate, errors, duration plus one business metric; alerts on symptoms with a runbook.

## Aggregate or value object (if the project uses DDD)

- ★ Invariants enforced inside; private setters; created by a factory that returns a result.
- Typed id; references other aggregates by id only; value objects immutable.
- One aggregate changed per transaction unless a reason is written.

## Large refactoring or debt paydown

- ★ Tests pin current behaviour before the first change.
- ★ Shipped in small steps, each releasable; no long-lived rewrite branch.
- Old and new paths have an end date; progress visible.
