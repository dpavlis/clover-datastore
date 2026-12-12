# 5. Architecture


## 5.1 Placement in the codebase

| Piece | Location (proposed) | Pattern followed |
|---|---|---|
| Catalog, namespaces, policy, lifecycle, replicas | `S/datastore/**` (Spring context `applicationContext-dataStore.xml`) | `S/datamanager/**` |
| Shared storage foundation | `S/managedstorage/**`, extracted from `S/datamanager/schema` | D1 |
| SQL compilation | `S/datastore/query/**` using Calcite (already on the classpath) | `PerformanceLogsManager` (existing Calcite use) |
| Public REST | `web/WEB-INF/rest/data-store/v1/data-store-openapi.yaml`, generated module `cloverdx.server.rest-datastore`, controllers `S/api/restdatastore/v1` | Public DM REST |
| MCP tools | `S/mcp/tool/{descriptor,catalog}/datastore`, new `ToolCategory` or reuse of `DATA_MANAGER`'s gate pattern | CLO-37003 |
| Engine contract | New `IAuthorityProxy` methods that return leases, plus the request and session classes and two interfaces, `StoreLeaseWriter` and `StoreLeaseReader`, in `E/datastore/*` (package `org.jetel.datastore`). Lease requests from workers go through `ServerAuthorityProxyApi`. Proxied fallback for row-policy datasets and `lease.mode` | DM `IAuthorityProxy` methods, `worker.jndi.datasource` |
| Lease executors | `cloveretl.server.worker.commons`, package `com.cloveretl.server.worker.commons.datastore`: the executors behind the two engine interfaces, with one sink class per load method (D58) | — |
| Job config | `datastore_keep_namespace` (D39) and `datastore_quota_datasets`, `_rows`, `_bytes` ([§7.12](07-run-namespaces.md#712-quotas)) added to the engine's job config keys (`E/jobconfig/PropertyKey`), resolved by `S/graph/runtime/GraphConfigManager` | `log_level` and the other job config properties |
| Components | `cloveretl.component.commercial`: `StoreReader`, `StoreWriter`, `StoreQuery`, `StoreOperation` | DM readers and writers |
| Lookup | `cloveretl.lookup.commercial`: `storeLookup` | `ReferenceLookupTable` |
| Wrangler | `SourceReplicaProvider` in `E/wrangler` (Server implementation in `S/wrangler`), `STORE_READER` emitted by `WConnectorSource`, `WStoreSource` / `WStoreTarget`, lookup index and staging in the source and step conversion | `SourceCacheProvider`, `WDataSetSource` |
| CTL functions | `cloveretl.ctlfunction.commercial`: `storeExists`, `storeRowCount`, `storeAsOf`, `storeState`, `storeKind`, `storeLifetime` (D28) | Existing commercial CTL function libraries |
| Web UI | `cloverdx.frontend/cloverdx.webapps/src/server/data-store/` (admin: namespaces, replicas, freshness) | `src/server/data-sets` |
| Scheduling | `Task.TaskType.datastore_replica_refresh`, `datastore_maintenance` | `data_manager_maintenance` |

## 5.2 Component view

```mermaid
flowchart LR
  subgraph Clients
    G["Graphs / Jobflows<br/>StoreReader · StoreWriter · StoreQuery · StoreOperation · storeLookup"]
    W["Wrangler<br/>sources · lookups · previews"]
    R["REST /api/rest/data-store/v1"]
    M["MCP store_* tools"]
    UI["Admin UI<br/>namespaces · replicas"]
  end

  subgraph Server["CloverDX Server (core JVM)"]
    AP["ServerAuthorityProxy<br/>(principal + runId → root run)"]
    CAT["Catalog<br/>namespaces · datasets · schema versions"]
    POL["Policy<br/>ACL + row policy"]
    QB["Structured query builder"]
    QC["Analytical compiler<br/>(Calcite)"]
    LC["Lifecycle manager<br/>run namespaces · cleanup · publish"]
    RM["Replica manager<br/>refresh · freshness · retention"]
    MS["Managed storage foundation<br/>dialect DDL · patches · bulk load"]
    Q["Quartz / Task processors"]
    EV["Server events<br/>JobFinished / Error / Aborted / Unknown"]
  end

  DB[("Store DB<br/>PostgreSQL · Oracle · SQL Server<br/>(may be shared with Data Manager)")]
  SRC[("Slow sources<br/>Salesforce, REST APIs, files")]

  G -- "lease request: in-process / gRPC from worker" --> AP
  G -- "lease execution: worker pool, DML-only account" --> DB
  W --> AP
  R --> POL
  M --> POL
  UI --> CAT
  AP --> POL
  POL --> CAT
  POL --> QB
  POL --> QC
  QB --> MS
  QC --> MS
  LC --> CAT
  LC --> MS
  EV --> LC
  Q --> RM
  RM -- "runs refresh job" --> G
  G -. "connector subgraph" .-> SRC
  MS --> DB
  CAT --> DB
```

## 5.3 Data plane: how records travel

Today DM components send every record through `IAuthorityProxy`. For a worker, that means a gRPC hop to the core, which runs JDBC. This is fine for DM volumes. It would be the bottleneck for replica loads and large reads.

| Mode | Path | Security | Throughput |
|---|---|---|---|
| **Direct lease** | The core compiles the statement (ACL checked, row policy applied, physical names resolved) and hands the worker a **lease**. The worker executes the lease on a worker-local connection pool. | Store DB credentials sit in the worker JVM, where user Java code also runs (see the trust boundary below) | Native JDBC and bulk APIs |
| **Proxied** | Worker ⇄ gRPC (record blocks in CloverDX binary format) ⇄ core ⇄ JDBC | Credentials never leave the core | Bounded by the core |

**D4 (decided). Direct lease from the start. Proxied mode remains for what must not be leased.**

**The lease** is a short-lived, single-use object the core issues per component and statement. It holds:

- the compiled SQL and its bind values, with the row policy already in the statement
- the physical tables, as pinned for the caller's tree (snapshot pinning, [§8.6](08-replicas.md#86-consumer-contract-and-snapshot-pinning))
- the operation kind (read, append, upsert, bulk load)
- the run id
- an expiry

The worker executes exactly that statement. It never builds SQL from logical names, and it never sees the catalog. A job on the core JVM uses the same lease, executed in process.

The expiry (`datastore.lease.ttl`) limits how long a lease may wait before it **starts** executing. It does not limit how long the statement runs; that is the job's own timeout. Aborting the job cancels the statement in the worker.

**Lease registry (D32, proposed).** The core records every issued lease in a catalog table, `LEASE`:

- dataset, physical table and operation kind
- run id, root run id and node
- issue time and last heartbeat (the lease executor reports every `datastore.lease.heartbeat`)

The row is removed when the executor reports completion. A lease whose heartbeat is older than three intervals, and whose run is final, is removed by maintenance. The registry is the single source for four things:

| Use | Rule |
|---|---|
| Write coordination ([§7.8](07-run-namespaces.md#78-concurrency-inside-a-tree)) | Replace, truncate, alter and drop are done by the core. They check the registry for leases on the dataset and wait or fail per `lockTimeout`. While one of them is pending, no new lease is issued for that dataset. |
| Pins ([§8.6](08-replicas.md#86-consumer-contract-and-snapshot-pinning)) | A physical table with a lease, or with a tree pin, is never dropped. This replaces the fixed grace period for `RETIRED` tables. |
| Forced release ([§7.6](07-run-namespaces.md#76-detecting-that-a-tree-has-finished)) | Releasing a namespace by force lists the leases it will break. |
| Visibility | "Who is using this dataset now", with a cancel action, in the admin UI. |

The worker account still has no rights on catalog tables. The executor reports through the gRPC API, and the core writes the registry.

As built in P1:

- A lease id is the id of its registry row. The node is `cluster.node.id`, or `node01` when that is not set. A write outside any run (an `INSERT` through REST) records run id 0.
- The wait of replace, truncate, alter and drop for running leases, and the wait of a lease request while a dataset is changing, are both bounded by `datastore.lockTimeout` (default `PT5M`).
- When the core refuses to lease a write (row policy, `lease.mode`, a rows or bytes quota), the same call opens the proxied write and says why, so the component needs no second request.
- A swap interrupted by a crash is recovered at the first store request on a node and by maintenance, not at Server start. A change is treated as abandoned after the longer of `lockTimeout` and three heartbeat intervals.

**Bounded lock waits (D57, decided 3 December 2026).** No store path waits for a database lock without a limit, with one exception named below. After an audit of every path on live PostgreSQL and Oracle, ending a change, swap recovery, truncate, index and column DDL, dropping tables, retention batches and keyed updates and deletes all end after about `datastore.lockTimeout`.

- On Oracle the JDBC query timeout does not end a statement that waits for a row lock. The store therefore takes `SELECT … FOR UPDATE WAIT n` first, retries DDL that fails at once with ORA-00054 until the bound, and precedes `ALTER TABLE ADD` by `LOCK TABLE … IN EXCLUSIVE MODE WAIT n`.
- PostgreSQL bounds the row wait of a keyed write by `datastore.query.timeout`, Oracle by `lockTimeout`.
- **The exception:** an Oracle `INSERT` that meets another transaction's uncommitted key waits without a bound. Oracle offers no `WAIT` clause for it. This is left as it is for now.
- Publish copies have no statement timeout and so no bound on either database ([§7.4](07-run-namespaces.md#74-publish-build-in-isolation-swap-atomically)).
- SQL Server is not covered by the audit.

**Worker connections (D31, proposed).** Each worker gets a connection pool for the store DB that is **private to the lease executor**:

- It is created from the store's own settings, not from `worker.jndi.datasource[n].*`, and it is **not bound in JNDI**. Pools configured through `worker.jndi.datasource` are JNDI resources in the worker, and a graph DB connection can name one. A store pool registered that way would let any graph read store tables with a plain `DBInputTable`.
- The store DB's JDBC driver must be in the worker classpath (`worker.classpath`, by default `${clover.home}/worker-lib`). The server checks this at worker start.
- The pool size is `datastore.worker.pool.maxSize` (default 10). A graph holds one connection per store component that is running, so this bounds the store components a node can run at once.
- The worker pool always takes its URL and driver from `datastore.jdbc.url` and `datastore.jdbc.driverClassName`, whatever `datastore.datasource.type` is. With `JNDI` or `datamanager`, an administrator sets these two keys as well, or no lease can be executed.
- The core's own pool for the owner account has a fixed maximum of 20 connections. It retries with the system database's `datasource.tries` and `datasource.tries.delay`.

**Two DB accounts:**

- The **owner** account is used only by the core. It runs DDL, catalog writes, swaps and maintenance.
- The **worker** account can only select, insert, update and delete on store data tables. It has no DDL rights and no rights on catalog tables. A worker therefore cannot drop tables, alter schemas or move a dataset's current-table pointer.

**Trust boundary.** In lease mode, ACL and row policy bind every platform path: components, Wrangler, REST and MCP. No stock component can reach the store pool, because it is not in JNDI (D31). User **Java code** running in a worker (a Java transform, a custom component) is a different matter: the worker JVM holds the worker account's credentials, and the worker is started with the server's configuration file. Such code could connect with that account and read or change any table it reaches. So with leases on, **object ACL is enforced on platform paths and is advisory against user Java code in the worker**. This is the same trust level as graph DB connections today, whose credentials are also in the worker. Three rules keep the hard boundaries where they matter:

1. **Datasets with a row policy are never leased.** The worker account has no grant on their tables, and they are always served proxied. Row policy therefore stays a hard boundary, even against user code.
2. **`datastore.lease.mode`** (`ALL` | `SYSTEM_JOBS` | `OFF`, default `ALL`) lets a deployment that needs ACL as a hard boundary restrict leases:
   - `SYSTEM_JOBS`: only replica refresh, staging and lookup-index builds are leased
   - `OFF`: everything is proxied
3. **The worker account's grants are managed by the core** on each table's creation, drop and policy change. They never include catalog, audit or DM tables.

The proof of concept measured both modes on a 10M-row load into PostgreSQL: the lease ran at 3.50 times the rate of `DBOutputTable` and the proxied write at 3.42 times, so the cost of `OFF` is small on that setup.

**Bulk load** uses the JDBC bulk APIs inside the lease executor:

| Database | Load method | State |
|---|---|---|
| PostgreSQL | Binary `COPY` through `CopyManager` | Built and measured |
| Oracle | Array binding (JDBC batches of 50,000 rows). Direct path is not used: it needs a commit per batch (ORA-12838), which would break the one-transaction write and the retry of a failed batch, and it measured no faster. | Built and measured |
| SQL Server | `SQLServerBulkCopy` | Written, not run against a live database |
| Any other case | JDBC batches of the lease's single-row statement | Fallback, logged once per load method |

**D58 (decided December 2026). The engine owns the contract, the Server owns the executors.** The executors and the PostgreSQL `COPY` encoder are in `cloveretl.server.worker.commons`, not in the engine as first placed. They are compiled against the PostgreSQL and SQL Server drivers, which are not bundled, and no longer call them by reflection. The engine keeps the request and session classes and the interfaces `StoreLeaseWriter` and `StoreLeaseReader`, which `IAuthorityProxy` returns. When a bulk API cannot be used, because the driver's classes are not there or the connection is not the vendor's, the lease runs in JDBC batches instead of failing.

**Batches and the retry of a failed batch.** A bulk batch ends at 8 MB of records or at the lease's row limit, whichever comes first. A failed batch is sent again in halves, each after a savepoint, down to 64 rows, which go row by row. The records of one batch stay in memory for this, about 8 MB per running lease. Sizing by bytes matters because each batch costs several round trips to the database (a savepoint, the load, the release): with batches of 1,000 rows a 10M-row load ran 3.6 times slower than with one stream.

**D59 (decided 4 December 2026). A load through the store must be at least 1.5 times as fast as `DBOutputTable`** writing the same rows to the same database from the same worker. The benchmark of P0 is run again after every change to the write path. Measured on 10M rows after the batch change: 2.62 times on PostgreSQL 18.6 (118,018 rows/s) and 1.79 times on Oracle 26ai Free (143,618 rows/s; informative only, because of that edition's limits).

## 5.4 Where the catalog lives

The Data Manager keeps metadata in the **system DB** and data in the DM DB. The store has different needs:

- run namespaces create and drop tables at high rates
- publish and replica swaps must change the catalog pointer and the physical table together

**D5 (decided).** The store catalog lives in the **store DB**, next to the tables, so pointer swaps and DDL commit together where the dialect allows it:

- PostgreSQL: transactional DDL
- SQL Server: mostly transactional
- Oracle: DDL auto-commits, so swap uses a two-phase protocol with a recoverable `SWAPPING` state

Users, groups and run records stay in the system DB and are referenced by id. A repair task reconciles catalog rows with physical tables (orphans in either direction).

As built in P1 and P2:

- **Patches.** The catalog is created and upgraded by patches of its own, in `WEB-INF/dbpatches/data_store_db` (key `dbPatches.datastore.location`), recorded in the table `<prefix>schema_patches`. A pending store patch on an existing store database asks for the same upgrade confirmation as a system database patch. A failed store patch makes the store unavailable, not the Server. With `persistence.generateDdl=true` no patches run, so there is no catalog either; this is how the Data Manager behaves too.
- **Maintenance** is the task type `datastore_maintenance`, run by a Quartz schedule that an installer creates at start when the store is enabled and no such schedule exists. The administrator edits the interval on the schedule afterwards. With the store off nothing is created, and a schedule left over from earlier finishes as `Skipped`. No cluster lock is taken: every step is a conditional update or an ordinary leased write.
- **Order of one maintenance run:** recover interrupted changes, remove dead leases, release finished trees, release expired namespaces, release kept data over its budget, drop expired scratch namespaces, then expired snapshot tokens, the orphan repair and the retention rules.
- **Orphan repair.** An orphan table is dropped at its second sighting, at least one interval after the first, because PostgreSQL keeps no creation time for a table. The repair looks in the store schema, the current run schema and every schema recorded in the catalog.
- **Overlapping runs (D61, decided 4 December 2026).** When a maintenance run takes longer than the interval, the next one starts while it is still going. The result stays correct, but work is done twice and one deletion can leave several audit records. A guard that skips a run while the node's previous one is going is left for later.

## 5.5 Type model

**D6 (decided). Scalars first, containers later.** Store columns carry CloverDX field types, not the DM's six types. From P1:

- string, integer, long, number, decimal(p,s), boolean
- date, which maps to a UTC timestamp (D26)
- byte and cbyte

**From P5: list, map and variant**, mapped to JSON:

- PostgreSQL: `jsonb`
- SQL Server: `nvarchar(max)` with an `ISJSON` check
- Oracle: `JSON` or `CLOB`

They come only after their mapping, null handling and SQL behaviour have been proven on all three databases. Until then, a writer whose metadata contains a container field is refused with a message naming the field. Graphs flatten or serialise containers first.

Logical metadata (field name, label, nullability, default, precision and scale, format hints) is stored as a **versioned schema** with a monotonic version number. Writers state the version they expect. A mismatch either fails or, for additive changes, upgrades with `LayoutDiff`-style DDL.

Type mapping is owned by the store (class `StoreWriteSql`), not by the engine `JdbcSpecific` and not by the shared `ManagedSqlDialect`, which keeps the Data Manager's six types. `PostgreSpecific` has no type mapping of its own.

**Physical names.** A physical table is the prefix plus its catalog id padded to six digits (`DS_000184`). Six digits are the least, not the most: the id is a 19-digit number, shared by shared tables and run tables, and a name gets longer after 999,999 (`DS_1000000`). Its columns are `C1`, `C2`, …, numbered when a field enters the dataset and never reused. The numbers are kept in the schema, so renaming a field (D49) changes no table.

**Where the tables are (D62).** By default the catalog tables, the tables of shared datasets and the run tables are all in the schema of the owner account. Three things keep them apart:

- **Names.** Catalog tables are `<prefix>cat_<name>` and `<prefix>schema_patches`. A data table is the prefix (`DS_`, or `DSR_` for a run table) followed by digits only, in exact case. Cleanup and orphan repair treat nothing else as a data table.
- **Rights.** The worker account gets its rights per data table and has none on a catalog table ([§5.3](#53-data-plane-how-records-travel)).
- **Storage.** `datastore.data.tablespace` names a tablespace for the tables of shared datasets, so that data is stored apart from the catalog. Run tables can go to a schema of their own ([§7.11](07-run-namespaces.md#711-physical-storage)).

**D62 (decided 4 December 2026). Data tables are separated from the catalog by tablespace, not by schema.** A schema of its own for shared data tables was considered first and rejected. On Oracle a schema is a user, and the owner account would need system-wide `ANY` privileges (`CREATE`, `ALTER` and `DROP ANY TABLE`, `GRANT ANY OBJECT PRIVILEGE` and others) that reach every schema of the database. A tablespace needs no such right and exists on all three databases.

| | PostgreSQL | Oracle | SQL Server |
|---|---|---|---|
| What the key names | a tablespace | a tablespace | a filegroup |
| Clause on the table and on its indexes | `TABLESPACE "x"` | `TABLESPACE "x"` | `ON [x]` |
| Large values | TOAST follows the table | LOB segments follow the table | `TEXTIMAGE_ON [x]`, written only when the table has an `NVARCHAR(MAX)` or `VARBINARY(MAX)` column |
| What the owner account needs | `CREATE` on the tablespace (not for the database's default) | a quota on it, or `UNLIMITED TABLESPACE` | nothing more; the filegroup must exist |

As built:

- **What goes there:** the tables of shared datasets, tables created with `publishTo` (D33) and the staged tables of a `REPLACE`, with their indexes. An index built later on an existing table goes to that table's tablespace, which is read from the database dictionary.
- **What does not:** run tables and the catalog tables.
- **Empty key** (the default): no clause is written and the tables go to the default storage of the owner account. This works on every database, including managed services that have only the default storage (Azure SQL Database has one filegroup; some managed PostgreSQL services allow no tablespace of their own).
- **Changing the key** affects only tables created afterwards. The catalog does not record the tablespace. Repair, licence size and quotas need no change, because they find tables by schema and name and the size functions count every tablespace.
- **Fallback.** At start the store checks that the tablespace exists and that the owner account may create tables in it. When the check fails or cannot run, the store stays available: it logs one warning that names the key, the value and the reason, and creates tables in the default storage. Tables created during a fallback stay there. A corrected tablespace is used after the next start.
- **Where an administrator sees it.** The store has no status page yet. While the key is set, the log of every *Data Store Maintenance* task run ends with a line `Data storage: …` that says where tables are created, and why when the tablespace is not used.
- **Not run live:** SQL Server (the statements are covered by unit tests only), and a tablespace other than the database's default. The test databases have no second tablespace, so the live tests and the gate name the default one (`pg_default`, Oracle `USERS`). The clause, the start check and the fallback are therefore proven, but the placement in a second tablespace is not.

**D26 (decided, Q4). Dates are stored as UTC in a plain timestamp.** A CloverDX `date` is an instant with millisecond precision. Its per-field `timeZone` metadata is used only for formatting.

| Database | Column type |
|---|---|
| PostgreSQL | `TIMESTAMP(3)` |
| SQL Server | `DATETIME2(3)` |
| Oracle | `TIMESTAMP(3)` |

- **Writing and reading** go through the storage foundation and always state UTC explicitly: `setTimestamp`/`getTimestamp` with a UTC `Calendar`, or `LocalDateTime` in UTC. The JVM's default time zone never takes part.
- **Why not copy the Data Manager.** The Data Manager writes `new Timestamp(epochMillis)` with no calendar (`SchemaHandler.toTimestamp`). With standard JDBC behaviour, its stored wall time therefore depends on the JVM's time zone, and could shift if that changes or if cluster nodes differ. The store does not inherit that.
- **The field's `timeZone` is kept** in the logical schema, so metadata served to graphs and Wrangler formats as it did at the source.
- **Dataset SQL** ([§10.2](10-components-and-apis.md#102-sql-scope-d42)) reads date literals and comparisons as UTC. The query documentation says so, with an example of filtering by a local calendar day.
- **DM foreign datasets** ([§4.3.1](04-placement.md#43-integration-points-with-the-data-manager)) are the one place the two conventions meet. Their scan mapping converts the DM's JVM-zone wall time to UTC, so a join between store and DM dates compares instants.

**A date without a time of day is stored as UTC midnight of its calendar day (*decided* 12 December 2026, built the same day).** D26 as first built held for instants only. A calendar day has no zone, and the paths disagreed: REST and CSV import stored `2026-12-12` as UTC midnight, while a job stored it as midnight in the job's own zone, which in a zone ahead of UTC is an instant of the day before. A comparison with a date literal, a join with a day loaded another way and `system.today` in a row policy then missed such rows. The gate of P9 found it.

- **Which field is date-only.** A `date` field whose own format has no part for a time of day: none of the pattern letters `H h k K m s S a A n N` outside quotes. A `java:` or `joda:` prefix is ignored; of the `iso-8601:` formats only `iso-8601:date` counts. A field **without a format of its own** is a timestamp, though the default format of a Server shows a day only: the catalog cannot tell a default from a written format, and a Server whose default is changed would otherwise change the meaning of stored data. This last rule holds for datasets created after it; an older dataset keeps what its catalog says.
- **Writing and reading in a job.** `StoreWriter` and the other writing paths of the store take the calendar day of the value in the field's zone and store UTC midnight of that day. Reading gives back midnight of that day in the reader's zone. REST and CSV stored UTC midnight before and are unchanged. Only the store's paths changed; the engine's handling of dates did not.
- **Rows stored before** are not migrated. A value that is not at UTC midnight is read as the instant it is, as before. Data written by a job in a zone other than UTC before the change is loaded again to be right.
- **Replicas.** A column that the source's JDBC driver reports as `DATE` gets the format `yyyy-MM-dd` and is date-only; Oracle is left out, because its `DATE` carries a time of day. Whether a column is date-only is recorded with the replica's columns. A replica loaded before the change has no such record and is marked `INCOMPATIBLE` at its next refresh, with the columns named: an administrator purges it and refreshes ([§8](08-replicas.md)). The columns of a library connector follow the first rule: its metadata has to give a calendar day a format without a time of day.
- **Known limit.** A job whose engine runs with a default time zone other than the one of the Worker's JVM can still shift the day of a replica's `DATE` column, because the engine's database reader builds the value before the store sees it. Curing it needs a change in the engine's date reading, which the store's build does not touch (open items register, B58).
- **Tested,** by the build's report: a live test that writes and reads from Prague, Tokyo, New York and UTC; a replica test in seven zones on PostgreSQL; the store's tests on PostgreSQL, Oracle and SQL Server.

## 5.6 Security

**Principals.**

| Caller | Principal |
|---|---|
| REST or MCP | The authenticated user |
| Graph | The run's executing user. The server resolves it from `runId` and never trusts a value the job supplies. |
| Replica refresh | The replica's *refresh principal* ([§8.8](08-replicas.md#88-security)) |

**Global permissions.** New branch of `Operation`:

```
data_store_all
 ├─ data_store_admin        (manage namespaces, replicas, policies)
 ├─ data_store_create       (create datasets in namespaces where granted)
 └─ data_store_use          (read/write per ACL; required for components and REST)
```

- `data_store_use` is required for every call, also from a holder of `data_store_admin`.
- **The installer's admin group gets `data_store_all`** (D53, decided 3 December 2026). Existing installations get it by a system database patch. Without this, the administrator of a fresh installation could not use the store until someone granted it.
- The branch shows in the group permission tree also when the store is switched off, because a permission cannot be hidden by configuration. The same holds for the maintenance task type in the list of task types.

**Object ACL.** Grants are on the namespace and are inherited by its datasets. A dataset can narrow them. Grants come from two sources (D24):

- **Explicit grants** to users or groups
- **Derived grants** from a linked sandbox or Wrangler workspace ([§6.1](06-namespaces.md#61-linking-a-namespace-to-a-sandbox-d24))

| Level | Allows |
|---|---|
| `READ` | Schema, structured read, SQL |
| `WRITE` | Insert, update, delete, truncate |
| `MANAGE` | Create, drop, alter, publish into |
| `ADMIN` | Grants and policies |

Rules as built in P1:

- **Narrowing.** A dataset with grant rows of its own gives the lower of the namespace level and the dataset level, and a caller with no matching dataset grant has no access. Two things are never narrowed: `ADMIN` on the namespace, and `data_store_admin`.
- Dropping a namespace needs `ADMIN`. Changing a description needs `MANAGE`.
- Derived grants are listed in [§6.1](06-namespaces.md#61-linking-a-namespace-to-a-sandbox-d24).
- An object the caller cannot reach at all is reported as not found. One the caller can see, with too low a level, is reported as forbidden.

**Row policy.** A policy limits which rows of one dataset a caller can read. It is a filter in the text form of the structured read ([§10.3](10-components-and-apis.md#103-structured-read)), over the dataset's logical fields, which may also name principal attributes in place of a literal:

- `user.name`
- `user.groups` (with `IN`)
- user properties (`user.property.<name>`). The Server user has no free-form properties, so the names are `firstName`, `lastName`, `email` and `domain`.
- for a run, its sandbox and job file (`run.sandbox`, `run.jobFile`)
- built in P9 (D66): the date and time of the Server (`system.today`, `system.tomorrow`, `system.now`), and per-user attributes (`user.attributes.<prefix>.<name>`, with `IN`); see below

Example: `region IN user.groups OR owner = user.name`.

A policy takes its values only from the Server's own records of the user and the run. A parameter of the graph or job and a value sent with a REST request are refused in a policy, because the author of the job or the caller controls them. A caller's own filter is added to the policy with `AND` and can only narrow the result.

Rules (D46, proposed):

- A policy belongs to one dataset and is set by a holder of `ADMIN` on it. It may be limited to named users or groups; without that it applies to everyone.
- A caller's effective filter is the `OR` of the policies that apply to them. If the dataset has policies and none applies to the caller, the caller reads no rows.
- Nobody is exempt by role. A `data_store_admin` who needs every row is given a policy that says so (`true`).
- A dataset without a policy is readable in full by anyone with `READ`.
- Policies filter reads. A write is governed by `WRITE` alone. An upsert or delete by key does not tell the caller whether a row they cannot read exists.

The policy is compiled below every scan: in a structured read it is added to the filter with `AND`, and in dataset SQL it is placed under the scan of its dataset ([§10.2](10-components-and-apis.md#102-sql-scope-d42)).

**Per-user attributes and system values in a policy (D66, *decided* 8 December 2026, *planned*).** A policy often needs a value that belongs to the user and is neither their name nor a group: the regions of a salesperson, the cost centres of a controller. Server groups named after the values work for a few values and do not scale, and an application cannot maintain them.

- **The mapping.** The store keeps one system-wide mapping of user, attribute name and values. An attribute has zero or more values per user. A policy reads it as a list: `region IN user.attributes.pricing.region`.
- **Scoped names.** An attribute name has a prefix and a name (`pricing.region`). The prefix keeps two applications from using the same name for different things, and it is the unit of the right to maintain attributes.
- **Who maintains it.** A `data_store_admin`, and any user or service account granted the right to manage the attributes of one prefix. That right is apart from store administration, so that an application can maintain its own mapping and nothing else. Every change is written to the audit.
- **Through REST** ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)): read, set and remove one user's values, and replace the whole mapping of one attribute in one call, which readers see either as before or as after.
- **Effect.** A change applies from the next statement. A statement that is running keeps the values it started with.
- **No value, no rows.** A user with no value for the attribute gets an empty list, and the condition is false for them. A missing mapping therefore closes access; it never opens it.
- **A user who sees everything** is written in the policy as a condition of its own, for example `region IN user.attributes.pricing.region OR 'pricing-all' IN user.groups`. There is no wildcard value, because it could be a real value of the data.
- **From the Data Manager.** The mapping may come from a Data Manager data set that a steward maintains. It is taken over by an explicit refresh, not read live. The first form is a job that reads the data set and replaces the mapping through the REST call; a setting on the attribute that names its data set, with a *Refresh* action, may follow.
- **Date and time.** `system.today` and `system.now` are fixed for one statement. Which time zone `system.today` uses is to be settled with the package.
- **Not built.** A lookup into another dataset by a subquery in a policy. The attributes cover the case, and work the same in a structured read and in dataset SQL, because the values are bound as a plain list.

**Settled with the package (11 December 2026, approved by the product owner; being built as P9, [§14.17](14-implementation-plan.md#1417-p9-row-policy-values)).**

- **Limits.** At most 1,000 values per user and attribute (the limit of an `IN` list on Oracle), each at most 400 characters. More is refused with the numbers.
- **Kept by user id,** named by user name in REST, jobs and the Console, as grants are. A rename keeps the values. The maintenance task removes the values of deleted users and audits it.
- **Attributes are declared.** An attribute exists, with a description, before it has values. A policy that names an undeclared attribute is refused when it is saved, so a typo never closes access silently. Declaring is done in the Console, with REST beside it and later the definition file of [§6.4](06-namespaces.md#64-definitions-as-files-d67). The job that fills an attribute never declares one. Dropping an attribute that a row policy names is refused, with the policies listed.
- **Names.** A prefix and a name follow the rule of the catalog's names (letters, digits and underscore, not starting with a digit), are not case-sensitive, and are written in a policy without quoting: `user.attributes.pricing.region`.
- **The right for a prefix** is a store grant of its own, to users or groups, given and taken by a `data_store_admin`. It allows declaring and dropping the attributes of the prefix and changing their values, nothing else, and needs `data_store_use` like every store call.
- **API tokens.** A token reaches the attribute routes only if it names the prefix (a new optional field of a token) and its owner holds the right.
- **Date and time.** `system.now` is the instant at the start of the statement. `system.today` is the date at that instant in the Server's default time zone; the key `datastore.policy.timeZone` overrides the zone. Compared with a timestamp field, `system.today` means its midnight in that zone.
- **One mapping per read, also across pages.** A replace raises the attribute's generation. A statement takes the values of one generation; a paged REST read carries the generations in its cursor beside its snapshot, and an old generation lives as long as the snapshots that use it (`datastore.rest.snapshotTtl`).
- **The job.** A new operation of `StoreOperation`, `REPLACE_ATTRIBUTE`, takes records of user name and value on its input port and replaces the mapping of one attribute, as the job's user with the right for the prefix. Any source can feed it; a template job with `ReferenceDataSetReader` shows the Data Manager case. A Data Manager on another Server is read as any remote source. The *Refresh* setting on the attribute is left for later.
- **Unknown users and empty mappings.** Rows that name an unknown user are skipped and reported (their number and the first 100 names) in the answer, the job log and the audit; the switch `strict` refuses the whole replace instead. A replace that would leave the attribute empty is refused unless the call says `allowEmpty`, because an empty mapping closes access for everyone.
- **Console.** An *Attributes* view for a `data_store_admin` and a holder of the right for a prefix: declare and drop attributes, give and take the right (admin only), and add or remove one value for one user. There is no bulk edit; that stays with the job and REST. *Changed by D74 on 12 December 2026: the view shows a table of users and their values for an attribute and changes the whole set of one user in one step; see [§10.6](10-components-and-apis.md#106-server-console-data-store-pages).* The view shows when and by whom an attribute was last replaced as a whole, and a manual change says that the next replace may undo it. The effective access of D73 lists the attribute values that a user's policies use.
- **Audit of row policies.** Creating and dropping a row policy writes an audit record with the filter and the principals. As built before P9 it did not; P9 closes the gap.

**As built (12 December 2026; gate report of the build; accepted by the product owner the same day).** The six packages are built and the gate has run: the store's tests pass on PostgreSQL, Oracle and SQL Server, the integration suite on PostgreSQL and, with one intermittent failure outside P9, on Oracle; the page tests and the check of the obfuscated build pass. What the build added to, or found against, the points above:

- **A text on the left of `IN`.** The form `'pricing_all' IN user.groups`, which this section uses for the user who sees every row, was refused by the grammar as first built. It is accepted now, in row policies only.
- **No value under `NOT`.** A condition on an attribute for which the user has no value is unknown in SQL's sense, so `NOT` does not make it true. As first built it was true under `NOT`, against the rule that a missing mapping never opens access; found in the build's own review and fixed. `user.groups` keeps its behaviour: `NOT IN user.groups` is true for a user in no group.
- **Values.** A value with a space at either end is refused, because SQL Server ignores trailing spaces when it compares. A value that cannot be read as the type of the field it is compared with never matches.
- **Deleted users and groups.** The maintenance task also removes their rights for a prefix, and an administrator can take such a right at once by the id.
- **Who sees what.** Every user of the store sees the names and descriptions of the attributes, because authors of policies need them; the values and their number only a holder of the right for the prefix and an administrator. A holder may list the rights for the prefix. A route lists the rights the caller sees.
- **Tokens.** The prefixes of a token are set when it is created, like the rest of its scope (D70).
- **Date and time in a paged read** are fixed for the whole read, as the attribute values are (decided and built 12 December 2026): the cursor carries the instant of the first page. The cursor is not signed, so a later page accepts the instant only within one minute of the start of the read and is refused otherwise.
- **One value in REST** is passed in the body of the request, not in the address, which ends in logs (decided and built 12 December 2026). Adding uses `PUT` and removing a `POST` to a route of its own, since a `DELETE` with a body is not defined.
- **Negation around a larger condition.** `NOT (region IN user.attributes.x AND b = 2)` gives a user without values the rows where `b` is not 2. Every user gets those rows whatever the values, so the missing value opens nothing; tests cover the direct, the wrapped, the nested and the double `NOT`.
- **SQL Server.** Saving a policy and dropping its attribute at the same moment ended in a deadlock on SQL Server; fixed.

**SQL Server's limit of 2,100 parameters** (decided and built 12 December 2026). A statement on SQL Server that would pass the limit and holds attribute values is refused before it runs, with the numbers. Binding the values through a temporary table is left as an item to settle before SQL Server is supported.

**Users are kept by id only: a known limit** (confirmed 12 December 2026). Tokens, attribute values, grants, the principals of row policies, the rights for a prefix and the user a replica refreshes as are kept by the numeric id of the user or group, without the name. On a Server whose system database is restored or replaced while the store's database is kept, they attach to whoever has the id now, and the maintenance of deleted users does not notice. The guide says so. The safeguard is D75, below.

**The store belongs to one system database (D75, *decided* 12 December 2026; not built; the product owner gave the go to build the same day, after the acceptance of P9 and before P10).** The store keeps ids that the system database hands out: the ids of users and groups, of runs, after which run namespaces are named ([§7](07-run-namespaces.md)), and of the schedules of replica groups. The two stop matching when the system database is replaced (a fresh or another one is pointed at an existing store, a Server is moved by configuration export and import, a staging Server is made from a copy) or goes back in time (it is restored from an older backup while the store is kept). The ids of the store then name other users and groups.

- **A pairing mark.** The system database has an identity of its own from its first start, and the store records it. A difference at start means the system database was replaced. The Data Store then does not serve: every call is refused with a message that names the case, while the rest of the Server runs.
- **Names beside the ids.** For each user and group it refers to, the store keeps the name: domain and user name, or the code of the group. It compares them with the system database at start and in maintenance. A different name means another principal, whatever the id says.
- **A mismatch of one principal makes its rows inert.** Its tokens are refused, its grants give nothing, its attribute values are not used, a replica group that refreshes as it is paused. Nothing is deleted, so no row policy loses its principals and widens to everyone. A `data_store_admin` sees the list and re-maps a principal by name, or removes its rows.
- **Re-binding after a replaced system database** is a deliberate action of a `data_store_admin`, in the Console or by REST: first a list of what would change, then a confirmation, then an audit record. It re-maps by name what has a name in the new system database, so a Server moved by export and import keeps its access, and leaves the rest inert.
- **Runs need nothing new.** A run with an id that a kept run namespace already has is refused with a clear message, and no data is mixed.
- **Consequences.** Two Servers with different system databases cannot use one store; a cluster is not affected, because its nodes share one system database. A test setup that resets the system database has to reset or re-bind the store too.

*How it was decided.* The first proposal of the spec author was a pairing mark with high-water marks of the id counters, without names. The assessment of the build showed that the counters miss the likely cases: on PostgreSQL and Oracle one counter serves every kind of record and passes the mark within hours of a restore; two backups put back in turn and a copied system database pass as well; and a Server moved by export and import could only be re-bound by deleting every token, value and grant. The assessment also found that deleting the principals of a row policy opens it to everyone, and that the schedule ids of a replica group are ids of the same kind. The counters were dropped and the names taken.

*The plan of the build (12 December 2026, read by the spec author in outline).* Seven packages, about fourteen days: the pairing mark with its catalog patch; the names, their check and the following of renames; the enforcement of inert principals with the guard for row policies and the stamp for schedules; the administrator's view of inert principals; the re-bind; the changes of the test setup; the documentation. Points it settles:

- **Schedules of replica groups.** As built, a group finds its schedules by the kind of task and the id of the group, and a firing schedule is not checked for belonging to this store, so a schedule of another Server with the same group id could refresh a group here. The store gets an identity of its own, stamps it on every schedule it creates, and a refresh requires the stamp. Schedules that exist are stamped at upgrade.
- **Where inert is enforced.** Nearly every check of the caller passes through one class; an inert user is masked and inert groups are dropped there, which covers grants, attribute values, rights for prefixes and uploads. The login with a token and the user a replica refreshes as have their own check.
- **Row policies.** An inert principal stays in the list of a policy. Removing the last principal of a policy drops the policy, confirmed and audited, and an empty list is refused.
- **Renames.** A user name cannot change; a domain can, so the name of a user is compared without the domain. The code of a group can change: the store follows a rename made in the Server and audits it; a difference it cannot explain makes the group inert until a `data_store_admin` accepts it.
- **Condition of the go:** the first package shows by a test that user names are unique across domains.

*For P10:* the configuration import matches replica groups by id across stores, which its design has to solve on the base of D75; the second Server of its gate needs a store of its own.

**`system.today` and a field with a time of day (*decided* 12 December 2026, built the same day).** `system.today` is midnight of the Server's day. Against a date-only field it is compared as a calendar day, which is right since such a field holds UTC midnight of its day ([§5.5](#55-type-model), D26). Against a field with a time of day, `=` holds only for a row stamped at midnight exactly, which is seldom what the author means.

- **`system.tomorrow`** is added: midnight of the next day in the same zone. The policy text has no arithmetic, so a day is written as the range `field >= system.today AND field < system.tomorrow`.
- **A warning, not a refusal.** Saving a row policy that compares a field with a time of day to `system.today` with `=` or `!=` succeeds and answers an optional list `warnings`; the text names the field and shows the range. The Console shows it as a notice after the save. A date-only field gives no warning.
- **Corrected on the way.** The spec author first held that the range would not cure the case, because a job stored a day at its own midnight; that was the defect in the writer, fixed as above, and with it the range is right.

**Run namespaces bypass object ACL, not row policy.** Inside its own run namespace a job tree is `ADMIN`. Data read *from* shared namespaces keeps its row policy even after being copied into the run namespace, because the policy was applied when it was read. Publishing *out* requires `MANAGE` on the target namespace.

## 5.7 Configuration (proposed keys)

The keys of the first block exist in the product's `config.properties` after P2, with these defaults. The second block is still proposed, for the phases named.

```properties
# Built (P0 to P2)
datastore.enabled=false
datastore.datasource.type=            # JDBC | JNDI | datamanager | empty (disabled)
datastore.datasource.jndiName=
datastore.jdbc.driverClassName=       # also needed by the worker pool with JNDI or datamanager (§5.3)
datastore.jdbc.url=                   # the same
datastore.jdbc.username=
datastore.jdbc.password=
datastore.jdbc.worker.username=       # DML-only account used by leases in workers (§5.3)
datastore.jdbc.worker.password=
datastore.lease.mode=ALL              # ALL | SYSTEM_JOBS | OFF (§5.3)
datastore.lease.ttl=PT10M             # a lease must start executing within this time (§5.3)
datastore.lease.heartbeat=PT30S       # lease executor heartbeat to the lease registry (D32)
datastore.worker.pool.maxSize=10      # private store pool in each worker (D31)
datastore.tablePrefix=DS_             # run tables take the same prefix with R before the last character: DSR_ (§7.11)
datastore.data.tablespace=            # tablespace (SQL Server: filegroup) of shared data tables; empty: default storage (§5.5, D62)
datastore.lockTimeout=PT5M            # waits for leases and for database locks (§5.3, D57)
datastore.maintenance.interval=PT5M   # read when the maintenance schedule is created (§5.4)
datastore.query.timeout=PT5M
datastore.query.maxRows=              # a SELECT over the limit is refused, not cut (§10.2)
datastore.rest.snapshotTtl=PT15M
datastore.rest.uploadTtl=PT24H
datastore.rest.maxInlineBytes=
datastore.rest.defaultRateLimit=
datastore.run.retainedDefault=P7D     # retention of RETAINED run datasets unless the dataset sets its own (§7.3)
datastore.run.drainWarnAfter=PT6H     # report a namespace still DRAINING (daemon child) after this
datastore.run.schema=                 # optional separate DB schema for run tables (§7.11)
datastore.run.retainOnFailure=PT24H   # how long a kept tree's TEMPORARY data stays (§7.7)
datastore.run.keptMaxBytes=           # storage budget for all KEPT run data, in bytes, oldest released first (D39)
datastore.scratch.maxTtl=P7D          # longest TTL a scratch namespace may ask for (§7.9)
datastore.run.defaultQuota.datasets=  # empty = no limit (§7.12)
datastore.run.defaultQuota.rows=
datastore.run.defaultQuota.bytes=
dbPatches.datastore.location=/WEB-INF/dbpatches/data_store_db
executor.datastore_keep_namespace=NEVER  # server-wide default of the keep switch: NEVER | ON_FAILURE | ALWAYS (D39)

# Proposed (P3 and P4)
datastore.replica.maxConcurrentRefreshes=4
datastore.staged.maxBytes=            # storage budget of the staged namespace (LRU)
datastore.staged.idleTtl=P14D
wrangler.lookup.inMemoryMaxBytes=      # above this a lookup uses the lookup index (§9.5)
wrangler.staging.mainSourceMinBytes=   # main file sources at least this large are staged (§9.6)
```

Server keys parse no units for sizes, so byte values are plain numbers.

## 5.8 Licensing

**D25 (decided, Q2). A module flag, plus optional limits.** Seat-based licensing, like the Data Manager's, does not fit machine use.

| Licence element | Meaning | Enforcement |
|---|---|---|
| `LicenseModules.dataStore` ("Data Store") | Gates the feature: components, REST, MCP, Wrangler integration, admin UI | Same pattern as `DataSetManager.requireDataManagerLicense()`. Without it, store calls fail with a licence message, and Wrangler behaves as if no replicas existed. |
| `maxDataStoreReplicas` (optional) | Number of replica instances in states other than `REQUESTED` | Approving or creating one more is refused. Existing replicas keep refreshing. |
| `maxDataStoreBytes` (optional) | Total stored size across all namespaces (shared, scratch, run, replica, staged), from catalog statistics | A warning at 90 %. Above 100 %, writes that grow storage are refused, except replica refreshes of existing replicas. Reads, drops and truncates always work. |

**How it is built (decided 1 December 2026).** Every licence check is in the code from the first phase, at the places this table names, but all of them ask one class, the store's licence gate, and nothing else reads the licence. Until the licence format carries the Data Store properties, that class answers "enabled" and "no limit". When the licence gets its properties, only that class changes: it then reads the property that says whether the Data Store is enabled, and the limits. No check has to be found and added later.

As built: `LicenseModules.dataStore` exists, and the gate is the class `DataStoreLicenseGate`. The stored size is read from the database's own statistics over the store's tables, shared (`DS_`) and run (`DSR_`) alike, including a separate run schema. On Oracle a run schema that is another user counts as 0, because the owner account cannot read that user's segments. The limit is checked when a write starts and before each commit, and not for a `DELETE`.

When a limit is absent, it does not apply. Packaging can therefore change in the licence file without code changes. The limits are a new kind of licence property, next to the seat counts in `LicenseMaxUserCounts` but not a user count, and are read by `LicenseBean`.

---

← [4. Placement relative to the Data Manager](04-placement.md) · [Index](README.md) · [6. Namespaces](06-namespaces.md) →
