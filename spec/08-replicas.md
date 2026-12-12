# 8. Replicas (shadow datasets)


## 8.1 Concept

A **replica** is a store dataset whose content is owned by a **source binding**, not by user writes. The replica manager keeps it within a freshness target by running a refresh job, and records *how fresh* it is. Consumers state *how fresh it must be*.

| Kind | Source reference | Typical example | Section |
|---|---|---|---|
| `CONNECTOR` | Library code, connector path and parameter values (the Wrangler connector: a `.sgrf` with no input and one output) | Salesforce Account object | [§8.2](#82-two-layers-connector-capability-and-replica-instance)–[§8.9](#89-replica-state) |
| `JOB` | Any graph or subgraph with one output port, plus parameters | A custom REST extraction | Same as `CONNECTOR`, with the capability given in the instance |
| `DATABASE` | A CloverDX database connection plus a table name or a SQL query (D44) | A slow or distant ERP database, copied next to where the data is processed | [§8.11](#811-database-replicas-d44) |
| `FILE` | URL plus parser settings and metadata. Freshness is a file **fingerprint**, not a clock. | Excel lookup table | [§9.6](09-wrangler.md#96-staged-file-datasets-excel-and-csv-lookups) (*staged datasets*) |
| `QUERY` | Dataset SQL over other store datasets (materialised view) | Dashboard aggregates | P5 (materialised queries, [§11](11-phasing.md#11-phasing)) |

## 8.2 Two layers: connector capability and replica instance

Only the connector's author knows how to find what changed at the source, how deletes show up, and which parameters do not affect content. The operator decides how often to refresh, how long to keep data, and who may read it. The spec separates the two.

**Capability**: declared by the connector author in the library's `library.json`. It is an optional `replica` object beside the existing connector entry in `publicInterface.dataConnectors.sources[]`, so it is versioned with the library:

```json
{
  "path": "graph/subgraph/SalesforceObject.sgrf",
  "description": "Reads one Salesforce object",
  "replica": {
    "replicable": true,
    "refreshJob": "graph/subgraph/SalesforceObjectReplica.sgrf",
    "delta": { "key": ["Id"], "maxGap": "P14D" },
    "parameters": {
      "OBJECT": "identity",
      "FIELDS": "projection",
      "WHERE": "identity",
      "BATCH_SIZE": "volatile",
      "TIMEOUT": "volatile"
    },
    "defaults": { "freshnessTarget": "PT24H", "hardExpiry": "P7D", "schedule": "0 0 1 * * ?" },
    "info": { "changeDetection": "SystemModstamp cursor with a 15-minute overlap", "deletes": "queryAll, IsDeleted" }
  }
}
```

| Capability field | Meaning | Required |
|---|---|---|
| `refreshJob` | The paired **replica subgraph** that produces the replica's content ([§8.4](#84-refresh), D40) | No. Without it the connector itself is run and its whole output is loaded. |
| `delta.key` | The fields that identify a row. The store needs them to merge a delta. | Only if the replica subgraph can return a delta |
| `delta.groupKey` | For child rows delivered with their parent: the parent's key field. The store replaces all stored rows of each parent that occurs in the delta ([§8.12](#812-check-against-a-second-source-xero)). | No |
| `delta.maxGap` | The longest time between two refreshes for which a delta is still trustworthy | No |
| `parameters` | Which parameters are part of the replica's identity ([§8.3](#83-identity-and-parameters)) | No. Undeclared parameters count as identity. |
| `defaults` | Starting values for a new instance. May include `maxConcurrentRefreshes` for all replicas of this library, to protect a source with a small API quota. | No |
| `info` | Free text for administrators, shown in the Server Console: how changes and deletes are detected. The store does not act on it. | No |

**Instance**: a row in the store catalog. It names the connector and the concrete parameter values, and holds the operational policy:

```yaml
replica: crm.sf_account               # dataset name (namespace.dataset)
source: { kind: CONNECTOR, library: salesforce, connector: graph/subgraph/SalesforceObject.sgrf,
          parameters: { OBJECT: Account, FIELDS: "Id,Name,Industry,OwnerId,SystemModstamp,IsDeleted" } }
refresh:
  # FULL or DELTA is not set here: the store asks, and the replica subgraph answers (D40)
  apply: COPY_AND_SWAP                # COPY_AND_SWAP | IN_PLACE, for DELTA results (D35)
  schedule: "0 0 1 * * ?"             # from capability defaults unless overridden
  fullReconcile: "0 0 2 * * SUN"      # required when the capability has a delta block (D36)
  window: { notBefore: "22:00", notAfter: "05:00" }
  principal: svc_salesforce
  minOnDemandInterval: PT1H           # rate limit for "Refresh now"
freshness: { target: PT24H, hardExpiry: P7D, onStale: USE_WITH_WARNING }
retention: { snapshots: 3, maxSnapshotAge: P30D, dropIfUnusedFor: P90D }
validation: { maxShrink: 20% }        # refuse a FULL swap that loses more than 20 % of rows
substitution: OPT_IN                  # OPT_IN | ALL_MATCHING: which Wrangler sources read it (D37)
```

The two layers combine as follows:

- **A `JOB` source has no `library.json`.** Its instance carries the capability fields itself. A `DATABASE` source has neither a capability nor a subgraph ([§8.11](#811-database-replicas-d44)).
- **Instances are created in the admin UI or through the REST or MCP API**, by holders of `data_store_admin`. Each instance inherits the capability defaults.
- **Wrangler users request, admins approve (D16).** Any Wrangler user who may execute a replicable connector can choose "Keep a replica of this source". That creates an instance in state `REQUESTED`, with the source's parameters and the capability defaults, and notifies data store admins. An admin approves it, possibly adjusting the schedule, window, retention or readers, which moves it to `EMPTY` and schedules the first load. An admin can also reject it with a reason. Until approval, Wrangler keeps reading the source live and shows "replica requested". Requests are deduplicated by replica identity: a second request for the same connector and parameters joins the first.
- **A library upgrade re-validates the instances of its connectors.** `LibraryManager` already notifies Wrangler of library changes. The replica manager listens on the same hook.

**D9 (replaced by D40).** ~~The capability is declared in `library.json`. Instances live in the store catalog. A connector without a `replica` block can still be replicated, but only with `FULL` refresh and with every parameter treated as identity.~~ D40 ([§8.4](#84-refresh)) keeps all of this and changes what the capability holds: it names a replica subgraph, and no longer describes watermark fields for the store to act on.

## 8.3 Identity and parameters

**D38 (proposed, revised 1 December 2026).** Replica identity is: library reference + connector path + the normalised **identity** parameters, sorted by name.

- **The library reference includes the version, as the consumer names it.** An installed library's sandbox code is `name[_version][~libraryId]`, for example `DataCatalogCoverageLib_0.6`, and that code is what a `.wsrc` stores in `libraryCode`. The identity is the library name, the library id and the version *as referenced*. From CloverDX 7.7 the version may be the special value **`latest`**, which stands for the highest installed version.
  - A replica defined on `latest` serves the sources that reference `latest`, and an upgrade does not orphan it. This is the recommended form, and the default when a replica is created.
  - A replica defined on a fixed version serves only sources that reference that version. Two versions of a library can be installed side by side with different connector logic, so they must not share a replica. (The first draft of D38 left the version out, which would have let them.)
  - A source on a fixed version and a replica on `latest` do not match, even while `latest` resolves to that version. The match must not change by itself on the next upgrade.
- **When `latest` moves to a new version**, the replica's next refresh runs the new version's connector or replica subgraph, and is a FULL refresh with an empty `REPLICA_STATE`: the new subgraph may detect changes differently, and the old state means nothing to it. The current snapshot stays served meanwhile, unless the output metadata changed (below).
- **Moving a fixed-version replica to another version** is an edit of the instance in the Replicas page ([§8.10](#810-management-in-the-server-console-d41)). It keeps the data and triggers the same FULL refresh. This closes Q23: sources follow `latest` by themselves, and fixed versions are moved deliberately.
- *To verify against 7.7:* how a `.wsrc` stores a reference to `latest`.
- **A change to the library's configuration forces a rebuild.** A connector's endpoint and credentials come from the library's `library.prm` and its OAuth2 connection, and an admin can change both in place. Pointing the same library at another Salesforce org changes every row without changing the identity. So when `LibraryManager` reports a configuration change (the notification that already clears Wrangler preview caches), each replica of that library is marked `INCOMPATIBLE`: it is not served, and its next refresh is a FULL rebuild. Two installations of one library, such as production and sandbox, have different library ids and so different replicas.
- **Normalisation** is: trim surrounding whitespace; for a parameter of a list type (`fields`, `sortKey`), split, trim and, for `projection` parameters, sort the items. Values are otherwise compared exactly, including case.
- **Secure parameters** enter the identity as a salted hash of the decrypted value. The catalog stores them encrypted with the server's secure-parameter key, and the admin UI, REST and MCP never return them.
- `volatile` parameters are dropped from the identity. Undeclared parameters count as identity.
- **`projection` parameters are matched by containment, not equality.** A `projection` parameter is a list of output fields (`FIELDS` in the example). A replica serves a source whose identity parameters are equal and whose projection list is a **subset** of the replica's. The reader then selects only the requested columns, in the requested order. The author declares a parameter as `projection` only if each item is an output field name and leaving an item out changes nothing but that column. When several replicas could serve a source, the one with the fewest fields is used. This is not the parameter-to-predicate pushdown deferred below: no row filter is derived.
- `NUM_OF_PREVIEW_RECORDS` is never part of the identity. `LibraryManager` already excludes it from connector parameters.
- **Values must be concrete.** Wrangler applies runtime parameter values to the source before conversion (`WranglerManager.loadWModelAttributes`, called from `translateJobForExecution`). A value can still contain a `${…}` reference that is resolved only when the generated graph runs. The resolver expands such references against the sandbox's parameters before hashing, the same values the generated graph would see. If a reference cannot be resolved at that point (for example it depends on a value known only at graph runtime), the source does not match any replica: it is read live and the run logs a warning naming the parameter (D15). *To verify in P3:* the generated graph links no parameter file today (`MGraph.addParameterFile` has no callers), so which values a `${…}` reference in a connector parameter actually resolves to must be confirmed before the resolver is built.
- **The output metadata is checked on every use.** The connector's current output metadata is compared with the replica's `connectorSchemaHash`. A mismatch marks the replica `INCOMPATIBLE`. It is not served, and the next refresh is a FULL rebuild. Each snapshot also records the version that `latest` resolved to (`libraryVersion`, [§8.5](#85-freshness-metadata)).
- **Calendar days (12 December 2026).** A field of the connector's output that holds a day without a time of day has to say so by a format without a time of day, for example `yyyy-MM-dd`; a `date` field without a format of its own is stored as a timestamp ([§5.5](05-architecture.md#55-type-model)). A `JDBC` replica gets this from the source's column type. A replica loaded before this rule is marked `INCOMPATIBLE` at its next refresh, with the columns named, and is purged and refreshed.
- **Pushdown parameters, which answer a narrower request from a broader replica, are deferred** (former Q8). They need a parameter-to-predicate mapping that only the connector author can define, and identity-only matching is correct, if wasteful.
- **Connectors that use the caller's own credentials are not replicable** in the first release (former Q13, see [§8.8](#88-security)).

## 8.4 Refresh

**D40 (proposed, [issue #2](https://github.com/dpavlis/clover-datastore/issues/2)). A replica is refreshed by a paired replica subgraph that the connector's author writes.** Working out what changed at a source can be hard, and it differs from source to source: a timestamp cursor, a change token, a diff of two extracts, a bulk export. The store does not try to derive it from declared fields. The author implements it in a subgraph, and the store supplies the mechanics around it: scheduling, staging, validation, applying, swapping, snapshots and state.

**The two subgraphs of a replicable connector**

| | Data source connector | Replica subgraph |
|---|---|---|
| Declared in `library.json` | `sources[].path` (exists today) | `sources[].replica.refreshJob` |
| Called | When the source is read live | When a replica of it is refreshed |
| Parameters | The connector's public parameters | The same public parameters, plus the `REPLICA_*` parameters below |
| Output | Port 0: the connector's records | Port 0: records, in the connector's output metadata. Port 1 (optional): the keys of deleted records. A subgraph that feeds several replicas has such a pair of ports per replica ([§8.13](#813-replica-groups-d45)). |

**Contract of the replica subgraph**

| Element | Direction | Meaning |
|---|---|---|
| `REPLICA_MODE` | in | `FULL` or `DELTA`: what the store asks for. `FULL` on the first load, on `fullReconcile`, after `maxGap`, after a schema, configuration or library version change, and on an admin's "rebuild". Otherwise `DELTA`, if the capability has a `delta` block. |
| `REPLICA_STATE` | in | The opaque state string this subgraph returned from its last successful refresh. Empty on the first load. The store never interprets it: a timestamp, a token or a small JSON document are all fine. |
| `REPLICA_LAST_REFRESH` | in | Start time of the last successful refresh, in UTC |
| Port 0 | out | For `FULL`: every row. For `DELTA`: new and changed rows. |
| Port 1 | out | For `DELTA`: keys of rows to delete, in the metadata of the `delta.key` fields. Not used for `FULL`. |
| `replicaResult` (dictionary) | out | `FULL` or `DELTA`: what the subgraph actually produced. It may answer `FULL` to a `DELTA` request, for example when it finds its state too old. It may not answer `DELTA` to a `FULL` request. |
| `replicaState` (dictionary) | out | The new state, stored only if the refresh commits |

The replica manager generates a **wrapper graph**: `SUBGRAPH(replica subgraph, parameters) → StoreWriter(staged table)`, with port 1 going to a second staged table. The SUBGRAPH is wired the same way `WConnectorSource.addReaderComponent()` wires a connector. The refresh is an ordinary server job:

- execution history, logs, worker placement and the job queue all apply
- its run id is recorded as `refreshRunId`
- the replica subgraph does not write to the store itself. It only emits records, so every refresh passes the same validation and swap (Q26, decided 1 December 2026: it may not). An author who needs full freedom writes an ordinary job that loads a shared dataset; that is a dataset with a schedule, not a replica.

**A connector without a replica subgraph** can still be replicated. The wrapper then runs the connector itself and treats its output as `FULL`. This costs the author nothing and suits sources small enough to reload each time.

**Applying a `FULL` result (snapshot and swap)**

1. Create a staged physical table.
2. Run the wrapper graph into it. Assign `__src_row` (arrival ordinal) per row.
3. Validate the load:
   - The connector schema hash must match.
   - The row-count change must be within `maxShrink`. This protects against a subgraph that "succeeds" with an empty result because of an expired credential or a wrong filter.
4. Swap the dataset's current-table pointer in one catalog transaction (as in [§7.4](07-run-namespaces.md#74-publish-build-in-isolation-swap-atomically)).
5. Mark the old table `RETIRED` and keep it as a snapshot under the retention rules.

A failed run or a failed validation leaves the previous snapshot current, keeps the old `REPLICA_STATE`, and sets `REFRESH_FAILED`.

**Applying a `DELTA` result (merge by key)**

1. Run the wrapper graph into a staged delta table and a staged deletes table.
2. Apply both by `delta.key`, in the way the instance's `apply` says (D35):
   - `COPY_AND_SWAP` (default): copy the current table inside the database (`CREATE TABLE … AS SELECT`, with its indexes), `MERGE` the delta into the copy and delete the listed keys, then swap the pointer as a FULL refresh does. The previous table becomes a `RETIRED` snapshot.
   - `IN_PLACE`: the same merge and delete on the current table, in one transaction.

   In both, new keys get the next `__src_row` values and updated keys keep theirs. With `delta.groupKey`, the merge is preceded by deleting every stored row whose group key occurs in the delta.
3. Store `replicaState` only when the swap or the merge commits.
4. Keep the staged delta and deletes tables as **delta batch N** (a numbered snapshot of kind `DELTA`) instead of dropping them, under the snapshot retention rules ([§8.7](#87-retention)). This prepares the change feed (D29). A delta row identical to the stored row is left out of the batch, so the change feed does not report rows that a subgraph re-read only as a safety overlap.

**D35 (proposed). A delta is applied to a copy and swapped in, unless the instance chooses `IN_PLACE`.** Merging into the current table would change it under running readers, so the guarantees of [§8.6](#86-consumer-contract-and-snapshot-pinning) and [§8.7](#87-retention) would hold for FULL replicas only.

| | `COPY_AND_SWAP` | `IN_PLACE` |
|---|---|---|
| A pinned run reads one unchanging snapshot | Yes | No. Each statement is consistent on PostgreSQL and Oracle, and on SQL Server only with read-committed snapshot isolation. A run can see different data in two statements. |
| Roll back to the previous snapshot; diff two snapshots | Yes | No. The admin UI says so. |
| Tracking's `snapshotId` reproduces what the run saw | Yes | No. It identifies the batch the run started on. |
| Cost per refresh | One copy of the table inside the database, plus the merge. No extra source calls. | The merge only |
| Storage | One extra table per retained snapshot | None extra |

`IN_PLACE` is for objects so large that a copy per refresh is not acceptable. There is no fixed size threshold (Q21, decided 1 December 2026). `COPY_AND_SWAP` is the default at every size. The Replicas page shows the measured copy time of each refresh and recommends `IN_PLACE` when the copy takes more than a quarter of the refresh interval, or when the extra table does not fit the storage quota. P3 measures the copy on the three databases to confirm that this rule is usable.

**D36 (proposed). What the store guarantees for delta replicas, and what the author must.** The store cannot check that a replica subgraph finds every change. It does three things that do not depend on how the subgraph works:

- **`asOf` is the start time of the last successful refresh** ([§8.5](#85-freshness-metadata)), never a value taken from the data.
- **`fullReconcile` is required.** An instance whose capability has a `delta` block must have a `fullReconcile` schedule; creating one without it is refused. A periodic FULL refresh is the only repair for what a delta misses.
- **`maxGap`** forces a FULL refresh when the last success is too long ago for the source to still report its deletes.

The author's guide for replica subgraphs lists the cases a delta commonly misses, and the reference replica subgraph, built for Xero ([§8.12](#812-check-against-a-second-source-xero)), handles the first:

- **Late commits.** A row whose transaction commits after a refresh has read past its timestamp is never seen by a strict "modified after the cursor" query. Re-read an overlap (the reference subgraph goes back 15 minutes from its stored cursor); the merge by key makes the overlap harmless.
- **Rows that leave the filter.** With a parameter that filters rows (`WHERE`), a row changed so that it no longer matches is not returned again, and stays in the replica until the next reconcile.
- **Changes that do not move the cursor**, such as a Salesforce formula field whose inputs changed on another object.

**Change feed (D29, decided for Q12).** Incremental replicas keep no SCD2 history and offer no "as of T" reads. What they do keep, from P3 on, is the delta batches, which hold the changed rows and the tombstones of each refresh. In P5 a reader can ask for **changes since batch N**:

- `StoreReader` gains `changesSince` (the last batch the consumer processed). It returns the rows of all later batches with an operation column (`UPSERT`, `DELETE`), plus the new last batch number for the consumer to store.
- REST adds `/replicas/{id}/changes?since=N`.
- Downstream jobs, for example a load into a warehouse, then process only what changed instead of the whole replica.
- **If batch N+1 has already been dropped by retention**, the call fails with an error telling the consumer to take a full read. Changes are never silently skipped.
- A FULL refresh (a `fullReconcile`, or a switch after `maxGap`) cannot be expressed as a delta. It starts a new batch sequence, and consumers that pass an older batch number get the same full-read error.

Batches cost almost nothing to keep, because the staged delta table already exists. Keeping them from P3 means the P5 feature needs no migration.

**Deletes.** How deletes are found is the replica subgraph's business. For Salesforce the existing components give a connector what it needs: `SalesforceReader` and `SalesforceBulkReader` have `readMode=includeDeleted`, which switches to `queryAll` and returns deleted records with `IsDeleted = true`. The replica subgraph routes those to its deletes port.

- **Gap limit.** Salesforce returns deleted records only for a limited time (the recycle bin retention; the exact period needs checking). The capability's `maxGap` captures that limit: if the last successful refresh is older than `maxGap`, the manager asks for `FULL`.
- **Hard deletes.** Records removed from the recycle bin are never returned. `fullReconcile` runs a periodic FULL refresh to catch them.

**Operational rules**

| Rule | Mechanism |
|---|---|
| Single flight | At most one refresh per replica, enforced by a conditional update of its state. A demand that arrives during a refresh joins it. |
| Source protection | `window` (allowed hours), `datastore.replica.maxConcurrentRefreshes` for the whole store, and `maxConcurrentRefreshes` per library from the capability defaults |
| On-demand refresh | "Refresh now" in Wrangler, the admin UI, REST or MCP. Allowed to holders of `READ` on the replica, limited by `minOnDemandInterval`. A request inside the interval joins the last refresh, or is refused with the time of the next allowed one. |
| First load | The replica is `EMPTY` until the first FULL refresh commits. Consumers in `PREFER` mode read live in the meantime ([§9.3](09-wrangler.md#93-behaviour-per-usage)). |
| Retries | `REFRESH_FAILED` retries with exponential backoff, capped by the next scheduled run |

```mermaid
sequenceDiagram
  autonumber
  participant QZ as Quartz / demand
  participant RM as Replica manager
  participant JE as Job execution (worker)
  participant SF as Salesforce
  participant DB as Store DB

  QZ->>RM: refresh crm.sf_account
  RM->>DB: state → REFRESHING (conditional update, single flight)
  RM->>RM: gap since last success > maxGap? then REPLICA_MODE = FULL else DELTA
  RM->>DB: create staged table DS_007001
  RM->>JE: run wrapper graph (replica subgraph) as svc_salesforce, REPLICA_STATE = stored state
  JE->>SF: queryAll (includeDeleted)
  JE->>DB: StoreWriter → DS_007001 (bulk)
  JE-->>RM: finished OK (replicaResult, replicaState, rows)
  RM->>DB: validate schema hash and row delta
  RM->>DB: copy current, MERGE delta into the copy, swap pointer (FULL: swap only, IN_PLACE: MERGE into current)
  RM->>DB: snapshot row (asOf, replicaState, rows), state → FRESH
  RM->>RM: invalidate Wrangler preview caches for this connector and parameters
```

## 8.5 Freshness metadata

Stored per snapshot. Exposed through REST, MCP and the admin UI, in the Wrangler source badge, and in job tracking.

| Field | Meaning |
|---|---|
| `snapshotId` | Physical version that a consumer pins ([§8.6](#86-consumer-contract-and-snapshot-pinning)) |
| `asOf` | The time at which the replica was last known to match the source: the **start time of the last successful refresh**, for FULL and DELTA refreshes alike (D36). It is never taken from the data. An object that nobody changed for a week is still current, so measuring staleness from its newest row would expire it. |
| `loadedAt` | When the load committed |
| `refreshRunId` | Run of the refresh job, linking to its execution history and log |
| `rows`, `bytes` | Size |
| `replicaState` | The opaque state the replica subgraph returned (D40). It is passed back on the next refresh and never used to judge freshness. |
| `batchNo` | Number of the delta batch for a delta refresh (D29) |
| `connectorSchemaHash`, `libraryVersion` | Detect drift after a library upgrade. `libraryVersion` is the concrete version that produced the snapshot, also when the replica is defined on `latest` (D38). |
| `state` | `REQUESTED`, `EMPTY`, `FRESH`, `STALE`, `EXPIRED`, `REFRESHING`, `REFRESH_FAILED`, `INCOMPATIBLE`, `DORMANT` |
| `lastAccessAt`, `accessCount` | Feeds `dropIfUnusedFor` and usage reporting |

## 8.6 Consumer contract and snapshot pinning

Each consumer (StoreReader, Wrangler source, REST read, SQL) may state `maxStaleness` and `onStale`. If it does not, the replica's defaults apply.

| `onStale` | Behaviour when `now − asOf > maxStaleness` |
|---|---|
| `FAIL` | Error naming the replica, `asOf` and the policy |
| `USE_WITH_WARNING` | Read the current snapshot and log a warning with `asOf` (job log, Wrangler badge) |
| `REFRESH_AND_WAIT` | Trigger or join a refresh, wait up to `waitTimeout`, then fall back to `USE_WITH_WARNING` |
| `LIVE` | Bypass the replica and run the source directly. Wrangler only, never inside SQL. |

`hardExpiry` overrides `USE_WITH_WARNING`: an expired replica is never served, whether silently or with a warning.

**Pinning.** A consumer resolves the replica to a `snapshotId` once, at the scope given in [§6.2](06-namespaces.md#62-catalog-model) (D32):

- a job: once per **tree**, at the first resolution by any member (for a Wrangler job, at conversion). The pin is stored with the tree's namespace record.
- a REST or MCP read: once per request, carried across pages by a snapshot token
- a SQL statement outside a tree: when it is compiled
- a tree whose root has no run record (D30) has no namespace record to hold a pin. Each of its statements resolves the pointer on its own.

The whole tree then reads that snapshot, even if a refresh swaps the pointer meanwhile. The run's tracking records the snapshot, which makes a run reproducible ("which data did this job see?"). Retention never drops a snapshot that a tree has pinned or a lease is reading. Pins are released when the tree's namespace is released.

This holds for FULL replicas and for delta replicas applied with `COPY_AND_SWAP`. An `IN_PLACE` replica has one table that every refresh changes, so a pin there fixes only which table is read, not its content (D35).

## 8.7 Retention

Four independent rules, all enforced by `datastore_maintenance`:

1. **Snapshots.** Keep the last *N* snapshots and none older than *T* (pinned ones excepted). This supports rollback ("re-point to the previous snapshot") and diffs between refreshes. Delta batches (D29) are not counted against *N*. They are kept up to age *T*, so the change feed reaches back as far as the snapshots do. An `IN_PLACE` delta replica (D35) has snapshots only from its FULL refreshes, so rollback returns it to the last reconcile.
2. **Rows.** Delete rows older than a field-based age, like DM `retention_days`.
3. **Unused replicas.** After `dropIfUnusedFor` without access, drop the data (state `DORMANT`) and keep the definition. The next use triggers a refresh.
4. **Compliance purge.** Remove a key, such as a person id, from the current table, all retained snapshots and all delta batches, and record it in the store audit.

## 8.8 Security

Who may read a replica follows from who could already get the same data live:

- **Default `READ` grant = the connector's execute groups.** Library connectors already carry execute and read groups (`S/library/DataConnector`). A connector that runs on the library's own credentials, such as a Salesforce integration user, already shows everyone who may execute it the same rows the replica holds. Defaulting the replica ACL to those groups exposes nothing new.
- **A database replica** ([§8.11](#811-database-replicas-d44)) whose connection is a file in a sandbox has the users who can read that sandbox as its default readers (*decided* 6 December 2026).
- **Two kinds of replica have no default readers** (*decided* 6 December 2026): a database replica on a JNDI connection, and a `JOB` replica. Only a `data_store_admin` and users with an explicit grant read them.
  - A JNDI name is configured in the application server and has no owner or permission in CloverDX to derive readers from, and any invented rule would open a whole table to more users than before.
  - For a `JOB` replica, the readers of the feeding job's sandbox are not the answer: who may read a job's source and who may see its output are different questions, and the job can move.
  - The Replicas page marks, for an admin, a replica that nobody but admins can read ([§8.10](#810-management-in-the-server-console-d41)), so that a closed replica is not taken for a broken one.
- **Wider grants are explicit.** The admin UI warns that replica readers bypass the source system's own visibility rules, such as Salesforce sharing rules.
- **Row policy narrows** where needed, for example `OwnerId IN user.attributes.sf.userIds`, with a per-user attribute ([§5.6](05-architecture.md#56-security), D66, *planned*).
- **Connectors that use the caller's own credentials** (a per-user OAuth token, for example) make the source output user-specific. They are **not replicable** in the first release. Per-principal replicas (one private copy per user) are a possible later extension.
- **Refresh principal.** The replica runs as a named user, typically a service account, with execute permission on the connector and `MANAGE` on the replica. Credentials come from the library's parameters or secrets, as for any job.

## 8.9 Replica state

```mermaid
stateDiagram-v2
  [*] --> REQUESTED: requested from Wrangler
  REQUESTED --> EMPTY: approved by admin
  REQUESTED --> [*]: rejected
  [*] --> EMPTY: created by admin
  EMPTY --> REFRESHING: schedule, demand or manual
  REFRESHING --> FRESH: commit OK
  REFRESHING --> REFRESH_FAILED: job or validation failed
  REFRESH_FAILED --> REFRESHING: retry with backoff
  FRESH --> STALE: age over target
  STALE --> EXPIRED: age over hardExpiry
  STALE --> REFRESHING
  EXPIRED --> REFRESHING
  FRESH --> REFRESHING: scheduled refresh
  FRESH --> INCOMPATIBLE: connector schema changed
  STALE --> INCOMPATIBLE: connector schema changed
  INCOMPATIBLE --> REFRESHING: forced FULL rebuild
  FRESH --> DORMANT: unused for dropIfUnusedFor
  DORMANT --> REFRESHING: next demand
```

In `REFRESH_FAILED` the previous snapshot is still served. A failed refresh makes the replica staler. It does not make it unavailable.

## 8.10 Management in the Server Console (D41)

**D41 (decided 6 December 2026, [issue #2](https://github.com/dpavlis/clover-datastore/issues/2)). The Server Console gets a Replicas page.** It is the one place where an administrator sees which replicas are configured, which of them hold data, and how healthy each is.

**Where.** A *Replicas* entry in the Server Console menu, in the Data Store section, shown to holders of `data_store_use`. It is part of the embedded `data-store` web app ([§5.1](05-architecture.md#51-placement-in-the-codebase)), built like the existing *Data Sets* page: a Vue page that uses only the store's REST API. A `data_store_admin` sees every replica. Any other user sees the replicas they can read, read-only, with *Preview* and *Refresh now* only (see *What a reader sees* below).

The Replicas page is built in P3 (package P3.9) and is the first page of the `data-store` web app, so P3.9 also creates the app and the *Data Store* section of the menu. The catalog browser and the API tokens page join it in P7 ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages)).

**Overview: one row per configured replica**

| Column | Content |
|---|---|
| Replica | Dataset name, and whether it is materialised (holds data) or only configured (`REQUESTED`, `EMPTY`, `DORMANT`) |
| Data source | Library, connector and the identity parameters. Secure values are never shown. |
| Last updated | `asOf` and `loadedAt` of the current snapshot, with the kind of the last refresh (FULL or DELTA) |
| Time until obsolete | Time left to the freshness target, then to `hardExpiry`, shown as a bar: fresh, stale, expired |
| Last refresh | Result and duration, with a link to the run in the Execution History. For a failure: the reason and the retry count. |
| Next refresh | The next scheduled time, or *paused* |
| Rows and size | Of the current snapshot, plus the storage held by retained snapshots |
| Used by | Distinct jobs that read it in the last 30 days, from `accessCount` |
| Readers | For an admin: a mark on a replica that only admins can read, because it has no default readers and no grant ([§8.8](#88-security)) |

Filters select the replicas that need attention: failing, stale or expired, requested, unused.

**Actions**

| Action | Effect | Who |
|---|---|---|
| Preview | Shows the first 100 rows of the current snapshot ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages)) | Admin, and a reader |
| Refresh now | Starts a refresh, or joins a running one. The admin chooses *as scheduled* or *full rebuild* (`REPLICA_MODE = FULL`). | Admin. A reader gets *as scheduled* only, within `minOnDemandInterval`. |
| Purge data | Drops the current table, all snapshots and delta batches, and clears `REPLICA_STATE`. The definition stays and the replica becomes `DORMANT`, so the next demand or schedule reloads it in full. The dialog lists the jobs that read the replica and says which of them require it. | Admin |
| Pause / resume | Stops scheduled and on-demand refreshes. The data stays served under the freshness rules. | Admin |
| Roll back | Re-points to an earlier snapshot ([§8.7](#87-retention)). Not offered for an `IN_PLACE` replica (D35). | Admin |
| Edit | Schedule, window, freshness, retention, validation, substitution (D37) and readers | Admin |
| Delete | Purges the data and removes the definition | Admin |
| Approve / reject | For a `REQUESTED` replica (D16). Added in P4 with the Wrangler requests; in P3 a replica is created by an admin and no replica is `REQUESTED`. | Admin |

**Detail of one replica.** The refresh history (time, kind, rows added, changed and deleted, duration, validation result, run link), the retained snapshots with their sizes and pins, the consumers, and the capability's `info` text, which tells the admin how this connector detects changes.

**What a reader sees** (*decided* 6 December 2026). The page lists only the replicas the user can read ([§8.8](#88-security)): by an explicit grant, or as a default reader of the connector or of the database connection. A user who can read none gets an empty page that says so; the menu entry does not depend on it.

- **The filter is applied by the Server**, in `GET /replicas`, before paging. The number of replicas is bounded by the licence, so the Server reads the list and filters it in memory. The default-reader check is worked out once per library for a request, not once per replica.
- **A reader's row** holds the replica's name and state, last updated, time until obsolete, last and next refresh, rows and size. It leaves out what only an admin sees: the data source's parameters, *Used by* and the consumers, and the storage held by retained snapshots. The only actions are *Preview* and *Refresh now*, as scheduled.
- **The other routes** follow the same check. The detail, the refresh history and the snapshots of a replica the user cannot read answer `404`, as if it did not exist; an action a reader may not take answers `403`.
- **Groups.** Members of a replica group can have different readers. A user sees the members they can read, and the names of the other members are not shown to them.
- **Messages.** A refresh of a group reports reasons that can name a member, for example a schema mismatch of one dataset. A reader gets the reason when it concerns a member they can read. Otherwise they get only that another member of the group failed, without its name. This holds for the last-refresh column, the refresh history and the answer of *Refresh now*.
  - **A reason is kept per member.** When a refresh refuses members (a changed schema, a refused delta, a shrink beyond `maxShrink`, a missing run dataset), each refused member has its own reason, and the run keeps the full text with every member. An admin gets the full text. A reader gets the reasons of the members they can read, and one line saying that another member of the group failed when a member they cannot read has a reason.
  - **A failure of the whole group** (the refresh job failed, the refresh could not run or be scheduled, its result could not be applied, the run user lacks a right) has no member reasons. Its text is not written by the Server alone: it carries the job's error or an exception message, which can hold SQL, the names of other members' datasets and namespaces, the run user and the connector, and values from the source. A reader therefore gets a generic line, such as "The refresh job failed; details are shown to administrators", with the id of the run; the link to the run works for those who may open it in the execution history. The same holds for a member's reason that embeds such text.
  - **Texts the Server builds itself** are shown to readers as they are: an interrupted refresh, a wrong mode, and the member reasons above.
  - **Failed runs from before this rule** show the generic line to readers, because their text cannot be classified.
  - **An API token** counts as a reader here, whatever its holder's rights.

  Decided on 6 December 2026, after a check of what the reasons can contain. It is part of P3.8.

The same data and actions are in REST ([§10](10-components-and-apis.md#10-components-and-apis)): `GET /replicas` returns the overview rows, and `POST /replicas/{id}/refresh`, `/purge`, `/pause` and `/resume` are the actions. The page uses only that API.

## 8.11 Database replicas (D44)

A common case has nothing to do with Wrangler connectors: a database that is slow to read, far away, or not to be loaded during the day, whose tables several jobs need. Today each job reads it again, or a team builds its own staging tables. Of the kinds in [§8.1](#81-concept), only `JOB` could cover this, and it would make somebody write and maintain a graph that only says "copy this table".

**D44 (proposed). `DATABASE` is a replica kind of its own.** The admin names a connection and a table or query. The store generates the refresh graph.

```yaml
replica: erp.orders
source: { kind: DATABASE, connection: "sandbox://ERP/conn/erp.cfg",
          table: "SALES.ORDERS" }            # or  query: "SELECT … FROM …"
refresh:
  delta: { key: [ORDER_ID], changeColumn: LAST_UPDATED, overlap: PT10M }   # optional
  schedule: "0 0 1 * * ?"
  fullReconcile: "0 0 2 * * SUN"             # required with delta (D36)
  principal: svc_erp
freshness: { target: PT24H, hardExpiry: P3D }
```

| Aspect | Rule |
|---|---|
| Connection | A database connection as graphs use it: a `.cfg` file in a sandbox, or a JNDI name. Its credentials stay where they are. The store keeps only the reference. |
| Refresh graph | Generated: `DBInputTable → StoreWriter`, run as an ordinary job on a worker, as for the other kinds ([§8.4](#84-refresh)). The rows travel source → worker → store database. |
| Schema | Taken from the query's result set metadata and mapped to store types ([§5.5](05-architecture.md#55-type-model)). A column whose type has no mapping fails the creation with its name. A changed result set marks the replica `INCOMPATIBLE`, as a changed connector does. |
| FULL | Reads the whole table or query |
| DELTA | Optional, and declared here because the store writes the query itself: with `delta.changeColumn`, the refresh reads rows whose change column is at or after the stored value minus `overlap`, and merges them by `delta.key`. This finds inserts and updates only. |
| Deletes | Not detected by a delta. `fullReconcile` removes them. A source that needs more (a change table, soft-delete flags) is replicated as kind `JOB` with a replica subgraph (D40). |
| Identity | Connection reference + table or normalised query text. Changing the connection file's URL or user marks the replica `INCOMPATIBLE`, as a library configuration change does (D38). |
| Access | No default readers. The admin grants `READ` explicitly, because the store cannot tell who may read the source table. |

**How jobs use it.** A graph reads the replica by name with `StoreReader`, or joins it in `StoreQuery` SQL with other store datasets, which is where a local copy pays most: the join runs in the store database, not row by row across the network. The freshness contract ([§8.6](#86-consumer-contract-and-snapshot-pinning)) applies as for any replica.

- **There is no silent substitution.** A `DBInputTable` in an existing graph keeps reading the source. The store does not rewrite graph SQL to point at a replica. A developer switches a graph deliberately.
- **Writes still go to the source.** A replica is read-only. A graph that updates the ERP writes to it as before, and the replica shows the change after its next refresh.
- Wrangler does not offer database tables as sources today, so the Wrangler hook ([§9](09-wrangler.md#9-wrangler-integration)) is not involved.

## 8.12 Check against a second source: Xero

The replica design was worked out on Salesforce. This section checks it against the Xero Accounting API, read from its [requests and responses](https://developer.xero.com/documentation/api/accounting/requests-and-responses) and [invoices](https://developer.xero.com/documentation/api/accounting/invoices) pages on 1 December 2026. Rate limits and tenant handling are not on those two pages and are stated from general knowledge of the API; they need checking when the connector is built.

**What holds unchanged**

| Xero behaviour | How the design covers it |
|---|---|
| Changed records are requested with the `If-Modified-Since` header, a UTC timestamp accurate to the second | The replica subgraph keeps that timestamp as its `REPLICA_STATE` and re-reads an overlap (D36, D40). The store never needed to know the mechanism, which is the point of D40: the declarative watermark of the former D9 assumed a filter *parameter*, and Xero uses a header. |
| The documentation says that some changes do not move `UpdatedDateUTC`, for example `DueDate` or `SentToContact` on a partially paid transaction, and contact balances | This is the "changes that do not move the cursor" case of D36. It confirms that `fullReconcile` must be required and not optional. |
| Nothing is physically deleted. An invoice becomes `Status` `DELETED` or `VOIDED` and is returned as a changed record | Simpler than Salesforce: no deletes port, no `maxGap`. The author decides whether such rows stay in the replica with their status (recommended, since accountants ask for voided documents) or are routed to the deletes port. |
| Paging is by `page` and `pageSize` (default 100, at most 1000), with a stable default order by `UpdatedDateUTC` and id. A request that would return more than 100,000 invoices is refused. | Internal to the subgraph. A FULL load of a large organisation takes hundreds of calls and many minutes, which the refresh job, its window and its timeout already allow for. |
| Dates arrive as `/Date(1439434356790)/` | The connector converts them. The store sees CloverDX dates (D26). |
| One connection reads one organisation | The organisation is an identity parameter, or belongs to the library's configuration. Each organisation is its own replica, and the ACL keeps them apart. |
| Preview and browsing calls count against the API quota | This is where replicas help most: Wrangler previews and source browsing read the replica (D14) and cost no API calls at all. |

**What the check changes**

1. **Child rows need "replace by parent" (added to D40).** An invoice response carries its `LineItems` as a nested list, and Wrangler needs flat records, so a library offers *Invoices* and *Invoice lines* as two connectors. When an invoice changes, Xero returns the invoice with its current lines. A line that was removed is simply absent; nothing reports its `LineItemID` as deleted. A merge by `delta.key` would leave the removed line in the replica until the next reconcile. The capability therefore gains **`delta.groupKey`**: when it is set (here `InvoiceID`), the store first deletes every stored row whose group key occurs in the delta, then inserts the delta's rows. The subgraph does not have to know what the replica holds. This applies equally to Salesforce child objects read through a parent.

2. **Several replicas from one extraction (now D45).** *Invoices* and *Invoice lines* come from the same API calls. As two independent replicas they call the API twice, and they are refreshed at different moments, so a line can refer to an invoice version the other replica does not hold yet. A replica subgraph with several outputs, feeding a group of replicas that are swapped together, solves both ([§8.13](#813-replica-groups-d45)).

3. **Limits per source, not only per store (added to the operational rules).** An API with a small quota per connection must be protected from the store's own parallelism: two replicas of the same library must not refresh at once just because `datastore.replica.maxConcurrentRefreshes` allows it. The capability's `defaults` may give **`maxConcurrentRefreshes`** for the library, and the instance's `minOnDemandInterval` already limits manual refreshes. A subgraph that is told to slow down (HTTP 429) waits and continues; the refresh fails only when its timeout is reached.

4. **Reports are FULL only, and multiply.** Endpoints such as a profit and loss report take a date range and return a computed result with no change timestamp. Each parameter combination is its own FULL replica. That is correct but can produce many small replicas, so the licence limit `maxDataStoreReplicas` (D25) and `dropIfUnusedFor` matter more for such a library than for Salesforce.

**Conclusion.** The concept holds: the two-layer split, the paired subgraph with opaque state, the freshness contract and the required reconcile all fit Xero without change, and D40's move of change detection into the subgraph is what makes it fit. The check found one gap in the delta contract (`groupKey`, now added), one missing limit (per library), and one extension, replica groups, which the product owner decided to support (D45).

**Reference library and testing (decided 1 December 2026).** The reference library of P3 is built for Xero, not for Salesforce, because no Salesforce organisation is available for testing. It offers:

- *Contacts*: one replica, with a delta by `If-Modified-Since` and an overlap
- *Invoices* and *Invoice lines*: a replica group fed by one subgraph (D45), the lines with `delta.groupKey = InvoiceID`
- one report as a FULL-only replica

Two parts of the design have no counterpart in Xero and are tested with the test connector of P3 only: the deletes port and `maxGap`. The Salesforce passages of this chapter stay as worked examples of the design; nothing in the phases depends on a Salesforce connection. Tests against Xero use a demo company and are kept few, because every call counts against the API's daily quota.

## 8.13 Replica groups (D45)

**D45 (Q29, decided 1 December 2026: supported; the design below is proposed). One run of a replica subgraph can feed several replicas.** When a source returns two or more entities from one read, and each entity is its own replica, they are refreshed by one run and become visible together. Xero invoices with their lines are the example ([§8.12](#812-check-against-a-second-source-xero)). An order with its items and payments, or a Salesforce parent queried with its children, is the same case.

**Capability.** Connectors of one library that share an extraction name the same `refreshJob` and say which of its output ports are theirs:

```json
{ "path": "graph/subgraph/XeroInvoices.sgrf",
  "replica": { "refreshJob": "graph/subgraph/XeroInvoicesReplica.sgrf",
               "ports": { "records": 0, "deletes": 1 },
               "delta": { "key": ["InvoiceID"] } } },
{ "path": "graph/subgraph/XeroInvoiceLines.sgrf",
  "replica": { "refreshJob": "graph/subgraph/XeroInvoicesReplica.sgrf",
               "ports": { "records": 2 },
               "delta": { "key": ["LineItemID"], "groupKey": ["InvoiceID"] } } }
```

- Connectors that name the same `refreshJob` form a **group**. Without `ports`, a connector is alone on ports 0 and 1, as in D40.
- The members must declare the same identity parameters, because one run serves all of them with one set of values. `library.json` is refused at installation if they differ.
- `REPLICA_MODE`, `REPLICA_STATE`, `replicaResult` and `replicaState` exist once per group. The subgraph answers `FULL` or `DELTA` for all its outputs together.

**Instances.** Each member is still a replica of its own, with its own dataset name, description, readers, retention and Wrangler matching. What the members share is everything about *when and how* data arrives:

| Per group | Per member |
|---|---|
| Schedule, window, `fullReconcile`, `apply`, refresh principal | Dataset name, description (D43), ACL and row policy |
| `REPLICA_STATE`, `asOf`, state (`FRESH`, `STALE`, …), refresh history | `delta.key`, `delta.groupKey`, validation (`maxShrink`) |
| Freshness target and `hardExpiry` | `substitution` (D37), snapshot retention count, usage figures |

- An admin chooses which members to materialise. The output of a member without an instance is discarded by the wrapper graph.
- Adding a member later makes the group's next refresh a FULL one, since the new member has no data to apply a delta to.
- A request from Wrangler for one member (D16) shows the admin the whole group, with the other members offered as options.

**Refresh.** The wrapper graph connects every materialised member's ports to its own staged tables and runs the subgraph once.

1. Each member's result is validated on its own.
2. If every member passes, all pointers are swapped **in one catalog transaction**. With `IN_PLACE`, all merges run in one database transaction.
3. If one member fails, nothing is swapped for any member, the old `REPLICA_STATE` is kept and the group is `REFRESH_FAILED`.

Readers therefore never see lines of an invoice version that the invoice replica does not hold.

**Reading.** A group has one snapshot number across its members.

- A tree that pins one member pins the same snapshot of the others at that moment (D32), so a job that reads invoices first and lines ten minutes later gets matching data, even if a refresh ran in between.
- Retention keeps or drops the members' tables of one snapshot together, and *Roll back* in the Replicas page moves the whole group.
- `StoreQuery` joins members like any other datasets. Inside one statement they are always from the same snapshot.

**Management.** The Replicas page ([§8.10](#810-management-in-the-server-console-d41)) shows a group as one row that expands to its members. *Refresh now*, *Pause*, *Purge data* and *Roll back* act on the group. Rows, size, readers and *Used by* are shown per member.

**Limits of the first release.** A group lives inside one library and one `refreshJob`. A `JOB` replica can be a group, with the ports given in the instance. A `DATABASE` replica cannot: each table or query is refreshed by itself ([§8.11](#811-database-replicas-d44)).

---

← [7. Run-scoped namespaces](07-run-namespaces.md) · [Index](README.md) · [9. Wrangler integration](09-wrangler.md) →
