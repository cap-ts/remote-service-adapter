# @cap-ts/remote-service-adapter

[![Version npm](https://img.shields.io/npm/v/@cap-ts/remote-service-adapter.svg)](https://www.npmjs.com/package/@cap-ts/remote-service-adapter)

> **A CAP service implementation that turns CDS projections and views into working OData endpoints over remote
> backends (read, write, actions), without per-entity handler code.**
> `@sap/cds` ^9.9.1 or ^10, plain CommonJS output, TypeScript typings included.

## 📦 About

`@cap-ts/remote-service-adapter` exports one class, `RemoteApplicationService`. Make it the implementation of a CDS
service (annotate the service `@remote`, or extend the class) and every entity of that service is served from the
entity's source: a remote OData V2 / V4 service, a SOAP service (via `@cap-ts/soap-adapter`), another CAP service of the
same application, or the database. The service reads the mapping from the projection itself (aliases, calculated
columns, association paths, structured fields, the projection's `where`) and translates every request to the backend's
names and every answer back.

What you get without writing a handler:

| Area | Features |
| --- | --- |
| Reading | Hybrid `$filter` push-down, field aliases, calculated columns, association path columns, structured fields, the projection's own `where`, `$expand` across services, `$search`, `$orderby`, paging, `$count`, DISTINCT / GROUP BY / aggregates, JOIN views, static data |
| Filters through associations | `_A/_B/Field eq 'v'` and OData `any()` through to-one and to-many associations, answered by key semi-joins instead of full reads |
| Reads by key | A filter that pins the source key (or lists several keys) becomes one read by key per key; unknown keys answer 404 |
| Writing | CREATE / UPDATE / DELETE on the projection written to its source; write rules checked before the backend is written; deep writes; non-CRUD APIs (every change a POST) |
| Operations | Bound and unbound actions / functions forwarded to the source operation |
| Backend quirks | Opt-in annotations for fields a backend cannot filter, flags it cannot compare, date-time fields exposed as dates |
| Operations support | `[remote]` log line of every backend request, request-scoped tracing, secret redaction |

It has no authentication or authorization model of its own (CAP's `@requires` / `@restrict` apply as usual), no
business logic and no override seams: bespoke behavior goes into ordinary CAP handlers of your service.

---

## 📑 Table of Contents

📥 [Installation](#-installation)\
🧭 [How it works](#-how-it-works)\
⚡ [Quick start](#-quick-start)\
🏷️ [Annotation reference](#️-annotation-reference)\
📝 [Modelling reference](#-modelling-reference)\
🔍 [Reading data](#-reading-data)\
🔗 [Filters through associations](#-filters-through-associations)\
🔑 [Reads by key](#-reads-by-key)\
🧠 [Caching](#-caching)\
✏️ [Writing data](#️-writing-data)\
⚙️ [Actions and functions](#️-actions-and-functions)\
🔌 [Class API](#-class-api)\
🧩 [CAP plugin: the `@remote` annotation](#-cap-plugin-the-remote-annotation)\
🧼 [SOAP backends](#-soap-backends)\
🛠️ [Configuration and logging](#️-configuration-and-logging)\
🤖 [AI agents and MCP](#-ai-agents-and-mcp)\
🚦 [Errors and results](#-errors-and-results)\
🚀 [Performance guide](#-performance-guide)\
🔒 [Boundaries and security](#-boundaries-and-security)\
🩺 [Troubleshooting](#-troubleshooting)\
⚠️ [Known limitations](#️-known-limitations)\
💬 [Support and feedback](#-support-and-feedback)\
📄 [License](#-license)

---

## 📥 Installation

[↑ Table of Contents](#-table-of-contents)

```bash
npm install @cap-ts/remote-service-adapter
```

The package registers itself as a CAP plugin (`cds-plugin.js`): no `require()` is needed for the `@remote` annotation.
`cds watch` and `cds build` pick it up. Importing the class (`import { RemoteApplicationService } from
'@cap-ts/remote-service-adapter'`) works either way.

| Peer | Version | Notes |
| --- | --- | --- |
| `@sap/cds` | `^9.9.1 \|\| ^10` | CAP runtime. Node.js >= 20 (cds 10 needs >= 22). |
| `@cap-ts/soap-adapter` | `^0.4.0` | Used at runtime only for services of `kind: 'soap'`; a required peer because the SOAP dispatch imports it. |
| `@sap-cloud-sdk/connectivity`, `@sap-cloud-sdk/http-client` | `^4.7.0` | Destination lookup and HTTP for `@cap-ts/soap-adapter`. |
| `@cap-js/cds-types` | `>=0.18.0`, optional | TypeScript types for `@sap/cds`. |

No runtime `dependencies` of its own (everything else is a peer or a Node.js built-in).

---

## 🧭 How it works

[↑ Table of Contents](#-table-of-contents)

```diagram
Client (OData V4 / Fiori)
      │
      ▼
Your CAP service (implementation: RemoteApplicationService, via @remote or a subclass)
      │  READ / CREATE / UPDATE / DELETE / actions of every entity
      ▼
RemoteApplicationService: query in local names → query in source names → backend → rows in local names
      │  cds.connect.to() / a service of this application / cds.db / soap.read()
      ▼
Backends: OData V2 / V4, SOAP (@cap-ts/soap-adapter), other CAP services of this application, the database
```

For every request the service:

1. Splits the `$filter` into the part the backend can evaluate (pushed) and the rest (evaluated in memory).
2. Translates the pushed part, `$select`, `$orderby`, keys and paging to the source's names.
3. Sends the query to the service that owns the source entity (paging through the backend when it needs every row).
4. Maps the answer back: aliases, calculated columns, structured fields, association paths, `$expand`.
5. Applies what was not pushed (filter, `$search`, sort, paging, `$count`) and prunes to the requested shape.

Services can be stacked: a projection on an entity of another `@remote` service is served the same way, and each layer
pushes down what it can to the layer below.

---

## ⚡ Quick start

[↑ Table of Contents](#-table-of-contents)

**1. Configure the external service** (`package.json` or `.cdsrc.json`):

```json
{
  "cds": {
    "requires": {
      "RemoteOrders": {
        "kind": "odata-v4",
        "model": "srv/external/RemoteOrders",
        "credentials": { "destination": "ORDERS_DESTINATION" }
      }
    }
  }
}
```

`kind` is `odata`, `odata-v2`, `odata-v4` or `soap`. It decides the `$search` case rule and, for `soap`, the dispatch.

**2. Declare the projection service, annotated `@remote`:**

```cds
using { RemoteOrders } from './external/RemoteOrders';

@remote
service OrderService {
    entity Orders as projection on RemoteOrders.Orders {
        key ID,
        OrderName as Title,              // alias: local Title <-> remote OrderName
        Amount,                          // same name
        _Customer.Name as CustomerName,  // to-one association path
        _Items                           // association, for $expand
    };
}
```

**3. Run `cds watch`.** `GET /odata/v4/order/Orders` is live: no handler file.

**Alternative: extend the class**, when the service also needs handlers of its own:

```ts
// srv/OrderService.ts
import { RemoteApplicationService } from '@cap-ts/remote-service-adapter';

export class OrderService extends RemoteApplicationService {
    async init(): Promise<void> {
        // Handlers registered here run BEFORE the generic ones (READ, writes, operations of every entity).
        this.before('CREATE', 'Orders', (req) => { /* validation, derived values */ });
        await super.init();
    }
}
```

With a handler file (or `@impl`, or `cds.requires.<Service>.impl`), the plugin leaves the service alone.

---

## 🏷️ Annotation reference

[↑ Table of Contents](#-table-of-contents)

Every annotation goes on the definition it describes, in the local (projection) service.

| Annotation | On | Effect | Section |
| --- | --- | --- | --- |
| `@remote` | service | Makes `RemoteApplicationService` the service's implementation (CAP plugin). | [CAP plugin](#-cap-plugin-the-remote-annotation) |
| `@response.data: [ {...} ]` | entity | Static rows: returned as they are, no backend call. Not writable. | [Static data](#static-data) |
| `@remote.paging: false` | entity / service | A read of every row of a remote source (in-memory filter, no limit) is one request, as before this package paged such reads. For a backend that can not page. | [Reading data](#-reading-data) |
| `@remote.filter.local` | element / entity | Request `$filter` and `$search` on the element run in memory. On the entity: every element whose source field the backend declares not filterable (OData V2 `@sap.filterable: 'false'`, OData V4 `Capabilities.FilterRestrictions.NonFilterableProperties`); `@remote.filter.local: false` on an element opts it out. | [Fields the backend cannot filter](#fields-the-backend-cannot-filter) |
| `@remote.cache: true` / `false`, `@remote.cache.ttl: <seconds>` (`@remote.cache: { ttl: 60 }`) | entity / service | Opt-in cache of reads by key of the entity (service: all its entities); `false` on an entity opts out. For a GROUP BY / DISTINCT entity it also enables the aggregate cache. | [Caching](#-caching) |
| `@remote.cache.invalidates: [Orders, Items]` (`@remote.cache: { invalidates: [...] }`) | action / function | What a forwarded call drops from the caches and search copies: exactly these entities (`[]`: nothing). Without it a function drops nothing and an action drops its entity (unbound: every cache). | [Actions and functions](#️-actions-and-functions) |
| `@remote.warmUp`, `@remote.warmUp: { where, every, retry, limit, enabled, search }`, `@remote.warmUp: [ {...}, ... ]` | entity | Read the entity when the server starts and again before the caches the read filled expire, so users find them filled. `where`: a CDS expression or a string; one read per record. `search: 'read'` / `'push'`: keep a copy of the rows for a case-insensitive `$search` on a backend without `tolower`. | [Warm-up](#warm-up-remotewarmup) |
| `@remote.search.rank`, `@remote.search.rank: { by, columns, orderBy, maxRows }`, `@remote.search.rank: false` | entity | Opt-in: `$search` results ordered by relevance before `$skip` / `$top`; the rows and `$count` stay those of an unranked read. `false` switches off what a projection inherited. | [Relevance ranking](#relevance-ranking) |
| `@remote.search.score` | virtual element | Filled with the row's 1-based rank in the ranked result when the request has `$search`, else `null`. | [Relevance ranking](#relevance-ranking) |
| `@remote.search.maxRows: <n>` | entity | Opt-in: a `$search` that matched more than `n` rows of this entity, whose association paths must be resolved, is refused (502) instead of read. | [Reading data](#-reading-data) |
| `@remote.budget: { requests, rows, seconds }` (`@remote.budget.rows: <n>`), `@remote.budget: false` | service / entity | The request budget of a request the client sends to this service (entity: to this entity), as `cds.query.remote.budget`, which fills the limits it leaves open; `false`: no budget. | [Per service and entity](#per-service-and-entity) |
| `@remote.maskBackendErrors: true` / `false` | service / entity | Backend error texts masked (or not) for a request the client sends to this service or entity, as `cds.query.remote.maskBackendErrors`. | [Per service and entity](#per-service-and-entity) |
| `@remote.pushdown: false` | calculated element | Filters on the element stay in memory (no boolean-flag push-down). For a plain element use `@remote.filter.local`. | [Calculated columns](#calculated-columns) |
| `@remote.operation: 'Name'` / `'<Service>.<Name>'` | action / function | Forwards to the bound operation `Name` of the source entity, or to the unbound operation of another service. | [Actions and functions](#️-actions-and-functions) |
| `@remote.write.asInsert: ['UPDATE', 'DELETE']` | entity | Sends these events as `INSERT` (POST) with the source keys in the body. | [Non-CRUD backends](#non-crud-backends) |
| `@remote.write.operation: { field, CREATE, UPDATE, DELETE }` | entity | Sets the source field `field` to the event's code in the body. | [Non-CRUD backends](#non-crud-backends) |
| `@remote.write.truncate` | entity / element | Cuts strings to the element's length before the write (`false` on an element opts out). | [Writing data](#️-writing-data) |
| `@remote.write.deep` | association | Data of the association is written with the parent (upsert per child row). | [Deep writes](#deep-writes) |
| `@remote.assert: (case when <cond> then '<message>' end)` | element | Check evaluated before the backend write; the first matching `when` is the error. | [Write rules](#write-rules) |
| `@remote.assert.args: [ ... ]` | element | Message arguments (`{0}`, `{1}`, ...) of `@remote.assert`: paths or `(<expression>)`. | [Write rules](#write-rules) |
| `@remote.assert.target` | to-one association | The target must exist (`ASSERT_TARGET`). | [Write rules](#write-rules) |
| `@remote.write.value: (<expression>)` | element | Value computed before the write when the data has none. | [Write rules](#write-rules) |

Standard annotations the service reads:

| Annotation | Effect |
| --- | --- |
| `@cds.search: false` / `true` (element), `@cds.search: { A, B }` (entity) | Which columns `$search` uses. |
| `@cds.query.limit: { default, max }` (source entity or its service) | Page size when every source row is read (GROUP BY, DISTINCT, association fetches). |
| `@sap.filterable: 'false'` (source element, from the EDMX) | Terms of the projection's own `where` on it are evaluated in memory; request filters with `@remote.filter.local`. |
| `@Capabilities.FilterRestrictions.NonFilterableProperties` (source entity, OData V4 EDMX) | The same for the listed properties. |
| `@odata.Type: 'Edm.Date'` (local element) | A date-time source value is delivered as a date, date literals are compared as days. |
| `@mandatory` (child element) | Checked on every child row of a deep write (CAP checks the root only). |
| `@readonly` | CAP drops client values; your handler may set them (backend-only values). |

---

## 📝 Modelling reference

[↑ Table of Contents](#-table-of-contents)

The local ↔ remote mapping comes from the projection's columns. Never hard-code remote field names in TypeScript.

```cds
entity Orders as projection on RemoteOrders.Orders {
    key ID,
    OrderName as Title,                           // alias
    Amount,                                       // same name
    virtual Flag : Boolean,                       // never requested from the backend
    left(OrderName, 2) as Prefix : String(2),     // calculated in memory
    case when Status = 'X' then true else false end as IsClosed : Boolean,   // boolean flag, filter pushed
    Address.City as City,                         // field of a structured element
    _Customer.Name as CustomerName,               // to-one association path, any depth
    _Items,                                       // association, $expand
    _Customer : redirected to Customers           // association to another entity of this service
} where Kind = 'A';                              // the projection's own WHERE, applied to every read and write
```

| Element | Behavior |
| --- | --- |
| `Remote as Local` | Translated both ways. A remote field exposed under several names (`*` plus `Field as Alias`) is requested once and fills every name. |
| `virtual` | Never requested; filters on it run in memory. |
| Calculated (`<expr> as Name`) | Computed in memory from the source values: a CASE, or one function call (`left(Field, 2)` reads the source's `Field` even when the projection renames it). Its source fields are requested automatically. Never sent to the backend. |
| Boolean flag (`case when Field = 'v' then true else false end`) | Computed in memory; a filter `Flag = true / false` is pushed as `Field = 'v'` / `Field != 'v'`. |
| `exists` flag (`case when exists _Items then true else false end`) | The association is read for the rows of the answer, then the flag is computed in memory. See [Association flags (`exists`)](#association-flags-exists). |
| Structured field (`Struct.Field as X`) | The backend is asked for the structure, the answer flattened. Filters on it run in memory. Written back as `{ Struct: { Field } }`. |
| Path column (`_A._B.Field as X`) | Resolved across to-one associations at any depth, one batched key fetch per hop. A to-many hop or filtered segment requested explicitly is 501. |
| Association | Declare the ON condition (or managed keys). Used for `$expand`, path columns, filters through associations, write rules and deep writes. |
| `Date` element over a date-time source field | Delivered as `yyyy-mm-dd`; date literals compared with it are sent as day ranges. |
| `String(n)` | A `$search` word longer than `n` is not pushed for that column. |

### Static data

```cds
@response.data: [{ ID: 'A', Name: 'Alpha' }, { ID: 'B', Name: 'Beta' }]
entity Codes as projection on RemoteOrders.Codes { key ID, Name };
```

Returned without a backend call, never written. A request `$filter` (and `$count`) is evaluated on the rows in memory, like any
filter on a projection that cannot be pushed.

### JOIN views

```cds
entity OrderLines as select from RemoteOrders.Orders as o
    join RemoteOrders.Items as i on i.OrderID = o.ID and i.Status = 'Active'
    left join RemoteCustomers.Customers as c on c.ID = o.Customer {
        key i.ID, o.Title, i.Quantity, c.Name as CustomerName, i.Quantity * i.Price as Total : Decimal(15, 2)
} where o.Kind = 'STD';
```

Sources of any kind (remote OData, SOAP, CAP-served, the database), `inner` and `left` joins, any number of them:

- The terms of the request's `$filter` (and of the view's own `where`) that read plain columns of one source are pushed
  to that source (not to the right side of a left join, not `!=` / `not`, not when the filter has a top-level `or`), as
  are the constants an ON condition sets for the source it joins (`i.Status = 'Active'`).
- The inner joins before the first left join start at their most restricted source (the key of a read by key first,
  then the request's filter, the view's `where`, ON constants): `OrderLines('I1')` reads the item `I1` first, then its
  order by the join key. From the first left join on, the sources are read in the order of the FROM. Every next
  source is read by the join keys of the rows found so far (`in` lists of 200 values).
- Each source contributes at most `cds.query.remote.join.maxRows` rows (default 5000, read in pages of its
  `@cds.query.limit.max`); more is a 502 asking for a `$filter`.
- The rows are joined here (inner: every ON condition holds, constants included; left: a row without partner keeps its
  columns `null`), then the view's columns (plain columns and expressions), its `where`, the request's `$filter`,
  `$search`, `$orderby`, `$count`, paging, `$expand` and `$select` apply. A read by key without row is 404.
- 501: `right` / `full` / `cross` joins, a source joined without an equality to the others, a column or a filter that
  goes through an association, `exists` or a sub-select in a `where`. JOIN views are not writable.
- An application with a database compiles every view to SQL: annotate a JOIN view over a remote entity
  `@cds.persistence.skip` and `@cds.persistence.mock: false`. CAP gives `@cds.persistence.skip` only to a view with a
  plain `from` over a remote entity, not to a JOIN view. When `cds watch` (or `cds deploy --with-mocks`) mocks the remote
  services, it removes every `@cds.persistence.skip` except where `@cds.persistence.mock: false` is set, so without it
  the view is deployed and fails ("Invalid navigation ... having annotation @cds.persistence.skip").

---

## 🔍 Reading data

[↑ Table of Contents](#-table-of-contents)

### `$filter` push-down

The WHERE is split at its top-level `and`. Each term is pushed to the backend when it only reads plain mapped fields;
otherwise it is evaluated in memory after the fetch. Evaluated in memory: virtual, calculated, path and unmapped
fields, structured fields, fields with `@remote.filter.local`, and (for SOAP) any function. The in-memory evaluator
understands `and` / `or` / `not`, comparisons, `[not] in`, `[not] like`, `[not] between`, `is [not] null`, `exists`
(OData `any()`), and the functions `contains`, `startswith`, `endswith`, `indexof`, `tolower` / `toupper`, `length`,
`trim`, `substring` (zero-based, a negative start counts from the end), `concat`, `replace`, `left`, `right`,
`coalesce` / `ifnull`, `round`, `floor`, `ceiling`, `abs`, `year`, `month`, `day`.

**Query semantics.** Every query answers what the database would answer for the same rows (CAP's semantics), whether
it is computed here or by the backend: `=`, `<>`, `<`, `>`, `<=`, `>=`, `in`, `like` and `between` are unknown for a
null value (also under `not`), `!=` / `==` are two-valued (CAP), `= null` is `is null`; a function of a null value is
null (`concat` with a null argument too); `like` is case-sensitive; null sorts lowest (first ascending, last descending)
unless `nulls first` / `nulls last` says otherwise. A remote OData service is two-valued, so a term it can not answer
the same way is rewritten or kept in memory (table below). The package's CQL conformance suite checks this against a
database for a remote, a CAP-served and a layered source.

Pushed in a backend-friendly form:

| Request term | Sent as |
| --- | --- |
| `F <> v` (to a remote OData service) | `F ne v and F ne null` (`ne` alone matched rows without a value) |
| `F is null` / `F is not null` | `F eq null` / `F ne null` |
| `F not in (a, b)` | `F ne a and F ne b and F ne null` |
| `F like 'v%'` / `'%v'` / `'%v%'` / `'v'` | `startswith` / `endswith` / `contains` / `eq`; any other pattern, `not like`, `not between` and a `not` over a condition: in memory |
| `Prefix = 'AB'` on `left(Field, 2) as Prefix` | `startswith(Field, 'AB')` |
| `IsClosed = true` on `case when Status = 'X' then true else false end as IsClosed` | `Status = 'X'` (`false`: `Status != 'X'`) |
| `Day >= 2026-09-28` on a `Date` element over a date-time source | `Day >= 2026-09-28T00:00:00Z` (only `>=` / `<=`; `=` becomes the day range) |
| The same condition twice (e.g. from two stacked layers) | Once |
| A literal comparison that is false (`'1' = '2'`, written by CAP for a restriction whose `$user` attribute is missing) | Nothing: the answer is empty, the backend is not called |

If the backend rejects the pushed filter (an error with `400` or `filter` in it, or an association path complaint),
the read is repeated without the filter, with the fields the WHERE reads, and the whole WHERE is applied in memory.

A read whose filter is (partly) evaluated in memory needs every row the pushed part leaves: `$top` is not sent. Such a
read, and every other read of a remote source without a limit (for example the read of a projection on another entity
of this package, which asks that entity for every row), first asks for one page of the source's
`@cds.query.limit.max` (entity, then service, then `cds.query.limit.max`, else 1000) with the count, in the backend's
own order. When that is every row (the usual case) it is the answer. A longer answer is read again in pages ordered by
the source key, up to `pagesInParallel` at a time: a single request for every row can exceed what the backend answers
at once (S/4: HTTP 500 `SYSTEM_NO_ROLL`). One request without paging, as before: `@remote.paging: false` on the entity or
its service, `cds.query.remote.paging: false`, a source without key, or a backend that rejects the page request (400).

A filter or sort on an element that `$select` leaves out works, also on a calculated or path element (its source
fields are read): rows are filtered and sorted before they are pruned. A sort the backend does completely keeps the
backend's order.

A projection on an entity of another service of this package (a layered model) may rename its elements
(`Item as ItemKey`): columns, `$filter`, `$orderby` and keys go to that entity in its own names.

### Fields the backend cannot filter

OData V2 services declare some fields `sap:filterable="false"` and ignore a `$filter` on them without an error (every
row comes back); OData V4 services list them in `Capabilities.FilterRestrictions.NonFilterableProperties`. Opt in to
in-memory evaluation:

```cds
@remote.filter.local                                   // every field the source declares not filterable
entity Entries as projection on Remote.Entries {
    *,
    @remote.filter.local: false Note                   // ...except this one: pushed
};

entity Tasks as projection on Remote.Tasks {
    key ID, Owner,
    @remote.filter.local Label                         // just this element, whatever the EDMX says
};
```

The read then fetches every row the rest of the filter leaves, so opt in where that set is small (for example when
another pushed term restricts it to one user's rows). Terms of the projection's own `where` on such fields are always
evaluated in memory, without annotation. `$count`, paging and sorting are applied after the in-memory filter.

The V4 list names the fields of the entity it is on. CDS copies it unchanged to projections above, so on a layer that
renames such a field annotate the layer whose source is the external entity, or the element itself.

### The projection's own WHERE

```cds
entity OpenOrders as projection on RemoteOrders.Orders {
    key ID, Amount, _Customer.ValidTo as CustomerValidTo
} where Status != 'CANCELLED' and _Customer.ValidTo >= current_date;
```

- Plain source fields are pushed with the request's filter (they need not be projected).
- To-one association paths are resolved and evaluated in memory.
- `$user`, `$user.<attribute>`, `$now`, `current_date`, `current_time`, `current_timestamp` take the request's values.
- Reads by key re-check every term in memory; a row that fails is 404. Projections on top inherit the filter.
- Writes respect it: CREATE fills `Field = 'v'` terms (a different value is 400), UPDATE / DELETE of a row outside is 404.
- What can be neither pushed nor evaluated (`exists`, a sub-select, `$at`, a to-many or filtered path, `like` /
  `between` / an unknown function in an in-memory term) is 501, never ignored.

### Paging and `$count`

- `$top` / `$skip` go to the backend only when nothing is evaluated in memory afterwards; otherwise every row matching
  the pushed part is read and the page is cut here (logged once per entity as a warning on `cds.log('remote')`).
- `$count` is always a number. It is the backend's count when nothing is filtered in memory, else the count after local
  processing. OData V2 sends its count as text; the service converts it.
- A count only (`$top=0&$count=true`) is one `GET <Entity>/$count?$filter=...`: no rows move. Fallbacks: one row plus
  the total, then reading in pages. A count never reads every row in one request. With a `$search` sent to the backend
  as the search itself (see `$search`), one row and the backend's count of the matches are read; otherwise the matches
  are read and counted here. The count only always agrees with the rows a read with a page returns.
- When every source row is needed (GROUP BY, DISTINCT, association fetches of a stacked service), the source is read in
  pages of its `@cds.query.limit.max` (entity, then service, then `cds.query.limit.max`, CAP default 1000), ordered by
  the source key, until the backend's total is reached. A backend that caps its pages below that size just needs more
  pages. Ending short of the total is a 502, never a partial result.
- A page past the end returns `[]` with the full `$count`.
- `$orderby` with `$top` / `$skip`: the backend sorts, so the page is the right one. The leading sort terms on plain
  elements are sent in the source's names (also CAP's implicit key order, which CAP adds to every paged OData request).
  A backend that rejects the sort (400) is asked again without it, and the page is sorted among itself. An explicit
  sort on a path or calculated element is applied here over every row, after one count request, for at most 5000 rows;
  above that the page is read as before and sorted among itself (logged on `cds.log('remote')`). CAP's implicit key
  order never causes a read of every row.
- In-memory sorts compare numeric elements as numbers, also when the values arrive as strings.

### `$expand`

- Declare the association; `$expand=_Items` becomes batched `<key> in (...)` reads of the target (at most 200 parent
  keys per request), grouped per parent. Nested expands, `$filter`, `$orderby` and `$count` inside the expand work.
- Children the backend delivered inline are mapped, filtered, limited and expanded further in place.
- A target served by another `RemoteApplicationService` is read without a page limit, in pages up to its total.
- A managed to-one association is joined on its foreign key elements (`<assoc>_<key>`); an association from an EDMX
  model without ON condition joins on the key names it shares with its target.
- A backend that rejects the expand query is asked again without columns, filter and order.
- A query's expand in CQL's infix form (`_Orders[Status = 'O' order by Amount desc limit 1] { ID as OrderID }`) gets
  its filter, order and limit per parent like OData's; each expanded row has exactly the expand's columns, aliases
  included (keys read only to match the rows to their parents are not part of it). A `*` keeps every column.

### Path columns

`_A._B.Field as X` is resolved after the main read: one batched key fetch per hop level for all rows. To-many hops and
filtered segments are 501 when requested in `$select`, `$filter` or `$orderby` (left out otherwise). `$orderby` on a
path sorts by the resolved value.

### Columns of a handler's query

A handler that reads through the service (`this.run(SELECT ...)`) can name path columns, aliases and expressions,
as with any CAP service:

```js
const row = await this.run(SELECT.one(Orders).columns(
    'Amount as Total', 'Customer.Name', 'Customer.City as Town', { func: 'upper', args: [{ ref: ['Customer', 'Name'] }], as: 'Loud' }
).where(key));
// { Total: 10, Customer_Name: 'Acme', Town: 'Berlin', Loud: 'ACME' }
```

The source is read with plain columns: the elements these columns read, and an `$expand` of every association a path
goes along (for every source kind: database, CAP-served, OData, SOAP, and JOIN views). The answer has them under CAP's
names: the alias, else the path joined by `_`; `null` when the association has no target. Expressions are computed in
memory after the read: literals, elements, to-one paths, `||`, `+ - * /` (a null operand gives null), CASE and the
functions evaluated in memory (`upper`, `lower`, `concat`, `substring`, `left`, `right`, `length`, `trim`, `replace`,
`coalesce`, `round`, `floor`, `ceiling`, `abs`, `year`, `month`, `day`, `contains`, `startswith`, `endswith`, ...).

| Column form (query) | Database / CAP-served source | Remote OData / SOAP source |
| --- | --- | --- |
| Element `Field` | Supported | Supported |
| `*` | Supported | Supported |
| Path along to-one associations `Assoc.Field`, `A.B.Field` | Supported, as `Assoc_Field` | Supported, as `Assoc_Field` |
| Path with an alias `Assoc.Field as X` | Supported, as `X` | Supported, as `X` |
| Alias on an own element `Field as X` | Supported, as `X` | Supported, as `X` |
| `expand`: `{ ref: ['Assoc'], expand: [...] }`, with or without alias | Supported, nested object / array | Supported, nested object / array |
| Expression with alias: `upper(Field) as X`, `A * B as X`, `A || '-' || B as X`, CASE, `1 as One`, paths inside | Computed in memory | Computed in memory |
| Aggregates (`count`, `count_distinct`, `sum`, `avg`, `min`, `max`), with or without `groupBy` / `having` | Computed in memory (see Aggregates of a query) | Same |
| Path over a to-many association, with an infix filter, ending on an association or structure | **501** naming the column | **501** naming the column |
| `inline`: `Assoc.{ Field }` | **501** (name each path instead) | **501** (name each path instead) |
| Expression without alias; a function or operator not listed above (comparison outside a CASE, `exists`, a sub-select); an expression as a function argument; `$user` / `$now` | **501** naming the column | **501** naming the column |

Path columns of the query are 501 on DISTINCT / GROUP BY projections (aliases and expressions are computed on the
aggregated rows).

### Calculated columns

Computed in memory on the source values: a CASE expression (simple or searched; conditions with comparisons, `and` /
`or` / `not`, `in`, `is null`), or one function call (`left(Field, 2)`, `concat(A, B)`, `coalesce(A, B)`, any function
listed above, also inside an expression). Operators outside a CASE (`A || B`, `A + B`) are not computed: write
`concat(A, B)`, or compute the value in a handler. A calculated element of an association target served by another `RemoteApplicationService` is computed by that service.
An association whose ON condition uses a calculated column is resolved with the computed value.
`@remote.pushdown: false` keeps filters on a calculated column in memory, for a backend that mishandles the comparison
of its source field (for example `Status != 'X'`).
A calculated column that reads a path across a to-many association (`coalesce(_Items.ID, 'none')`) is 501 when
requested in `$select`, `$filter` or `$orderby`: test the association with `exists` instead.

### Association flags (`exists`)

```cds
@remote
service OrderService {
    @readonly entity Orders as projection on RemoteOrders.Orders {
        *,
        _Items : Association to many Items on _Items.OrderID = $self.ID and _Items.Status = 'Active'
    };
    @readonly entity Items as projection on RemoteOrders.Items;
}

@remote
service OrderOverview {
    @readonly entity Orders as projection on OrderService.Orders {
        *,
        case when exists _Items then true else false end as HasActiveItems : Boolean,
        case when exists _Items[Quantity > 10] then true else false end as HasLargeItems : Boolean,
        exists _Items._Product[Blocked = true] as HasBlockedProduct : Boolean
    };
}
```

- `exists <association>` is true when the association has at least one row. Constant terms of its ON condition
  (`_Items.Status = 'Active'`) and infix filters (`[Quantity > 10]`) apply. Paths of any depth work, through to-one
  and to-many associations.
- Each association is read once for all rows of the answer, in batched key reads (one per hop and 200 parents), and
  only when the query asks for the flag.
- `$filter` and `$orderby` on the flag are evaluated in memory, on every row the pushed part of the filter leaves.
- A flag no filter or sort needs is computed after the page is cut: for the rows of the answer only.
- A read that computes a flag for more than 5000 rows is refused (**502**, "narrow it down with `$filter` or
  `$search`"): the association of every row would be read. A read of every row (a filter on the flag, or a layer above
  that filters on it) is counted first, so it fails in about one request; with `$search` the rows the search leaves
  are checked. A filter `Flag = true` is answered by a semi-join instead (Filters through associations), so a projection
  `where HasActiveItems = true` over tens of thousands of orders works when the association's target is small enough for
  `cds.query.remote.semiJoin.maxRows` (with the key set cache, every later request answers from memory). The flag of
  the rows such a filter leaves is `true` without reading the association again, and the 5000-row limit does not apply
  to it.
- A `$expand` of the same association keeps its own `$select`, `$filter` and `$top`.
- The association may also be one of the source only, when the projection lists its columns and leaves it out
  (`entity ActiveOrders as projection on OrderService.Orders { key ID, case when exists _Items then true else false end as HasActiveItems : Boolean }`).
- 501 when the query names the flag and it cannot be computed: the association is an element of neither the projection nor its source,
  an infix filter reads a path or contains `exists`, `exists` on a sub-select or inside a function call, or a DISTINCT /
  GROUP BY projection. A read without `$select` leaves such a flag out.

### Structured fields

`Address.City as City` asks the backend for `Address` and flattens the answer. Filters, `$search` and the `left()`
push-down on structured fields run in memory. Writes send `{ Address: { City } }`.

### `$search`

OData V4 syntax: words ANDed, `OR`, `NOT`, parentheses, `"phrases"`. Searched: string elements (keys included), to-one
path strings and calculated string columns; not LargeString, UUID, virtual, to-many paths, `String(n)` with n > 500.
Tune with `@cds.search`. The case rule follows the backend the data comes from (`cds.requires.<service>.kind`):
`odata-v2` case-sensitive, `odata` / `odata-v4` and local case-insensitive (`tolower`), `soap` matched here only
(every row is read, case-insensitive, nothing is pushed). A backend that rejects `tolower` (S/4:
`Filter function 'TOLOWER' not supported`) is remembered and searched case-sensitively: the first request is asked
again without it, and one line is logged per service and process, `[remote] - <Service> does not support the filter
function tolower: $search on it is case-sensitive from now on` (CAP's own warning with the backend's error is not
logged for it). For a case-insensitive search on such a backend, keep a search copy of the entity
(`@remote.warmUp: { search: 'read' }`, see [Warm-up](#warm-up-remotewarmup)).

A term with `&` must be quoted: CAP's OData parser ends an unquoted `$search` at `&`, also when it is sent as `%26`
(`$search=A%26B` searches for `A`). Send `$search="A%26B"` (`%22A%26B%22`).

A sound `contains(field, word)` filter is pushed where possible (including key lists of matching associated rows);
the local match always has the final say. Without any push the read is bounded at 5000 rows; more is a 502 asking for
a `$filter` that names why nothing was pushed, for example `$search could not be pushed to the backend (the term can not
be restricted: calculated column 'Label') and '<Entity>' has more than 5000 rows`.

When the pushed filter is the search itself, the page goes to the backend as well: every searched column is a plain
column, the term has no `NOT` and no word with `*`, `+` or `%`, and the filter is one query (no list of associated
keys split over several). Then `$top`, `$skip`, `$count` and `$orderby` are sent with it and only the page is read, so a
value help's type-ahead with a broad term reads ten rows, not every match. A backend that answers fewer rows than asked
(server paging) is asked again for the rest. Otherwise every match is read, then matched, counted, sorted and paged here.
The backend's rows and `$count` are the answer then, whatever case they match in: S/4 converts a filter value to upper
case for a field whose values have no lower case (customer or order numbers), so on a backend without `tolower`
`$search=c100` finds `C100` there, while other columns are still matched as typed. A row that does not contain the term
in any case makes the service read the request again and match, count and page it here.

`*`, `+` and `%` are plain characters, as in CAP (no wildcards): `cc*` matches values that contain `cc*`. They are
never sent to the backend (SAP Gateway and S/4 OData V4 reject them in `contains`): the longest piece between them is
(`cc`), and a word of only these characters is not pushed. The rows of a pushed search are read in pages, so a backend
that answers a fixed page size without `$top` (S/4 OData V4: 100) does not cut the result or `$count`. Parentheses group; an unmatched `(` or `)` standing alone (`$search=(`) is a word
and matches literally, one touching a word is ignored (`(Acme` = `Acme`). A lone `"` and `&` are rejected by CAP's
OData parser (400) before the adapter is called.

When the entity projects on an entity of another service of this package (a layered model) and every SEARCHED column of the entity
is a plain column, the search is handed to that service instead of being turned into a filter over its columns: the lower service
knows which of its columns are path or calculated columns and plans the push-down (and the key pre-queries) itself, so a search
through several layers reads what a search on the lowest layer reads. Columns that are not searched do not matter: an `exists`
flag or another calculated column of the upper entity is computed for the rows the lower service returns. The upper layer does not
bound its read (the lower layer pushes the search or bounds its own read) and matches the returned rows again. When both search the
same columns (`@cds.search`) with the same case rule, the lower answer is exact and the page, count and sort are sent down with
the search (see above).

Only a searched path or calculated column of the entity's own (a column the lower entity does not have, for example a path over an
association of the lower entity) stops the hand-off: its push-down is planned in its own layer, over the lower entity's
associations, and sent to the lower service as a plain filter. A term that matches more than 2000 associated rows cannot be turned
into a key list; the search then falls back to the bounded local match (see above).

For a value help over layered entities: keep the searched columns plain (`@cds.search: { ID, Name, ... }` on columns the lowest
entity has, leave out coded and calculated columns). Flags and other calculated columns may stay in the entity; they are not
searched and do not slow the search down.

#### Relevance ranking

By default the matches of a `$search` come in the request's `$orderby`, else in key order (CAP's implicit sort): a value
that starts with the term can be on page 3 behind values that contain it somewhere in the middle. With
`@remote.search.rank` the matches are ordered by relevance BEFORE `$skip` / `$top` are applied. The set of rows and
`$count` do not change, only the order.

```cds
@cds.search: { ID, Name, LongName, Code }
@remote.search.rank: {
  by      : ['match', 'position', 'column'],   // criteria, compared in this order
  columns : [ Code, Name, ID, LongName ],      // column priority
  orderBy : 'rank'                             // or 'request'
}
entity Partners as projection on backend.Partners {
  *, @remote.search.score virtual null as Relevance : Integer
};
```

`$search=ab` on rows whose `Code` is `ABFR`, `VAB`, ... answers `ABFR` (starts with the term) before `VAB` (contains it at
position 1), before a `LongName` that contains it at position 7, before one at position 19.

| Key | Values | Default |
| --- | --- | --- |
| `by` | criteria, compared in this order (see below) | `['match', 'position', 'column']` |
| `columns` | column priority: these searched columns first, then the other searched columns | the `@cds.search` order, else element order |
| `orderBy` | `'rank'`: rank first, the request's `$orderby` breaks ties. `'request'`: an explicit `$orderby` first, rank breaks its ties | `'rank'` |
| `maxRows` | most matches read for ranking a search the backend pages (see below) | 5000 |

| Criterion | Better |
| --- | --- |
| `match` | the whole value equals the word < the value starts with it < a word of the value starts with it (a word starts after a space, `-`, `.`, `/`, `(`) < it is contained |
| `position` | lower start index of that occurrence (0 = first character) |
| `column` | higher priority of the column (position in `columns`) |
| `length` | shorter value (closer to the word) |
| `words` | more words of the term matched (with `OR`) |

- For each word the best column of the row counts. A row with several words (`$search=ab nl`) is as good as its weakest
  word. A `"phrase"` is one word, words under `NOT` do not count, and `*`, `+`, `%` are plain characters as in the search.
- Values and words are compared ignoring case: the search decides the set, the rank only orders it.
- Ties: the request's `$orderby` (with `'rank'`), then the key, so the order is the same on every page.
- `@remote.search.rank` (no record) uses the defaults. The application default `cds.query.remote.search.rank` takes
  `true` or the same record (default `false`); the entity's keys win, and `@remote.search.rank: false` switches it off.
  An unknown criterion or `orderBy` value, or a `maxRows` that is not a positive integer, fails the start of the
  service. Names in `columns` that are not searched columns are ignored and logged once.
- `@remote.search.score` on a virtual `Integer` element: the 1-based rank of the row (`$skip` + position on the page)
  when the request has `$search`, `null` otherwise.

Where the ranking happens:

- A search copy, a search matched here and a JOIN view hold every match already: ranked, then paged. No request more.
- A search the backend answers with the page (see above): the page is read as before, with the number of matches. All
  matches on the first page: ranked here, no request more. Up to `maxRows` matches: every match is read once more (in
  pages), ranked, counted and paged here. More (or a backend that gives no count): the page is read as without ranking
  and ranked among itself, logged once per entity on `cds.log('remote')`, never an error because of ranking.
- Layers: CDS copies the annotation to the projections above. A layer whose layer below ranks the same way (same
  criteria, `orderBy` and column priority) keeps the order it receives; one that ranks otherwise, or ranks over a layer
  that does not, reads every match from the layer below (up to `maxRows`) and ranks itself; one with
  `@remote.search.rank: false` asks the layer below not to rank.
- A count only (`$top=0`) and a read by key are not ranked. Ranking 5000 matches takes a few milliseconds.

### DISTINCT and GROUP BY

An entity that declares `distinct` / `group by` itself; for a query's own GROUP BY see Aggregates of a query below.
Computed in memory over every source row (read in pages):
`count`, `count_distinct`, `sum`, `avg`, `min`, `max`. When every aggregate is a row count and the `$filter` fixes
every group column (`=` / `in`, at most 25 combinations), one `$count` request per combination replaces the read.

```cds
entity ItemCounts as projection on RemoteOrders.Items { key Category, Status, count(ID) as N : Integer } group by Category, Status;
annotate RemoteOrders.Items with @cds.query.limit: { default: 1000, max: 5000 };   // page size for reading every row
```

The entity can also be written as `select from`, also with `distinct` (applied to the groups):
`entity ItemCounts as select from RemoteOrders.Items distinct { key Category, Status, count(ID) as N : Integer } group by Category, Status;`
answers the same groups as the `projection on` form.

**HAVING.** A `having` of the projection filters the groups, for every read of the entity:

```cds
entity BusyStages as projection on RemoteOrders.Items { key Stage, count(*) as N : Integer }
  group by Stage having count(*) > 1 and Stage in ('OPEN', 'DONE');
```

Terms with an aggregate (`count`, `sum`, `avg`, `min`, `max`, also one that is not in the select list) are evaluated on every
group after the aggregation. Terms on group columns only (`Stage in (...)`) are a `where` in effect: they go to the backend like the
projection's own `where`, so fewer rows are read (evaluated here when the backend cannot filter that field). An aggregate of no
value is `null`, and a comparison with `null` is false. `between` is supported in aggregate terms. A `having` the adapter cannot
apply (no `group by`, a field that is neither a group column nor inside an aggregate, `like`, a function it cannot evaluate here,
`exists`, a sub-select) is answered with 501 instead of unfiltered groups. A `$filter` on an aggregate column of the request
narrows the groups that remain; `$count` is the number of groups after the `having`.

**Aggregates of a query.** A query with its own `groupBy`, aggregate columns or `having`, on any entity (a handler's
`SELECT`, OData `$apply`, an AI agent's query through an MCP server such as `@cap-js/mcp`), is grouped and aggregated here.
A query's `SELECT distinct a, b` is grouped the same way (`group by a, b`):

```js
await srv.run(SELECT.from('Orders').columns('Status', 'count(*) as N', 'sum(Amount) as Total')
  .groupBy('Status').having('sum(Amount) > 100').orderBy('Total desc'))
// GET /Orders?$apply=filter(Amount gt 0)/groupby((Status),aggregate(Amount with sum as Total))
```

The source is read once with the group columns and the aggregate arguments; the query's `where` and `$search` go to the
backend as usual. Like SQL: without `groupBy` the answer is one row (also for no source rows: `count` 0, the other
aggregates `null`), and every column that is not an aggregate must be a `groupBy` column. Group columns can be paths along
to-one associations (`_Customer.Country`, answered as `_Customer_Country`). `having`, `orderBy` (an alias, a group column,
an aggregate of the select list), `$top` / `$skip` and `$count` (the number of groups) apply to the groups. At most
`cds.query.remote.aggregate.maxRows` source rows (default 5000) are read; more is a 502: narrow the filter, or declare a
`group by` projection, which reads every row in pages. The read asks for the count too: a source that answers fewer
rows than it counts (a layer below, which CAP cuts to its `@cds.query.limit.max` per read, or a backend's server page
size) is read again in pages of that size, so an entity over another `@remote` service is grouped over every row as
well; a source that never reaches its count is a 502, never the groups of a part. A row count without `groupBy` and `having` (`count(*)`, OData
`$count`) is one count request, without that limit.

Answered with 400: `*` or a column that is neither a group column nor an aggregate, two columns of one name. With 501,
naming the column: an `expand`, any other expression, a `groupBy` that is not an element or a path, an aggregate of an
expression or of more than one argument, `*` or a literal in an aggregate other than `count`, a `having` / `orderBy` term
that is not evaluated here. Before, the query's `groupBy`, aggregates and `having` were left out and the plain rows answered.

---

### `$expand` and instance restrictions

CAP evaluates `@restrict ... where` only on the entity a request targets, not on expanded entities (CAP Node.js "Limitations"). An
association that the backend can expand itself (a managed association of an imported OData service) is normally expanded by the
backend, which can not apply a restriction that depends on the current user:

```cds
@(restrict: [{ grant: 'READ', where: (Field = $user.<attr>) }])
entity Targets as projection on Remote.Targets { ... };
```

An expand whose target (or a target further down) has a `@restrict` privilege for `READ` / `*` with a `where` is therefore not
sent to the backend as `$expand`: its rows are read through the target's own service, where CAP applies the restriction. Other
expands are unchanged; role-only restrictions are not affected.

---

## 🔗 Filters through associations

[↑ Table of Contents](#-table-of-contents)

Filters may go several associations deep, through to-one and to-many associations:

```http
GET /odata/v4/order/Orders?$filter=_Customer/_Group/Region eq 'EMEA'
GET /odata/v4/order/Orders?$filter=_Customer/_Contacts/any(c: c/_Mails/any(m: m/Address eq 'x@example.com'))
```

The main entity's backend cannot evaluate these. Instead of reading every order and expanding the associations, the
service answers them with **semi-joins**, hop by hop:

1. The first association's target (`Customers`) is read with the rest of the condition (`_Group/Region eq 'EMEA'`),
   selecting only its join keys. Its own service answers that rest the same way, so a chain of any length resolves
   level by level.
2. The main entity is filtered by the keys found:
   - at most 200 key values: pushed as `CustomerID in (...)` (backend `$top` and `$count` stay correct);
   - more (up to 5000): the same filter in memory; the main entity is read with one request per 200 keys (sent up
     to `pagesInParallel` at a time) when that takes fewer requests than reading all of its rows (one count request
     decides), else in full without any expand;
   - no key: an empty answer, the main entity is not read.
3. The target is read in pages ordered by its key, up to `pagesInParallel` at a time, for at most 5000 rows
   (`cds.query.remote.semiJoin.maxRows` raises it). A page has 1000 rows (`cds.query.remote.semiJoin.pageSize`: the
   read selects only the join keys, so a backend that allows larger pages needs fewer requests). A target served by
   this application gets at most its own page limit (`@cds.query.limit.max`, else `cds.query.limit.max`, else 1000):
   CAP answers no more per read, and larger pages would be read one after the other). Above that, or when the target's `$count` does not prove the key list
   complete, the filter is evaluated in memory on hidden expands of the associations (correct, slower).
4. When the target has more than one page of rows and the rest of the filter leaves at most 5000 rows of the main
   entity, the filter is evaluated on those rows if that takes fewer requests (their pages plus one association read
   per 200 rows) than reading the target's keys. One count request decides; the key set cache (Caching) skips it.

A filter `Flag = true` on an `exists` flag (`case when exists _Items[Status = 'Open'] then true else false end`, or
`exists _Items as Flag`) is the semi-join `exists _Items[Status = 'Open']`, also when the association is one of the
source only and when the filter comes in parentheses from a layer above. `@remote.pushdown: false` on the flag keeps it
in memory.

Rules per hop:

- The hop is joined on key pairs: the ON condition, managed foreign keys, or (EDMX associations without ON) the key
  names it shares with its target. Composite keys are pushed as `(k1 = a and k2 = b) or ...`; empty-string values are
  left out of the pushed filter (OData V2 backends answer `X eq ''` with no row) and the exact filter is applied in
  memory.
- A constant on the target side of the ON condition (`and _Partner.Role = 'BP'`) filters the target read; a constant on
  the parent side keeps the term in memory.
- Supported terms: `=`, `<`, `<=`, `>`, `>=`, `in`, `contains`, `startswith`, `endswith` on the leaf, and `exists` /
  `any()` with infix filters (nested). Not `ne` (`!=`): CAP's `!=` is two-valued, so a row without a target (or with a
  null value) matches it, and no key list selects such rows; it is evaluated in memory. To ask for a filled value,
  use `gt ''` instead of `ne ''` (a semi-join). A hop whose target is an external service (not a projection served by this application) only
  accepts a filter on a field of its own.
- The target's key reads use the request's user, tenant and locale, so the target's `@restrict` applies.

A filter or sort through an association that cannot be a semi-join (for example `or` across associations) is evaluated
in memory: the associations it reads are expanded with just the needed fields and removed from the answer again.

---

## 🔑 Reads by key

[↑ Table of Contents](#-table-of-contents)

| Request | Backend call |
| --- | --- |
| `Orders('O1')` | `Orders('O1')` (key in the source's names); no `$top`, no count |
| `$filter=ID eq 'O1'` (every source key pinned with `=`, or `in` with one value) | read by key, answer shaped back (list with `$count`, or `SELECT.one`) |
| `$filter=ID in ('O1','O2','O3')` | one read by key per value (at most 50), merged, sorted, counted and paged here |
| `$filter=(Company eq 'C1' and No eq '1') or (Company eq 'C2' and No eq '7')` | one read by key per key tuple |
| a key tuple that contradicts another pinned key (`Owner eq 'A' and ((Owner eq 'B' and ...) or ...)`) | dropped: no row, no call |
| an unknown key | 404 `Entity '<name>' not found` for a key read, an empty list for a filter; a backend that answers an unknown key with 400 instead of 404 is asked again with a filter, so the answer is the same |

A parenthesized group of ANDs counts like its terms (CAP adds a `@restrict ... where` as `(Field = 'value')`), so a key
completed by such a term is still a read by key. `$count=true` on a single entity answers `@odata.count: 1`.

Backends answer keys in a `$filter` slowly (a scan) or wrongly; the key in the URL addresses the row. The rest of the
WHERE is not sent (OData V2 services ignore a `$filter` on such a URL, some OData V4 services reject it) but evaluated on the returned
row (also the projection's own `where`); a row that fails is 404 (key read) or left out.

When the entity's key is not the source's key (a DISTINCT view, a different key element), `Entity('x')` is read with a
filter instead.

### Navigation by key (`Parent('k')/_Children`)

`GET Orders('O1')/_Items` (a to-many or to-one association of a local entity, any number of hops) reads the parent by
key, fills the association's `on` condition with its values and reads the target with that as a filter: one plain read
of the target (`Items where OrderID = 'O1'`), with the request's `$filter`, `$orderby`, `$top`, `$skip`, `$count`. The
`on` condition must be `=` terms joined by `and` (`<assoc>.X = $self.Y`, constants allowed); managed associations use
their foreign keys; an association with neither (a navigation property imported from an OData service, redirected to a local entity) is joined on
the key elements both entities share, as `$expand` does. An unknown parent key is 404 `Entity '<parent>' not found`; a parent without a value for the join
is an empty list. Every segment may carry its own key or filter (`Parent('k')/_Items(ItemID='i')/_Details(DetailID='d')`; on a
single-valued navigation it is a filter, as in CAP's path expressions): it narrows the rows of that hop together with the join.
Not supported (501): a path without a key on the first segment, a parameterized segment, another `on` shape, more than 200 rows
before the last hop.

---

## 🧠 Caching

[↑ Table of Contents](#-table-of-contents)

Three opt-in caches, kept in the memory of each process (nothing is shared between instances; an entry lives at most its time
to live). All are off until you switch them on; nothing changes for an entity you do not opt in.

**Key sets of semi-joins.** `cds.query.remote.cache.semiJoins: true` (or `@remote.cache` on the association's target or its
service) keeps the key set a filter through an association reads (Filters through associations), per target, filter and
tenant (and user with `perUser`). Every filter that needs the same key set then answers from memory, whatever else it
filters on. With it on, the key set is always read (to be reused) instead of the in-memory evaluation of a narrow request:
the first request after the time to live pays the full read, unless `staleWhileRevalidate` is set (below). Writes
through the adapter to the target drop it.

**Aggregates.** `cds.query.remote.cache.aggregates: true` caches GROUP BY / DISTINCT entities (a single entity can opt out
with `@remote.cache: false`, or opt in with `@remote.cache: true`). The whole group set of a filter is read once;
`$top`, `$skip`, `$orderby` and `$count` are applied to a copy, so every page and order of that filter shares one entry.
The key is the entity and the effective filter (it includes what CAP's `@restrict ... where` added), so users with different
restrictions never share an entry; the columns are not part of it (the rows are cached complete and cut to the `$select`). Not for `$search`, `$expand`, `SELECT.one`, a read by key, `@response.data` or SOAP.

**Rows by key.** `@remote.cache: true` on an entity, or on its service for all its entities:

```cds
@remote.cache: true            // service level: every entity of the service
service ReferenceData { ... }

@remote.cache: { ttl: 60 }     // entity level, own time to live
entity Regions as projection on ...;

@remote.cache: false           // opt out of the service's setting
entity LiveSet as projection on ...;
```

A read of a remote entity by key (`Entity('K')`, `$filter=Key eq 'K'`, `key in ('a', 'b')`, the key reads that resolve
`$expand` and path columns) is answered from the cache while the row is fresh. For `key in (a, b)` each key is one read, so
only the keys that are not cached go to the backend. The entry is the entity, the key and the columns read: another
`$select` is another entry. Collection reads (`$filter` on other fields, paging, `$search`) are not cached. Only the hop
that talks to the backend caches; a projection over another local service does not.

`@remote.cache` goes next to `@remote` on a service, it does not replace it: `@remote: { cache: true }` compiles to
`@remote.cache: true` only, and the service is then not served by `RemoteApplicationService` (501 "cannot be served
generically"; the plugin logs a warning). Write `@remote` and `@remote.cache: true` as two annotations.

**Time to live** (seconds, default 300): `@remote.cache.ttl` on the entity, else on the service, else
`cds.query.remote.cache.ttl`, else 300.

**Stale while revalidate** (`cds.query.remote.cache.staleWhileRevalidate: <seconds>`, default off): an entry past its
time to live is still answered for that many seconds, and one read in the background refreshes it. A request then never
waits for an expensive read (a large key set, an aggregate over every row) once the entry exists; only the very first
request, or one after the stale time too, reads the backend. A write through the adapter still drops the entry at once.
A refresh that fails is logged on `cds.log('remote')` and the old entry is answered until its stale time ends.

**Always:** every answer is a copy; an error or an empty answer is not kept; identical reads that arrive while one is
running wait for it (one backend read); a write or an action through the adapter drops what is cached from the entity
(an unbound action clears the cache; `@remote.cache.invalidates` names the entities instead, see
[Actions and functions](#️-actions-and-functions)); a function drops nothing; a read that started before a write does
not store its answer.

**`X-Cache` response header:** `HIT; age=<seconds>`, `MISS`, or `PARTIAL; hits=<n>; misses=<m>; age=<seconds>` when one HTTP
response needed several lookups (the age is the oldest hit). Without a cached entity involved there is no header.

**Limits:** per process (with several instances each has its own entries and an entry can be stale for up to its time to
live, also after a write that went through another instance); the data is as current as the last read. Set
`cds.query.remote.cache.perUser: true` when the backend answers differently per user.

### Warm-up (`@remote.warmUp`)

A cache helps from the second request on. `@remote.warmUp` makes the first one fast too: the entity is read when the
server starts, and again just before the caches that read filled expire, so users find them filled (a semi-join's key
set, an aggregate over every row).

```cds
// read once at start, then again before the filled caches expire
@remote.warmUp
entity ActiveCustomers as projection on ...;

// one read per filter the UI sends: each fills its own cache entry
@remote.warmUp: [
    { where: (HasOpenOrders = true) },
    { where: 'Country = ''DE''', every: 1800, limit: 10 }
]
entity Customers as projection on ...;
```

| Property | Meaning | Default |
| --- | --- | --- |
| `where` | Filter of the read: a CDS expression `(...)` (checked by the compiler) or a string in CDS expression syntax (parsed when the server starts; a string that does not parse is logged as an error and that read left out). | none |
| `every` | Seconds between the end of one read and the next. | 90 % of the shortest time to live of the caches the read went through, less the time the read took. A read that went through no cache runs once (logged). |
| `retry` | Seconds after a failed read before the next attempt, for a long `every` (a daily refresh need not wait a day after a failure). A successful read still follows `every`. | `every`, else 300 |
| `limit` | Rows read. A key set or an aggregate is cached whole, whatever the page. | 1 |
| `enabled` | `false` switches the record (or `@remote.warmUp.enabled: false` the entity) off, e.g. in a profile. | `true` |
| `search` | `'read'` (or `true`) / `'push'`: keep a copy of the rows for `$search` (see below). | none |

How it reads:

- Through the entity's own service, as the privileged user, with every cache lookup of the read a miss: the caches are
  read and stored again, also while their entries are still fresh. Once per tenant of `cds.query.remote.warmUp.tenants`.
- A cache entry is found only for the same effective query. The privileged user gets no `@restrict ... where` filter, so
  annotate the layer whose users get no user-dependent filter (the data layer, not the app service above it).
- CDS copies the annotation to every projection above the entity. Only the lowest entity of a projection chain with an
  enabled warm-up is read; a projection above it would fill the same caches. An expression that names an element a
  projection above does not have stops the compiler ("Assign a value for @remote.warmUp.where"): write the `where` as a
  string then.
- A failed read is logged as a warning and tried again after `retry`, else after `every`, else after 300 seconds; a search copy it holds
  keeps answering until shortly after that attempt (see below). Nothing is warmed with
  `cds.query.remote.cache.perUser` (no user would find the privileged user's entries). An annotation on an entity that
  no `RemoteApplicationService` serves is ignored with a warning.

Search copy (`search`). A backend that can not search ignoring case (OData V2, a service without `tolower` such as many
S/4 OData V4 APIs) answers `$search` case-sensitively. With `search` the warm-up also reads every row of the record's
`where` (all elements but associations and `exists` flags, in pages) and keeps them, and a `$search` on the entity, or
on a projection above that hands the search down, is matched on that copy ignoring case. The request's WHERE (with
CAP's `@restrict ... where`), the sort, the page and `$count` are applied to the copy; `exists` flags are computed for
the page only.

```cds
@remote.warmUp: { every: 3000, search: 'read' }
entity ActiveCustomers as projection on Customers { key Customer, Name, Country, case when exists _Orders then true else false end as HasOrders : Boolean };
```

| `search` | While no copy is held (before the first warm-up, after a write or action through the service that drops it, after it expired) |
| --- | --- |
| `'read'` | The first `$search` reads the copy (every row in pages, can take long on a large set), then matches it. |
| `'push'` | `$search` goes to the backend as without the option (case-sensitive) until the warm-up filled the copy. |

- The copy is used only when the request can be answered from it: its WHERE and `$orderby` name only elements of the
  copy (no `exists`, no association path, no sub-select), its WHERE contains the record's `where` as an AND term
  (a copy of `Country = 'DE'` answers only requests that filter `Country = 'DE'`), no `$expand`, no DISTINCT / GROUP BY,
  and the `exists` flags join on elements of the copy. Otherwise the search goes to the backend.
- A backend that searches ignoring case itself (OData V4 with `tolower`) is searched as before; a copy that is held
  answers there too.
- Lifetime: the copy lives until shortly after the next run (`every` + 10 %, else the cache's time to live), whatever
  `cds.query.remote.cache.ttl` says. A run replaces it only when the new copy is complete: searches during the run are
  answered from the old copy. A run that fails keeps the old copy until shortly after the next attempt (`retry` + 10 %,
  else `every` + 10 %; logged), so failing retries never leave searches without it. Copies
  do not count against `cds.query.remote.cache.maxEntries` and are never dropped to make room for other entries.
- What drops it: a write through the adapter on the entity (or a projection sharing its source), and an action: bound
  to the entity, unbound without `@remote.cache.invalidates`, or one whose `@remote.cache.invalidates` names the entity. Functions do
  not. For a copy refreshed once a day (`every: 86400`), annotate the actions that change other entities with
  `@remote.cache.invalidates`, see [Actions and functions](#️-actions-and-functions).
- Cost: memory for every row of the copy per process and tenant, and one full read per warm-up run. A copy above
  `cds.query.remote.cache.maxRows` rows (100000; logged) is not kept. A copy that can not be read is logged
  and the search goes to the backend. More than 5000 matches of an entity with an `exists` flag and no page are a 502.
- The copy is read as the privileged user: rows a user may not see are removed by the request's `@restrict ... where`,
  which must be evaluable on the copy (else the search goes to the backend).

When it runs (`cds.query.remote.warmUp`):

- `enabled`: default on in Cloud Foundry (`VCAP_APPLICATION`) or with the `production` profile, off in tests and local runs.
- Startup: the warm-up starts when the services are served. By default the server does not wait for it; a request
  that arrives during a warm-up read waits for that read instead of starting its own. With `await: true` (45 seconds)
  or `await: <seconds>` the server listens only after the first reads are done or that time is over (the reads go on in
  the background). Keep it below the platform's start-up health check timeout (Cloud Foundry: 60 seconds by default).
- `concurrency`: reads at the same time at start (default 1). Every instance warms its own caches (they are per process).

---

## ✏️ Writing data

[↑ Table of Contents](#-table-of-contents)

CREATE / UPDATE / DELETE on a simple projection are written to its source entity:

```cds
entity Orders as projection on RemoteOrders.Orders { key Company, key No, Note as Text, Header.Title as Title } where Kind = 'A';
```

- `POST Orders` sends `INSERT` into `RemoteOrders.Orders` with `Note`, `{ Header: { Title } }` and `Kind = 'A'` (from
  the `where`).
- `PATCH Orders(Company='C1',No='1')` reads the row by key first (404 when it is outside the `where`), then sends
  `PATCH Orders(Company='C1',No='1')`. After an answer without a row (OData V2: 204) the entity is read again.
- `DELETE` reads the row the same way, then deletes it.
- Keys: the source's keys come from the URL key and `req.data` (local names). When the entity's key is not the source's
  key, the missing source keys are read by the entity's own key (a handler that knows them can put them into
  `req.data` and save that read).
- Calculated, virtual and path elements are dropped from the data; an unknown element is 400; data for an association
  without `@remote.write.deep` is 501.
- Database sources are written by CAP's generic handler. JOIN views, static data and SOAP sources are 501.
- Backend errors keep their status (502 without one), code and message.
- `@remote.write.truncate` on the entity or an element cuts strings to the element's length.

Handlers of your service run first: a `before` handler validates or sets values; an `on` handler registered before
`super.init()` replaces the generic write unless it calls `next()`.

### Backend-only values

Values the backend needs but clients never send are projected as `@readonly` (often `@UI.Hidden`) elements and set by
your handler. CAP drops client values of `@readonly` elements, not the values your handler puts into `req.data`.

### Non-CRUD backends

For APIs where every change is a POST that names the operation in a field:

```cds
@remote.write.asInsert: ['UPDATE', 'DELETE']
@remote.write.operation: { field: 'Op', CREATE: 'C', UPDATE: 'U', DELETE: 'D' }
entity Entries as projection on Remote.Entries { key Company, key Rec, Note, @readonly @UI.Hidden Released };
```

`PATCH Entries(...)` becomes `POST Entries` with `{ Note, Company, Rec, Op: 'U' }`. A DELETE sent this way returns
the backend's row when it answers one. Invalid settings (another event in `asInsert`, an operation field that is not
an element of the source, codes without a field) are a 500 naming the entity.

Layered models: CDS copies these annotations to every projection above the entity. A layer whose source is served by
another `@remote` service and carries the same settings does not apply them: it passes the plain CREATE / UPDATE /
DELETE down, and the lowest layer converts it once. A layer with settings of its own (values its source does not have)
applies them. `null` switches a setting off on an entity:

```cds
annotate ExtService.Entries with @remote.write.asInsert: null @remote.write.operation: null;
```

### Write rules

CAP checks `@assert` after the write, against the database, and rolls back on failure. A remote backend cannot roll
back, so declare the rules with `@remote.*`; they are evaluated in memory before anything is written:

```cds
entity Bookings as projection on Remote.Bookings {
    key ID,
    Customer,
    @remote.assert.target
    _Customer : Association to one Customers on _Customer.ID = $self.Customer,       // ASSERT_TARGET on Customer
    Project,
    @remote.assert: (case when not exists _Project or _Project.Customer != Customer then 'ASSERT_TARGET' end)
    _Project : Association to one Projects on _Project.ID = $self.Project,
    @remote.assert: (case when Day < _Project.StartDate or Day > _Project.EndDate then 'BOOKING_OUTSIDE_PROJECT' end)
    @remote.assert.args: [Project, (left(_Project.StartDate, 10)), (left(_Project.EndDate, 10))]
    Day,
    @remote.write.truncate
    @remote.write.value: (Customer || ' - ' || _Customer.Name)
    CustomerText
};
```

- `@remote.assert`: a CASE expression; the first matching `when` gives the message (text or i18n key, looked up like
  CAP's `@assert`), target = the element. `@remote.assert.args` gives `{0}`, `{1}`, ... (paths or `(<expression>)`).
- `@remote.assert.target` on a to-one association: the target must exist (`ASSERT_TARGET`, target = its foreign key).
- `@remote.write.value`: computed when the write's data has no value (a value from the caller or a handler wins); on
  UPDATE computed from the stored row merged with the data.
- Expressions read the entity's elements and one-hop to-one paths (`_Assoc.Field`, `exists _Assoc`, `not exists
  _Assoc`), with CASE, `||`, `+ - * /`, comparisons, `and` / `or` / `not`, `is [not] null` and the in-memory functions.
  Each association is read once per write through the service that owns its target. Deeper or to-many paths are 501.
- All failing checks are collected: one 400 error, or `MULTIPLE_ERRORS` with `details`.
- A date compared with a date-time compares as instants.

### Deep writes

```cds
entity Projects as projection on Remote.Projects {
    key ProjectID, Name,
    @remote.write.deep
    _Packages : Association to many Packages on _Packages.ProjectID = $self.ProjectID
};
entity Packages as projection on Remote.Packages { key ProjectID, @mandatory key PackageID, Description };
```

- `POST` / `PATCH Projects` with `_Packages: [...]` writes the project, then every package row as an upsert (`PATCH`
  when a row with its key exists, else `POST`; a row without all its keys is created), the join keys filled in from the
  parent, recursively for the packages' own `@remote.write.deep` associations.
- Checked before anything is written: the shape (to-many: an array of objects, to-one: an object; 400) and `@mandatory`
  of every child row (join keys from the parent excepted).
- A failing row does not stop its siblings (its own children are skipped). All failures come back as one
  `MULTIPLE_ERRORS` (400 when all are 4xx, else 502) with the path of each row (`_Packages[1]/_Items[0]`). Rows written
  before stay written: there is no transaction across backend requests. Children left out of the payload are not
  deleted. No ETag handling.

---

## ⚙️ Actions and functions

[↑ Table of Contents](#-table-of-contents)

Operations of the local service are forwarded to the source without a handler:

```cds
entity Documents as projection on Remote.Documents { key DocNo as No, Title } actions {
    action Cancel() returns many Remote.CancelResult;   // bound operation of the same name on Remote.Documents
    function GetPDF() returns Remote.PDF;
    @remote.operation: 'Release'
    action ReleaseDocument();                           // bound operation `Release` of Remote.Documents
};

@remote.operation: 'Remote.upsertStatus'               // unbound operation of another service
action setStatus(DocNo : String(10), Status : String(20)) returns Statuses;
```

- Bound: the URL key is translated to the source's names and sent as the binding parameter (OData V2: a function import
  with the keys as parameters), the parameters as data.
- Unbound: the parameters are sent as they are (their names must be the source operation's names).
- `returns X` / `returns many X` with `X` an entity of this service over a remote source: rows mapped to local names
  (calculated columns included). Other answers are returned as they come.
- A handler you register before `super.init()` wins. `@remote.operation` naming no existing operation fails `init()`.
- Backend errors keep their status (502 without one) and message.

Caches after a call ([Caching](#-caching), search copies of [Warm-up](#warm-up-remotewarmup)), also after a failed call:

| Operation | Drops |
| --- | --- |
| function (bound or unbound) | nothing: an OData function has no side effects |
| bound action | what is cached from its entity and the entity's sources |
| unbound action | every cache and search copy |
| `@remote.cache.invalidates: [Orders, Items]` (action or function) | what is cached from exactly these entities and their sources; `[]`: nothing |

```cds
@remote.operation: 'Remote.postEntries'
@remote.cache.invalidates: [Entries, EntryTotals]     // the customer value help keeps its search copy
action postEntries(Data : LargeString) returns Integer;

@remote.operation: 'Remote.calculate'
@remote.cache.invalidates: [Prices]                   // a function that does change data in the backend
function calculate(Order : String(10)) returns Decimal;
```

Names are entities of the service (or fully qualified); one that names no entity fails `init()`. The record form
`@remote.cache: { invalidates: [...] }` is the same annotation. A function whose
backend operation changes data needs `@remote.cache.invalidates`, else the caches keep the old data until their time to live
ends.

---

## 🔌 Class API

[↑ Table of Contents](#-table-of-contents)

```ts
import { RemoteApplicationService } from '@cap-ts/remote-service-adapter';

export class OrderService extends RemoteApplicationService {
    async init(): Promise<void> {
        this.after('CREATE', 'Entries', async (row, req) => {
            // a further write inside the same, already authorized request
            await this.writeSource('UPDATE', 'Entries', { ...row, Released: true }, { checkWhere: false });
        });
        await super.init();
    }
}
```

| Member | Description |
| --- | --- |
| `init()` | Registers READ, CREATE / UPDATE / DELETE and the operation forwarding for every entity, then `super.init()`. Called by CAP. |
| `readSource(entity, where, { columns }?)` | One row through the read pipeline without the service's handlers (aliases, calculated columns, the projection's `where`; a filter on the source key is a read by key). `where` = element values compared with `=`. Returns the row in local names or `undefined`. |
| `writeSource(event, entity, data, { checkWhere, checks }?)` | The generic write without the service's handlers and without CAP's authorization and input checks; `@readonly` values are kept. `checkWhere: false` skips the read of the row against the projection's `where`; `checks: false` skips the write rules. Only from a handler that has authorized the request. |
| `supportsSkipPagination` | `true`: other instances may send this service the internal "all rows" hint of association fetches. |

`entity` is the definition or the name (with or without the service prefix); user, tenant, locale and headers come
from `cds.context`. Both methods are 501 for an entity without a remote source.

Every request gets an 8-character correlation id that appears in every log line of that request.

---

## 🧩 CAP plugin: the `@remote` annotation

[↑ Table of Contents](#-table-of-contents)

```cds
@remote
service Catalog {
    entity Partners as projection on ExternalPartners.Partners { key ID, Name as Title };
}
```

- `@remote` on the local service is the entire opt-in. The plugin does not look at what the entities project on or at
  `cds.requires`; `cds.requires.<name>` only configures how the sources are reached.
- A service keeps its own implementation when it has `@impl`, `cds.requires.<service>.impl`, or a handler file CAP
  would load (`<name>.js` / `.mjs`, `.ts` with TypeScript, next to the `.cds`, in `lib/` or `handlers/`). To combine
  both, extend `RemoteApplicationService` in that file.
- A service marked external (`@cds.external`, `@external`, `cds.requires.<name>.external`) is never patched.
- Do not point `cds.requires.<external>.impl` at `RemoteApplicationService`: it reads through
  `cds.connect.to(<external>)`, which would return itself.
- `DEBUG=remote-service` logs which services were patched.

---

## 🧼 SOAP backends

[↑ Table of Contents](#-table-of-contents)

```json
{ 
  "cds": { 
    "requires": { 
      "Partners": { 
        "kind": "soap", 
        "wsdl": "srv/external/wsdl/Partners.wsdl", 
        "credentials": { 
          "destination": "PARTNERS_DESTINATION" 
        } 
      } 
    } 
  }
}
```

Annotate the external model as `@cap-ts/soap-adapter` documents. Reads go through `soap.read` (a fresh request per
call, forbidden headers stripped), results are de-duplicated by the entity's keys, filter functions run in memory,
`$search` matches every row here, case-insensitively (nothing is sent to the SOAP service). An association declared on
the SOAP entity (`extend <Soap>.Entity with { _X : Association to ... }`) works for `$expand`, path columns and filters
through it. SOAP sources are not writable, and a filter on
the key is not turned into a read by key (the SOAP operation gets its parameters from the URL key or a flat `and` of
equalities).

A SOAP source with `@Soap.filterRestriction` keeps its rules through the projection: a read without one of the
`mandatoryFields` (in the projection's names, also in the key of a read by key) is a 400 `MISSING_MANDATORY_FILTER`
before any call, and with `multipleSelection: false` a key `in (...)` list is one SOAP call per value (the SOAP
adapter's fan-out). A refusal of the SOAP adapter (`MISSING_MANDATORY_FILTER`, `UNSUPPORTED_MULTI_SELECTION_FILTER`) is
final: it is never read again without the filter.

---

## 🛠️ Configuration and logging

[↑ Table of Contents](#-table-of-contents)

Nothing has to be configured: the service is driven by `cds.requires.<Service>` and the annotations. Global runtime
knobs live under `cds.env.query.remote` (the `cds.query.remote` key in `package.json` / `.cdsrc.json`, or an environment
variable such as `CDS_QUERY_REMOTE_PAGESINPARALLEL=3`), next to CAP's own `cds.query.limit`. All are optional; the values
shown are the defaults, except `search.maxRows` and `budget`, which have none (the numbers are examples):

```json
{
  "cds": {
    "query": {
      "remote": {
        "pagesInParallel": 5,
        "paging": true,
        "capClientLog": false,
        "budget": { "requests": 200, "rows": 50000, "seconds": 60 },
        "maskBackendErrors": false,
        "audit": false,
        "agentHints": false,
        "search": { "maxRows": 5000, "rank": false },
        "semiJoin": { "maxRows": 5000, "pageSize": 1000 },
        "join": { "maxRows": 5000 },
        "cache": {
          "aggregates": false,
          "semiJoins": false,
          "ttl": 300,
          "staleWhileRevalidate": 0,
          "perUser": false,
          "maxEntries": 500,
          "maxRows": 100000
        },
        "warmUp": {
          "await": false,
          "concurrency": 1,
          "tenants": []
        }
      }
    }
  }
}
```


| Setting | Description |
| --- | --- |
| `cds.requires.<Service>.kind` | `odata`, `odata-v2`, `odata-v4`, `soap`: `$search` case rule, SOAP dispatch. |
| `cds.requires.<Service>.model`, `.credentials.destination`, `.credentials.url` | Standard CAP: model of the external service, BTP destination, or a URL for local development. |
| `cds.requires.<Service>.impl` | Your own implementation: the plugin leaves the service alone. |
| `cds.query.remote.capClientLog: true` | Keep CAP's own remote-client debug lines and its warnings for failed requests the adapter handles: a rejected filter function, the 404 / 400 of a read by key (dropped by default, see below). |
| `cds.query.remote.budget: { requests, rows, seconds }` | Opt-in budget of one incoming request, over every layer of `RemoteApplicationService` below it: requests sent to external systems, rows they answered, seconds since the request began. Going over is a **502** `REMOTE_BUDGET_EXCEEDED` naming the setting. Each limit is optional; default: none. `@remote.budget` of a service or entity wins, see [Per service and entity](#per-service-and-entity). |
| `cds.query.remote.maskBackendErrors: true` | The client gets `The backend system could not process the request (reference <id>)` with the backend's status instead of its text; the detail is logged under the reference. Default off. `@remote.maskBackendErrors` of a service or entity wins. |
| `cds.query.remote.audit: true` | One line per incoming request on `cds.log('remote-audit')` (info): event, entity, user, tenant, protocol, status, backend requests and rows, time; no filter values. Default off. |
| `cds.query.remote.agentHints: true` | Adds hints for agents to the `@remote` services, their entities and elements (MCP `describe` and server description, OData `$metadata` `Core.Description`), never to database artifacts. Default off. See [Hints and instructions](#hints-and-instructions). |
| `cds.query.remote.aggregate.maxRows: <n>` | Source rows a query with its own GROUP BY / aggregates may read (default 5000; more is a 502). Not for `group by` entities, nor for a row count. See Aggregates of a query. |
| `cds.query.remote.paging: false` | Every read of all rows of a remote source that is not an aggregation is one request (see `@remote.paging`). Default `true`. |
| `cds.query.remote.pagesInParallel: <n>` | Requests of one read sent at the same time (default 5; `1` = one at a time): the pages of a full read (DISTINCT / GROUP BY, a filter evaluated in memory, association fetch, unpushed `$search`) after the first page, and the key chunks (200 parents each) of an association-path column fetch or `$expand`. The page size is `@cds.query.limit.max` of the source entity, else of its service, else `cds.query.limit.max`, else 1000. |
| `cds.query.remote.search.maxRows: <n>` | Opt-in limit for every entity: a `$search` that matched more than `n` rows of an entity whose association paths must be resolved is refused with a 502 naming `$filter` (the paths of every matched row are read before the page is cut). Default: no limit. `@remote.search.maxRows` on an entity wins. |
| `cds.query.remote.search.rank: true` / `{ by, columns, orderBy, maxRows }` | Relevance ranking of `$search` results for every entity (default `false`); `@remote.search.rank` of an entity wins per key, `false` on it switches it off. See [Relevance ranking](#relevance-ranking). |
| `cds.query.remote.cache.aggregates: true` | Cache the answers of every GROUP BY / DISTINCT entity (default off), see [Caching](#-caching). |
| `cds.query.remote.cache.semiJoins: true` | Cache the key sets of filters through associations (default off), see [Caching](#-caching). |
| `cds.query.remote.semiJoin.maxRows: <n>` | Most target rows a filter through an association reads for its keys (default 5000), see [Filters through associations](#-filters-through-associations). |
| `cds.query.remote.join.maxRows: <n>` | Most rows one source of a JOIN view contributes to a read (default 5000); more is a 502 naming `$filter`. See [JOIN views](#join-views). |
| `cds.query.remote.semiJoin.pageSize: <n>` | Rows per page when a filter through an association reads its target's keys (default 1000; a target served by this application: at most its `@cds.query.limit.max` / `cds.query.limit.max`). |
| `cds.query.remote.cache.ttl: <seconds>` | Time to live of cache entries when no annotation gives one (default 300). |
| `cds.query.remote.cache.staleWhileRevalidate: <seconds>` | An expired entry is still answered this long while a background read refreshes it (default 0: off), see [Caching](#-caching). |
| `cds.query.remote.cache.perUser: true` | Keep entries per user (needed when the destination propagates the user to the backend; default: shared). |
| `cds.query.remote.cache.maxEntries` / `.maxRows` | Entries kept (default 500, least recently used go first; search copies do not count) / rows an aggregate entry or a search copy may hold (default 100000, a larger answer is not kept). |
| `cds.query.remote.warmUp.enabled` | Run the `@remote.warmUp` reads (default: in Cloud Foundry or with the `production` profile), see [Warm-up](#warm-up-remotewarmup). |
| `cds.query.remote.warmUp.await: true` / `<seconds>` | The server listens only after the first warm-up reads, at most 45 seconds / that long (default: it does not wait). |
| `cds.query.remote.warmUp.concurrency` / `.tenants` | Warm-up reads at the same time (default 1) / tenants to warm (default: the one without tenant). |
| `@cds.query.limit.max` / `cds.query.limit.max` | Page size for reads of every source row. |

### `[remote]` query log

Every request sent to an external system (remote OData or SOAP, not the database or a service of this application)
is logged on `cds.log('remote')`:

- `info`: `[remote] - GET <destination>:<path>/<Entity>?$select=...&$filter=...` (SOAP: `[remote] - SOAP <service> <entity>`)
- `debug`: the query in the backend's names as one JSON line.

Both contain filter values. They are quiet by default (the plugin sets the level to `warn`); show them with `cds.log.levels.remote: 'info'` or `CDS_LOG_LEVELS_REMOTE=info`. CAP's
own remote-client lines on that channel (the request with headers, "Executing via @sap-cloud-sdk/http-client.") are
dropped, so debug shows exactly these two lines. So is CAP's warning (with the error and its stack) for a failed request the
adapter handles: a backend that rejects `tolower` in a `$search` filter (see `$search`), and a read by key answered with
404 (no such key: no row, or 404 to the client) or 400 (asked again as a filter). `cds.query.remote.capClientLog: true`
keeps them.

### Tracing (environment variables, read once at start)

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEBUG` | unset | Must contain `remote-service` or `*`. Unset: no-op logger, zero cost. |
| `LOG_LEVEL` | `debug` with `DEBUG`, else `error` | `trace` < `debug` < `info` < `warn` < `error`; falls back to `CDS_LOG_LEVELS_ESI`. |
| `LOG_TO_CONSOLE` | `true` with `DEBUG` | `warn` / `error` to stderr, the rest to stdout. |
| `LOG_TO_FILE` | `false` | Also write `${LOG_DIR:-logs}/remote-service-YYYYMMDD-HHMMSS.log` (plus `remote-service-latest.log`). Disabled when `NODE_ENV=production`. |
| `LOG_DIR` | `logs` | Directory of the log file. |

```bash
DEBUG=remote-service LOG_TO_FILE=true npm run watch
```

Each line: ISO timestamp, level, correlation id (`[boot]` outside a request), `[module.method]`, message, redacted JSON
context. Redacted keys (case-insensitive, recursive): `authorization`, `auth`, `password`, `pwd`, `token`,
`access_token`, `refresh_token`, `apikey`, `api_key`, `secret`, `cookie`, `set-cookie`, `x-csrf-token`.

---

## 🤖 AI agents and MCP

[↑ Table of Contents](#-table-of-contents)

A `@remote` service is a regular CAP service. Served over the [Model Context Protocol](https://modelcontextprotocol.io)
with SAP's plugin [`@cap-js/mcp`](https://cap.cloud.sap/docs/guides/protocols/mcp), an AI agent reads the same
projections as an OData client: the same push-down to the backends, the same mapping, the same `@requires` /
`@restrict` checks, and no tool code. This package has no dependency on any MCP package; the opt-in settings below
work for every protocol (MCP, OData, REST, Joule, A2A).

### Serving a service over MCP

1. Add the plugin to the application, with an exact version: `npm install --save-exact @cap-js/mcp`.
2. Name the protocols of the service. `@mcp` is a protocol annotation like `@odata`, and a service that names protocols
   is served by those only, so name `@odata` too to keep the OData endpoint:

   ```cds
   annotate CatalogService with @odata @mcp @mcp.instructions: 'Order Status: O open, X closed, C cancelled. Call setCustomerStatus only after the user confirmed the change.';
   ```

3. Turn on the settings for agents (see [Guardrails](#guardrails)) and, optionally, the plugin's own settings:

   ```json
   {
     "cds": {
       "mcp": { "prefix": true },
       "query": { "remote": { "agentHints": true, "budget": { "requests": 200, "rows": 100000, "seconds": 60 }, "audit": true, "[production]": { "maskBackendErrors": true } } }
     }
   }
   ```

The service is served at `/mcp/<service path>` (e.g. `/mcp/catalog`) next to `/odata/v4/catalog`. An agent connects
to it as a remote MCP server over Streamable HTTP, with the credentials of a user of the application. Under
`cds watch` the plugin can also register the endpoints with local agents (`cds.mcp.autowire`); see its documentation.

| Tool (`<Service>-` with `prefix`) | What `RemoteApplicationService` does with it |
| --- | --- |
| `describe` | Nothing at run time: the model, its docs and `@description` texts, including the hints of `agentHints`. |
| `query` | One CQL `SELECT`, run as a query of the service: filter, order and limit pushed to the backends, path columns and expands read by key across systems, GROUP BY / aggregates computed on at most `cds.query.remote.aggregate.maxRows` rows read. |
| `call` | An unbound action or function of the service: your handler, or forwarded to the backend with `@remote.operation`, as for an OData call. |

### Hints and instructions

`cds.query.remote.agentHints: true` writes what the adapter knows into the model (`Adapter hints: ...`), which
`describe` shows, the MCP server uses as its description and OData `$metadata` carries as `Core.Description`:

| Hint of | Text |
| --- | --- |
| the service | Entities of other systems are read on every request: select only the columns needed, keep a limit, totals with GROUP BY (at most `aggregate.maxRows` rows read); which entity comes from which system; its budget (`@remote.budget`, else `budget`), when set. |
| an entity | A filter on the whole key is one read by key; the row cap of aggregates and JOIN views; the mandatory filters of a SOAP source; its own `@remote.budget`. |
| an element | Filtered in memory (`@remote.filter.local`): combine it with another filter; an association to another system costs further requests. |

Where the hint goes:

- After your own doc comment, as a further paragraph.
- Without a doc comment: in `@description`, after your own `@description` text. An i18n text key
  (`@description: '{i18n>...}'`) is left as it is and gets no hint.
- Never as the first paragraph of a doc comment: the SQL for SAP HANA turns that paragraph into the `COMMENT` of a
  table, a column or a view, and a `@remote` service can have entities served from the database. So the hints reach
  neither SAP HANA (`cds build`, `cds deploy`) nor SQLite or PostgreSQL; a `COMMENT` there is your own doc.

`@mcp.instructions` is for what only your application knows: the meaning of codes, which action needs a confirmation,
what the services are for.

### Guardrails

An agent writes its own queries and retries. These opt-in settings bound and describe what it can do; they work for
every protocol:

- **Budget** (`cds.query.remote.budget`): the limits of each feature (join, aggregates, `exists`, `$search`, semi-joins)
  bound one step; a free-form query can stack them. The budget counts the whole incoming request, every layer of
  `RemoteApplicationService` included, and stops it with a 502 before the next backend request. A warm-up read and the
  background refresh of a stale cache entry have no budget.
- **Error masking** (`cds.query.remote.maskBackendErrors`): backend texts (host names, table names, values) do not reach
  the client; the adapter's own messages (400 / 501 / 502 saying what to change) are kept. Only the outermost layer
  masks: a layer below keeps the original error, its fallbacks read it.
- **Audit line** (`cds.query.remote.audit`): `READ CatalogService.Orders {"reference":"1a2b3c4d","user":"alice",
  "protocol":"mcp","status":200,"backendRequests":2,"backendRows":120,"elapsedMs":85}`. The protocol is the OData
  adapter's, else the first segment of the URL path (`mcp`, `rest`), else `internal`. The debug lines of the tracing
  log carry the same protocol, user and counts.
- **Agent hints** (`cds.query.remote.agentHints`): the docs of the services, entities and elements, see
  [Hints and instructions](#hints-and-instructions).

All four are in the example of [Serving a service over MCP](#serving-a-service-over-mcp); each one is independent of
the others.

### Per service and entity

The settings of `cds.query.remote` apply to every request of every `@remote` service. An application that serves
curated services to agents and others to its apps on the same process sets the budget and the masking on the agent
services only:

```cds
@remote
@remote.budget: { requests: 50, rows: 20000, seconds: 30 }
@remote.maskBackendErrors
service AgentService {
    entity Orders as projection on CatalogService.Orders;
    @remote.budget.rows: 2000                     // a tighter limit for one entity
    entity Items as projection on CatalogService.Items;
}
```

- The settings of the service the client called apply: its entity's annotation, then the service's, then
  `cds.query.remote`. The budget is resolved per limit (`requests`, `rows`, `seconds`); `@remote.budget: false` on the
  service or the entity: no budget at all. `@remote.maskBackendErrors: false` keeps the texts where the global setting
  masks them.
- The service must be a `@remote` service, the outermost one of the request: the layers below it (here
  `CatalogService`) count against its budget and keep their own annotations for requests sent to them directly. The
  apps reading `CatalogService` are not limited.
- The 502 names the annotation: `more than @remote.budget.requests of AgentService (50) allows`.
- An annotation on an entity is propagated to projections on it, like any annotation.

### The agent is the user

Every tool call runs as the user of the agent's connection (basic authentication, a JWT), with that user's roles and
attributes, as an OData request would:

- `@requires` and `@restrict ... where` apply; an entity or action the user may not see is left out of `describe`.
- A restriction on `$user.<attribute>` is pushed to the backend as a filter; a user without the attribute gets no row
  and no backend call.
- An `$expand` to a restricted entity is read through that entity's service, so the restriction applies there too.
- Caches keep one entry per effective filter, the restriction included: a cached row or total never reaches a user
  whose restriction would not let it through.

### Limits

- The MCP tools read and call unbound operations; CREATE / UPDATE / DELETE and bound actions are not served over MCP.
  Expose a change as an unbound action (`@remote.operation` forwards it).
- Backend data can contain text that tries to steer an agent. Connect trusted agents only and keep a human
  confirmation on every `call`.
- Every MCP query is a query of the service: `@cds.query.limit` and the `cds.query.remote` limits apply as for OData.
- The tools are meant for agents and are not a stable API; programs use OData.

---

## 🚦 Errors and results

[↑ Table of Contents](#-table-of-contents)

| Situation | Result |
| --- | --- |
| Backend rejects the pushed filter (400-like, or an association path) | Read again without the filter, whole WHERE in memory |
| Read by key of an unknown key | **404** `Entity '<name>' not found` (also when CAP wraps the backend's 404 as 502) |
| Read by key answered with 400 by the backend ("X does not exist" for an unknown key) | Asked again as a filter: **404** for a URL key read, no row for `in (...)`; a real error stays |
| Read by key whose WHERE re-check (request or projection) drops the row | **404** |
| Navigation `Parent('k')/_Assoc`: unknown parent key | **404** `Entity '<parent>' not found` |
| Navigation without a key on the first segment, a parameterized segment, an ON that is not equalities, more than 200 rows before the last hop | **501** |
| `$count=true` on a single entity | `@odata.count: 1` |
| Filter on the key that finds no row | `[]` with `$count = 0` |
| `SELECT.one` | One object, `undefined` without a row (OData: 404, or 204 for a nullable singleton) |
| Empty result | `[]`; with `$count`, `$count = 0` |
| WHERE with a false literal comparison | `[]`, no backend call |
| Path column across a to-many / filtered segment requested; path column on DISTINCT / GROUP BY | **501** before any backend call |
| Query column that can not be read (a path that is not to-one, `inline`, an expression without alias or with a function / operator not computed here) | **501** naming the column, before any backend call |
| A sub-select in the query's WHERE or HAVING (`ID in (SELECT ...)`) | **501** before any backend call |
| `SELECT distinct` over `*` / over an expression | **400** / **501** (over elements and paths: grouped here) |
| `order by` a column the query computes (`Qty * 2 as Double`) on more than 5000 matching rows | **502** (up to 5000: sorted, paged and counted here) |
| Calculated column over a to-many path, or an `exists` flag that cannot be computed, requested | **501** before any backend call |
| Projection `where` that can be neither pushed nor evaluated | **501** |
| JOIN view: a `right` / `full` / `cross` join, a source without an equality to the others, a column or a filter through an association, `exists` / a sub-select in a `where` | **501** |
| JOIN view: a source with more rows for the request than `cds.query.remote.join.maxRows` | **502** naming `$filter` |
| `$search` not pushable on more than 5000 rows | **502** naming the backend's rejection when a push failed |
| `$search` that matched more rows than `maxRows` (opt-in limit) of an entity with association-path columns | **502** naming `$filter`, before any path is read (the paths of every matched row would have to be read before the page is cut) |
| Paged read ends short of the backend's total | **502** (no partial aggregates) |
| Query with its own GROUP BY / aggregates: `*` or a column neither grouped nor aggregated, two columns of one name | **400** |
| Query with its own GROUP BY / aggregates: an expand, another expression, an aggregate or `having` / `orderBy` term not computed here | **501** naming the column |
| Query with its own GROUP BY / aggregates over more than `cds.query.remote.aggregate.maxRows` source rows | **502** naming the setting |
| An `exists` flag computed for more than 5000 rows | **502** naming the flag and the row count, before its association is read |
| Write to a JOIN view, static data, a SOAP source; association data without `@remote.write.deep`; source key not exposed | **501** |
| Write: unknown element, missing key, value contradicting the projection's `where`, deep data of the wrong shape | **400** |
| Write: row outside the projection's `where`, or no row for the entity's own key | **404** |
| Write rule fails | **400** with the rule's message; several: `MULTIPLE_ERRORS` with `details` |
| Write rule not serviceable (`@remote.assert` not a CASE, deeper / to-many path) | **501** |
| Invalid write settings | **500** naming the entity |
| Deep write with failed child rows | `MULTIPLE_ERRORS` (400 when all are 4xx, else 502), `details[].target` = row path |
| `writeSource` / `readSource` on an entity without a remote source | **501** |
| More backend requests / rows / seconds for one incoming request than `cds.query.remote.budget` or `@remote.budget` allows | **502** `REMOTE_BUDGET_EXCEEDED` naming the setting or the annotation |
| Any other backend error (read, write, operation) | Its status (502 without one), code and message; with `maskBackendErrors` (or `@remote.maskBackendErrors`): its status, code `REMOTE_SERVICE_ERROR`, a generic message with the reference |
| SOAP returns several rows per key | One per key |
| SOAP source with `@Soap.filterRestriction`: a mandatory filter field missing; a refusal of the SOAP adapter | **400** `MISSING_MANDATORY_FILTER` before any call; the adapter's code (never retried without the filter) |

---

## 🚀 Performance guide

[↑ Table of Contents](#-table-of-contents)

| Concern | Guidance |
| --- | --- |
| Filters evaluated in memory | Every row matching the pushed part is read, in pages (up to `pagesInParallel` at a time). Keep filters on plain mapped fields; push a restricting term along. |
| Filters through associations | Semi-joins are fast when the matching keys are few (pushed up to 200, in memory up to 5000) and each hop is joined on keys of projections served by this application. Declare an explicit ON when a managed association's derived keys are wrong. |
| Keys in a `$filter` | Lists of keys become reads by key (up to 50). |
| `$expand` / path columns on many rows | One batched request per association / hop and 200 parents; large parent sets mean several requests, sent up to `pagesInParallel` at a time. The association paths of every matched row are read before the page is cut: keep `$search` / `$filter` narrow, or set `search.maxRows` to refuse a search that is too broad. |
| `$search` without push-down | Bounded at 5000 rows (an answer cut by a page cap within the bound is read in pages); add a `$filter`. |
| `@remote.search.rank` | Free where every match is read anyway (search copy, local match, JOIN view): a page of tens of thousands of matches costs a few milliseconds, only the first `$skip` + `$top` rows are put in order. A search the backend pages reads every match once more when they are more than the page (at most `maxRows`): keep the term narrow, or use a search copy for a value help. Same settings on every layer: only the lowest one reads. |
| JOIN views | Each source contributes every row the pushed terms leave (at most `join.maxRows`) and is joined here; filter on plain columns (pushed), read by key (starts at the key's source). |
| DISTINCT / GROUP BY | Every source row, in pages (the first page with the count, the rest up to `pagesInParallel` at a time); prefer count requests (filter fixing every group column). A page that takes longer than the destination's `requestTimeout` (CAP, default 60000 ms) fails the read: lower the page size.  `$top` / `$skip` / `$orderby` apply to the groups after the aggregation (without `$top`, CAP's default page of groups: set `@cds.query.limit` on an aggregate with more groups); `$count` is the number of groups. |
| A query's own GROUP BY / aggregates (`$apply`, a handler's or an agent's query) | One read of at most `cds.query.remote.aggregate.maxRows` rows with the count (502 above); a source that answers less per read (a layer below: its `@cds.query.limit.max`) is read again in pages; filter first. A frequent or large aggregation belongs in a `group by` entity (paged, count requests, aggregate cache). |
| Many reads of the same stable data | Opt-in caches: `cds.query.remote.cache.aggregates` for GROUP BY / DISTINCT, `@remote.cache` for reads by key (see Caching). |
| A slow first read of a cached entity | `@remote.warmUp` reads it at start and renews the cache before it expires (see Warm-up). |
| `$expand` over a restricted target | Read through the target's service (one read per parent up to 50, then one filter read per batch): correct rows, more requests than a backend `$expand`. |
| Navigation paths | One read per segment. |
| Fields the backend ignores in `$filter` | `@remote.filter.local`, only where the remaining set is small. |
| Metadata | Alias maps, column plans and association metadata are cached per definition: free after the first request. |

---

## 🔒 Boundaries and security

[↑ Table of Contents](#-table-of-contents)

| Boundary | Detail |
| --- | --- |
| No authentication or authorization of its own | The request's user, tenant and locale are propagated to the connected services; CAP's `@requires` / `@restrict` on your service apply, and the target's restrictions apply to semi-join and association reads. |
| No business logic | Validation and derived values are declared (`@remote.assert`, `@remote.write.value`) or written in your handlers. |
| Writes are pass-through | No transaction across backend requests (deep writes stay partially written on failure). |
| No CDS definitions of its own | It only reads `cds.model`. |
| Minimal public surface | The package exports `RemoteApplicationService`; nothing else is part of the published typings. No override seams. |
| Logs | Filter values appear in `[remote]` lines; secrets are redacted in the tracing log; the audit line has none. |
| Backend error texts | Passed through by default; `maskBackendErrors` keeps them in the log only. |
| Shared caches | An entry is per effective filter, the `@restrict` condition included: a user never gets a row or total another user's restriction let through, also without `cache.perUser`. |

---

## 🩺 Troubleshooting

[↑ Table of Contents](#-table-of-contents)

| Symptom | Cause and fix |
| --- | --- |
| A filter is not pushed | The term reads a virtual, calculated, path, structured or unmapped field (or a function on SOAP). Map the field 1:1, or accept the in-memory evaluation. |
| A filter is ignored (every row comes back) | The backend cannot filter that field (`sap:filterable="false"`, V4 `NonFilterableProperties`). Add `@remote.filter.local`. |
| A filter through an association is slow | More than 5000 matching keys, or a hop without key join: the filter runs on expands. Check the `path-semijoin` log line ("Target read for a path filter"). |
| A boolean flag filter stalls the backend | The backend mishandles `Field != 'v'`: `@remote.pushdown: false` on the flag. |
| A date filter is rejected ("Invalid token") | A `Date` element over a date-time source without the date type: declare the element `Date` or `@odata.Type: 'Edm.Date'`. |
| 501 on `$select` / `$filter` / `$orderby` | Path across a to-many association or a filtered segment, or a path column on DISTINCT / GROUP BY. A calculated column over a to-many path: use `exists`. An `exists` flag the message names as not supported: see [Association flags (`exists`)](#association-flags-exists). |
| 501 "The WHERE of `<entity>` can not be applied" | The projection's `where` uses `exists`, a sub-select, `$at`, a to-many path, or `like` / `between` in an in-memory term. Move it into a `before('READ')` handler. |
| 502 `$search` "more than 5000 rows", or "matched more than <n> rows ... association paths" (only with `search.maxRows` set) | Add a `$filter`: the search is too broad to read the association paths of every matched row. Without `search.maxRows` a broad search over association paths is answered, slowly (200 parents per request, `pagesInParallel` at a time). |
| 404 on a read by key | Unknown key, or the WHERE re-check (request or projection) dropped the row. |
| `$expand` children missing | The association's join keys are wrong (managed association without declared keys). Declare the ON condition. |
| Write 400 `ASSERT_*` / `MULTIPLE_ERRORS` | A write rule failed; `details` name each element or child row. |
| 501 "Navigation '<assoc>' in the path" | A navigation path needs a key on its first segment and an association joined by equalities, foreign keys or shared keys; a parameterized segment and more than 200 parents before the last hop are not supported. |
| An unknown key in `key in (...)` / `Key eq 'x'` gives 502 | The backend answers an unknown key with 400; the adapter asks again as a filter. A 502 that remains is a real error (the filter read failed too, a malformed value, a bad column). |
| An `$expand` is `null` although the element has a value in the answer | The join key is read before any handler of your own changes the row (`after('READ')` and the like): an association over a value that a handler derives sees the raw backend value. Derive it in the model (a calculated column) and join on that, or expand in the layer above. |
| A text expand returned every language | CAP does not apply `@restrict ... where` to expanded entities; an expand over such a target is read through its service (not pushed to the backend). The restriction must be on the target entity's own definition. |
| 501 "cannot be served generically" after `@remote.cache` | `@remote: { cache: true }` is `@remote.cache` only: write `@remote` and `@remote.cache: true` as two annotations (the plugin logs a warning). |
| A cached answer looks stale | Entries live until their time to live and are per process; check `X-Cache` (`HIT; age=..`). A write through the adapter drops them in that process only. |
| One row makes a full read fail (backend 500 for one value of a column) | The adapter cannot skip a column: select the other columns, or correct the data. GROUP BY / DISTINCT read only the columns they use. |
| 502 `REMOTE_BUDGET_EXCEEDED` "Request budget exceeded ... cds.query.remote.budget.<limit>" (or "@remote.budget.<limit> of <service or entity>") | One incoming request needed more backend requests / rows / time than the opt-in budget: narrow it (a selective filter, fewer `$expand`, a smaller page) or raise that limit where the message names it. |
| `near "COMMENT": syntax error` at the deployment with `agentHints` (1.0.3 and earlier) | SQLite compiled with the SQL dialect `hana` (`cds.sql.dialect` or the `dialect` of the database) got the hints of a database projection of a `@remote` service as a view comment. Later versions never put the hints into the SQL: update the package. |
| "The backend system could not process the request (reference ...)" | `maskBackendErrors` is on: the backend's message is in the log, `cds.log('remote')` error line `Backend error (reference ...)`. |
| 502 "More than N source rows (cds.query.remote.aggregate.maxRows)" | A query's own GROUP BY / aggregates matched more rows than the limit: add a `$filter`, raise the setting, or model the aggregation as a `group by` entity (read in pages). |
| Nothing in the log | `DEBUG` must contain `remote-service`; check `LOG_LEVEL`, the sinks, `NODE_ENV=production` (no file), and the boot line "Registering READ and write handlers". |

Follow one request: find its correlation id and `grep '\[<id>\]' logs/remote-service-latest.log`.

<!--
### Application does not start: `CAPTS_LICENSE_MISSING` / `CAPTS_LICENSE_INVALID` / `CAPTS_LICENSE_EXPIRED`

The licence check of `@cap-ts/remote-service-adapter` failed in production. The message gives the reason. `MISSING`: `cds.capts.license`
is not set (check that the `CDS_CAPTS_LICENSE` variable reached the app: `cds env get capts`). `INVALID`: the token was
changed or truncated, does not grant `@cap-ts/remote-service-adapter`, or is bound to another Cloud Foundry org or space. `EXPIRED`: the
grace period is over. Contact SAP-Code-World for a new token. See [Licence](#licence-token).
-->

---

## ⚠️ Known limitations

[↑ Table of Contents](#-table-of-contents)

Pinned by the package's regression tests:

1. **JOIN views** are joined in memory: each source contributes the rows the pushed terms leave, at most
   `cds.query.remote.join.maxRows` (502 above). `right` / `full` / `cross` joins and paths through associations are 501.
2. **In-memory filters** (path, calculated, `exists` flag, structured, `@remote.filter.local` fields, filters through
   associations above 5000 keys) read every row the pushed part leaves: correct, but slow on very large sets. The first full read
   per entity is logged as a warning.
3. **Deep writes** are not transactional and do not delete children missing from the payload.
4. **Aggregates of a query** (`groupBy` / aggregate columns / `having` of the query, not of the entity) read at most
   `cds.query.remote.aggregate.maxRows` source rows (502 above) and are not cached.
5. **Caches** are per process (no sharing between instances) and `Cache-Control: no-cache` from the client is not honored.
5. **Navigation paths** need a key on the first segment; a parameterized segment is not supported; more than 200 parents before the last hop is 501.
6. **`$expand` over a restricted target** costs one read of the target per expand (up to 50 parents one read by key each, then one filter read per batch) instead of one backend `$expand`.
7. **`exists` flags** are computed for at most 5000 rows per read (502 above, see Association flags).
8. **Reads of every row in pages** are not one snapshot: rows written between two page requests can be missed or read
   twice, as can rows whose declared key is not unique. Only answers longer than one page are paged.
9. **An explicit `$orderby` on a path or calculated element** sorts only the page when the entity has more than 5000
   rows (logged).
10. **`@remote.warmUp`** reads as the privileged user: entries of entities whose users get a `@restrict ... where` filter
    are not found by them; a write through another instance does not trigger a new warm-up.
11. **`@remote.search.rank`** ranks only the page (logged) when a search the backend pages matches more than `maxRows`
    rows (default 5000) or the backend gives no count: a row on a later page can then rank higher than one on the first.
12. **Query semantics** (see `$filter` push-down) are those of the projection pipeline; the WHERE of a JOIN view's
    sources and the filters a semi-join plans keep their own push rules. Sub-selects are not supported (501). A sort by
    a column the query computes reads every matching row (at most 5000).

---

## 💬 Support and feedback

[↑ Table of Contents](#-table-of-contents)

- Bug reports and feature requests: [GitHub issues](https://github.com/cap-ts/remote-service-adapter/issues).
- Questions: [GitHub Discussions](https://github.com/orgs/cap-ts/discussions).

---

## 📄 License

[↑ Table of Contents](#-table-of-contents)

This package is provided under the terms of the **SAP-Code-World** [Usage License Agreement](LICENSE).
<!--
### Licence token

Using `@cap-ts/remote-service-adapter` in production needs a licence token from SAP-Code-World. The token is a signed text string. The
package checks it when the first `RemoteApplicationService` is initialised (server start), offline: no call home, no network access.

Set it as `cds.capts.license`. One setting serves every `@cap-ts` package. Keep it out of source control, like any
other credential:

| Where | How |
| --- | --- |
| Environment variable (Cloud Foundry, Kyma, local shell) | `CDS_CAPTS_LICENSE=<token>`, for example `cf set-env <app> CDS_CAPTS_LICENSE <token>` or an `mta.yaml` `properties` entry |
| Kubernetes secret | mount it as `<CDS_CONFIG root>/capts/license` (see CAP's `CDS_CONFIG` directory mode) |
| Local development | `.cdsrc-private.json`: `{ "capts": { "license": "<token>" } }` |

A licence covers this package only, selected `@cap-ts` packages, or every `@cap-ts` package. Several tokens (for
example one per package) go into the same setting, separated by spaces or commas, or as a JSON array; the best one for
each package is used.

What happens:

| Licence state | Production | Not production |
| --- | --- | --- |
| Valid | `info` log: licensee, expiry date, licence ID | same |
| Expires within 30 days | `warn` log | same |
| Expired, inside the grace period (30 days unless your licence says otherwise) | `error` log; reads keep working | same |
| Expired after the grace period, invalid, not granted for this package, or not set | the application does not start: error `CAPTS_LICENSE_EXPIRED`, `CAPTS_LICENSE_INVALID` or `CAPTS_LICENSE_MISSING` with the reason | `warn` log; the package runs in evaluation mode |

- **Production** means the cds profile `production` (`NODE_ENV=production`, which the Cloud Foundry Node.js buildpack
  sets) or running on Cloud Foundry.
- The check runs when a `@remote` service (or your subclass of `RemoteApplicationService`) is served. `cds build` and
  `cds compile` never run it.
- A licence can be bound to Cloud Foundry org or space GUIDs. It is then only valid in those orgs or spaces.
- A running application is never stopped. Renewing means setting the new token and restarting the app.
-->
© 2025 **SAP-Code-World**. All rights reserved.
