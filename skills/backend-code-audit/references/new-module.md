# New Module Review

For a new module, from boundaries to CI. Levels and marks: `reviews/README.md`. Each feature inside the module still goes through [new-feature](new-feature.md).

## 1. Is the module needed, and where are its boundaries?

| # | Question | Good looks like |
|---|---|---|
| ★ NM1 | One business responsibility and a business name? | Can be explained in one sentence to a non-developer |
| ★ NM2 | Checked that it is not part of an existing module? | Data and rules that must change together stay together |
| ★ NM3 | Written: data it owns, data it receives, what it exposes? | Short table in the design doc |
| NM4 | Domain model style chosen deliberately? | Rich domain where rules can be broken; plain CRUD elsewhere |
| NM5 | Read models or separate read storage only for a measured slow screen? | Otherwise plain queries to DTOs |
| NM6 | Significant decision recorded? | ADR for the new boundary |

## 2. Structure and registration

| # | Question | Good looks like |
|---|---|---|
| ★ NM7 | Same layout as its neighbours? | Api / Application / Domain / Infrastructure / Contracts (or the project's equivalent) |
| ★ NM8 | Registered with one call from the host? | `Add<Module>Module()` / `Map<Module>Endpoints()`; the host holds only composition |
| ★ NM9 | Feature folders from day one? | No type folders, no dumps |

## 3. Data and links

| # | Question | Good looks like |
|---|---|---|
| ★ NM10 | Own schema, own data context, no keys or joins into other schemas? | As listed |
| ★ NM11 | Links to other modules only through contracts and events; no cycles? | As listed |
| NM12 | Contracts hold only what others need? | Ids, simple DTOs, events; no entities |
| NM13 | Needs other modules' data for search? | Local copy kept fresh by events, not joins |

## 4. Security, CI, operations, docs

| # | Question | Good looks like |
|---|---|---|
| ★ NM14 | Module declares its own permissions; endpoints closed by default? | As listed |
| ★ NM15 | Architecture tests, schema isolation and endpoint inventory cover it automatically? | No per-module test code needed |
| NM16 | Its tests run in CI's affected selection? | As listed |
| NM17 | Logs and traces carry the module name; background jobs visible? | As listed |
| NM18 | New infrastructure or paid API costed? | Monthly cost now and at ×10 |
| ★ NM19 | System map, module map and diagrams updated in the same change? | As listed |
