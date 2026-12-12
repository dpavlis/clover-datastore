# 11. Phasing


```mermaid
flowchart LR
  P0["P0 · PoC<br/>Calcite compile on 3 DBs<br/>lease executor + worker pool,<br/>lease vs proxied throughput,<br/>extract managed storage layer"] --> P1["P1 · Store core<br/>shared namespaces, catalog, descriptions,<br/>Reader/Writer/Query with full SQL,<br/>dataset versions: pointer swap, tree pins,<br/>lease registry, indexes, ALTER, row audit, retention,<br/>REST read + small writes + tokens,<br/>ACL + row policy"]
  P1 --> P2["P2 · Run scopes<br/>run + scratch namespaces, lifetimes,<br/>cleanup + sweeper, keep switch, publish, quotas,<br/>Execution History Data tab,<br/>REST upload sessions"]
  P1 --> P3["P3 · Replicas<br/>FULL + DELTA refresh by<br/>paired replica subgraph, replica groups,<br/>database replicas,<br/>schedules, freshness contract, retention,<br/>Replicas page, reference Xero library"]
  P3 --> P4["P4 · Wrangler<br/>SourceReplicaProvider, matching + substitution,<br/>requests + approvals, replica-fed previews,<br/>source browse, staged files,<br/>lookup index + storeLookup"]
  P2 --> P4
  P4 --> P5["P5 · Advanced<br/>SQL join pushdown for lookups,<br/>DM foreign datasets, replica<br/>change feed, JSON container types,<br/>materialised queries"]
  P3 --> P6["P6 · MCP tools<br/>store_list, store_schema,<br/>store_read, store_query, store_insert,<br/>replica status + refresh"]
  P2 --> P7["P7 · Server Console<br/>catalog browser, data view with query box,<br/>access, API tokens"]
  P3 --> P7
  P7 --> P8["P8 · Designer<br/>an editor for every attribute,<br/>dataset preview, design-time checks"]
  P7 --> P9["P9 · Row policy values<br/>per-user attributes with REST,<br/>system date and time"]
  P7 --> P10["P10 · Definitions as files<br/>definition file per namespace, plan + apply,<br/>namespace lock, origin and drift"]
```

**What each phase needs from the others** (re-checked 1 December 2026):

| Phase | Needs | Why |
|---|---|---|
| P2 | P1 | Run namespaces add lifetimes and cleanup to the catalog, versions and leases of P1 |
| P3 | P1 only | A replica refresh is a staged table plus a pointer swap, and a job reading a replica pins it per tree. Both mechanisms are therefore built in P1, not in P2: P1 creates the tree's namespace record (D30) to hold pins (D32), and P2 adds `run.*` datasets to it. |
| P4 | P2 and P3 | Wrangler reads replicas (P3) and stages files and lookup indexes in store-managed tables with their own lifetime (P2) |
| P5 | P4 | Extensions. None is needed by an earlier phase. |
| P6 | P1, and P3 for the two replica tools | The MCP tools call the services behind the REST API ([§10.5](10-components-and-apis.md#105-mcp-tools)) |
| P7 | P1, P2 and P3 | The catalog browser shows shared, scratch, kept run and replica namespaces, and lives in the web app that P3 creates for the Replicas page ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages)) |
| P8 | P1; placed after P7 | Required since 8 December 2026 (D68); before, it was optional. No other phase depends on it ([§10.7](10-components-and-apis.md#107-designer)). |
| P9 | P1; placed after P7 by decision | Per-user attributes and system values for row policies (D66, [§5.6](05-architecture.md#56-security)). It changes the policy parser and adds a catalog table and REST routes of P1. A Console page for the mapping, if one is wanted, belongs with the P7 pages. |
| P10 | P1 and P3; placed after P7 | Definitions as files (D67, [§6.4](06-namespaces.md#64-definitions-as-files-d67)). It reads and changes the catalog of P1 and the replica definitions of P3, extends the configuration export, and shows origin and drift on the Console pages of P7. If P9 is built first, the names of per-user attributes are part of the file. |

P2 and P3 can be built in parallel. P6 and P7 need nothing from P4 or P5. The order of building after P3 was *decided* on 6 December 2026: P7, then P8, then P4 and P5, with P6 at any point after P3 when it is asked for ([§14.1](14-implementation-plan.md#141-how-the-work-is-organised)). The Console comes first so that the store can be worked with and tested by hand before the Wrangler integration is built. Four changes came out of the re-check:

- **Tree pins and the pointer swap moved from P2 to P1.** P3 did not depend on P2 on paper, but did in fact.
- **Everything that needs a Wrangler source moved from P3 to P4:** replica requests and approvals (D16), identity matching with projection containment (D38), substitution (D37). In P3 a replica is created by an admin and read by name.
- **Replica groups (D45) are in P3, not later.** The group is part of the catalog model and of the wrapper graph, and adding it after replicas exist would mean migrating every replica.
- **P3 delivers a reference library, for Xero.** Several P3 criteria need a real source with deltas. No Salesforce organisation is available for testing, so the reference library is built for the Xero Accounting API ([§8.12](08-replicas.md#812-check-against-a-second-source-xero)), with connectors and replica subgraphs. It is also the worked example for connector authors. What Xero cannot show (a deletes port, `maxGap`) is tested with a test connector whose behaviour the tests control.

**Phases added on 1 December 2026.** The MCP tools, the Server Console pages for browsing the catalog, and the Designer dataset picker were named in the spec but placed in no phase. They are now specified ([§10.5](10-components-and-apis.md#105-mcp-tools) to [§10.7](10-components-and-apis.md#107-designer)) and are phases P6, P7 and P8. Until P7, the user interfaces of the store are the *Data* tab of the execution history (P2) and the Replicas page (P3); everything else goes through components and REST.

**Where the build stands (11 December 2026).**

| Phase | State | Gate result |
|---|---|---|
| P0 | Accepted | All criteria passed on PostgreSQL. The 10M-row lease ran at 3.50 times `DBOutputTable`, the proxied write at 3.42 times. Calcite needed corrections for every dialect ([§10.2](10-components-and-apis.md#102-sql-scope-d42)), none of them a reason to change the design. |
| P1 | Accepted 3 December 2026 | All 14 criteria passed on PostgreSQL, and afterwards on Oracle. Five questions from the gate were decided: D50 to D54. |
| P2 | Accepted 4 December 2026 | All 12 criteria passed on PostgreSQL and on Oracle, single node and two-node cluster. The *Data* tab was checked by hand, because its Selenium test could not run. |
| After P2 | Done | The lease executors moved out of the engine (D58); loads batch by size (D59); the Oracle load was made fast enough; the first test of the obfuscated build found and fixed two defects (D60). |
| P3 | Accepted 7 December 2026 | The gate passed on PostgreSQL, single node and two-node cluster, with the Selenium tests of the Replicas page and of the *Data* tab on Firefox, and the live Xero test. By decision of the product owner this gate ran without Oracle, without the obfuscated build and without the load benchmark. Not verified at the final commit: Oracle, the obfuscated build, live SQL Server, MySQL and MariaDB as sources, and the web app in the release bundle. |
| P7 | Accepted 8 December 2026 | The gate passed on PostgreSQL, single node and two-node cluster: 141 integration tests with none failed and 5 skipped, the four Data Store page tests on Firefox (37 tests, the catalog on a dataset of 10M rows), and the cluster tests with a node failover. Not run at this gate: Oracle, SQL Server, the obfuscated build and the live Xero test. One finding: the query box does not show the row-policy banner, although its rows are filtered. |
| P8 | Accepted 11 December 2026 | Widened and made required on 8 December 2026 (D68). All packages are built. The gate report includes a run on Oracle. Running the real Designer found defects that the tests had not: the obfuscated build renamed the preview action, the obfuscated Server could not start, and the dataset editor used a package that is not exported; all fixed. The new components have icons of their own since 11 December 2026. |
| After P8 | Accepted with P8, 11 December 2026 | The changes from the product owner's two reviews of the pages and dialogs and what followed: D69 (first review), D70 (API tokens page), D71 (second review), D72 (a hard maximum for token limits), D73 (access at namespace level). Runs of 11 December 2026, by the build's reports: PostgreSQL, the page tests on Firefox, Oracle, the two-node cluster and the obfuscated build passed; SQL Server, which is not a gate, passed after one fix. The tests of D73 passed on PostgreSQL and Oracle. Carried over, not blocking: the library wizard's replica step (U11 of D69), which waits for a decision of its own; the page tests on Chrome; the list of small things in the open items register (list G); and a last full run at the final commit before the branch is pushed. |
| P9 | Accepted 12 December 2026 | D66. Work packages approved by the product owner on 11 December 2026 ([§14.17](14-implementation-plan.md#1417-p9-row-policy-values)). The automated gate passes on the three databases; the one failure on Oracle was a fault of the test. Built after the gate on the product owner's answers of 12 December 2026: the date-only rule ([§5.5](05-architecture.md#55-type-model)), the warning for `system.today` and `system.tomorrow` ([§5.6](05-architecture.md#56-security)), and the rebuilt *Attributes* page (D74). The product owner found the page in order and accepted P9 on 12 December 2026. He had first made the acceptance wait for the edit of row policies (D76) and gave it before that was built. Not verified at the acceptance: the integration suite on SQL Server, the cluster, the page tests on Chrome. |
| D76 | First part built, gate report of 12 December 2026, not accepted; index hint being built | Row policies are edited in the Console ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages)): the edit, the list of attributes and two small findings first, then the index hint; all before D75, by the product owner's word of 12 December 2026. Its own gate. |
| D75 | Planned, after D76 | The store belongs to one system database ([§5.6](05-architecture.md#56-security)). Go given by the product owner on 12 December 2026; seven packages, about fourteen days by the build's plan; its own gate. Sub-task CLO-38238. |
| P10 | Planned, after D75 | D67. Work packages approved on 11 December 2026 ([§14.18](14-implementation-plan.md#1418-p10-definitions-as-files)); P9 comes first, so that the file can carry the attribute names. |
| P4, P5, P6 | Not started | |

What the build changed in the design is written into the chapters, in paragraphs marked *as built*, and listed in [§12](12-decisions.md#12-decision-register) (D50 to D62 for P0 to P2; later decisions carry their own status).

**What the gates test against (decided 1 December 2026, changed by D60 on 3 and 4 December 2026).**

- **Database.** Every test that talks to a database runs on **PostgreSQL 18.6** and, since the P2 gate, on **Oracle** as well (Oracle AI Database 26ai Free), each in a database kept for this purpose. The store is written for PostgreSQL, Oracle and SQL Server: each has its dialect, DDL and patches. For SQL Server the gates check the generated SQL and DDL as text, in unit tests, and nothing more. Where a criterion below says "all three databases", it means executed on PostgreSQL and Oracle and generated correctly for SQL Server. SQL Server is not declared supported until the same tests have run against it, which is a separate step after these phases.
- **Limits of the Oracle test.** The Free edition is the 23ai line, newer than what customers may run, and it includes Enterprise Edition options. A pass on it does not prove an older release or Standard Edition. The lowest supported Oracle version is still to be named; the store uses no syntax that needs 23ai. Throughput measured on this edition is informative only.
- **The obfuscated build.** The shipped WAR is obfuscated, and the first three gates ran on the plain one. The store's integration tests cannot run on the obfuscated WAR, because their scripts name internal classes that obfuscation renames. Each gate therefore runs a smoke test on the obfuscated WAR: the worker starts, a load through a lease and one through `DBOutputTable` give the same data, the REST routes answer, and the *Data* tab renders. Its first run found two defects that only the obfuscated build had: the worker could not start, and every REST error came back as an HTML page.
- **Throughput.** The load benchmark of P0 is run again after any change to the write path, against the rule of D59.
- **Licence.** The licence gate answers "enabled" for now ([§5.8](05-architecture.md#58-licensing)). That every entry point asks the gate, and refuses when it says no, is tested in unit tests that replace the gate's answer. It is not tested on a deployed Server until a real licence property exists.

Exit criteria per phase:

- **P0**:
  - The acceptance statements A1 to A8 ([§11.1](#111-acceptance-statements)) compile for all three databases, run, and give the reference result. The statements of A8 are refused.
  - A 10M-row load through a lease, from a worker with the bulk API, reaches at least half the rate of `DBOutputTable` writing the same rows to the same database from the same worker (decided 1 December 2026). Proxied mode is measured and reported for comparison. Since 4 December 2026 the standing rule is stricter: at least 1.5 times (D59).
  - For each acceptance statement, the output metadata derived by the compiler has the expected CloverDX field names and types, and `SELECT *` returns the logical fields only, never a system column.
  - The time and heap the compiler needs per statement are measured and reported.
  - The worker account cannot run DDL, cannot touch catalog tables, and has no grant on a table with row policy.
  - The store's worker pool cannot be opened from a graph DB connection by JNDI name (D31).
  - The DM test suite passes on the extracted storage layer.
- **P1**:
  - The acceptance statements A1 to A7 ([§11.1](#111-acceptance-statements)) give the reference result from REST and from a graph, for a caller without a row policy and for one with it, where the policy is applied below each scan.
  - A statement with a correlated subquery, a common table expression, a window function and a `UNION` gives the same result on all three databases. `INSERT INTO … SELECT` writes its rows without any passing through the engine, and is refused on a replica (D42).
  - Every store entry point asks the licence gate, and refuses with a licence message when the gate says the Data Store is not licensed. With `datastore.enabled=false` on the deployed Server, every entry point refuses with a message saying the store is switched off.
  - A namespace linked to a sandbox follows a change of that sandbox's permissions at once.
  - A date written on a node in one JVM time zone reads back as the same instant on a node in another.
  - A truncate waits for a leased writer on another node to finish, and no new lease is issued meanwhile (D32).
  - Two children of one jobflow read the same version of a dataset across a `REPLACE` between them (D32).
  - A dataset created by a job without a description gets the generated one, and a later edit by a user is never overwritten (D43).
  - A statement using a function outside the allow-list of the store's database is refused, naming the function. One using an allowed dialect function is accepted and marked *not portable* (D42).
  - With `rowAudit`, a row written by a graph and later updated through REST carries the two users and the run id, and none of these columns appears in `SELECT *` or in the dataset's metadata (D47).
  - A retention rule deletes the rows past `deleteAfter` within one maintenance interval and leaves the others, while a reader is reading (D48).
  - A declared index exists on the new table after a `REPLACE`. Removing a field without `force` is refused; with it, readers naming the field fail with the field named (D49).
  - `PUT`, `PATCH` and `DELETE` of one record by key work for a key of one field and of two, and a row hidden by the caller's row policy answers `404` (D34).
  - A REST client paging through a dataset sees one version across a publish, a repeated write with the same idempotency key writes once, and a token limited to one namespace cannot read another (D34).
- **P2**:
  - A tree with a daemon child, a crash mid-run and a cluster failover leaves no orphan tables after one sweeper interval.
  - With the default switch, a tree that fails or crashes leaves no tables after one sweeper interval. With `datastore_keep_namespace=ON_FAILURE`, a child failure that the root handles keeps the tree's data for `retainOnFailure` (D39).
  - Kept data beyond `datastore.run.keptMaxBytes` is released oldest first (D39).
  - `run.*` in a data service tree is refused with the alternatives named.
  - A scratch namespace is dropped when its TTL expires.
  - `run.*` in a tree whose root has no run record is refused, naming `saveRunRecord` (D30).
  - The *Data* tab of a finished run lists its datasets and says which keep switch value applied ([§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history)).
  - Purging the execution history does not drop a `RETAINED` dataset before its retention ends, and does not release a namespace while a daemon member runs (D30).
  - Publishing a table created with `publishTo` moves no rows on any of the three databases (D33).
  - A REST upload session is invisible to readers until its commit, and an abandoned one is dropped (D34).
- **P3**:
  - A failed refresh never changes what readers see. Snapshot rollback works for FULL replicas and for `COPY_AND_SWAP` incremental ones; an `IN_PLACE` replica reports that it has none (D35).
  - A run pinned to a `COPY_AND_SWAP` replica reads the same rows before and after an incremental refresh (D35).
  - An incremental replica whose source did not change for longer than `hardExpiry` stays `FRESH` while its refreshes succeed (D36).
  - A replica subgraph that re-reads an overlap picks up a row committed at the source after a refresh with a timestamp before that refresh's cursor: shown with the test connector, where the test controls the timing, and the reference Xero subgraph re-reads its overlap on every delta (D36).
  - A connector without a replica subgraph is replicated by running the connector, as FULL. A replica subgraph that answers `FULL` to a `DELTA` request is applied as a swap. `replicaState` is stored only when the refresh commits (D40).
  - The Replicas page lists every configured replica with its last update, time until obsolete and row count. A user who is not an admin sees only the replicas they can read. *Purge data* leaves the definition and the next refresh reloads in full (D41).
  - Changing a library's configuration marks its replicas `INCOMPATIBLE` (D38).
  - A replica defined on library version `latest` survives an upgrade whose connector output is unchanged, and its next refresh is FULL. An upgrade that changes the output metadata marks it `INCOMPATIBLE` (D38).
  - A FULL refresh that returns more than `maxShrink` fewer rows is refused.
  - A delta refresh applies the records on the deletes port as deletes, and a gap longer than `maxGap` escalates to FULL (test connector). A Xero invoice that was voided arrives as a changed row and keeps its place in the replica with its new status.
  - With `delta.groupKey`, a child row removed at the source disappears from the replica when its parent arrives in a delta: an invoice line removed in Xero (D40, [§8.12](08-replicas.md#812-check-against-a-second-source-xero)).
  - Two replicas fed by one replica subgraph (Xero *Invoices* and *Invoice lines*) are refreshed by one run and become visible in the same transaction. When one of them fails validation, neither changes. A job that reads one and later the other gets the same snapshot of both (D45).
  - Two replicas of a library whose capability sets `maxConcurrentRefreshes: 1` never refresh at the same time.
  - Each delta refresh keeps its delta batch under snapshot retention.
  - A `DATABASE` replica of a table is created from a connection and a table name alone, refreshes in full, and with `delta.changeColumn` picks up inserted and updated rows (D44).
- **P4**:
  - The Wrangler lookup parity suite ([§9.5](09-wrangler.md#95-lookups)) passes.
  - An Excel lookup over 1M rows runs in bounded heap.
  - A recipe over a Xero replica produces output identical to the same recipe read live from the same data.
  - A replica requested from Wrangler stays live-read until an admin approves it (D16).
  - A source asking for a subset of a replica's `projection` fields is served from it with exactly those columns. A source on a fixed library version is not served by a replica defined on `latest` (D38).
  - Approving a replica with `substitution: OPT_IN` changes the output of no existing job. With `ALL_MATCHING`, the admin UI lists the jobs that switch before the setting is saved (D37).
- **P5**: each extension gets its exit criteria when it is scheduled.
- **P6**:
  - Each read tool returns what the matching REST call returns to the same user, including the effect of a row policy.
  - With the group switched off, or for a caller without `mcp_data_store`, the tools are absent from the tool list. The same holds when the licence gate says no.
  - `store_query` refuses an `INSERT` and names `store_insert`. Both write tools are in the Designer's gated list.
  - A result over the row or text limit is cut, and the answer says how to get the rest.
  - `store_replica_refresh` inside `minOnDemandInterval` joins the last refresh or is refused with the time of the next allowed one.
- **P7**:
  - A user sees only the namespaces they can read. A `data_store_admin` sees all.
  - The *Data* tab of a 10M-row dataset makes one read of 1,000 rows, shows the row count of the catalog, and says that sorting and the filter cover only the rows shown (D64).
  - The query box runs a `SELECT` with a join, cuts a result of 10M rows to 1,000 rows and says so, shows a syntax error with its position, and applies the viewer's row policy. Anything but a `SELECT` is refused by the Server.
  - A viewer with a row policy sees only their rows, with the banner.
  - Derived grants are shown apart from explicit ones with their origin, and follow a change of the sandbox's permissions on the next load.
  - Editing a description in the Console marks it `USER`, and a later job does not overwrite it (D43).
  - A new API token is shown once. After it is revoked, a REST call with it is refused.
  - Truncate and drop list the leases they wait for.
- **P9**:
  - A policy `region IN user.attributes.pricing.region` gives each of two users their own rows, in a structured read from a graph, through REST `/records` and in dataset SQL with a join. A user with no value reads no rows.
  - Replacing the mapping of one attribute through REST takes effect on the next statement, and a read that pages across the change sees one mapping.
  - A holder of the right for the prefix `pricing` can change `pricing.region` and is refused on another prefix. Each change is in the audit.
  - A policy with `system.today` moves its window with the Server's date, and gives the same rows on all three databases.
  - A policy that names a graph parameter or a request value is refused when it is saved.
  - A job that reads a Data Manager data set and replaces the mapping changes what the users see, and rows that name an unknown user are reported.
- **P10** (D67):
  - Export on a development Server writes the definition file of a namespace with datasets, a row policy and a database replica. Applied on a second, empty Server, it gives the same catalog there, and a second apply changes nothing.
  - The same file works on both Servers with a different schedule and refresh user, taken from each sandbox's parameters. A reference without a value refuses the file and names the parameter.
  - Plan lists an added field, a changed retention and a new index, and changes nothing. Apply makes them, and the rows of the dataset are as before.
  - A file that no longer holds a field or a dataset leaves both in place and reports them. With the removal named in the file, the plan marks data loss and apply removes them.
  - On a locked namespace, a change of definition is refused from the Console, REST, `StoreOperation` and `createIfMissing` for a missing dataset. Writing rows, a refresh, a rollback and `createIfMissing` for an existing dataset work.
  - A removed row policy is shown apart in the plan, and a new dataset with a policy is never readable without it.
  - The namespace shows the file, its version, the user and the time of the last apply, and the audit holds the apply with its changes. After a change in the catalog of an unlocked namespace, and after a change of the file, the Server shows the drift with the differences.
  - The Server's configuration export carries the same definitions, and its import follows the same rules as apply.
- **P8** (D68):
  - The dataset editor lists the namespaces and datasets the Designer user can read, with descriptions, and for a writer only those the user can write. Choosing one fills the attribute, and the component's metadata follows from the catalog.
  - `fields`, `sort` and `filter` of a `StoreReader` are set without typing a field name. *Validate* on a filter reports an unknown field and a value of the wrong type.
  - *Validate* on a `StoreQuery` reports an error with its position, sets the output metadata of a valid statement, and shows the *not portable* mark.
  - Every attribute of the four components has an editor other than plain text where [§10.7](10-components-and-apis.md#107-designer) names one. A graph configured only through the editors runs on the Server, and a graph written by hand before P8 opens in the editors unchanged.
  - A `StoreWriter` whose input lacks a required field of the dataset shows the error in the Designer, before a run.
  - The preview shows 100 rows of a dataset, with the reader's filter and without it. A user with a row policy sees only their rows, and a user without `READ` gets the refusal as a message.
  - A value given as a graph parameter is kept by every editor.
  - In a local project the editors that need the Server, the checks and the preview are disabled with the message naming the Server.

## 11.1 Acceptance statements

Defined under D46. P0 and P1 are checked with one small model and a fixed list of statements, so that "the SQL compiler works" has the same meaning on every database and in every phase.

**Model.** Two datasets in a namespace `acc`, filled by a generator with a fixed seed so that every run has the same rows:

| Dataset | Fields | Rows |
|---|---|---|
| `acc.customer` | `id` long (key), `name` string, `country` string, `created` date, `credit` decimal(12,2), nullable `segment` string | 10,000 |
| `acc.orders` | `id` long (key), `customer_id` long, `ordered` date, `amount` decimal(12,2), `status` string, `sales_rep` string, nullable `discount` decimal(5,2) | 100,000, of which some refer to no customer and some customers have none |

Row policies for the second caller of P1, one on each side of the joins: `country IN user.groups` on `acc.customer`, and `sales_rep = user.name` on `acc.orders`.

**Reference result.** The test computes the expected rows in Java from the generated data, without SQL. A statement passes when its result equals that, values and order included where the statement orders.

| # | Statement | Checks |
|---|---|---|
| A1 | One dataset with a filter, a sort and a limit, as a structured read and as SQL | Both forms give the same rows |
| A2 | Inner join of orders and customers with a condition on each side | Join, name resolution across two datasets |
| A3 | Left join from customers, keeping those without orders, and from orders, keeping those without a customer | Outer rows, nulls in the joined side |
| A4 | `GROUP BY` country with `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` and a `HAVING` | Aggregates, decimal results to the cent |
| A5 | Orders of one UTC day and a count per day over a month | Date literals and truncation as UTC (D26), whatever the time zone of the JVM and of the database session |
| A6 | Decimal arithmetic with `CAST` and rounding, for example amount less discount | The same digits on all three databases |
| A7 | `IS NULL`, aggregates over a nullable field, `ORDER BY` a nullable field | Null handling and the fixed null ordering of [§10.3](10-components-and-apis.md#103-structured-read) |
| A8 | Must be refused: an unknown dataset, a physical table name, a catalog table, a second statement after a semicolon, `UPDATE`, `DROP`, a function outside the allow-list | The limits of [§10.2](10-components-and-apis.md#102-sql-scope-d42), each with a message naming the cause |

In P0 the structured read and the function allow-list do not exist yet. A1 is then run in its SQL form only, and A8 without its allow-list case. P1 runs both in full.

With the row policies, every statement is computed over the permitted customers and the permitted orders only. Each policy acts on its own dataset before the join: an order of a hidden customer counts as an order without a customer in A3 and is absent from A2 and from the per-country figures of A4, and a customer whose orders are all hidden counts as a customer without orders.

---

← [10. Components and APIs](10-components-and-apis.md) · [Index](README.md) · [12. Decision register](12-decisions.md) →
