# 12. Decision register


| # | Decision | Content | Status |
|---|---|---|---|
| D1 | Relation to Data Manager | Separate subsystem. `SchemaHandler` is split into a shared `ManagedSqlDialect`, exception translators move, the patch runner base is reused. DM behaviour unchanged. | decided |
| D2 | Store database | Own datasource config. May reuse the DM database (`type=datamanager`), only when DM is local. Own prefix and patch table. | decided |
| D3 | Naming (Q1) | Feature "Data Store", objects "datasets". Always qualified where DM data sets also appear. Machine names `store`/`datastore`, never `dataset`. | decided |
| D4 | Data plane | Direct lease from the start: core-compiled statements executed on a worker pool with a DML-only account. Row-policy datasets always proxied. `datastore.lease.mode` can restrict leases. | decided |
| D5 | Catalog location | In the store DB, next to the tables | decided |
| D6 | Type model | Scalar CloverDX types from P1, list/map/variant as JSON from P5. Versioned schemas, mapping owned by the storage foundation. | decided |
| D7 | Designer local runs | As the Data Manager: metadata from the Server at design time for Server projects, data only in Server runs. Run datasets take explicit (shared `.fmt`) metadata. | decided |
| D8 | Wrangler lookups | Staged file datasets plus `storeLookup` first, SQL join pushdown for lookups later (P5), all behind a parity suite (detailed by D13) | decided |
| ~~D9~~ | ~~Replica definitions~~ | ~~Capability in `library.json` (key, watermark, deletes, parameter classes, defaults). Instances in the store catalog.~~ Replaced by D40. | replaced |
| D10 | Wrangler hook | `SourceReplicaProvider` in `ConversionContext`, resolved on the Server once per conversion, snapshot pinned for the whole run | decided |
| D11 | Replica content | The connector's native output plus `__src_row`. Wrangler's converter and row filler stay in the graph. | decided |
| D12 | Replica access | Default `READ` = the connector's execute groups. Wider grants explicit. Connectors using per-user credentials not replicable at first. | decided |
| D13 | Large lookups | Lookup index (keys computed in the engine, first row per key by `__src_row`) plus `storeLookup` above a size threshold, in memory below it | decided |
| D14 | Wrangler browsing | Replica-fed previews and graph-free source browsing | decided |
| D15 | `${…}` in connector parameters (Q14) | Resolve against the sandbox's parameters before matching. If unresolvable, read live and warn. | decided |
| D16 | Replica creation from Wrangler (Q15) | Request from Wrangler, approval by a data store admin (`REQUESTED` state). Direct creation only by admins. | decided |
| D17 | Stale replica in unattended Wrangler runs (Q16) | `USE_WITH_WARNING` by default. Stricter behaviour is opted into per replica or per `.wsrc`. | decided |
| D18 | Staged file datasets (Q17) | All lookup sources, plus main sources above a size threshold. Main sources are staged only during full runs. | decided |
| D19 | Incremental refresh (Q18) | Ships with replicas in P3, together with FULL refresh, `maxGap` escalation and `fullReconcile`. | decided |
| D20 | Sharing outside the tree (Q5) | Scratch namespaces (TTL + ACL) now. Join token later, prepared by the `NAMESPACE_MEMBER` relation. | decided |
| ~~D21~~ | ~~Tree outcome (Q6)~~ | ~~Failed if any member failed. A failed tree keeps `TEMPORARY` data for `retainOnFailure`. Plus `keepOnFailure` per dataset and `datastore.run.keepNamespace` per job.~~ Replaced by D39. | replaced |
| D22 | Local store (Q7) | None. Store graphs run on the Server only. | decided |
| D23 | Data services (Q19) | `run.*` refused in `RESTJOB` trees. Use shared or scratch namespaces. | decided |
| D24 | Namespaces and sandboxes (Q3) | Own ACL plus an optional link to one sandbox or workspace that adds live-derived grants (never `ADMIN`). Names stay global. | decided |
| D25 | Licensing (Q2) | `dataStore` module flag, plus optional `maxDataStoreReplicas` and `maxDataStoreBytes` limits, enforced only when present | decided |
| D26 | Dates (Q4) | UTC in `TIMESTAMP(3)` / `DATETIME2(3)`, written and read with an explicit UTC calendar. Field `timeZone` kept for formatting. | decided |
| D27 | Wrangler step pushdown (Q10) | None. Step previews always run the recipe graph. | decided |
| D28 | CTL functions (Q11) | Read-only metadata functions: `storeExists`, `storeRowCount`, `storeAsOf`, `storeState`. No data or SQL from CTL. | decided |
| D29 | Incremental replica history (Q12) | No SCD2 or as-of reads. Delta batches kept from P3 under snapshot retention. A "changes since batch N" feed in P5, failing loudly when batches are gone. | decided |
| D30 | Tree record | The run namespace row carries the store's own record of the tree (root, sandbox, job, user, times, outcome). Retention and access after the run use it, not the run record. `run.*` is refused when the root has no run record. A purged root record alone never releases a namespace. | proposed |
| D31 | Worker pool (amends D4) | The store's worker pool is private to the lease executor and not bound in JNDI. With leases on, object ACL is advisory against user Java code in the worker; row policy stays a hard boundary. `datastore.lease.mode` defaults to `ALL` (Q20, agreed). | proposed |
| D32 | Lease registry and pin scope | Issued leases are recorded in the catalog with a heartbeat. Replace, truncate, alter and drop coordinate through it; a table with a lease or a pin is never dropped. A job tree pins a dataset version once for all its members; REST pins per request with a snapshot token. | proposed |
| D33 | Publishable tables | A run table created with `publishTo` is built logged, in the target's schema, with the target's indexes, so publish `REPLACE` is a pointer swap on all three databases. Without it, publish copies. Statistics are refreshed after each load and publish. | proposed |
| D34 | REST for applications | API tokens tied to a user and narrowable to namespaces, as an object of the store (Q24, agreed). Keyset paging with a snapshot token. Small writes with idempotency keys and schema version. Upload sessions as REST build-then-publish. Asynchronous operations, rate limits, one error shape. | proposed |
| D35 | Applying incremental refreshes (amends D19) | By default the delta is merged into a copy of the current table, which is then swapped in, so pinning, rollback and reproducibility hold. `IN_PLACE` is an option for very large objects and gives them up. No fixed size threshold: the console recommends `IN_PLACE` from measured copy time (Q21, agreed). | proposed |
| D36 | Delta correctness (amends D19) | `asOf` is the start of the last successful refresh for FULL and DELTA alike. `fullReconcile` is required for replicas that take deltas, and `maxGap` forces a FULL. Finding every change, including a safety overlap, is the replica subgraph's job (D40). | proposed |
| D37 | Substitution (amends D17) | A replica has `substitution`: `OPT_IN` (default) or `ALL_MATCHING`. A `.wsrc` without a `replica` element reads a replica only under `ALL_MATCHING`, which an admin sets after seeing the jobs that will switch. `OPT_IN` as the default is agreed (Q22). | proposed |
| D38 | Replica identity (amends D40) | Library name, id and the version as referenced; the 7.7 value `latest` is the recommended reference and survives upgrades, with a FULL refresh when it moves. A library configuration change forces a rebuild. Secure parameters as salted hashes. Defined normalisation. `projection` parameters match by containment. Replicas are listed in the Data Catalog. | proposed |
| D39 | Keeping temporary run data (issue #1, replaces D21) | `TEMPORARY` data is dropped at tree end in every case by default. The job config switch `datastore_keep_namespace` (`NEVER`, `ON_FAILURE`, `ALWAYS`) keeps it for debugging, within a storage budget. The definition of a failed tree is kept from D21. A restarted job does not adopt kept data (Q25, agreed). | proposed |
| D40 | Replica refresh (issue #2, replaces D9) | The capability in `library.json` names a paired replica subgraph written by the connector's author. The store passes it a mode and an opaque state, and applies the FULL or DELTA result it returns. Key and other fields are needed only for merging; change detection is not declared to the store. `delta.groupKey` replaces child rows by parent. Without a replica subgraph the connector is run as FULL. Instances stay in the store catalog. The subgraph only emits records and never writes to the store (Q26, agreed). | proposed |
| D41 | Replica management (issue #2) | A Replicas page in the Server Console: every configured replica with last update, time until obsolete, rows and size; actions refresh, purge, pause, roll back, edit, delete. The same through REST. | proposed |
| D42 | SQL scope (issue #3) | Full SQL over store datasets in `StoreQuery`, REST and MCP: joins, grouping, sub-selects, set operations, window functions, and `INSERT INTO … SELECT`. No `UPDATE`, `DELETE`, `MERGE` or `CREATE TABLE AS` for now (Q27, agreed). Database functions from a shipped allow-list (Q28, agreed). Compiled by the core, so ACL, row policy and pins always apply. | proposed |
| D43 | Descriptions | Namespaces and datasets have an optional `description`. The store writes a default only for longer-lived objects it knows something about (job-created shared and `RETAINED` datasets, scratch namespaces, replicas, staged files), marked `AUTO` and never overwriting a user's text. | proposed |
| D44 | Database replicas | A replica kind `DATABASE`: a database connection plus a table or query, with a generated refresh graph and an optional delta by change column. Read by name with `StoreReader` or `StoreQuery`; no silent substitution of `DBInputTable`. | proposed |
| D45 | Replica groups (Q29) | One run of a replica subgraph can feed several replicas, each on its own ports. The members share schedule, state and snapshot number, are swapped in one transaction and are pinned together. Supporting this is agreed; the design is proposed. | proposed |
| D46 | Self-contained specification | This spec no longer cites the earlier *Dataset Store* document it built on. What was taken from it by reference is defined here: the structured read ([§10.3](10-components-and-apis.md#103-structured-read)), writing and its modes ([§10.4](10-components-and-apis.md#104-writing)), the form and combination of row policies ([§5.6](05-architecture.md#56-security)) and the acceptance statements of P0 and P1 ([§11.1](11-phasing.md#111-acceptance-statements)). | proposed |
| D47 | Row audit columns | Option `rowAudit` per dataset: `__ds_created_at/by`, `__ds_updated_at/by`, `__ds_run_id`, filled by the store. System columns are outside the logical schema and returned only when named. Off by default; not for run datasets or replicas. | proposed |
| D48 | Retention of rows | A shared or scratch dataset can delete rows older than a period by a date field (`deleteAfter`), run by the maintenance task. Archiving to a history table is left to P5. | proposed |
| D49 | Indexes and schema changes | Declared indexes beside the key. `ALTER` adds and widens fields freely, renames and removes with `force`, and refuses other type changes. | proposed |

---

← [11. Phasing](11-phasing.md) · [Index](README.md) · [13. Open questions](13-questions.md) →
