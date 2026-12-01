# 11. Phasing


```mermaid
flowchart LR
  P0["P0 · PoC<br/>Calcite compile on 3 DBs<br/>lease executor + worker pool,<br/>lease vs proxied throughput,<br/>extract managed storage layer"] --> P1["P1 · Store core<br/>shared namespaces, catalog, descriptions,<br/>Reader/Writer/Query with full SQL,<br/>dataset versions: pointer swap, tree pins,<br/>lease registry, REST read + small writes + tokens,<br/>ACL + row policy"]
  P1 --> P2["P2 · Run scopes<br/>run + scratch namespaces, lifetimes,<br/>cleanup + sweeper, keep switch, publish, quotas,<br/>Execution History Data tab,<br/>REST upload sessions"]
  P1 --> P3["P3 · Replicas<br/>FULL + DELTA refresh by<br/>paired replica subgraph, replica groups,<br/>database replicas,<br/>schedules, freshness contract, retention,<br/>Replicas page, reference Salesforce library"]
  P3 --> P4["P4 · Wrangler<br/>SourceReplicaProvider, matching + substitution,<br/>requests + approvals, replica-fed previews,<br/>source browse, staged files,<br/>lookup index + storeLookup"]
  P2 --> P4
  P4 --> P5["P5 · Advanced<br/>SQL join pushdown for lookups,<br/>DM foreign datasets, replica<br/>change feed, JSON container types,<br/>materialised queries"]
```

**What each phase needs from the others** (re-checked 1 December 2026):

| Phase | Needs | Why |
|---|---|---|
| P2 | P1 | Run namespaces add lifetimes and cleanup to the catalog, versions and leases of P1 |
| P3 | P1 only | A replica refresh is a staged table plus a pointer swap, and a job reading a replica pins it per tree. Both mechanisms are therefore built in P1, not in P2: P1 creates the tree's namespace record (D30) to hold pins (D32), and P2 adds `run.*` datasets to it. |
| P4 | P2 and P3 | Wrangler reads replicas (P3) and stages files and lookup indexes in store-managed tables with their own lifetime (P2) |
| P5 | P4 | Extensions. None is needed by an earlier phase. |

P2 and P3 can be built in parallel. Three changes came out of the re-check:

- **Tree pins and the pointer swap moved from P2 to P1.** P3 did not depend on P2 on paper, but did in fact.
- **Everything that needs a Wrangler source moved from P3 to P4:** replica requests and approvals (D16), identity matching with projection containment (D38), substitution (D37). In P3 a replica is created by an admin and read by name.
- **Replica groups (D45) are in P3, not later.** The group is part of the catalog model and of the wrapper graph, and adding it after replicas exist would mean migrating every replica.
- **P3 delivers a reference library.** No Salesforce connector ships with the product today, and several P3 criteria need one. P3 therefore includes a reference Salesforce library with a connector and a replica subgraph. It is also the worked example for connector authors.

Not placed in any phase, because the spec does not define them yet: a Server Console page for browsing namespaces and datasets, and the Designer dataset picker. The review proposed both. Without the first, P1 has no user interface besides REST.

Exit criteria per phase:

- **P0**:
  - Base §10 acceptance checks pass.
  - A lease loads at least X rows per second from a worker with the bulk API, and proxied mode is measured for comparison (X to be set).
  - The worker account cannot run DDL, cannot touch catalog tables, and has no grant on a table with row policy.
  - The store's worker pool cannot be opened from a graph DB connection by JNDI name (D31).
  - The DM test suite passes on the extracted storage layer.
- **P1**:
  - Base §10 join and aggregate checks pass from REST and from a graph, with row policy applied below each scan.
  - A statement with a correlated subquery, a common table expression, a window function and a `UNION` gives the same result on all three databases. `INSERT INTO … SELECT` writes its rows without any passing through the engine, and is refused on a replica (D42).
  - Without the `dataStore` licence module, every store entry point refuses with a licence message.
  - A namespace linked to a sandbox follows a change of that sandbox's permissions at once.
  - A date written on a node in one JVM time zone reads back as the same instant on a node in another.
  - A truncate waits for a leased writer on another node to finish, and no new lease is issued meanwhile (D32).
  - Two children of one jobflow read the same version of a dataset across a `REPLACE` between them (D32).
  - A dataset created by a job without a description gets the generated one, and a later edit by a user is never overwritten (D43).
  - A statement using a function outside the allow-list of the store's database is refused, naming the function. One using an allowed dialect function is accepted and marked *not portable* (D42).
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
  - The reference Salesforce replica subgraph picks up a row committed at the source after a refresh with a timestamp before that refresh's cursor (D36).
  - A connector without a replica subgraph is replicated by running the connector, as FULL. A replica subgraph that answers `FULL` to a `DELTA` request is applied as a swap. `replicaState` is stored only when the refresh commits (D40).
  - The Replicas page lists every configured replica with its last update, time until obsolete and row count. *Purge data* leaves the definition and the next refresh reloads in full (D41).
  - Changing a library's configuration marks its replicas `INCOMPATIBLE` (D38).
  - A replica defined on library version `latest` survives an upgrade whose connector output is unchanged, and its next refresh is FULL. An upgrade that changes the output metadata marks it `INCOMPATIBLE` (D38).
  - A FULL refresh that returns more than `maxShrink` fewer rows is refused.
  - A delta refresh applies Salesforce tombstones as deletes, and a gap longer than `maxGap` escalates to FULL.
  - With `delta.groupKey`, a child row removed at the source disappears from the replica when its parent arrives in a delta (D40, [§8.12](08-replicas.md#812-check-against-a-second-source-xero)).
  - Two replicas fed by one replica subgraph are refreshed by one run and become visible in the same transaction. When one of them fails validation, neither changes. A job that reads one and later the other gets the same snapshot of both (D45).
  - Two replicas of a library whose capability sets `maxConcurrentRefreshes: 1` never refresh at the same time.
  - Each delta refresh keeps its delta batch under snapshot retention.
  - A `DATABASE` replica of a table is created from a connection and a table name alone, refreshes in full, and with `delta.changeColumn` picks up inserted and updated rows (D44).
- **P4**:
  - The Wrangler lookup parity suite ([§9.5](09-wrangler.md#95-lookups)) passes.
  - An Excel lookup over 1M rows runs in bounded heap.
  - A recipe over a Salesforce replica produces output identical to the same recipe read live from the same data.
  - A replica requested from Wrangler stays live-read until an admin approves it (D16).
  - A source asking for a subset of a replica's `projection` fields is served from it with exactly those columns. A source on a fixed library version is not served by a replica defined on `latest` (D38).
  - Approving a replica with `substitution: OPT_IN` changes the output of no existing job. With `ALL_MATCHING`, the admin UI lists the jobs that switch before the setting is saved (D37).

---

← [10. Components and APIs: delta to Base §4–§8](10-components-and-apis.md) · [Index](README.md) · [12. Decision register](12-decisions.md) →
