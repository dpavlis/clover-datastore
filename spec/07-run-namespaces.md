# 7. Run-scoped namespaces


## 7.1 Requirements

- R1. A top-level job and all its descendants (ExecuteGraph, ExecuteJobflow, subgraphs, Wrangler jobs) share one namespace, isolated from every other run.
- R2. Jobs in the tree can create, alter, write, read and drop datasets in it, and can also work with shared namespaces under normal ACL.
- R3. Temporary datasets disappear when the tree finishes, including after a crash. This is the default in every case. A switch can keep them for debugging (D39).
- R4. Results built in the run can be made visible to others atomically.
- R5. It works when children run on other cluster nodes or in worker JVMs.
- R6. A run that never uses the store pays nothing.
- R7. When the keep switch is set, the data of a failed or crashed tree can be inspected long enough to debug it.

## 7.2 Membership and identity

**Rule.** The namespace key is the tree's root run id: `root(run) = run_record.root_run_id ?? run.id`.

A root job's own run record has `root_run_id = null`. Every child gets *parent's root ?? parent's id* when its execution command is prepared:

- `ServerAuthorityProxy.prepareExecutionCommand` and `prepareWranglerExecutionCommand`
- `MasterStartingStrategy` (partitioned cluster graphs)
- `WranglerJobStartingStrategy`

`ExecutionHelper` fills the `ROOT_RUN_ID` graph parameter by the same rule, so a job sees the same value the store uses.

Which start paths join which tree:

| Start path | Namespace | Notes |
|---|---|---|
| Schedule, event listener, REST, SOAP, HTTP API, Server Console, Designer "run on Server" | Its own tree, as root | |
| ExecuteGraph, ExecuteJobflow, ExecuteWranglerJob, WranglerJob component | The parent's tree | Daemon children included |
| Subgraph component | The parent's run | |
| Partitioned cluster graph (worker partitions on several nodes) | The master's tree | |
| Data service request (Data App, `RESTJOB`) | **None**: `run.*` is refused in the whole tree | [§7.10](#710-data-service-requests-q19) |
| A root without a run record (`persistentRunRecord = false`): a schedule or task with `saveRunRecord=false`, a Wrangler preview, a view-data run | **None**: `run.*` is refused in the whole tree (D30) | Such a run has a negative id from an in-memory sequence, which is not unique over time or across nodes, and the sweeper cannot see it. Children inherit the flag. The error names the `saveRunRecord` setting. Wrangler staging uses the `staged` namespace, never `run`. |
| A child without a run record whose root has one (the profiler's `executeGraphSync`) | The root's tree | It is a synchronous child, so a member with a run record always outlives it. |
| A job started *because of* another tree: a jobflow or file event listener, or an HTTP call made by a job | **Its own tree**. It is not a member. | Sharing data with it is covered in [§7.9](#79-sharing-with-jobs-outside-the-tree-q5). |

**Resolution in the core.** Every store call arrives through `ServerAuthorityProxy`:

- in process, it holds the calling run's runtime environment
- from a worker, the gRPC API carries `runId`, and the core finds the environment among its running jobs

The root is read from that environment, with no DB lookup per call. The caller never names its namespace, which guarantees isolation: a job cannot reach into another tree's namespace by guessing its id.

Inside a run, a job writes `run.x`. Its own stored name, `run_<root>.x`, is refused. Results and lease names show the stored name; errors of the write path use the name as written. At check time a `run.x` whose metadata cannot be resolved is reported as a warning, not an error, because the writer of the same graph may create it.

**Lazy creation (R6).** The namespace row is created on the first `run.*` reference, by a conditional insert on the unique root id. Concurrent first calls from parallel children are safe. A tree that never says `run.` costs nothing. A tree that only reads shared datasets gets the row too, to hold its pins ([§6.2](06-namespaces.md#62-catalog-model)), but no tables.

**D30 (proposed). The store keeps its own record of the tree.** The execution history cannot be relied on after the run:

- The archivator deletes run records older than its limit (30 days by default), one node at a time and with no regard for trees. A root's record can go while a daemon child still runs.
- Deleting a sandbox, or importing a server configuration, deletes that sandbox's run records.

So the namespace row carries a **tree record**, written at creation and completed at release:

- root run id, sandbox, job file and executing user
- start time, end time and outcome ([§7.7](#77-tree-outcome-and-keeping-data-for-debugging-q6))

Retention, access after the run ([§7.3](#73-dataset-lifetimes-inside-a-run-namespace)) and the *Data* tab ([§7.13](#713-visibility-in-the-execution-history)) read the tree record, never the run record. Only the question "is a member still running?" uses run records, because a running member always has one (D30 refuses `run.*` to roots without a record).

**D55 (decided 3 December 2026). A tree record is matched to its root run, not only to the run id.** Run ids start again when the Server's system database is replaced while the store database is kept. A new tree could then find the released record of an earlier run with the same id. When a tree enters, the store compares the record with the root run: sandbox, job file and start time. A released record of another run is retired (renamed and detached from the run id) and a new one is created. An `ACTIVE` record of another run is refused with an error that names it.

**Platform findings (ticket `CLO-38063`).** Four behaviours of the platform, found while building this and not changed, limit what the store can know about a tree:

- The archivator spares only `RUNNING`, `READY` and `ENQUEUED` run records, so records in other non-final states can be deleted.
- Deleting a sandbox or importing a configuration deletes all run records of the sandbox, running ones included. A running member in another sandbox than its root can then become invisible to the member query.
- `solveUnresolvedGraphs` never resolves a `WAITING` run.
- With `cluster.node.touch.forced_stop.solve_running_jobs.enabled=false`, the trees of a dead node stay `DRAINING` until the node restarts.

## 7.3 Dataset lifetimes inside a run namespace

| Lifetime | Behaviour at tree end | Use |
|---|---|---|
| `TEMPORARY` (default in `run`) | Dropped, whatever the outcome. The keep switch ([§7.7](#77-tree-outcome-and-keeping-data-for-debugging-q6)) can hold it for debugging. | Staging, intermediate results, lookups |
| `RETAINED` | Kept, read-only, for a retention period (per dataset, default `datastore.run.retainedDefault`) | Run outputs worth inspecting, audit evidence |
| `PUBLISHED` (an action, not a state) | The physical table is moved into a shared dataset ([§7.4](#74-publish-build-in-isolation-swap-atomically)). Nothing is left in the run namespace. | Build-then-swap |

**Choosing the lifetime.** `StoreWriter` and `StoreOperation CREATE` take a lifetime. When none is given, the dataset gets the default of its namespace: `TEMPORARY` in `run`, `PERSISTENT` elsewhere. An explicit `PERSISTENT` in `run` is refused, naming `TEMPORARY` and `RETAINED`. The retention period of a `RETAINED` dataset is the attribute `retainedFor`.

**After the run**, a retained or kept dataset is addressable read-only as `run_<rootRunId>.x`, while the namespace is `KEPT` or `RETAINED_ONLY`, by:

- users who could see that root run in the execution history: read permission on the sandbox named in the tree record (D30), or `run_record_list_unlimited`. This is checked against the tree record, so it still works after the run record is purged. Any level derived from the sandbox counts: read, write, owner, `sandbox_unlimited_access`, workspace viewer or editor.
- holders of `data_store_admin`

The data can be read by name from jobs of other trees, through REST and through the Server's services. In REST it is the ordinary records route, `GET /datasets/run_<rootRunId>.<dataset>/records`; the preview of the *Data* tab ([§7.13](#713-visibility-in-the-execution-history)) uses it and needs no route of its own.

As built (confirmed by the build on 6 December 2026):

- **The level is `READ` only**, and `data_store_use` is needed as for every call. A write is refused.
- **Grants and sandbox links do not apply** to run namespaces. Only the two groups above read the data.
- **The tree's own members** have `MANAGE` while the namespace is `ACTIVE` or `DRAINING` and lose their access when it is released; after that they read it like any other user, by the rule above.
- **A user outside the two groups** gets `404`, as for a dataset that does not exist. A namespace whose data is dropped (`RELEASED`), or whose tree is still running, answers as absent or refused, which is why the *Data* tab takes the reason from the description of the run namespace and not from the refused read.

If the sandbox has been deleted, only `data_store_admin` holders can read the data.

An admin can also **publish a retained or kept dataset after the run**, for example to promote the output of a run that failed only at its final step. It is reached from the *Data* tab ([§7.13](#713-visibility-in-the-execution-history)) and, since P7.1a, through the REST route `publish` of the run's namespace ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)).

Writes to **shared** datasets from inside a run are ordinary writes. They are not undone if the tree fails. All-or-nothing behaviour comes from publish, not from distributed transactions.

## 7.4 Publish: build in isolation, swap atomically

```mermaid
sequenceDiagram
  autonumber
  participant JF as Root jobflow (run 1001)
  participant C1 as Child graph (run 1002)
  participant AP as ServerAuthorityProxy
  participant LC as Lifecycle manager
  participant DB as Store DB

  JF->>AP: StoreOperation CREATE run.customers_new (TEMPORARY)
  AP->>LC: root(1001) = 1001, create namespace run_1001 if absent
  LC->>DB: create DS_005512, catalog rows
  JF->>C1: ExecuteGraph (child gets root 1001)
  C1->>AP: StoreWriter run.customers_new (runId 1002)
  AP->>LC: root(1002) = 1001 → run_1001.customers_new
  AP->>DB: bulk insert DS_005512
  C1-->>JF: finished OK
  JF->>AP: StoreOperation PUBLISH run.customers_new → crm.customers (mode REPLACE)
  AP->>LC: check MANAGE on crm, schema compatible with crm.customers
  LC->>DB: BEGIN, crm.customers.current_table := DS_005512, old table → RETIRED, COMMIT
  Note over LC,DB: readers holding the old pointer finish on the old table, a RETIRED table is dropped by maintenance once no lease or tree pin refers to it (D32)
```

Publish modes:

- `REPLACE`: pointer swap
- `APPEND`: `INSERT … SELECT` inside the DB
- `MERGE`: upsert by key, inside the DB

`REPLACE` is atomic on every dialect. It is O(1) only when the table was built to be published.

**D33 (proposed). Publishable tables.** A table created as an ordinary `TEMPORARY` run table cannot always be published by moving a pointer:

- On PostgreSQL it is `UNLOGGED` ([§7.11](#711-physical-storage)). Making it permanent needs `ALTER TABLE … SET LOGGED`, which rewrites the table and writes all of it to the WAL.
- With `datastore.run.schema` set, it sits in the run schema. Oracle cannot move a table to another schema without copying it.

So `StoreOperation CREATE` and `StoreWriter createIfMissing` take `publishTo=<ns.dataset>`:

| Aspect | A table created with `publishTo` |
|---|---|
| Physical placement | Created logged, in the target namespace's schema, with the `DS_` prefix |
| Structure | Created with the target's schema, key and indexes, so the swap needs no rebuild. Indexes may be built after the load, before publish. |
| Permission | Creating it requires `MANAGE` on the target namespace, the same as publishing |
| Catalog | Listed in the run namespace as `run.x` until it is published or the tree ends. If the tree ends first, it is dropped or kept like any `TEMPORARY` dataset. |
| Publish `REPLACE` | A pointer swap: O(1) on all three dialects |

Publishing a table created **without** `publishTo` still works. The store then copies it (`INSERT … SELECT` into a new table in the target's schema) and swaps. The job log says that a copy was made and names `publishTo` as the way to avoid it.

After any publish or bulk load the store refreshes optimizer statistics on the new table (`ANALYZE` or the dialect's equivalent), so that queries on it get a sound plan at once.

Publish as built in P2:

- **Schema compatible** means what the write path means by it: fields are matched by name and must have the same types, and the target's other fields must be nullable or have a default.
- **`REPLACE` falls back to a copy**, named in the job log, in three cases: the source was not created with `publishTo`, it names another target, or the target changed after the source was created.
- **What happens to the source:** it is dropped after any `REPLACE`, and kept after `APPEND` and `MERGE`.
- **Indexes** of a `publishTo` table take the target's index names in the swap. On PostgreSQL this changes the catalog only.
- **A target that does not exist yet** is created by the publish and needs `data_store_create` besides `MANAGE`.
- **`publishTo` accepts only a shared namespace** as its target. It may be combined with `RETAINED`.
- **No statement timeout** applies to a publish copy.
- **Quotas** are not checked for a publish into a shared namespace.

## 7.5 Namespace lifecycle

A run is final when its `Result.isStop()` is true: `FINISHED_OK`, `ERROR`, `ABORTED`, `TIMEOUT` or `UNKNOWN`.

```mermaid
stateDiagram-v2
  [*] --> ACTIVE: first run.* call in the tree
  ACTIVE --> DRAINING: root run final
  DRAINING --> RELEASING: no member run left that is not final
  RELEASING --> KEPT: keep switch set and it applies (D39)
  RELEASING --> RETAINED_ONLY: TEMPORARY dropped, RETAINED kept
  RELEASING --> RELEASED: nothing kept
  KEPT --> RETAINED_ONLY: keep period over, TEMPORARY dropped
  RETAINED_ONLY --> RELEASED: retention expired
  RELEASED --> [*]
  note right of DRAINING
    daemon children may still run,
    so members can still write
  end note
```

As built:

- At `RELEASING`, each `TEMPORARY` dataset goes through the ordinary drop: it waits for leases up to `lockTimeout`, then its pins and tables are removed at once. Tables are not left as `RETIRED` for maintenance. A drop that fails leaves the namespace in its state, and it is tried again.
- The namespace becomes `KEPT` only when at least one dataset is actually held.

## 7.6 Detecting that a tree has finished

The platform has no "tree finished" signal, and daemon children can outlive the root. The design combines an event trigger with a sweeper:

1. **Event trigger.** A `ServerEventListener` receives job end events (`JobFinished`, `JobError`, `JobAborted`, `JobUnknown`, timeout) and resolves the run's root.
   - If the run is the root, the namespace moves to `DRAINING`.
   - In either case, if the namespace is `DRAINING`, the listener checks for members still running: `id = R OR root_run_id = R`, with a status that is not final (`RunRecordFilter.setRootRunId`; `root_run_id` is indexed). If there are none, the namespace moves to `RELEASING`.
2. **Sweeper.** The `datastore_maintenance` task (the `TaskProcessorDataManager` pattern) re-evaluates `ACTIVE` and `DRAINING` namespaces whose root is final. This covers:
   - lost events
   - cluster failover
   - runs moved to `UNKNOWN` by `solveUnresolvedGraphs` after a crash
3. **Cluster safety.** State changes are conditional updates (`… SET state='RELEASING' WHERE id=? AND state='DRAINING'`). Only the node whose update wins drops the tables, so no cluster lock is needed.
4. **Orphans (D30).** A missing root run record alone never releases a namespace. The rule depends on the state:
   - `ACTIVE` or `DRAINING`: if the root's run record is gone, the sweeper treats the root as final and runs the member check of step 1. The namespace moves to `RELEASING` only when no member run is running **and** the lease registry (D32) shows no lease for the tree. The outcome is then recorded as `FAILED`, because it can no longer be computed.
   - `KEPT` or `RETAINED_ONLY`: the purge of run records has no effect. These states end by their own timers (`release_after`), using the tree record.
5. **A daemon child that never ends** keeps its namespace in `DRAINING`. Tables are never dropped under a running member. Instead:
   - after `datastore.run.drainWarnAfter`, the namespace is reported in the admin UI and the log
   - an admin can abort the daemon, or release the namespace by force; the daemon's next store call then fails with "run namespace released"

As built in P2:

- **How long a crash takes to clean up.** A dead lease is recognised after three `datastore.lease.heartbeat` intervals, and the tree is then released by the next sweeper run. At the P2 gate, with a heartbeat of 30 s, the tables of a killed worker and of a killed cluster node were gone about 90 seconds after the kill, on PostgreSQL and on Oracle.
- **The drain warning** is written once per cluster, not once per node.
- **Force release** is for holders of `data_store_admin`, reached from the *Data* tab and, since P7.1a, through the REST route `release` of the run's namespace ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)).
- **Force release answers at once (D65, *decided* 7 December 2026; being built in P7).** As built in P2 the call dropped the tables itself and waited for the leases of running writers, up to `datastore.lockTimeout` (5 minutes by default). A test of P7.1a released a namespace while a member was writing, and the request stayed open for two minutes. From P7 the call marks the namespace `RELEASING`, writes the audit record, removes the pins and answers. New store calls from the tree's members are refused from then on. The tables are dropped in the background once no lease holds them, and the *Data* tab shows `RELEASING` until they are gone.

## 7.7 Tree outcome and keeping data for debugging (Q6)

**D39 (proposed, [issue #1](https://github.com/dpavlis/clover-datastore/issues/1); replaces D21). Temporary data is always cleaned up, unless a switch says to keep it.** By default a tree's `TEMPORARY` datasets are dropped when the tree finishes, whether it succeeded, failed, was aborted or crashed. Keeping them for debugging is something a developer or an administrator turns on.

**The switch** is the job config property `datastore_keep_namespace`:

| Value | At tree end |
|---|---|
| `NEVER` (default) | Everything `TEMPORARY` is dropped at once |
| `ON_FAILURE` | A failed tree keeps its `TEMPORARY` data for `datastore.run.retainOnFailure` (state `KEPT`). A successful tree drops it at once. |
| `ALWAYS` | Every tree keeps it for `datastore.run.retainOnFailure`, whatever the outcome |

**When a tree counts as failed** (kept from D21). If *any* member run ended `ERROR`, `ABORTED`, `TIMEOUT` or `UNKNOWN`, even when the root handled the failure and finished `FINISHED_OK`. A crash is covered: the runs of a crashed node are set to `UNKNOWN` when the node restarts or is declared dead, and the sweeper then applies the switch ([§7.6](#76-detecting-that-a-tree-has-finished)).

**Restarting a failed job does not adopt its kept data** (Q25, decided 1 December 2026). A restart starts a new root and so a new, empty run namespace. Where the keep switch preserved the failed tree's data, the restarted job can read it read-only by its stored name (`run_<rootRunId>`), passed in as a job parameter. This is to be revisited if restart-from-checkpoint becomes a product feature.

The outcome is computed at `RELEASING` from the members' run records (the same `root_run_id` query as [§7.6](#76-detecting-that-a-tree-has-finished)), so no member needs to report anything.

**Where the switch is set.** It is read once, for the root job, through the existing job configuration (`GraphConfigManager.getPropertyValue`), so it can be set at any of the usual levels:

- in the job file's own job config properties
- in the Server Console, for one job or for a whole sandbox (the `graph_config` table)
- server-wide, as `executor.datastore_keep_namespace` in the configuration file

Job config keys are a closed enum in the engine (`org.jetel.jobconfig.PropertyKey`), so `datastore_keep_namespace` is added there. Children do not read it: the root's value holds for the tree.

The value is read from the root's job configuration at the tree's first store call and stored with the namespace. The three values are matched exactly, in upper case. An unknown or unreadable value counts as `NEVER`, with a warning in the Server log (not in the job log). The Designer shows the new key without a description for now.

The *Data* tab of a finished run ([§7.13](#713-visibility-in-the-execution-history)) says which value applied. For a run whose data was dropped, it says how to turn the switch on before running the job again.

**Kept data is bounded.** Besides its time limit, all `KEPT` data together has a storage budget, `datastore.run.keptMaxBytes`. When it is exceeded, the oldest kept namespaces are released first. A job that fails every few minutes with the switch on therefore cannot fill the store. The budget is a plain number of bytes. It counts the tables that are not `RETAINED`, by a size query per table; on Oracle that is the table and index segments, without LOBs, and a table in another user's schema counts as 0.

**One finer control remains:**

- **Per dataset: `keepOnFailure`**, default `true`, set on `StoreOperation CREATE` and on `StoreWriter createIfMissing`. It is refused outside `run`. It matters only when the switch is `ON_FAILURE` or `ALWAYS`. Setting it to `false` drops a large intermediate dataset even then, when keeping it is not worth the space. A dataset that must survive every run uses the `RETAINED` lifetime instead, which the switch does not affect.

## 7.8 Concurrency inside a tree

Parallel children often write the same dataset.

| Concern | Rule |
|---|---|
| Create | `CREATE IF NOT EXISTS` with a schema equality check. Two children creating the same dataset with the same schema both succeed. Different schemas fail. |
| Append | Concurrent appends allowed, in separate transactions |
| Replace or truncate | Done by the core, through the lease registry (D32, [§5.3](05-architecture.md#53-data-plane-how-records-travel)). The core marks the dataset as *changing*, which stops new leases, then waits for the write leases on it to finish, or fails per `lockTimeout`. A leased writer cannot take a catalog lock itself, because the worker account has no rights on the catalog. |
| Schema change | The same protocol, waiting for read leases too. It bumps the version. A lease request that states an older version is refused. A writer never holds a stale lease across the change, because the change waits for it. |
| Read-your-writes | A writer's commit (per batch or at component end, configurable like `DBOutputTable`'s commit) makes rows visible to siblings |

## 7.9 Sharing with jobs outside the tree (Q5)

Some orchestrations leave the ExecuteGraph tree. A jobflow can finish and trigger another job through an event listener, call a Data Service over HTTP, or start a job through REST. Those jobs are roots of their own trees ([§7.2](#72-membership-and-identity)). Three ways to let them see the data:

| Option | How | For | Against |
|---|---|---|---|
| **A. Strict tree** | Not possible. Use ExecuteGraph, or publish into a shared namespace. | Simplest. No new trust model. | Event-driven designs must publish into a long-lived shared namespace and clean up themselves |
| **B. Join token** | The root obtains a token bound to its namespace and user, and passes it as a job parameter. The started job presents it and is recorded as a member, so `DRAINING` also waits for it. | Real membership, cleanup covers the joined job | A bearer secret in job parameters, which the execution history displays. Needs signing, expiry and same-user rules. |
| **C. Scratch namespaces** | `StoreOperation CREATE_NAMESPACE tmp_${ROOT_RUN_ID} ttl=P1D grant=…` creates a **scratch** namespace ([§6](06-namespaces.md#6-namespaces)): shared by name, with a time-to-live and an ACL. Any job with access uses it by name. Maintenance drops it when the TTL expires. | Normal ACL, no secret. Also useful outside run trees. | No membership: cleanup is by TTL, not by tree end |

**D20 (Q5). Option C now, option B later.** Scratch namespaces ship with run namespaces:

- **Creation.** `CREATE_NAMESPACE` is idempotent for the same creator and name, so a retried jobflow does not fail. As built, creating a scratch namespace that exists succeeds for its creator and the result record says `changed` = false. The TTL can be extended (`EXTEND_TTL`) and the namespace dropped early (`DROP_NAMESPACE`).
- **Contents.** Datasets in a scratch namespace are `PERSISTENT` within it. They live as long as the namespace does. Retention rules (D48) apply to them.
- **The definition.** The three operations take a `namespace` attribute. `ttl`, `grant`, `quota` and `description` are members of the operation's JSON definition. A grant names a user or a group and a level, in the shape the configuration export uses.
- **The TTL** is capped at `datastore.scratch.maxTtl`. `EXTEND_TTL` beyond the cap is shortened to it, with a message, and does not fail.
- **Expiry.** An expired namespace cannot be used from that moment. Its creator cannot create it again until the sweeper has dropped it.
- **Not yet:** a scratch namespace cannot be created through REST (left to P7), and scratch namespaces are not part of the configuration export.

So that a join token (option B) can be added later without a migration, membership is modelled now as a `NAMESPACE_MEMBER` relation:

- **Today the relation is derived:** the members are the runs whose root is the namespace's root.
- **The `DRAINING` check reads it through one query.** A later explicit member row (a run that joined with a token) is then also waited for, with no change to the lifecycle.

## 7.10 Data service requests (Q19)

A Data App or Data Service request is a root of its own (`RESTJOB`), and such requests can arrive many times a second. If a data service uses `run.*`, every request creates and drops tables. That is DDL churn on the store DB and catalog bloat on PostgreSQL. Lazy creation ([§7.2](#72-membership-and-identity)) means a data service that does not use `run.*` costs nothing.

**D23 (Q19). `run.*` is refused in data service trees.** A tree whose root is a `RESTJOB` gets no run namespace, and that includes its children (the root is recognised the way `JobQueue.isChildOfDataService` does it: among the node's running jobs, and by the root's run record when the tree record would be created). A child whose `RESTJOB` root keeps no run record and is not found on the node gets the message of D30, naming `saveRunRecord`, and not this one. The error names the alternatives:

- a shared namespace, for data the service reads or maintains
- a scratch namespace with a short TTL, for data that must outlive one request

Ordinary quotas apply to both. This keeps the load a busy Data App puts on the store DB predictable.

## 7.11 Physical storage

Run tables use their own name prefix (`DSR_`) and, where configured, a separate DB schema. Maintenance and space accounting can then treat them apart from shared data. The exception is a table created with `publishTo` (D33): it is built where it will be published, and is accounted to the run namespace through the catalog until then.

- **The prefix** has no key of its own. It is `datastore.tablePrefix` with `R` before its last character, so `DS_` gives `DSR_`.
- **The schema** is `datastore.run.schema`; empty means the store's own schema. The worker account needs the right to use it.
- **The run schema on Oracle is not supported yet.** On Oracle a schema is a user, so a run schema of another user needs the system-wide `ANY` privileges that D62 rejected for data tables ([§5.5](05-architecture.md#55-type-model)). It has never run live on Oracle, its space counts as 0 in the licence size, and no start check exists for the key on any database. Until this is settled, leave the key empty on Oracle.
- **The tablespace** of shared data tables (`datastore.data.tablespace`, D62) does not apply to run tables. A table created with `publishTo` is the exception, as above.
- **D56 (decided 3 December 2026). The catalog records the schema of every physical table.** Changing `datastore.run.schema` therefore affects only tables created afterwards, and the tables already there are still found and cleaned up. The schema is returned by the queries that already read the table name, so no path makes an extra query for it.

| Dialect | `TEMPORARY` tables | Drop |
|---|---|---|
| PostgreSQL | `CREATE UNLOGGED TABLE`: no WAL, much faster loads. An unlogged table is emptied after a database crash. That is acceptable for temporary data: the runs writing it end as `UNKNOWN`, and a kept table after a DB crash is simply empty. A `RETAINED` table is created logged from the start, so it never needs `SET LOGGED`. Heavy create and drop bloats `pg_class`, which autovacuum handles. Quotas limit the rate. | `DROP TABLE` |
| Oracle | Ordinary table. `NOLOGGING` and direct-path loads are not used ([§5.3](05-architecture.md#53-data-plane-how-records-travel)). | `DROP TABLE … PURGE`. Without `PURGE`, dropped tables stay in the recycle bin and keep their space. |
| SQL Server | Ordinary table. `tempdb` and `#temp` tables cannot be used, because they are tied to one session, and the members of a tree use many connections. | `DROP TABLE` |

## 7.12 Quotas

Per run namespace: maximum datasets, rows and bytes. Exceeding a quota fails the write with an error naming the quota. This is new: the job queue tracks only CPU and heap.

As built in P2:

- **Where a quota is set.** Server defaults `datastore.run.defaultQuota.datasets`, `.rows` and `.bytes` (empty means no limit), and the job config keys `datastore_quota_datasets`, `datastore_quota_rows` and `datastore_quota_bytes` (positive whole numbers), which can be set per job or per sandbox like any job config property. They are read once, for the root, and stored with the namespace.
- **Scratch namespaces** take a `quota` at `CREATE_NAMESPACE`. A value above the server default needs `data_store_admin`.
- **Counting.** Rows are counted exactly, by `COUNT(*)` over the namespace's tables, and only when a rows limit is set. Bytes come from the database's statistics.
- **A write into a namespace with a rows or bytes quota is served by the core** (proxied), so that the check sees the rows not yet committed. Checking a leased write as exactly would need the pending row count passed with the commit check, a change of the engine contract that is not made.
- **Errors.** A refused commit rolls the write back and fails the job. Through REST, `QUOTA_EXCEEDED` is status 429.
- **Not covered:** a publish into a shared namespace, and REST upload sessions.

## 7.13 Visibility in the execution history

The execution detail of a root run gets a **Data** tab. The detail tabs are defined in `executions_right.xml` and owned by `ExecutionsController`; the tab embeds a web component, as the Job Inspector tab does. It shows:

- namespace state and the datasets in it
- each dataset's lifetime, rows, size and the member run that created it
- for kept and retained data, the date it will be dropped

Actions there: *release now*, *extend retention*, *publish* (admin). This view lets people debug with the data, not just the log.

As built in P2:

- **The tab is a server-rendered JSF tab**, the last one of the execution detail, not a web component. This is a stopgap: the feature branch could not build the web apps from source in P2. **P7 replaces it with a Vue component** (package P7.6, *decided* 6 December 2026), as this section describes it above and as the newer pages of the Server Console are built. Its actions then go through the REST routes of P7.1a ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)). The rules for the hint and for the actions offered are in one place on the Server, used by the JSF tab and by the routes.
- **No "created by member run" column.** The catalog stores the user who created a dataset, not the run.
- **Rows** are an exact `COUNT(*)` each time the tab is shown, which can be slow on a large retained table.
- **It also shows** the keep switch value that applied and the tree's outcome. For a run whose data was dropped, it says how to keep the data next time; for a run that used no run datasets, it says so.
- ***Release now*** is offered only while the namespace is `ACTIVE` or `DRAINING`. From P7 it answers at once and the tab shows `RELEASING` until the tables are gone (D65, [§7.6](#76-detecting-that-a-tree-has-finished)).
- **Preview of a dataset.** With the Vue tab of P7.6, each dataset of a `KEPT` or `RETAINED_ONLY` namespace can be previewed: its first 100 rows, by the rules of [§10.6](10-components-and-apis.md#106-server-console-data-store-pages) (*decided* 6 December 2026). Who can read them is the rule of [§7.3](#73-dataset-lifetimes-inside-a-run-namespace): whoever sees the root run in the execution history, and a `data_store_admin`. The JSF tab has no preview.
- ***Extend retention*** moves the drop date on by the given period, from the current date or from now if that has passed. In `KEPT` it extends only the kept temporary data, not the retention of `RETAINED` datasets that follows. A retained dataset's drop date is the namespace's.

## 7.14 Designer and local runs

The store follows the Data Manager precedent:

- For a Server project, `GuiAuthorityProxy` asks the Server for design-time information (metadata).
- In a local execution, data calls fail with "Using Data Sets is not possible in local executions" (`PrimitiveAuthorityProxy`).

**D7 (decided).** Store metadata is available at design time for Server projects. Store data is accessed only in runs on the Server.

**D50 (decided 3 December 2026). The Designer gets the store's metadata now, not in P8.** Without it, metadata did not propagate from `StoreReader` and `StoreQuery` in the Designer, and a wrong edge metadata showed only when the graph ran.

- The Server's web service for the Designer has two new operations, `GetStoreReadMetadata` and `GetStoreQueryMetadata`, and `GuiAuthorityProxy` calls them.
- Metadata propagation and check config that run on a worker now ask the core as the Designer's user. Before, they asked as the system user, which holds no store permission. This applies to every call they make, also for Data Manager metadata and sandbox files.
- A `run.x` that cannot be resolved at design time is reported as a warning, as on the Server.

**In a local execution every store call is refused** with "Using the Data Store is not possible in local executions; run the job on a CloverDX Server". `StoreReader` and `StoreQuery` report this from `checkConfig` as an error.

**Run datasets have no design-time catalog entry**, because they exist only while a tree runs. A `StoreReader` of `run.x` therefore takes explicit metadata. The idiomatic pattern is one external `.fmt` shared by the writer that creates `run.x` and every reader. `StoreOperation CREATE` can take that same metadata. A future improvement could propagate the writer's metadata through the jobflow, but that is not proposed now.

**D22 (Q7). No embedded local store.** Graphs that use the store run on the Server. A local run fails with a clear message, as Data Manager graphs do today. That leaves no second SQL dialect to keep in step with PostgreSQL, Oracle and SQL Server.

---

← [6. Namespaces](06-namespaces.md) · [Index](README.md) · [8. Replicas (shadow datasets)](08-replicas.md) →
