# 10. Components and APIs


| Element | Purpose | Notes |
|---|---|---|
| `StoreReader` | Structured read of `ns.dataset` ([§10.3](#103-structured-read)) | Metadata from the catalog (`MetadataProvider`), freshness options for replicas (`maxStaleness`, `onStale`, `waitTimeout`, `repin`). As built it has no output of freshness information as dictionary or graph properties; a graph reads the state and the time of a replica with the CTL functions `storeState` and `storeAsOf` (D28). |
| `StoreWriter` | Append, upsert, delete by key or replace into `ns.dataset` ([§10.4](#104-writing)) | `createIfMissing` with lifetime, expected schema version, batch and commit size, rejected-record port |
| `StoreQuery` | Dataset SQL ([§10.2](#102-sql-scope-d42)): a `SELECT` with output records, or an `INSERT INTO … SELECT` with a row count | Result metadata derived from the compiler at design time through the server |
| `StoreOperation` | Jobflow-style control: CREATE, DROP, TRUNCATE, ALTER ([§10.8](#108-dataset-definition-and-its-changes)), PUBLISH, REFRESH_REPLICA, WAIT_FRESH, plus CREATE_NAMESPACE, EXTEND_TTL and DROP_NAMESPACE for scratch namespaces (D20) | One operation per input record, like the file operation components |
| `storeLookup` | Lookup table over a lookup index | [§9.5](09-wrangler.md#95-lookups) |
| CTL functions (D28) | `boolean storeExists(string name)`, `long storeRowCount(string name)`, `date storeAsOf(string name)` (null unless a replica), `string storeState(string name)` (the replica state, or `ACTIVE`), `string storeKind(string name)` (`SHARED`, `SCRATCH`, `REPLICA` or `RUN`), `string storeLifetime(string name)` (`PERSISTENT`, `RETAINED` or `TEMPORARY`) | Read-only metadata for jobflow conditions, in `cloveretl.ctlfunction.commercial`. They resolve `run.*` within the calling run and need `READ`. Server runs only, like the components. No data access or SQL from CTL: rows are read through components, or through `storeLookup` with CTL's existing `lookup(name).get(key)` syntax. |
| REST | `/api/rest/data-store/v1/namespaces`, `/datasets/{ns}.{name}/schema`, `/records`, `/query`, `/replicas`, `/replicas/{id}`, `/replicas/{id}/refresh`, `/purge`, `/pause`, `/resume` (D41), `/replicas/{id}/snapshots`, `/replicas/{id}/changes?since=N` (P5, D29) | Public, OpenAPI-first like the DM public API |
| MCP | `store_list`, `store_schema`, `store_read`, `store_query`, `store_insert`, `store_replica_status`, `store_replica_refresh` | [§10.5](#105-mcp-tools). Write tools gated in the Designer like `ToolConfirmation.GATED`. |
| Server Console | *Data Store* pages: catalog browser, access, API tokens, and the Replicas page | [§10.6](#106-server-console-data-store-pages), [§8.10](08-replicas.md#810-management-in-the-server-console-d41) |
| Designer | Metadata of `StoreReader` and `StoreQuery` at design time (built, D50). An editor for every attribute, design-time checks and a preview (D68, planned) | [§7.14](07-run-namespaces.md#714-designer-and-local-runs), [§10.7](#107-designer) |

**State after P2.** Built: `StoreReader`, `StoreWriter`, `StoreQuery`, `StoreOperation` without the two replica operations, the four CTL functions, and the REST routes for namespaces, schema, records, query, tokens and upload sessions. Not built yet: `storeLookup`, the replica routes, MCP, the Server Console pages.

Details of the components as built:

- `StoreOperation` takes the dataset or namespace definition as a JSON `definition`. A duration inside that JSON (`ttl`, `timeout`, `maxStaleness`) is written in the ISO form only (`PT10M`); the component attributes also accept the short form (`10m`).
- `StoreOperation` refuses to run without an operation, and without a namespace where the operation needs one. The component's descriptor does not mark the two attributes as required, so the Designer shows no marker for them; the documentation page calls them required.
- `StoreReader` takes `filterParameters` as `name=value` pairs separated by `;` or a new line.
- `StoreQuery` writes one record with the row count to its second output port for an `INSERT`.
- `storeRowCount` is an exact `COUNT(*)` under the caller's row policy.
- `storeExists` is true once the dataset is defined in the catalog. That includes a replica that isn't loaded (`EMPTY`, `DORMANT`, `REFRESH_FAILED`); whether it has data is the question of `storeState`. In `run.*` it is true only once the dataset was written in the calling run. An unknown name, or a dataset the caller cannot read, answers false. *Decided 8 December 2026.* A job that used `storeExists` to mean "the replica has data" asks `storeState` instead.
- `storeState` gives a replica the state the Replicas page shows, so a replica stored as `FRESH` reads as `STALE` once it is past its freshness target. `storeAsOf` gives the time of the last successful refresh. *As built, 8 December 2026;* until then both were stubs for replicas (null and `ACTIVE`).
- `storeKind` gives the kind of the dataset's namespace. `storeLifetime` gives what happens to the dataset at the end of a run ([§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace)); outside a run namespace it is always `PERSISTENT`. *Decided 8 December 2026.*
- The rejected-record port follows `DBOutputTable`: `ErrCode` is empty and `ErrText` is the database's message.

## 10.1 REST for applications (D34)

The table above lists routes. An application outside CloverDX needs more than routes: an identity that is not a person, pages that stay consistent, and a safe way to load data. [§10.3](#103-structured-read) and [§10.4](#104-writing) define the read and write operations themselves; this section adds what the API needs around them.

**D34 (proposed). The public REST API is a full client of the store, read and write, with these rules.**

**Identity.** An application calls with an **API token**, not a user's password.

- A token belongs to a Server user, typically a service account, and acts with that user's grants and row policy attributes. It can be narrowed further to named namespaces and to `READ` or `WRITE`.
- Tokens are created and revoked by the user or by a `data_store_admin`, have an expiry, and are shown once. The store keeps a hash.
- A `data_store_admin` can create a token for another user (*decided* 8 December 2026, being built in P7.5): the request names the user. The token belongs to that user and acts with their grants and row policies, and the audit records both the admin who created it and the owner. This is how a service account of an application gets its token without anyone signing in as it. Nobody else can name another user.
- The token is an object of the store, kept in its catalog (Q24, decided 1 December 2026). It is separate from the session tokens and the MCP OAuth2 access tokens that `S/security/HttpAuthenticator` already handles: those identify a signed-in person or an MCP client, and cannot be narrowed to namespaces.
- Every call is recorded in the store audit with the token's id.

**Reading.**

| Rule | Detail |
|---|---|
| Paging | `GET /datasets/{ns}.{name}/records?limit=…` returns a `next` cursor. The cursor is a keyset position (the last key, or `__src_row`), not an offset, so deep pages cost the same as the first. |
| Consistency | The first page pins the dataset's current physical table and returns a **snapshot token** inside the cursor ([§6.2](06-namespaces.md#62-catalog-model)). Later pages read the same table, even after a publish or a refresh. The token expires after `datastore.rest.snapshotTtl` without use, and an expired one gets `410 Gone`, which tells the client to start again. |
| Filter, sort, fields | As [§10.3](#103-structured-read), with the filter in its JSON form. Sorting by anything but the key needs an index on the dataset, or the request is refused above a row limit. |
| Freshness | For a replica, the response carries `asOf` and the replica's state. The request may state `maxStaleness` and `onStale` ([§8.6](08-replicas.md#86-consumer-contract-and-snapshot-pinning)), except `LIVE`. |
| Schema | `GET …/schema` returns the fields and the schema version, also as JSON Schema. |

**Writing.**

| Rule | Detail |
|---|---|
| Small writes | `POST …/records` with a JSON array or NDJSON: append, or upsert by the dataset's key. Limited to `datastore.rest.maxInlineBytes` per request. One request is one transaction. |
| Idempotency | A write may carry an `Idempotency-Key` header. A repeat of the same key within 24 hours returns the first result and writes nothing, so a client can retry after a timeout without duplicating rows. |
| Schema | A write states the schema version it was built for. A mismatch is refused with the current version (`409 Conflict`). |
| Rejected records | The response lists rejected records with their position and reason, up to a limit. The request chooses whether one rejection fails all. |
| One record by key | For a dataset with a key: `GET`, `PUT`, `PATCH` and `DELETE` on `…/records/{key}`. `PUT` writes the whole row, inserting it if absent. `PATCH` changes the fields given and answers `404` if the row is absent. `DELETE` removes it. A key of several fields is written in key order, separated by commas, each part URL-encoded. A row the caller's row policy hides answers `404` to all four. |
| Bulk loads | An **upload session**, the REST form of build-then-publish ([§7.4](07-run-namespaces.md#74-publish-build-in-isolation-swap-atomically)): `POST /datasets/{ns}.{name}/uploads` opens it and returns an id; the client sends any number of chunks (NDJSON or CSV); `POST …/uploads/{id}/commit` publishes with mode `REPLACE`, `APPEND` or `MERGE`; `DELETE` abandons it. Readers see nothing until the commit. |
| Session storage | A session builds a publishable table (D33) owned by the session. An abandoned session is dropped after `datastore.rest.uploadTtl`. Its storage counts against the caller's quota. |

**Long operations.** A query or a commit that may outlast an HTTP request can be sent with `Prefer: respond-async`. The reply is `202 Accepted` with an operation resource (`/operations/{id}`) to poll for state and result. `datastore.query.timeout` applies to both forms.

**Limits and errors.** Each token has a request rate and a daily volume limit, with defaults in configuration. The two limits can be changed after the token is created (D70, *decided* 10 December 2026, not built); what the token may reach (its level, namespaces and owner) and its expiry cannot.

- A new route changes the two limits only. The secret stays the same.
- The owner may always lower the limits. On a token the owner created, the owner may also raise them, up to what could be set at creation. On a token that a `data_store_admin` created for another user, only a `data_store_admin` may raise them.
- No limit goes above the Server's maximum (D72, *decided* 11 December 2026, built the same day, not accepted). The maximum is a setting of its own, apart from the default:
  - `datastore.rest.maxRateLimit` is the hard limit of requests per minute for one token. Nobody can exceed it, a `data_store_admin` included; raising it is a change of the Server's configuration.
  - `datastore.rest.defaultRateLimit` is the rate of a token that names none. The store refuses to start if the default is above the maximum. Where the maximum is not set, it equals the default.
  - Creating a token and changing one both refuse a rate above the maximum.
  - Each call is held to the lower of the token's rate and the maximum, so a maximum lowered later binds existing tokens at once. The tokens page shows when a stored rate is held down.
  - The daily volume has the same pair, a default and a maximum; a maximum that is not set means no hard limit.
  - A total limit across all tokens is not part of this; it is left for later.
  - As built on 11 December 2026 (by the build's reports): before D72 a token stored with a rate above the default was held to the default, so the default was the maximum in effect. The page shows a held rate as "5,000 per minute, held to 1,000 by the Server", and the dialog *Change limits* names the maximum. A call with a user's login in place of a token is held to the default. The rate column of the tokens page sorts by the stored rate, not by the rate in effect.
- A change takes effect at once. A lowered daily volume counts what was already used that day.
- Each change is audited with the old and the new value, who made it and when.
- For this the store records with each token who created it, who revoked it, and when it was last used (*decided* 10 December 2026). The last use is written when a call authenticates with the token, at most once every 5 minutes per token, so it costs no write per call. A token from before, with no creator recorded, counts as created by an admin for its owner.

 Errors use one JSON shape with a stable code (`DATASET_NOT_FOUND`, `SCHEMA_MISMATCH`, `QUOTA_EXCEEDED`, `REPLICA_EXPIRED`, `SNAPSHOT_GONE`, …), in the manner of the Data Manager public API.

**Data plane.** REST calls run in the core, never through a worker lease. They are meant for application traffic and moderate loads. Loads of tens of millions of rows belong in a graph with `StoreWriter`.

**As built in P1 and P2.**

| Topic | What the API does |
|---|---|
| Status codes | An object the caller or the token cannot reach answers `404`; a visible one with too low a level answers `403`. `QUOTA_EXCEEDED` is `429`. |
| Error codes | Besides the ones named above: `UNAUTHORIZED`, `TOKEN_NOT_FOUND`, `CONFLICT`, `PAYLOAD_TOO_LARGE`, `INTERNAL_ERROR`, `STORE_UNAVAILABLE`, `STORE_DISABLED` (`503`, the store is switched off), `UPLOAD_NOT_FOUND` (`404`), `UPLOAD_EXPIRED` (`410`). Every error is the JSON shape, also in the obfuscated build. |
| Dates (D52, decided 3 December 2026) | A request body may carry any RFC 3339 date-time, with or without milliseconds. The other Server REST APIs require milliseconds; the store's API has a reader of its own for this. |
| Tokens | A token never reaches `MANAGE`. It cannot create a namespace or a dataset, and so cannot commit an upload with `REPLACE`, which needs `MANAGE`. |
| Limits | A sort without the key or an index is refused above 10,000 rows. `/query` refuses a result above the smaller of `datastore.query.maxRows` and 10,000 rows. The rate limiter is kept in memory per node. |
| Audit | Every call is written to the store audit as `REST <route>`. |
| Schema | `?format=jsonschema` adds a `jsonSchema` property to the answer. |
| Keys in a URL | A key value cannot contain `/`. |
| Leases | A structured read through `/records` holds no lease row. A concurrent drop or alter therefore does not wait for it. A `REPLACE` is covered by the snapshot token. |
| A malformed body | Is answered `400` before the switch is checked, so with the store off it gets `400`, not `503`. |

**Upload sessions as built (P2).**

- Routes: `POST /datasets/{ns.name}/uploads`, `GET` and `DELETE …/uploads/{id}`, `POST …/uploads/{id}/chunks` (NDJSON or CSV by `Content-Type`), `POST …/uploads/{id}/commit?mode=`.
- A session's table is a `publishTo` table in the hidden `UPLOAD` namespace ([§6](06-namespaces.md#6-namespaces)).
- A chunk and the commit of one session are serialised on the session, bounded by `lockTimeout`; a timeout answers `409`. At most 4 chunk writes run at once per node, and more are answered `409` with "try again".
- Sending a chunk again is not idempotent: the client must not repeat a chunk whose answer it did not get, and abandons the session instead.
- No quota applies to a session, only the licence size and `maxInlineBytes` per chunk.
- A session left in the middle of its commit by a crashed node is not reopened, because an `APPEND` or `MERGE` that may already have committed cannot be told apart from one that has not. It is dropped after `datastore.rest.uploadTtl`.

**Not built yet:** `Prefer: respond-async` and the operation resource.

Additions to [§5.7](05-architecture.md#57-configuration-proposed-keys):

```properties
datastore.rest.snapshotTtl=PT15M
datastore.rest.maxInlineBytes=
datastore.rest.uploadTtl=PT24H
datastore.rest.defaultRateLimit=
```

**Added in P7 for the Console.** The pages of [§10.6](#106-server-console-data-store-pages) and the *Data* tab of the execution history use the same API. Its additions are open to any caller with the right named.

| Topic | What the API does | State |
|---|---|---|
| A root run's namespace | `GET /runs/{rootRunId}/namespace` returns the state, the outcome, the keep switch, the datasets, the pinned replicas, the hint of [§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history) and the actions the caller may take. A tree that used no run datasets answers with the state `NONE`. A child run is answered with its root. Reading uses the check of the execution detail, so a run the caller cannot see answers `404`, like a missing one. | Built in P7.1a |
| Actions on it | `release`, `extend-retention` and `publish` on the same resource, for a `data_store_admin`. `release` answers at once (D65, [§7.6](07-run-namespaces.md#76-detecting-that-a-tree-has-finished)). | Built in P7.1a; the immediate answer of `release` is being built |
| API tokens | A token is refused on all four routes of a run namespace. | Built in P7.1a |
| A cut result of `/query` | Two optional fields of the request. `maxRows` makes the Server return the first rows and set `truncated` in the answer when there are more; without it an oversized result is refused, as before. `readOnly` makes the Server refuse anything but a `SELECT`. Existing callers see no difference. | *Planned*, P7.1b |
| Catalog, access and storage | A namespace's dataset list, grants and row policies, storage detail, truncate and drop. | *Planned*, P7.1b and P7.1c |

**Per-user attributes (D66, *planned*, after P7).** Routes for the mapping that row policies read ([§5.6](05-architecture.md#56-security)): list the attributes of a prefix; read, set and remove the values of one user for one attribute; replace the whole mapping of one attribute in one atomic call. They need `data_store_admin` or the right to manage that prefix, and each change is audited. The paths are fixed with the package.

## 10.2 SQL scope (D42)

**D42 (proposed, [issue #3](https://github.com/dpavlis/clover-datastore/issues/3)). Dataset SQL is full SQL over store datasets, not a restricted query form.** A developer who knows SQL on PostgreSQL, Oracle or SQL Server should be able to write the query they would write there. The same language is accepted by `StoreQuery`, REST `/query` and the MCP tools `store_query` and `store_insert`.

**What is supported**

| Area | Supported |
|---|---|
| Joins | Inner, left, right and full outer, cross; any number of datasets, across namespaces, including a dataset joined to itself |
| Grouping | `GROUP BY`, `HAVING`, the standard aggregates, `DISTINCT`, `GROUPING SETS` / `ROLLUP` / `CUBE` |
| Sub-selects | Scalar subqueries, `IN` / `EXISTS` / `ANY`, correlated subqueries, derived tables in `FROM`, common table expressions (`WITH`) |
| Set operations | `UNION [ALL]`, `INTERSECT`, `EXCEPT` |
| Window functions | `OVER (PARTITION BY … ORDER BY …)` with ranking and aggregate functions |
| Ordering and limits | `ORDER BY`, `OFFSET` / `FETCH` (and `LIMIT`) |
| Expressions | `CASE`, `CAST`, arithmetic, string, date and numeric functions |
| Writing | `INSERT INTO ns.dataset [(fields)] SELECT …` and `INSERT INTO … VALUES …` |
| Parameters | Named bind parameters, never string substitution |

**How it stays inside the store's rules.** The statement is not sent to the database as written. The core parses and validates it with Calcite against the catalog, then generates SQL in the database's dialect. In that step:

- every `namespace.dataset` is replaced by its pinned physical table ([§6.2](06-namespaces.md#62-catalog-model)), so the statement reads one version of each dataset
- `READ` is checked on every dataset read, and `WRITE` on the target of an `INSERT`
- the row policy of each dataset is placed below its scan, so a join, a subquery or an aggregate can never see a row the caller may not read
- names that are not store datasets are refused. A statement cannot reach catalog tables, other schemas or database functions with side effects.
- `datastore.query.timeout` and `datastore.query.maxRows` apply. A `SELECT` whose result is over `maxRows` is refused, naming the key. It is not cut.

**Refused, with the cause named** (as built): `NATURAL JOIN`, `WITH RECURSIVE`, `VALUES` outside an `INSERT`, `INTERSECT ALL` and `EXCEPT ALL` on Oracle and SQL Server, and a named `WINDOW` on Oracle. Names of common table expressions match ignoring case.

**Result metadata.** The compiler derives the output record from the statement, and `StoreQuery` uses it as its output metadata. A column's name is its alias, or the field name for a plain field; an expression without an alias gets `expr_<position>`. Types map back as: `VARCHAR` and `CHAR` to string, `INTEGER` to integer, `BIGINT` to long, `DECIMAL(p,s)` to decimal with the same precision and scale, `DOUBLE` and `FLOAT` to number, `BOOLEAN` to boolean, `TIMESTAMP` to date, `VARBINARY` and `BINARY` to byte. A result type outside this list is refused with the column named, and the author adds a `CAST`.

- **D51 (decided 3 December 2026). A `DATE` result is a CloverDX `date`**, the day at 00:00 UTC. `TIME`, `SMALLINT` and `TINYINT` results are still refused.
- Aggregates: `COUNT(*)` is long. `AVG` of `decimal(p,s)` is `decimal(p,s)`, and `AVG` of an integer is `decimal(25,6)`. `SUM` of `decimal(p,s)` is `decimal(38,s)`.

**The compiler** renders SQL from the validated statement, not from Calcite's relational plan. Each dialect needed corrections to what Calcite writes: date truncation, cast types, aliases of derived columns and their case on all three; timestamp literals and `CAST AS DATE` on Oracle; null ordering and `OFFSET` without `ORDER BY` on SQL Server.

**`INSERT INTO … SELECT`** runs entirely inside the database. No row passes through the engine, so it is the fast way to derive one dataset from others.

- The target may be a shared or scratch dataset, or `run.x`. A replica is never a valid target.
- It is one transaction, coordinated through the lease registry like any other write (D32), and it counts against quotas.
- The selected columns must match the target's fields by name, or by position when a field list is given. Types follow the store's type mapping ([§5.5](05-architecture.md#55-type-model)).
- `StoreQuery` then has no output records. It returns the number of rows written, on an optional output port and in the job log.
- Through MCP an `INSERT` has its own tool, `store_insert`, a write tool gated like the other write tools; `store_query` accepts a `SELECT` only ([§10.5](#105-mcp-tools)). Through REST it needs a token with `WRITE` (D34).

**Functions and portability.** The three databases do not have the same functions.

- A **portable set** behaves the same on all three: the functions Calcite translates for each dialect. It is listed in the documentation, and a statement that uses only these runs unchanged on any store database.
- **Functions of the store's own database** are also accepted, provided they are on an allow-list of side-effect-free functions for that dialect. The validator marks such a statement *not portable*, and Designer shows the mark. This gives developers what the database offers without tying every deployment to the smallest common set.
- The allow-list is the agreed rule (Q28, decided 1 December 2026). The list for each dialect ships with the product and is extended by release, not by configuration: a function is added only after it is checked to have no side effects and no access outside the statement's datasets.
- As built, the lists are in the file `store-functions.properties`.
  - **Oracle** has `LENGTH`, and since 3 December 2026 `CHR`, `SOUNDEX`, `REGEXP_LIKE` (as a condition) and `REGEXP_REPLACE`. It has no equivalent of `LEFT`, `RIGHT`, `REPEAT`, `SPLIT_PART` or `LOG10`. `TO_CHAR` and `TO_DATE` are left out because their result depends on the session's language settings.
  - **SQL Server** has only `CONCAT` and `LOG10`. `DATEADD`, `DATEDIFF` and `DATEPART` cannot be parsed; `EXTRACT` is used instead.

**Not supported, by decision (Q27, 1 December 2026):** `UPDATE`, `DELETE` and `MERGE` statements, and DDL such as `CREATE TABLE … AS SELECT`. Rows are changed through `StoreWriter` (upsert, replace) and datasets are created through `StoreOperation`. This holds for now and can be revisited once the first release is in use.

**Reserved words (D71, *decided* 11 December 2026, built the same day, not accepted).** Dataset SQL is parsed by a standard SQL parser, so a namespace, dataset or field whose name is a reserved word of SQL, such as `rows`, is written in double quotes in a statement: `SELECT * FROM p8rep."rows"`. The Server gives each name in its SQL form, and the Console and the Designer use that form wherever they write or insert a name. Such a name is allowed; creating one gives a warning, not a refusal. A syntax error names the position and what to do, and does not list the parser's tokens ([§16](16-ui-review-2.md), 2.5).

## 10.3 Structured read

**D46 (proposed). This specification is self-contained.** It was written as an addition to an earlier document, the *Dataset Store — Technical Specification* of 8 November 2026, and cited it by section number. A reader should not need a second document, and the section numbers cited do not match the copy of that document that survives. The parts that this spec took from it by reference are therefore defined here: the structured read (this section), writing ([§10.4](#104-writing)), the form of a row policy ([§5.6](05-architecture.md#56-security)) and the acceptance statements of P0 and P1 ([§11.1](11-phasing.md#111-acceptance-statements)). They are restated from what the rest of this spec requires of them, and are proposals like any other.

A **structured read** is a request against one dataset with no SQL text. The same request serves `StoreReader`, REST `/records`, MCP `store_read`, Wrangler source browsing ([§9.4](09-wrangler.md#94-previews-and-browsing)) and, for its filter part, row policies.

| Part | Meaning |
|---|---|
| Dataset | `namespace.dataset` |
| Fields | The fields to return, in the order given. Default: all fields in schema order. `__src_row` is returned only when asked for. |
| Filter | A condition tree, see below. Default: none. |
| Sort | A list of fields, each ascending or descending. Nulls sort first when ascending and last when descending, on every database. Default: the dataset's key, or `__src_row` when it has none. |
| Limit and position | A row limit, with an offset (components, Wrangler) or a cursor (REST, [§10.1](#101-rest-for-applications-d34)) |
| Version | Chosen by the caller's pin ([§6.2](06-namespaces.md#62-catalog-model)). For a replica, the freshness options of [§8.6](08-replicas.md#86-consumer-contract-and-snapshot-pinning). |

**The filter** is a tree of conditions joined by `AND`, `OR` and `NOT`. A condition compares one field with literals:

| Operator | Values |
|---|---|
| `=`, `!=`, `<`, `<=`, `>`, `>=` | One |
| `IN` | A list |
| `BETWEEN` | Two, both included |
| `LIKE` | A pattern with `%` and `_`. `ILIKE` ignores case. |
| `IS NULL`, `IS NOT NULL` | None |

- A value is a literal of the field's type or a named parameter. It is never an expression, a function call or another field. Anything more belongs in dataset SQL ([§10.2](#102-sql-scope-d42)).
- Date literals are ISO 8601 and are read as UTC when they carry no offset (D26).
- A comparison with null is never true, as in SQL.
- String comparison follows the collation of the store database. `ILIKE` and a condition marked `ignoreCase` compare upper-cased values.

The filter has two written forms with the same meaning:

- **Text**, for the `filter` attribute of `StoreReader` and for row policies: `country = 'CZ' AND (amount >= 1000 OR vip = true)`. Graph parameters are resolved before parsing; named parameters are written `:name`.
- **JSON**, for REST and MCP: `{"and": [{"field": "country", "op": "=", "value": "CZ"}, {"or": [ … ]}]}`.

Spellings chosen in P1: in the text form, `ignoreCase` is written `IGNORE CASE` after a comparison or an `IN`. In the JSON form, a principal attribute in a row policy is `{"attribute": "user.name"}`. The key, or `__src_row`, is appended to any sort that lacks it, so every position in a paged read is unique.

**Rules**

- The store parses the filter itself and builds a parameterised statement from it. No part of the text reaches the database as written, and no Calcite compilation is needed.
- The caller needs `READ`. The caller's row policy is added to the filter with `AND`.
- An unknown field, or a value that does not fit the field's type, is refused with the field named.
- Sorting or filtering a large dataset by a field without an index is allowed in a graph. REST and MCP refuse it above a row limit ([§10.1](#101-rest-for-applications-d34)).
- `StoreReader` takes its output metadata from the catalog, limited to the requested fields.

## 10.4 Writing

Restated under D46, proposed. Rows are written by `StoreWriter`, by REST ([§10.1](#101-rest-for-applications-d34)) and by `INSERT` in dataset SQL ([§10.2](#102-sql-scope-d42)). All need `WRITE`; creating a dataset needs `MANAGE`.

**The key.** A dataset may declare a key: one or more fields that are unique and not null. It is set by `StoreOperation CREATE` or `ALTER`, or by `createIfMissing`, and is enforced by a unique index. Every row also has the system column `__src_row`, an ordinal the store assigns on arrival; it gives a stable order to datasets without a key. Further indexes, the allowed schema changes, row audit columns and retention are in [§10.8](#108-dataset-definition-and-its-changes).

**Modes of `StoreWriter`**

| Mode | Effect | Needs a key |
|---|---|---|
| `APPEND` | Inserts every record | No |
| `UPSERT` | Updates the row with the same key, inserts the others | Yes |
| `DELETE` | Deletes the rows whose key equals the key of an incoming record. Other fields of the record are ignored. | Yes |
| `REPLACE` | Loads the records into a new physical table and then moves the dataset's pointer to it ([§6.2](06-namespaces.md#62-catalog-model)). Readers see the old content until the swap and the new content after it, never a mixture. An empty input makes the dataset empty. | No |

`TRUNCATE` is not a writer mode. It is a `StoreOperation`, done by the core ([§5.3](05-architecture.md#53-data-plane-how-records-travel)).

**Rules**

- **Fields are matched by name.** A record field missing from the dataset is refused. A dataset field missing from the record gets its default, or null; if it is not nullable and has no default, the write is refused before the first row.
- **Schema version.** The writer may state the schema version it expects. A mismatch fails, or, for an additive change with `allowSchemaUpgrade`, adds the new fields first ([§5.5](05-architecture.md#55-type-model)). As built, `allowSchemaUpgrade` adds nullable fields only.
- **`createIfMissing`** creates the dataset from the input metadata, with the lifetime, key and description given on the component ([§6.3](06-namespaces.md#63-descriptions-d43), [§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace)). It also takes `rowAudit`, and in a run namespace `retainedFor`, `keepOnFailure` and `publishTo` ([§7](07-run-namespaces.md#7-run-scoped-namespaces)).
- **Counting.** `rowsWritten` counts the records accepted. `DELETE` ignores record fields that are not in the dataset.
- **Transactions.** `REPLACE` is always atomic. For the other modes `commitSize` sets the number of rows per transaction; the default `0` means one transaction for the whole input, so a failed write leaves nothing. With a `commitSize`, the batches committed before a failure stay.
- **Rejected records.** A record the database refuses (a null in a not-nullable field, a value too long, a duplicate key in `APPEND`) goes to the rejected-record port with its reason. When the port is not connected, the first rejection fails the write. When a batch fails, the lease executor sends it again in halves to find the rejected records ([§5.3](05-architecture.md#53-data-plane-how-records-travel)).
- **Batches.** A bulk load ends a batch at 8 MB of records. The other paths (upsert, delete, and Oracle's array inserts) use 50,000 rows per batch, with the same 8 MB limit. A batch size set on the component replaces the row count; the 8 MB limit stays. The speed required of a load is D59 ([§5.3](05-architecture.md#53-data-plane-how-records-travel)).
- **Coordination.** A write holds a lease for its duration (D32). Two writers may append to one dataset at once. `REPLACE`, truncate, alter and drop wait for running leases ([§7.8](07-run-namespaces.md#78-concurrency-inside-a-tree)).
- **Replicas** are written only by their refresh. Every other write to a replica is refused.
- **Quotas and the licence limit** are checked when the write starts and again at each commit ([§5.8](05-architecture.md#58-licensing), [§7.12](07-run-namespaces.md#712-quotas)). A write into a namespace with a rows or bytes quota is served by the core, not leased.
- **Which path a write takes** is decided by the store. A component cannot ask for the proxied path; only `datastore.lease.mode=OFF` forces it.

## 10.5 MCP tools

Phase P6. The tools give an AI assistant the same access a REST client has, as the calling user, under that user's ACL and row policy.

| Tool | Kind | Does |
|---|---|---|
| `store_list` | Read | Namespaces the caller can read, or the datasets of one, each with its description (D43), kind, row count estimate and, for a replica, its state and `asOf` |
| `store_schema` | Read | Fields, types, key and schema version of one dataset |
| `store_read` | Read | A structured read ([§10.3](#103-structured-read)) with the filter in JSON form. A page of at most 200 rows, 50 by default. |
| `store_query` | Read | One `SELECT` in dataset SQL ([§10.2](#102-sql-scope-d42)). An `INSERT` is refused, naming `store_insert`. |
| `store_insert` | Write | One `INSERT INTO … SELECT` or `INSERT INTO … VALUES`. Returns the number of rows written. |
| `store_replica_status` | Read | State, `asOf`, last refresh and next scheduled refresh of one replica |
| `store_replica_refresh` | Write | Starts a refresh of one replica, or joins a running one. Needs `READ` on the replica and observes `minOnDemandInterval`, as every on-demand refresh does ([§8.4](08-replicas.md#84-refresh)). |

- **Group and gate.** The tools form their own group, a new `ToolCategory`, built like the Data Manager group: a configuration switch (`clover.mcp.datastore.enabled`), an endpoint of their own beside the existing ones, and membership of `/mcp/all/v1`. The group is admitted only where the `dataStore` licence module is present and the store is enabled, to a caller who holds `data_store_use` and a new permission `mcp_data_store`. Whether a call spends an AI seat follows the Data Manager group.
- **Hidden when not available.** Where the gate refuses, the tools are absent from the tool list, not listed and failing.
- **Limits.** Row and text limits follow the existing `dataset_query` tool: a cap on rows, on the length of one value and on the whole answer, and the statement timeout of `datastore.query.timeout`. A cut answer says how to ask for the rest.
- **Write tools** are listed in the Designer's `ToolConfirmation.GATED`, so the Designer asks the user before either runs.
- **Same code path.** The tools call the services behind the REST API and add no logic of their own, so a tool and the matching REST call always agree.

## 10.6 Server Console: Data Store pages

Phase P7. A *Data Store* entry in the Server Console menu, beside *Data Sets*, shown to holders of `data_store_use`. It is the embedded `data-store` web app that already holds the Replicas page ([§8.10](08-replicas.md#810-management-in-the-server-console-d41)). The design review proposed more than this; what is listed here is the first version.

**The menu.** The *Data Store* section of the Console menu has three entries. All three are Vue pages of the one web app, built like the newer pages of the Console and after the rules of [§10.9](#109-rules-for-every-web-page-d63).

| Entry | Page | Shown to | Phase |
|---|---|---|---|
| *Data Store* | The catalog browser | `data_store_use` | P7 |
| *Replicas* | The Replicas page ([§8.10](08-replicas.md#810-management-in-the-server-console-d41)). An admin sees every replica, another user those they can read. | `data_store_use` | P3 |
| *API tokens* | The API tokens page | `data_store_use` | P7 |

The store has one more view, outside this section: the *Data* tab of a run in the execution history ([§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history)).

**Catalog browser.** On the left, namespaces grouped by kind: *Shared*, *Replicas*, *Scratch*, *Runs with kept data*. A user sees the namespaces they have `READ` on; a `data_store_admin` sees all. On the right, the datasets of the selected namespace (name, description, rows, size, schema version, last write), or one dataset in tabs.

The arrangement, as an illustration only; the visual design follows the Console's component library and is not fixed here:

```
┌ Namespaces ───────────┬ sales (shared) ───────────────────────────────────┐
│ Shared                │ Dataset     Description   Rows    Size   Last write│
│   sales               │ customers   …             1.2M    310MB  today     │
│   finance             │ orders      …             8.4M    2.1GB  today     │
│ Replicas              ├───────────────────────────────────────────────────┤
│   xero                │ customers:  [Data] [Schema] [Access] [Storage]     │
│ Scratch               │  the first 1,000 rows, and a query box             │
│   tmp_4711            │                                                    │
│ Runs with kept data   │                                                    │
│   run 98231           │                                                    │
└───────────────────────┴────────────────────────────────────────────────────┘
```

The tabs of one dataset:

| Tab | Content | Shown to |
|---|---|---|
| **Data** | The first 1,000 rows of the dataset, read-only, and a box to run a `SELECT` and see the first 1,000 rows of its result (D64, below). When a row policy applies to the viewer, a banner says the rows are filtered. | `READ` |
| **Schema** | Fields, types, key; the list of schema versions; download as CloverDX metadata (`.fmt`) | `READ` |
| **Access** | Since D73: what the namespace gives, the grants that narrow it for this dataset, the row policies, and the effective access of a user or group. Editing for `ADMIN`. The grants of the namespace are in the namespace's own *Access* tab. | Every user for their own access; `ADMIN` on the namespace for the rest |
| **Storage** | The current physical table, retired tables waiting to be dropped, and the leases and pins that hold them (D32) | `data_store_admin` |

**Actions**

- Namespace: create, edit the description, link to a sandbox or unlink, set a quota, extend the TTL of a scratch namespace, drop
- Dataset: edit the description (which makes it a `USER` description, D43), truncate, drop. Truncate and drop first list the leases they would wait for.
- A run namespace with kept data links to its run in the execution history, whose *Data* tab ([§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history)) links back.

**The *Data* tab of a dataset (D64, *decided* 7 December 2026).** The Console is an administration tool. It lets a user inspect a dataset and debug with it; it is not a browser for whole datasets of any size. An application or a later widget on top of a dataset can offer that through the REST API, outside the Console.

- **The rows shown.** One read of the first 1,000 rows, in the order of the key where the dataset has one, by the rules of the preview below. There is no paging through the dataset and no sorting or filtering on the Server.
- **The count** comes from the catalog: "1,000 of 2,400,000 rows".
- **Sorting and the text filter** work in the browser on the rows shown, and the tab says so: sorting orders only these rows, and the filter shows "12 of 1,000" ([§10.9](#109-rules-for-every-web-page-d63)).
- **The query box.** A text box, filled in with `SELECT * FROM namespace.dataset`, and a *Run* button. The statement is Dataset SQL ([§10.2](#102-sql-scope-d42)), so it may filter, order, aggregate and join other datasets the user can read. Access rights and row policies apply as on every other path.
  - The result is shown in the same table, cut to its first 1,000 rows, with a note when the statement returns more.
  - Only a `SELECT` runs. The Server refuses anything else, so the box cannot write even when the page is bypassed.
  - An error shows the compiler's message with its position in the statement.
  - The box uses `/query` with the row limit and the read-only switch of [§10.1](#101-rest-for-applications-d34) (*planned* for P7).

**Access at namespace level (D73, *decided* 11 December 2026, built the same day, not accepted).** As built in P7 the grants of a namespace were shown only in the *Access* tab of a dataset, so a namespace without datasets had no place to manage access, and the same namespace grants appeared under every dataset.

- **Namespace.** The namespace has an *Access* view of its own, beside its header, also when it has no datasets. It shows and edits the explicit grants on the namespace, and shows the grants derived from a linked sandbox or workspace with their origin (D24).
- **Dataset.** The *Access* tab of a dataset keeps what belongs to the dataset: the grants that narrow the namespace for it, and its row policies. A line above them says what the namespace gives, with a link to the namespace's view.
- **Effective access.** Both places answer "what may this user or group do here, and why": the effective level, and each reason as a fact (an explicit grant, a grant to a group the user is in, a grant derived from a sandbox permission, `data_store_admin`, a narrowing grant on the dataset); for a dataset also the row policies that apply. The Server computes it with the code that checks access. A holder of `ADMIN` or a `data_store_admin` may ask for anyone; every user may ask for themself.

As built on 11 December 2026 (by the build's report; unit tests only, not accepted):

- **Two tabs under the namespace header**, *Datasets* and *Access*, in place of a view "beside" the header. The address carries the open tab.
- **The dataset's *Access* tab is shown to every user**, not only to a holder of `ADMIN`, because every user may ask for their own access. A user without `ADMIN` sees the line on what the namespace gives and their own effective access; the grants and row policies stay with `ADMIN`.
- **Effective access** shows the caller's own access first; a holder of `ADMIN` or a `data_store_admin` picks any user or group. A new REST route gives the answer, worked out by the code that checks access.
- **A wrong text corrected:** the page said a row must match all row policies of a dataset. The rule is any one of them ([§5.6](05-architecture.md#56-security)), and the text now says so.

**Editing row policies (D76, *decided* 12 December 2026; the edit and the list of attributes built, gate report of that day, not accepted; the index hint built, its gate not run).** As built, a row policy can be added and dropped on the *Access* tab, not changed, and the *Filter* field offers attributes without showing which exist. The product owner asked for both after working with the page; the index hint was proposed by the spec author on his question about the cost of a policy.

- **Edit.** A row policy can be changed in place: the dialog opens with the current principals and filter, and a save writes one audit record. The warnings of a save ([§5.6](05-architecture.md#56-security)) are shown as for a new policy.
- **The declared attributes.** Beside the *Filter* field, in the dialogs for adding and editing, an action opens the list of declared attributes with prefix, name and description. Choosing one inserts `user.attributes.<prefix>.<name>` at the cursor. Nothing new is needed for it: the names and descriptions of declared attributes are readable by every user of the Data Store, and values stay with those who may see them today.
- **An index hint.** After a save, when the policy compares a field that has no index and the dataset is large, a notice names the field and offers *Create index* (D49). It is a hint and never happens with the save, because an index change may block writers (D54) and an index helps only when the policy leaves a user a small share of the rows. It appears from an estimated 100,000 rows, a number the key `datastore.policy.indexHintRows` changes (the build's proposal, recommended by the spec author); a key field or the first field of an existing index counts as indexed.
- **Why `IN` only, and what it costs.** An attribute is a list, so `=` has no clear meaning and stays refused. The values are bound as a plain list; with one value the databases treat `IN` as `=`, and with several they probe an index once per value. `NOT IN` cannot use an index, as `!=` cannot.
- **Plain indexes only.** Bitmap indexes are not offered: only Oracle has them, in one edition, and they lock badly under concurrent writes.
- **As built (12 December 2026, by the build's gate report).** The edit and the list of attributes are built and their gate has passed. Editing needs `ADMIN` on the dataset, as creating a policy does. A statement that is running, or a cursor that is open, keeps the filter it started with; the next page of a paged REST read uses the changed filter, as it does after a policy is added or dropped, so a tightened policy holds at once. A token gets `403` on the route, an unknown policy `404`. *Insert attribute* puts the name at the cursor or in place of the selected text. The help text of the dialog names the per-user attributes and the system values.
- **The index hint as built (12 December 2026, by the build's report; merged, its gate not run).** The answer of a save lists each compared field that no index and no key starts with, when the dataset has 100,000 rows or more. The row count is the database's own estimate, the number the dataset list shows, because the catalog keeps none; on a table whose statistics are stale the hint may be missing. *Create index* asks for confirmation, saying that the dataset is marked as changing and may wait for running writes. The route needs `MANAGE`, which a holder of `ADMIN` has, writes the audit action `CREATE_INDEX`, and refuses a bytes field and a field that already starts the key or an index.
- **REST, by the build's plan.** Two routes are new, because neither existed, contrary to what the spec author assumed: `PUT /datasets/{dataset}/row-policies/{policy}`, which keeps the id of the policy, writes the audit action `UPDATE_ROW_POLICY` and answers the warnings as a create does; and `POST /datasets/{dataset}/indexes` for a plain index, which marks the dataset as changing as a change of its definition does. The answer of a save gets an optional list `indexHints`. Nothing existing changes.
- **Order (product owner, 12 December 2026).** The edit and the list of attributes are built first, with the two small findings of the *Attributes* page; the index hint and its route follow, and all of it comes before D75. He first made the acceptance of P9 wait for the edit, then accepted P9 the same day before it was built. By the build's plan: edit 2 days, list 1, hint 3 to 3.5, findings 0.5, gate 1.

**Preview** (*decided* 6 December 2026). Wherever the Console lists data the store holds, the user can look at its first 100 rows, to inspect what is stored. It is one component, used in three places:

| Place | Offered for | Phase |
|---|---|---|
| The Replicas page ([§8.10](08-replicas.md#810-management-in-the-server-console-d41)) | Each replica that holds data | P3 |
| The *Data* tab of a run in the execution history ([§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history)) | Each dataset of a kept or retained run namespace | P7 |
| The catalog browser | Every dataset; the *Data* tab uses the same component with a limit of 1,000 rows and adds the text filter and the query box (D64) | P7 |

- **It is an ordinary read**, one call of the structured read ([§10.3](#103-structured-read)) with a limit of 100. The viewer needs `READ`, a row policy filters the rows and the banner says so, and the call is audited like any REST read. It adds no Server code of its own.
- **Which rows.** In the order of the key, where the dataset has one. Without a key the order is the database's and can differ between two previews; the preview says so. Run datasets usually have no key.
- **Wide values.** A long string or a binary value is cut in its cell, and the full value is shown on demand.
- **Nothing to show.** A replica that is only configured, or whose snapshot may not be served ([§8.3](08-replicas.md#83-identity-and-parameters)), shows the reason and no rows. So does a run namespace whose data was dropped, or whose tree is still running; the reason comes from the description of the run namespace, not from the refused read.
- **Read-only.** No filtering or editing. To filter or query, the user opens the dataset in the catalog browser. The columns can be sorted, and the preview says that this orders only the 100 rows shown ([§10.9](#109-rules-for-every-web-page-d63)).
- **Changed on 10 December 2026 (D69, *decided*, not built).** Every preview is one viewer with the same limits: 100 rows first, 100 more on request, up to 1,000; the catalog *Data* tab too, which no longer loads 1,000 rows at once (this amends D64). The viewer has the query box, folded by default, also on the Replicas page; so "to query, open the catalog browser" no longer holds. The count above the table is the number of rows loaded, and all of them can be reached in one scroll area ([§15](15-ui-review.md), 2.4 to 2.6).

**API tokens.** A page listing the caller's tokens, and for a `data_store_admin` everyone's: create with expiry and limits, show the secret once, revoke (D34). For a `data_store_admin` the create dialog has an *Owner* choice, to create the token for another user ([§10.1](#101-rest-for-applications-d34)).

Changed on 10 December 2026 (D70, *decided*, not built), from the product owner's review of the page:

- **State filter.** *Active*, *Expired*, *Revoked*, *All*; *Active* by default. It replaces the switch that showed revoked and expired tokens.
- **Detail panel.** A click on a row opens a read-only panel: name, owner, access level, every namespace on its own line, expiry, created, state (revoked when and by whom), the two limits, who created it, and the last use, which is exact to 5 minutes. A value the store did not record for an older token shows as "not recorded". Facts are label and value ([§10.9](#109-rules-for-every-web-page-d63)).
- **Revoke** is a button in the panel and an entry of the row's menu. As built in P7 the menu button did not show and *Revoke* was reachable by right-click only; that is a defect and is fixed first.
- **Limits.** The panel changes the rate limit and the daily volume of a token, by the rules of [§10.1](#101-rest-for-applications-d34).

**API.** The pages use the public REST API. What it lacks (grants, policies, tokens, storage detail) is added to the same OpenAPI document under routes that need `ADMIN` or `data_store_admin`.

Left for later: an overview page with storage by kind and items needing attention, a query console of its own beyond the query box of the *Data* tab, and the per-dataset *Activity* and *Used by* lists.

**The *Attributes* page (D66; changed by D74, *decided* 12 December 2026, built the same day).** The page for the per-user attributes of row policies ([§5.6](05-architecture.md#56-security)). As first built in P9 the detail of an attribute showed the values of one user at a time, chosen from a list, so nobody could see who has values at all; and the rights for the prefixes sat below the list of attributes, off the screen once the list is long. The product owner asked for both to change after his look at the page.

- **Two tabs: *Attributes* and *Rights to prefixes*,** each with its own address, as *Datasets* and *Access* of a namespace. A `data_store_admin` sees and changes the rights of every prefix. A holder of a right sees the tab too, read-only, with the prefixes held.
- **The detail of an attribute is a table of users and their values.** One row for each user who has at least one value. The values are shown as small tags, the first few and the number of the rest. A line above says how many users have values, and when and by whom the mapping was last replaced as a whole.
- **One filter** matches the user name or a value, so "who has `EMEA`" is one search. Paging and filtering are done by the Server, because a mapping filled by a job can hold many thousands of users.
- **Editing in the table.** *Add user* picks a user and takes one or more values. *Edit* shows the user's values as tags, each with its remove mark, and a field to add; several values can be pasted at once; one save writes one audit record. *Remove* takes all values of the user. It is confirmed by the rule of [§10.9](#109-rules-for-every-page-d63) for an action that changes what others see and can be undone: the user loses rows at once, and adding the values again undoes it.
- **The notice stays** that the next replace of the whole mapping by a job may undo a manual change.
- **The list of attributes** gets a column with the number of users who have values, shown only to those who may see values.
- **REST.** Two routes are added, for a holder of the right for the prefix and a `data_store_admin`: `GET /attributes/{attribute}/users`, the users and values of one attribute with filter, sort and paging; and `PUT /attributes/{attribute}/users/{user}`, which sets the whole value list of one user. The second was thought to exist when D74 was written; it did not. Its audit action is `SET_ATTRIBUTE_USER_VALUES`, which names up to twenty added and twenty removed values.
- **As built (12 December 2026, by the build's report).** The tab is chosen by `?view=rights`. Filter, sort and paging run in the Server's memory (open items register, B57). Seen in a browser at 1,280 px as an administrator and as a holder of a prefix right. Two small things are left (register, G11 and G12): with the detail open the list of attributes scrolls sideways in its own box, and the holder's line says "prefixes" for one prefix.

This widens what [§5.6](05-architecture.md#56-security) settled for the Console (one value of one user at a time). The page now changes the whole set of one user in one step. It stays with one user at a time: there is no import and no change across users; those remain with the job and REST. The table is in the detail panel at the right, as on the other pages; if that proves too narrow at 1,280 px, the build reports before another layout is chosen.

## 10.7 Designer

Phase P8, required since 8 December 2026. Until it is built, every component works with each attribute typed as text and metadata propagated from the Server. The metadata part is already built (D50, [§7.14](07-run-namespaces.md#714-designer-and-local-runs)): the Designer gets the output metadata of `StoreReader` and `StoreQuery` through two operations of the Server web service.

**D68 (*decided* 8 December 2026, *planned*). A Designer user configures every store component inside the Designer.** The aim was set by the product owner on 8 December 2026: an attribute is stored as text, as for every component, but the Designer offers an editor for it, so that nobody has to open the Server Console to find a name, a field or a value. An existing editor of the Designer is used where one fits, adapted where it nearly fits, and a new one is written only for the rest. The phase also adds a preview of a dataset's rows. With this decision P8 is no longer optional.

**How the Designer reaches the catalog** (checked in the code on 8 December 2026). The Designer reaches the Server's data and catalog through the Server web service with the session of the Server connection; the Data Manager's data set picker and the metadata calls of D50 do so. It uses plain HTTP only for file transfer and for the AI Assistant, and calls no REST API of the Server. P8 therefore adds operations to the web service. They call the services behind the REST routes of [§10.1](#101-rest-for-applications-d34), with the Designer user's grants and row policies, and add no logic of their own.

**Editors.** The Data Manager components are the model: their data set attribute has an editor (`dataSet`) that lists the data sets from the Server and offers only those fit for reading or writing, and their column attribute has one (`dataSetColumns`) that is filled from the chosen data set.

| Attribute | Components | Editor |
|---|---|---|
| `dataset`, `publishTo` | all | **New, modelled on `dataSet`.** Namespaces with their datasets, a filter box, the description, kind (shared, replica, scratch) and fields of the selected one, and for a replica the time of its snapshot. It lists what the user can read, or write for a writer. A writer with `createIfMissing` may type a new name in a chosen namespace. |
| `namespace` | `StoreOperation` | The same editor, choosing a namespace only. As built it lists scratch namespaces, because only the scratch operations (`CREATE_NAMESPACE`, `EXTEND_TTL`, `DROP_NAMESPACE`) use the attribute. |
| `fields` | `StoreReader` | **New, modelled on `dataSetColumns`:** two lists, filled from the dataset |
| `sort` | `StoreReader` | The Designer's sort editor, filled from the dataset's fields instead of an edge |
| `filter` | `StoreReader` | **New.** A text editor that offers the dataset's fields and the operators of [§10.3](#103-structured-read), with *Validate*: the Server reports a syntax error with its position (the cursor moves there), and an unknown field or a value of the wrong type by the field's name. As built in P8.1, the last two carry no position. A filter has no functions ([§10.3](#103-structured-read)), so the editor offers none. |
| `filterParameters`, `queryParameters` | `StoreReader`, `StoreQuery` | A name and value editor that writes plain `name=value` lines. The Designer's shared editor escapes values (`10\:00`); it is not changed for other components. |
| `sqlQuery` | `StoreQuery` | The SQL text editor it has, with a list of datasets and fields to insert, and *Validate*: the Server compiles the statement, shows errors with their position, lists the fields of the result and shows the *not portable* mark (D42). As built, the output edge gets its metadata by the propagation of D50 when the text is saved; an edge with metadata of its own keeps it and gets a warning. An `INSERT` is allowed, as in the component: it is refused only while the output port is connected. |
| `maxStaleness`, `waitTimeout`, `retainedFor` | several | The Designer's time interval editor: a text field that checks a value such as `10m`. As built it has a check of the store's own that also accepts the ISO form, because the shared check refuses `PT10M`, which graphs already hold. The shared editor is unchanged. |
| `retentionDeleteAfter` | `StoreWriter` | **New.** A number with a unit: days, months or years |
| `limit`, `offset`, `commitSize`, `batchSize`, `expectedSchemaVersion` | several | The number editor |
| `keyFields` | `StoreWriter` | The key editor, as built |
| `retentionField` | `StoreWriter` | The field editor, limited to date fields of the input |
| `indexes` | `StoreWriter` | **New.** A list of indexes, each with its fields chosen from the input and a unique mark |
| `definition` | `StoreOperation` | **New.** A form for the chosen operation that writes the JSON. The JSON stays editable as text. As built the form covers CREATE, ALTER, PUBLISH, CREATE_NAMESPACE, EXTEND_TTL, REFRESH_REPLICA and WAIT_FRESH; the first design named only the first three kinds. |

- **The text is the truth.** An editor reads and writes the attribute's text and keeps what it does not understand. Where an existing editor writes another form than the component reads today, the component accepts both (*decided* 8 December 2026): a sort as `name DESC` or as the editor's `name(d)`, a duration as ISO `PT10M` or as the editor's `10m`.
- **Graph parameters.** Every editor accepts a `${…}` reference in place of a value. The dataset editor resolves a parameter to show the dataset, and offers to write a graph parameter that holds the chosen namespace, since jobs name a namespace by parameter to stay portable ([§6.1](06-namespaces.md#61-linking-a-namespace-to-a-sandbox-d24)).
- **Groups.** The writer's attributes that count only with `createIfMissing`, and those that count only in a run namespace, are shown as groups of their own. As built: *New dataset* (`keyFields`, `description`, `rowAudit`, `retentionField`, `retentionDeleteAfter`, `indexes`) and *Run namespace* (`lifetime`, `retainedFor`, `keepOnFailure`, `publishTo`).
- **`run.*` names** exist only while a job runs. They are typed by hand, and the editors that need the dataset's fields take them from the edge metadata.
- **`storeLookup`** (P4) gets the dataset editor when it is built.

**Checks at design time.**

- `StoreWriter` compares its input metadata with the dataset: a field missing from the dataset, a required field missing from the input, a type that does not fit. Today these fail when the graph runs ([§10.4](#104-writing)).
- When the dataset exists, a writer offers its metadata for the input edge.
- A dataset's schema can be saved as a metadata file, for the shared `.fmt` of the `run.x` pattern ([§7.14](07-run-namespaces.md#714-designer-and-local-runs)).

**Preview.** A user can look at a few rows of a dataset without running a graph and without the Console.

- **Where.** In the dataset editor for the selected dataset, and as an action on a configured `StoreReader`, `StoreWriter` and `StoreQuery`.
- **What it shows.** The first 100 rows in the Designer's data viewer. For a `StoreReader` the component's fields, filter and sort apply, and the user can switch them off to see the dataset as it is. For a `StoreQuery` the statement runs with a limit of 100 rows. For a writer it shows the target dataset.
- **Rights.** It is a read by the Designer user: it needs `READ`, the user's row policy applies and the viewer says so, and it is counted and audited as a REST read is.
- **Replicas.** The preview reads the current snapshot, shows its time, and never starts a refresh. As built in P8.1: a preview of a dormant replica is refused, where a REST read would ask for a refresh; a preview counts as a use of the replica, as a REST read does, so it delays the purge for disuse; and the preview of a `StoreQuery` shows no snapshot time, because a statement may read several replicas.
- **Limits.** 100 rows, long values cut, a time limit on the statement. It is not an export. As built in P8.1 the time limit is the one of dataset SQL (`datastore.query.timeout`, 5 minutes by default); there is no shorter one for a preview. A long value is shown cut, with a note, and cannot be opened in full. Dates are shown in the Server's default time zone. The viewer does not say that the order is the database's or that sorting a column orders only the rows shown, as the Console's preview does.
- **Changed on 10 December 2026 (D69, *decided*, not built).** The preview loads 100 rows first and 100 more on request, up to 1,000, through a limit argument of the web service operation. The SQL dialog of `StoreQuery` and the filter editor of `StoreReader` get a *Preview*. The row-number column is narrow. The viewer says that the order is the database's ([§15](15-ui-review.md), 2.5, 2.13, 2.14).
- **Not for `run.*`.** A run dataset has no rows at design time; the data of a run is seen on its edges and in the *Data* tab of the run.

**Server projects only.** In a local project the editors that need the Server, the checks and the preview are disabled with a message saying that the Data Store needs a Server (D22). The attributes stay editable as text.

**Not in P8:** a view of the whole catalog in the Designer, with a drag of a dataset onto the canvas. The Console's catalog browser serves that purpose; it is worth doing only when users ask for it.

## 10.8 Dataset definition and its changes

Four parts of a dataset's definition, taken from the original *Dataset Store* document and not specified until now. All are set by `StoreOperation CREATE` and `ALTER`, by `createIfMissing` on `StoreWriter`, through REST and in the Server Console, and need `MANAGE`.

### Indexes (D49)

- A dataset declares its **key** ([§10.4](#104-writing)) and any number of **indexes**. An index is a list of fields in order, optionally unique.
- The store creates and names the physical index. Callers never see or use the physical name.
- Adding or dropping an index does not change the schema version and does not block readers.
- **D54 (decided 3 December 2026, amends D49). An index change may block writers.** It marks the dataset as changing, so no new lease is issued meanwhile, and on PostgreSQL `CREATE INDEX` waits for running writes. Building the index without blocking (`CREATE INDEX CONCURRENTLY`) is not done.
- On Oracle, an index statement that fails or times out leaves no catalog row behind. An index already built by an earlier statement of the same change may remain.
- After a `REPLACE`, a publish or a replica refresh, the new physical table has the same key and indexes. They are built after the load and before the swap.
- A replica's indexes are set on the replica instance. Wrangler lookup indexes ([§9.5](09-wrangler.md#95-lookups)) are separate and managed by the store itself.

### Schema changes (D49)

**D49 (proposed). `ALTER` makes a fixed set of changes. A change that can lose data must be forced, and a change of meaning is done by building a new dataset.**

| Change | Allowed | Effect |
|---|---|---|
| Add a field, nullable or with a default | Yes | New schema version. A nullable field needs no rewrite. A field that is not nullable and has a default fills the existing rows with an `UPDATE` (D54). Writers on the previous version keep working when they opt in ([§10.4](#104-writing), `allowSchemaUpgrade`). |
| Widen a field: a longer string, integer to long, a decimal with more digits | Yes | New schema version |
| Change label, description, format or default of a field | Yes | New schema version, no change to the table |
| Add or drop an index; set, change or remove the key | Yes | No new schema version. Setting a key first checks that the data is unique and not null. |
| Rename a field | With `force` | New schema version. Readers and writers using the old name fail from then on. |
| Remove a field | With `force` | New schema version. The data of the field is lost. |
| Narrow a field, or change its type otherwise | No | Create a new dataset and fill it with `INSERT INTO … SELECT` ([§10.2](#102-sql-scope-d42)), then publish or switch the readers. |

- Every change follows the protocol of [§7.8](07-run-namespaces.md#78-concurrency-inside-a-tree): no new lease is issued, running leases finish, then the change is made.
- A forced change is recorded in the store audit with the user and the fields affected. The Server Console asks for the dataset's name to be typed before it sends one.
- Removing a field that a row policy, the key, an index or the retention rule uses is refused, also with `force`. Renaming a field rewrites the filters of the row policies that name it.
- Widening a column that has an index is not handled on SQL Server yet.
- A long `CREATE INDEX` on PostgreSQL inside an `ALTER` is cancelled after `lockTimeout` and reported as a lock timeout.
- A replica's fields follow its connector ([§8.3](08-replicas.md#83-identity-and-parameters)). `ALTER` on a replica accepts only indexes and the description.

### Row audit columns (D47)

**D47 (proposed). A dataset can ask the store to record, for each row, who wrote it and when.** The option `rowAudit` adds system columns that the store fills by itself. A graph author maps nothing.

| Column | Content |
|---|---|
| `__ds_created_at`, `__ds_created_by` | When the row was inserted (UTC), and by whom |
| `__ds_updated_at`, `__ds_updated_by` | The last update. Equal to the created pair until the row is first updated. |
| `__ds_run_id` | The run that last wrote the row. Null for a write through REST or MCP. |

- **"By whom"** is the principal of [§5.6](05-architecture.md#56-security): the run's executing user for a graph, the token's user for REST, with the token id appended. It is never the database account.
- **System columns are not part of the logical schema.** `SELECT *` and a read without a field list return logical fields only. A system column is returned when it is named, in a structured read or in SQL, and can be used in a filter. This holds for `__src_row` as well.
- **They cannot be written.** A record field with a system column's name is refused.
- **Per mode:** `APPEND` sets all five. `UPSERT` sets the created pair on insert and the updated pair and run id on update. `REPLACE` loads new rows, so all are set anew. `INSERT INTO … SELECT` sets them in the generated statement.
- **Cost.** The values are the same for every row of one write, so they are sent as constants of the statement and not once per row. In a PostgreSQL `COPY` they are constant columns of every row.
- **Default.** Off. It is meant for shared datasets that people and applications change. It is not offered for run datasets or replicas, where the tree record and the refresh history already say where the data came from ([§7.2](07-run-namespaces.md#72-membership-and-identity), [§8.5](08-replicas.md#85-freshness-metadata)).
- **Turning it on later** adds the columns, and existing rows have nulls in them. Turning it off drops them and needs `force`.

This is row-level provenance, not a change history. Who changed which value, and what it was before, stays the Data Manager's job ([§4.1](04-placement.md#41-two-different-products)).

### Retention (D48)

**D48 (proposed). A shared or scratch dataset can have a retention rule: rows older than a period are deleted.**

```yaml
retention: { field: event_date, deleteAfter: P5Y }
```

- `field` is a date field of the dataset, or `__ds_created_at` when the dataset has row audit columns.
- The maintenance task deletes the rows whose `field` is older than `deleteAfter`, in batches, as an ordinary write under the lease registry (D32). It never blocks readers for longer than one batch.
- Each run is recorded in the store audit with the number of rows deleted. The Server Console shows the rule and the last run on the dataset.
- As built: a batch is 10,000 rows, found through the retention index, in no particular order. An audit record is written per dataset and run only when rows were deleted. When two maintenance runs overlap, each deletes its own batches and writes its own record (D61, [§5.4](05-architecture.md#54-where-the-catalog-lives)).
- A retention rule needs an index on its field. Setting the rule creates one if none exists.
- Not for run datasets, whose lifetime is the tree's ([§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace)), nor for replicas, whose content is the source's ([§8.7](08-replicas.md#87-retention)).
- **Archiving is not in this version.** The original document also described moving rows to a history table before deleting them (`archiveAfter`). That is left to P5, where it can use native partitioning. Until then, a job that needs the old rows copies them with `INSERT INTO … SELECT` before they expire.

## 10.9 Rules for every web page (D63)

*Decided* by the product owner on 7 December 2026. The rules hold for the whole project: every page and dialog of a web interface built for the Data Store, in the Server Console, in Wrangler and in any later web app. They bind the agents that build the pages and the agents that review them. A page that cannot meet a rule says where and why in the report of its work package.

**Tables**

- **Sorting.** Every table can be sorted by any of its columns, ascending and descending, by a click on the column header. The header shows the current order.
  - The order follows the value, not the text shown: sizes, dates and durations sort by their amount.
  - Where a table shows only part of the data, sorting either runs on the Server over all rows, or the table says that it orders only the rows shown.
- **Filter.** A table that is expected to hold many rows has a simple filter.
  - The table shows how many rows match, such as "12 of 240".
  - A filter that matches nothing has its own message, so it is not mistaken for a table without data.

**Words and values**

- **Plain words.** Labels are words a user understands, not constants or codes. The same holds for values:
  - a schedule is given in words ("Every day at 04:00"), not as a cron expression
  - a duration as "10 seconds", not `PT10S`
  - a date and time in the user's time zone and format
  - a number with its unit
  - a state, kind or mode as words, not as its code
- **Hover.** A hover text gives information that is not already on the screen. If there is nothing to add, there is no hover text.
  - The raw value behind a readable one (the cron expression, the code, the exact time) is a good hover text.
  - Two cases are allowed although they repeat: the full text of a value cut by its column, and the name of a button that shows only an icon.
  - Nothing a user needs is given only in a hover text, since keyboard and touch users do not get it.

**Layout and states**

- **Fit the window.** The page's own content fits a window 1280 px wide: every column and control can be reached without scrolling sideways. A dialog fits a window 800 px high.
  - The rule is about the content of the page, not the frame around it. The Console's theme gives every page a minimum width of 1300 px, so the whole document scrolled by 20 px at 1280 px (as built on 11 December 2026 the minimum is lifted on the Data Store pages, by the build's report, so the page no longer scrolls sideways); that is outside the store and is not counted.
  - The Selenium check therefore measures the page's own area, with the Console menu open.
- **Four states.** Every list tells apart: loading, no data, an error, and no access.
- **Failures explain themselves.** Wherever a failed state is shown, its reason is shown with it. The message says in plain words what happened and what the user can do, and names no internal table, patch or class.
- **No dead ends.** A link or an action is shown only to a user who may follow it.
- **Destructive actions confirm.** The confirmation names the object and says what is lost.

**Forms and dialogs** (*added* by the product owner on 7 December 2026, from his review of the Replicas page)

- **Units.** Every number field shows its unit, either as a choice beside the field ("seconds", "days") or as text after it ("20 %", "3 snapshots"). A choice of units always shows a value: the usual unit of the field while the field is empty.
- **Example values.** An empty field shows an example of what to enter, such as `22:00` for a time or a full `sandbox://` address for a file.
- **Widths fit the value.** A field is as wide as its values need, not as wide as the dialog: a time field is short, a choice of a few words is narrow. Fields side by side never overlap.
- **Sandbox files.** A field that takes a file of a sandbox has a *Browse* button beside it. The picker lists the sandboxes and their files through the Server's existing APIs, offers only the kinds of file the field accepts, and has a filter. It is a Vue component, not a JSF dialog.
- **Guided forms.** Each step of a form in steps says what the step is for, and each field has a hint.
- **Text and links in one line.** A link beside text sits on the same line and the same baseline as the text.

**Added on 10 December 2026** (D69, from the product owner's review of the pages; the places each rule applies to are in [§15](15-ui-review.md))

- **Counts.** An entry that stands for a set (a namespace, a group) shows the size of the set beside its name.
- **Descriptions on hover.** In a list of named objects, the hover of an entry shows the object's description when the row does not show it in full.
- **Facts as pairs.** Properties of an object are shown as label and value, one property per line or cell, the label in another style.
- **Messages use labels.** A message names a field by the label on the page, not by the name of an API field.
- **Counts are of loaded rows.** The number above a table is the number of rows loaded. All of them can be reached, in one scroll area, with a visible scroll bar.
- **Runs in progress.** A list of runs includes the run in progress, marked as running, and updates when it ends without blanking the list.
- **Fold what is seldom used.** An optional input that most visits do not need, such as the query box, is folded by default and takes one line.
- **One control per action.** A view does not offer the same action twice; no button that only opens a tab of the same panel.
- **Descriptions are multi-line.** A description field is a multi-line field: several lines in a dialog of its own; one line that grows with the text in a busy form.
- **Lists are edited item by item.** *Add* and *Edit* open the item; the list changes on confirm and never holds an empty item.
- **One viewer.** Every preview uses the same viewer, with the same limits (100 rows, 100 more on request, up to 1,000) and the folded query box ([§10.6](#106-server-console-data-store-pages)).

**Added on 11 December 2026** (D71, built the same day, not accepted; from the product owner's second review; the places each rule applies to are in [§16](16-ui-review-2.md))

- **A detail can have the page.** Where a list and the detail of one entry share a page, the detail can be maximised and can be opened in a window of its own. Each has an address.
- **Short facts first.** In a header, short facts come first on one line. A text that can be long is below them, shows at most three lines, and can be unfolded in place; its hover shows the whole text.
- **Confirmations have three parts.** The title says the action and names the object. The information says what is lost. The warning, what cannot be undone, is on a line of its own, in bold. The body does not repeat the title. The red button and the warning are for an action that loses something. An action that changes what others see and can be undone, such as the rollback of a replica, revoking a grant or unlinking a namespace from its sandbox, is confirmed too, never on *Enter*, without them: its third line says how it is undone (decided 11 December 2026).
- **Never on Enter.** A destructive action is never the default: *Enter* does not confirm it, and the focus starts on *Cancel*.
- **Names stand out.** In the title and the text of a dialog, the name of the object has a look of its own, the same everywhere: fixed-width on a light grey ground.
- **No parser output.** An error of a statement gives the position, what was found there and what to do. It never lists what a parser expected.
- **The row menu is visible.** A table whose rows have actions shows the menu button in every row at every width; the right-click menu is an addition, never the only way. Every icon a page uses exists in the Console's icon font, and a test says so.
- **Suggested statements run.** A statement the page fills in or suggests is valid for every name, with quotes where SQL needs them.

**Building and testing**

- **Console components first.** A page uses the components of the Console's own library and looks like the Data Manager and Data Sets pages. A new component is built only where none fits. The DevExtreme grid is not used.
- **Each rule has a test.** Wording and formatting are covered by unit tests of the components. Layout is covered by a Selenium check of the page's own content at 1280 px. The gate report of a phase with pages says which rules were checked and how ([§14.6](14-implementation-plan.md#146-the-phase-gate)).
- **Review by another.** Each new page is reviewed on a running Server by an agent or a person other than its builder, against these rules.
- **Code.** A line of frontend code is at most 100 characters long, except a single text of the translation file.

## 10.10 Rules for every Designer dialog (D69)

*Decided* by the product owner on 10 December 2026, from his review of the Designer dialogs; not built. Until then the Designer had no such list, and [§10.9](#109-rules-for-every-web-page-d63) binds web pages only. The rules hold for every dialog and editor of the Data Store in the Designer. The places each rule applies to are in [§15](15-ui-review.md).

1. **Labels, not ids.** Messages, hints and dialog texts name an attribute by its label, as the user sees it in the dialog. The id appears only in the hover of the label. The four store components no longer pass on the `[attribute = …]` prefix in their messages. A coded value is named by its label, with the code in brackets where the user may type it.
2. **Hover explains.** Every store attribute has a description, shown in the hover of its label. The format of the hover is shared by all components and stays as it is; changing it is a proposal to the Designer team.
3. **Facts as `Label: value`,** one per line, labels in bold.
4. **Plain words** in hints and messages, as in §10.9: "10 minutes; written 10m", not `PT10M`. The text forms the components accept ([§10.7](#107-designer)) do not change.
5. **Lists are edited item by item.** *Add…* and *Edit…* open the item; no empty rows. The indexes editor has no *Move Up* and *Move Down*.
6. **Preview wherever a read is edited,** with the common limits: 100 rows, more by 100 up to 1,000.
7. **Widths fit the value.** A column or field is as wide as its values need.
8. **Descriptions are multi-line.**
9. **The description of a listed object is one hover away,** and a namespace in a tree shows its number of datasets.
10. **The text is the truth; Server projects only; a failure is a message, never an empty list** ([§10.7](#107-designer)).
11. **Each rule has a check.** Logic and texts in unit tests; the look by hand in a running Designer, with the steps written into the gate report.

Added on 11 December 2026 (D71, [§16](16-ui-review-2.md)):

12. **Inserted names are valid.** A name the Designer inserts into a statement or a filter is written as that language needs it, in quotes where needed.
13. **Rows with the facts.** The facts of a dataset include its estimated number of rows, worded as in the Console; always shown, without an action.
14. **A destructive button is never the default.** A dialog that confirms a destructive action has *Cancel* as its default button, and its warning on a line of its own. The store has no such dialog today.
15. **Short facts first;** a description comes last.

---

← [9. Wrangler integration](09-wrangler.md) · [Index](README.md) · [11. Phasing](11-phasing.md) →
