# Database audit checklist

Use this list in every feature audit that touches persistence and in every general backend audit. The rules themselves live in the project's `docs/sdd/standards/database-rules.md` (template: [database rules](database-rules.md)); this file says how to find violations. Report each finding with file and line, the rule number, what goes wrong for users or data, and the fix.

Scope searches by path (`rg <pattern> src/Modules/<Module>`); exclude `Migrations/`, `bin/`, `obj/`.

## 1. Queries

| Look for | Search | Finding when |
| --- | --- | --- |
| Tracking reads | `rg -l "ToListAsync\|ToArrayAsync\|FirstOrDefaultAsync" <Queries and readers>` then check each for `AsNoTracking` or `Select` | A query path returns entities without `AsNoTracking`; a "read repository" type that tracks |
| N+1 | Loops whose body awaits a `DbContext`, repository, or `SaveChanges` call (`rg -n -A8 "foreach \(" ...` and read the body) | Any loop over rows from data; not a loop over a fixed handful of items |
| Repository calls that save | `rg -n "\.(AddAsync\|AddRangeAsync\|UpdateAsync\|UpdateRangeAsync\|DeleteAsync\|DeleteRangeAsync)\(" src` on repositories built on a base that calls `SaveChanges` inside | Called inside a loop (one commit per row) or together with other writes (see 3) |
| Whole table in memory | `ToListAsync()`/`ToDictionaryAsync()` without `Where` on growing tables, followed by LINQ filtering, searching, or paging | On an HTTP path, especially a public one; note whether a cache exists |
| Unbounded lists | List endpoints without `Skip`/`Take` | Not documented as an export |
| Entity loaded to map | Query handler that loads entities and maps in memory | A projection would do |

## 2. Indexes and search

| Look for | Search | Finding when |
| --- | --- | --- |
| Non-indexable search | `rg -n "ToLower\(\)\.Contains\|ToUpper\(\)\.Contains\|\.Contains\(search\|\.Contains\(term" src` | Always: replace with per-word `ILIKE` |
| Search without word split | Handlers with a `Search`/`SearchTerm` parameter that pass the whole string to one `ILIKE` | Several words do not each match |
| Missing trigram index | For each searched column, `rg "gin_trgm_ops" <Configurations>` and the model snapshot | Searched column has no `gin` + `gin_trgm_ops` index; `pg_trgm` extension not declared |
| Missing index for a list | The `Where`/`OrderBy` of paged lists against `HasIndex` in configurations | Growing table filtered or sorted on unindexed columns; composite index with the range or sort column before equality columns |
| Redundant index | Snapshot: single-column index `(A)` next to composite `(A, ...)` | Not the only FK index |
| Unused index | Needs production statistics (`pg_stat_user_indexes`, query in the rules); never guess from code | Ask the owner to run the read-only query |
| Full rewrite of a table | `ExecuteDeleteAsync()` of a whole table followed by re-insert | Scheduled rebuilds (index churn, empty reads) |
| Hand-written SQL | `rg -n "migrationBuilder.Sql\|ExecuteSqlRaw\|FromSqlRaw" src` | FK or filter without index, string-concatenated values |

## 3. Transactions

| Look for | Finding when |
| --- | --- |
| More than one `SaveChangesAsync` in one handler or job step | No explicit transaction around them and a partial result is harmful |
| Auto-saving repository calls (see 1) followed by more writes | Same as above: the first call already committed |
| `ExecuteDelete`/`ExecuteUpdate`/raw SQL + `SaveChanges` | Not in one `BeginTransaction` |
| HTTP or other external call between two saves, or inside a transaction | Not through the outbox |
| Upload to storage + database row | No compensation on database failure |
| Long job | One transaction for the whole job (locks for minutes), or steps that are not safe to re-run |

For each writing use case, write down what is saved, in how many commits, and what the data looks like if the process dies between them. State what the outbox already covers.

## 4. Concurrency

| Look for | Finding when |
| --- | --- |
| Read, check, write on shared state (status, counter, stock, balance, claim) | No conditional update, row version, or lock |
| Create with "does it exist?" check | No unique index, or no `catch` of the unique violation (the second request gets 500) |
| Idempotency key | Missing on a create the client may repeat |
| Jobs and manual "run now" buttons | The same job or two jobs writing the same table can run at the same time without an advisory lock or a scheduler group |
| Admin edit forms | No row version: the last save silently overwrites the first (report as low unless several people edit the same data) |
| `MAX(x) + 1` | Used for a number that must be unique |

Record what already protects each hot spot (`xmin`, `IsConcurrencyToken`, `FOR UPDATE SKIP LOCKED`, unique indexes) so the report also says what is fine. For each finding name the chosen method: atomic conditional update, optimistic, or pessimistic locking, and why.

## 5. Migrations

| Look for | Finding when |
| --- | --- |
| `Migrate(`/`MigrateAsync(` outside the migration job | Any call at API startup |
| Deploy workflow | Migration not a separate step before the service deploy, not single-instance, or the deploy does not wait for it |
| Destructive changes | A migration drops or renames a column or table the previous release still uses (no expand, then contract) |
| Locks | No `lock_timeout`; a large-table index without `CONCURRENTLY` |
| Applied migrations | An already applied migration edited |
| Review | No idempotent SQL script produced for review (recommendation, not a blocker) |
