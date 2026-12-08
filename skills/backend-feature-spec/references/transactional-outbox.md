# Transactional outbox

How a backend makes a database change and its follow-up work (a message to another system or another module) happen together, without a message bus and without in-process background loops.

## What it is

1. The use case saves its change and, in the **same `SaveChanges` (same transaction)**, inserts one row per follow-up into an `outbox` table in the module's schema: type, JSON payload, created at, attempts, next attempt at, processed at, last error.
2. Right after the commit, the request makes **one immediate attempt** to process its own rows, so the usual case has no delay.
3. A **dispatcher** processes what is left: it picks due rows (`processed_at is null and next_attempt_at <= now`, `FOR UPDATE SKIP LOCKED`, small batch), runs the handler for each type, marks it processed, or increases `attempts` and moves `next_attempt_at` forward with backoff. After the attempt limit the row stays failed and visible to an admin or a log alert; nothing is silently dropped.
4. Handlers are **idempotent**: a row may be processed twice (a crash between the side effect and the mark), so the receiver gets a stable key (the outbox row id or a business key) and ignores a repeat, or checks the target state first (the project's idempotency rules, section 3).

The outbox table, the dispatcher, and the handler registry are shared code in `BuildingBlocks.Infrastructure` (see the module rules, "Shared building blocks"); each module owns its outbox rows and its handlers.

## Running the dispatcher on Cloud Run

Cloud Run scales to zero and may stop CPU after a response, so an in-process loop, a hosted service timer, or Hangfire is not reliable there. Use:

- one protected internal endpoint per backend, for example `POST /internal/outbox/dispatch`, that processes due rows of every module and returns quickly when there are none;
- **one Cloud Scheduler job per backend** that calls it every minute with an OIDC token of a service account, checked by the endpoint;
- no MassTransit, no paid broker, no separate Cloud Run Job for the dispatcher (a call into the running API is cheaper and faster than starting a job).

Cloud Scheduler gives three free jobs per billing account; one outbox entry per backend fits that budget. Merge other periodic work into existing jobs instead of adding entries.

## When to propose it

Propose an outbox in the SDD design when a use case:

- writes to the database **and** has an external side effect that must not be lost or sent for a change that rolled back: sending an order to an ERP, a Telegram or e-mail notification, revalidating the public site, calling a payment or delivery API, uploading to a CDN;
- must tell **another module** about a change asynchronously (an integration event), when that module reacts in its own transaction;
- today calls the external system **before or after `SaveChanges` without a retry**, or calls `SaveChanges` twice to record "sent" status, or swallows a failed send;
- retries a side effect by hand (a «Retry» button) because the first attempt is sometimes lost.

## When not to use it

- The work is part of the same transaction and module: change both aggregates in one `SaveChanges` instead.
- A read-only call, or a side effect whose loss does not matter (a log line, a metric).
- The caller needs the external result synchronously to answer the user (a payment form, a live price from the supplier): call it directly and show the error; add an outbox only for the follow-up after success.
- A bulk import or a scheduled sync that already re-runs from its source: it is idempotent by design.

## In the SDD

The design names the outbox message types, their payload, the handler and its idempotency key, the retry limit, what the admin sees for a failed row, and the test plan: a unit test of the handler, and an integration test that the row is written in the same transaction and processed once.
