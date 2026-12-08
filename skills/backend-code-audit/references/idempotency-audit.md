# Idempotency audit checklist

Use this list in every feature audit with a write operation, an outbox handler, a webhook, a scheduled task, or an import, and in every general backend audit. The rules live in the project's `docs/sdd/standards/idempotency-rules.md` (template: [idempotency rules](idempotency-rules.md)); this file says how to find gaps. Report each finding with file and line, the rules section, what a repeat does to data or people (a second payment, a second Telegram message, a second order in 1C), and the fix.

Scope searches by path (`rg <pattern> src/Modules/<Module>`); exclude `Migrations/`, `bin/`, `obj/`.

## 1. Inventory

List every write endpoint and every at-least-once handler once, grouped where the verdict is the same:

- Endpoints: `rg -n "Map(Post|Put|Patch|Delete)\(" src` (or `[HttpPost]` and the like in controllers).
- Outbox handlers: `rg -n "IOutbox(Message)?Handler" src`.
- Webhooks: `rg -n -i "webhook|update_id|X-Telegram-Bot-Api-Secret-Token|signature" src`.
- Scheduled tasks and jobs: the scheduler's task registry, `Host.Jobs`/`Host.Seed` commands, `rg -n "ITickWork|IScheduledTask|BackgroundService" src`.
- Syncs and imports: `rg -n -i "Sync|Import" src --glob "*Handler.cs" --glob "*Service.cs" --glob "*Job.cs"`.

For each one write what a repeat does today and the verdict (protected by what, acceptable and why, or a gap). Keep this table in the rules document, section «Audit».

## 2. Request keys

| Look for | Search | Finding when |
| --- | --- | --- |
| Creates that need a key | Endpoints from the inventory that create money, stock movements, orders, numbered documents, payroll, public form submissions, offline-queue sends, or send anything outside | No `Idempotency-Key` header or `requestId` field |
| Key not stored with the result | The handler's `SaveChanges` and the key's entity | The key is saved in a separate commit, or only in memory or a cache |
| Missing unique index | `rg -n "RequestId|IdempotencyKey" <Configurations>` and the model snapshot | No unique index (a partial one `WHERE ... IS NOT NULL` for an optional column) |
| Race answered with 500 | `catch (DbUpdateException` near the key | The unique violation of a racing copy is not caught, or caught without reading the winner |
| Reused key with other data | The lookup branch | A repeat with other data silently returns the first result where the rules require 409, or creates a second row |
| Key lifetime | Cleanup task for idempotency records | Records never expire where they grow per request, or expire before a client may retry |
| Contract | The OpenAPI operation | The header or field and the 409 answer are not documented |

## 3. Transitions and natural idempotency

| Look for | Finding when |
| --- | --- |
| Send, close, cancel, publish, retry actions | A repeat sends the e-mail or message again, adds a second history row, or answers 500 instead of the current state |
| Delta writes (`+=`, `Quantity + n`, append to a ledger) behind a `PUT` or a retryable call | No key or operation id; a retry applies the delta twice |
| Deletes | A second delete answers 500 |

## 4. At-least-once handlers

| Look for | Finding when |
| --- | --- |
| Outbox handler | It writes rows or calls a system without first checking whether the work is done (a `SentAt`/`NotifiedAt`/status field) or without a dedupe key |
| Outbox completion | The handler's own state change and the outbox `ProcessedAt` are not saved in one transaction |
| External send with no dedupe key (Telegram, e-mail) | The duplicate window is not limited to a crash between send and commit, or a sent item can be sent again by a later run |
| Webhook | No check of an already handled event (`update_id`, event id, or the state it changes); a repeat answers non-2xx and the sender keeps retrying |
| Scheduled task | Two runs can overlap (no advisory lock or group), or a rerun for the same period repeats work (no period marker or per-item state) |
| Sync and import | Blind inserts instead of an upsert by the source's natural key; a rerun of the same file or period adds rows |

## 5. Tests

| Look for | Finding when |
| --- | --- |
| Repeat test | No test that a repeat with the same key returns the first result and saves and sends nothing |
| Race test | No integration test (real PostgreSQL) with two parallel requests and one key |
| Handler test | No test that a handler run twice with one message makes one side effect |
