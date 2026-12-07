# Data Store: open items register

Compiled 6 December 2026, with the build at P3.6 (database replicas; gate pending). Deviations 67 to 76 were added later the same day; P3.7 (replica security) and P3.7b passed their gate. Updated 7 December 2026 with the P3.8 result (REST for replicas), deviation 77, the P3.9 result (the Replicas page and its Create form), the P3.10 result (the Xero library) with deviations 79 and 80, the decisions for the P3 gate, the P3 gate result and its acceptance, and the decisions and first results of P7 (D64, D65, P7.1a, P7.1b), and the points for a lighter test suite (C27). A working file for one pass with the product owner. It is not part of the specification.

**Sources.** The deviation log of the build (entries 1 to 65 read in full, 67 to 76 added on 6 December), the gate reports of P0, P1 and P2, the specification (§12 decisions, §13 questions, §14.16 *To settle*), and points raised in status reports that are written down nowhere else. `dev 42.2` means point 2 of deviation 42. `gate P2` means the P2 gate report.

**What is not here.** Decisions already taken and built. Defects of the existing product that were found on the way and do not belong to the Data Store; they are tracked in Jira.

**How to read the lists.**

| List | Holds | What the pass does with it |
|---|---|---|
| A | Decisions waiting for the product owner | Decide |
| B | Behaviour accepted as built that may deserve a second look | Keep, change, or document for customers |
| C | Work put off on purpose | Confirm the phase, or drop |
| D | What has not been tested | Plan the test, or accept the gap |
| E | Changes the specification still needs | Write them |
| F | Points whose state the sources did not make clear, with the build's answers of 6 December | Nothing; kept as a record |

---

## A. Decisions waiting

### A.1 Across the whole work

| # | Decision | Source | Needed before |
|---|---|---|---|
| A1 | D30 to D49 are still *proposed* in §12, although most are built. Confirm them as *decided*, one by one or together. D41 (the Replicas page) was decided on 6 December 2026. The same holds for the answers to Q8, Q13 and Q23 in §13. | §12, §13, §14.1 | Release |
| A2 | The deviations whose status is still "open" and which only ask for acceptance of what was built: 1 to 7, 9 to 19, 21, 23, 24, 30 to 33, 37, 38, 41, 42, 47 to 49. Those with a real choice are listed singly below. | dev log | Gate P3 |
| A3 | **Closed 6 December 2026.** After P3 come P7, then P8 if asked for, then P4 and P5; P6 at any point after P3 when asked for. Written into §11 and §14.1. | §14.16 item 2 | — |
| A4 | The lowest Oracle version the store supports. Testing so far is on one recent free edition only. | §14.16 item 3 | Oracle declared supported |
| A5 | SQL Server: it now runs live in the test suites but is outside the gates (D60). Does it join the gates, and is it shipped as supported or as not verified? | §14.16 item 5, dev 61 to 63 | SQL Server declared supported |
| A6 | Priority of the platform ticket CLO-38063 (archivator and run records). | dev 36.1 | Release |
| A25 | A replica group marked `INCOMPATIBLE` is served again from its old snapshot as soon as its rebuild starts, because the group then becomes `REFRESHING`. §8.3 says an `INCOMPATIBLE` replica is not served. This holds for every reason: changed schema, changed library configuration, uninstalled library. It has been so since P3.2. The build's check of the code found two more ways for such data to become readable: a rebuild that fails before its schema check leaves the group `REFRESH_FAILED`, which serves the old snapshot, and a rollback ignores `INCOMPATIBLE` when the schema is unchanged. **Decided 6 December 2026** (product owner), to be built as P3.7b: every snapshot that exists when the group is marked is itself marked as not valid, with the reason; only the commit of a new snapshot gives the group a valid one. Reads and rollbacks refuse a marked snapshot and give the stored reason. `REFRESH_AND_WAIT` requests the rebuild and waits; `USE_WITH_WARNING` does not fall back to a marked snapshot. Job trees that pinned a snapshot before it was marked finish on it; only new pins are refused. One catalog patch, `0016`. **Closed 6 December 2026:** built in P3.7b and passed at its gate (D24); a DELTA refresh also never builds on a marked snapshot. One leftover is open, see C19. | dev 73, reports 6 Dec | — |
| A26 | Two first replica definitions on an empty catalog can both pass the licence limit `maxDataStoreReplicas`, as there is no group row to lock yet. **Decided 6 December 2026** (product owner), part of P3.7b: every definition locks one fixed catalog row, not only the first. **Closed 6 December 2026:** built in P3.7b. | dev 73, reports 6 Dec | — |
| A28 | **Decided 7 December 2026** (product owner): the scope of the P3 gate. It runs on PostgreSQL only, without Oracle, and the obfuscated WAR is neither built nor tested. This is an exception for this gate; §14.6 still asks for both. The four further points of the gate plan stand as the build recommended, by its plan and reports: no load benchmark, as the write path changed only for SQL Server since the last one; deviation 67 fixed before the gate (C18); MySQL and MariaDB carried as not verified (D22); the two-node cluster run on PostgreSQL included (D7). The gate started with the merge of `master` (255 commits) into the branch. What the gate therefore does not verify is listed in D29. | plan of the P3 gate, 7 Dec | — |
| A29 | **Decided 7 December 2026** (product owner), D64: the Console does not browse whole datasets. The *Data* tab of a dataset shows its first 1,000 rows, sorted and filtered in the browser, with the count from the catalog, and a query box that runs a `SELECT` and shows the first 1,000 rows of the result. The grid paged, sorted and filtered on the Server is dropped from P7.3. Decided with it: the row limit is fixed at 1,000; the replacement gate criterion; P7.1 is built in three parts; the JSF *Data* tab is removed in P7.6 with no time in which both exist. The specification holds all of this (§10.6, §11, §14.14). | product owner, 7 Dec | — |
| A30 | **Decided 7 December 2026** (product owner), D65: *release now* answers at once and the tables are dropped in the background. Built, by the build's report: the release marks the namespace `RELEASING`, writes the audit record, deletes the pins and answers, with the new hint `DROPPED_WHEN_WRITERS_STOP` in the route's answer; the JSF tab shows a matching message. The tables are dropped on the Server's existing thread pool. The release that a replica refresh uses still waits. Test state in D30. | product owner, 7 Dec; §7.6 | — |
| A31 | **Decided 7 December 2026** (product owner): the route falls back to the tree record. A run whose run record has been purged while its data is kept answered `404` on the new route to a user who is not a Data Store admin, because the read check was the one of the execution detail. §7.3 lets such a user read the data through the sandbox recorded with the tree, and the route will check that when the run record is gone. To be built in P7.1b with an integration test (purge the run record, then read as a user with read permission on the sandbox); it matters first in P7.2, where the catalog browser lists runs with kept data. Built in P7.1b, by the build's report; a run that exists but that the caller cannot see still answers `404`. Test state in D31. | report 7 Dec (P7.1a); product owner, 7 Dec | P7.2 |
| A32 | **Decided 7 December 2026** (product owner), three points of P7.1b, each with a condition. **Quota:** no quota action in the Console for now, because no service sets a quota on an existing namespace (C26). **Last write:** the catalog gets a column for the time of a dataset's last write, set when a write completes, with a patch on all three databases; the update is skipped when the stored time is recent, so that frequent small writes do not queue behind one catalog row. **Rows in the dataset list:** the database's estimate, shown as "about 2.4M" and marked as an estimate, in place of an exact count per dataset on every call; a table without statistics shows "unknown" or is counted exactly when small; the exact count stays in the header of the 1,000-row view. Built, by the build's report. The last-write time is a new column added by a patch of the store database on all three databases; existing datasets start with no value. It is set inside transactions that already exist: when a lease is released after a write, in the update that switches a dataset to a new table, and on truncate. It is skipped when the stored time is less than a minute old. For a job's own writes it is recorded right after the job commits, not in the job's transaction, because the worker account cannot reach the catalog. The row estimate is read in one query per page; a table without statistics is counted exactly up to 10 MiB and shows "unknown" above that; a dataset with a row policy shows no count, because a total would include rows the viewer cannot see. Test state in D31. | product owner, 7 Dec | P7.2 |
| A24 | **Closed 6 December 2026.** The P0 gate had no recorded acceptance in its report. The product owner confirmed the date, 2 December 2026; the build adds the acceptance line to the report. | F10 | — |

### A.2 Configuration and operation

| # | Decision | Source |
|---|---|---|
| A7 | The worker pool always needs `datastore.jdbc.url` and `datastore.jdbc.driverClassName`, also when `datastore.datasource.type` is `JNDI` or `datamanager`. Say so in §5.7, or derive the URL for `datamanager`. | dev 6 |
| A8 | Pool defaults: `datastore.worker.pool.maxSize` 10, owner pool fixed at 20 connections. | dev 7 |
| A9 | Where the module's orientation file for agents lives: `.ai/modules/datastore.md` as the plan says, or under `.claude/rules/` as the product repository does. | dev 1 |
| A10 | `datastore.run.schema` on Oracle: refuse the key at start, or document the `ANY` privileges it needs. A start check for the key on every database. | dev 54.4, §14.16 item 9 |
| A11 | Configuration export carries shared namespaces, grants and links only with "export all". Accept, or add a Console checkbox and a REST include value in P7. | dev 17.1 |

### A.3 Security and access

| # | Decision | Source |
|---|---|---|
| A12 | The ACL rules chosen during the build: `data_store_use` for every call, derived `MANAGE` for the sandbox owner, drop namespace needs `ADMIN`, the narrowing rule and the user attributes usable in a row policy. | dev 16 |
| A13 | A replica refresh passes secure parameter values to the child run in clear unless the library subgraph declares the parameter secure. Encrypt them for the child run always? | dev 56.2 |
| A14 | May an API token `REPLACE` a dataset through an upload? Today it cannot: D34 caps tokens at `WRITE`, and `REPLACE` needs `MANAGE`. | dev 48.2 |
| A15 | A database replica is not marked `INCOMPATIBLE` when only a password or another secure value of its connection changed. Accept, or include secure values in the fingerprint. The fingerprint of a library's configuration, built in P3.7, does include secure values, as keyed hashes; the two now differ. | dev 65.6, dev 69 |
| A27 | Rules added in P3.7 that the plan did not name. Only a Data Store admin may make another user the account a replica group refreshes as; otherwise a holder of `MANAGE` could run refreshes as any user. Adding a member needs `MANAGE` on every existing member, not only on the target namespace. The creator of a `REPLICA` namespace gets an explicit `ADMIN` grant, as for other namespaces. Confirm. | dev 70 to 72 |

### A.4 SQL, REST and components

| # | Decision | Source |
|---|---|---|
| A16 | A `SELECT` over `datastore.query.maxRows` is refused, not cut. The list of refused constructs (`NATURAL JOIN`, `WITH RECURSIVE`, and others per database). | dev 21.1 |
| A17 | Length functions: add `LEN` to the SQL Server function list, as `LENGTH` was added for Oracle. `CHAR_LENGTH` is on the PostgreSQL list only and is refused on Oracle; translate it, or leave `LENGTH` as the Oracle spelling. | dev 61.1, dev 40.1, F6 |
| A18 | REST choices made during the build: `404` against `403`, refusal of an unindexed sort above 10,000 rows, the extra error codes, every call audited. | dev 23.1 |
| A19 | Filter spellings: `… IGNORE CASE` in the text form, `{"attribute": "user.name"}` in JSON, the key appended to every sort. | dev 18.1 |
| A20 | REST creation of scratch namespaces (the OpenAPI model has no `kind` or `ttl`). To be decided in P7. | dev 41.2 |
| A21 | At most 4 chunk writes of upload sessions run at once per node; more are answered `409`. | dev 49.1 |
| A22 | A namespace with a rows or bytes quota forces every write through the core, without a lease. Pass the pending row count at commit later, so that leased writes can be checked exactly? It changes the contract between Server and worker. | dev 42.2 |
| A23 | A data service tree is recognised the way the job queue does it, and a run dataset's metadata refusal at check time is a warning, not an error. | dev 31.1 |

---

## B. Accepted as built, worth a second look

These work as described. Each was accepted or simply recorded. The pass decides whether one becomes work, a documented limit, or nothing.

### B.1 Could surprise a user

| # | Behaviour | Source |
|---|---|---|
| B1 | Removing a replica group member while a job tree has it pinned: the tree's next read fails with the generic "does not exist". The plan said the tree keeps reading. | dev 64.3 |
| B2 | Every store call is refused in a local run (Designer, local execution). | dev 49 |
| B3 | Shared namespaces cannot be created from a graph. | dev 20.2 |
| B4 | `REFRESH_AND_WAIT` works in jobs only. Outside a job it is refused, and as a group default it acts as `USE_WITH_WARNING` there. | dev 59.5 |
| B5 | Rollback of a replica is refused for `IN_PLACE`, for a refreshing or unloaded group, and when the schema changed. | dev 59.8, dev 64 |
| B6 | A replica loaded before delta refresh existed has no key; its `DELTA` is refused until it is purged. Loads with duplicate keys fail. | dev 60.4 |
| B7 | Database replicas: a NULL in a `delta.key` field at the source fails the refresh. Rows whose change column is NULL arrive only with a full refresh. Deletes are removed only by `fullReconcile`. | dev 65.8 |
| B45 | Database replicas: a delta by a date or timestamp change column works only where the store knows how the source database handles timestamps: PostgreSQL, Oracle and SQL Server, and MySQL and MariaDB (built, not yet run against a real server, see D22). On any other source (Snowflake, SAP HANA, DB2 and the rest) such a change column is refused at definition. Integer change columns and full refresh work on every source. An opt-in per replica, `delta.changeColumnType=WALL_CLOCK`, by which the admin declares that the column holds wall-clock values, is built in P3.6; zone-aware and session-dependent types stay refused even with it. See B46 for its overlap rule. | reports 6 Dec, dev 65 |
| B46 | Database replicas: with `delta.changeColumnType=WALL_CLOCK` the store requires `delta.overlap` of at least one hour (`PT1H`), so every refresh reads the last hour of changes again and merges them by key. The reason: the Server reads the highest change-column value through its web-service JDBC layer, which reads timestamps in the time zone of the JVM holding the connection. A value inside the hour that the spring clock change skips in that zone comes back one hour late; the overlap covers exactly that. A Server running in UTC has no such hour. The value is cut downwards to milliseconds. The alternatives, a zone-free read in the web-service JDBC layer or a read through JDBC escape functions, were not taken (product owner, 6 December 2026). | reports 6 Dec, dev 65 |
| B8 | Database replicas: a change of string length or nullability at the source is not seen as a changed result set. Recovery from `INCOMPATIBLE` is purge, then refresh. | dev 65.7 |
| B9 | A library upgrade marks a replica group `INCOMPATIBLE` only at its next refresh, not at once. | dev 58.3 |
| B47 | Default readers of a connector replica: grants only add access. A dataset grant cannot take `READ` away from a user who may run the connector (member of an execute group, with execute on the library's sandbox); read groups of the connector give nothing. Since P3.7b such a reader also finds the replica's namespace and sees it in listings, for visibility only: each dataset in it is still checked by itself, and the reader has no level on the namespace. The P3.7 gate found the gap, as REST answered "namespace not found". | dev 68 |
| B49 | A database replica on a JNDI connection and a `JOB` replica have no default readers: only admins and users with an explicit grant read them. Decided 6 December 2026 and written into §8.8; it is what P3.7 built. The Replicas page is to mark such a replica for an admin. | report 6 Dec (P3.7), §8.8 |
| B50 | The Replicas page does not fully meet the page rules of §10.9 in five places, by the build's report. A reader's run is shown as plain text, not a link, because the page cannot tell whether the reader may open the execution history. Retention and drop-if-unused show "Server default", because the Server does not send the values that apply. The hover text of a long name or source appears above a set length, not when the text is really cut. The "Stale or expired" filter does not list a replica that is not served, because the Server does the filtering. The history and snapshots tabs have no no-access state of their own; a replica the user cannot read never reaches them. Accept, or name the ones to fix. | report 7 Dec (P3.9), §10.9 |
| B51 | The row-policy flag of the records answer (`policyFiltered`) is set whenever the dataset has a row policy, whether or not the policy removed a row for this reader. The banner of the preview therefore means "a policy applies", not "rows were hidden". The query route and the read of one record by key do not carry the flag. | dev 78 |
| B52 | The Server serves the script of the `data-store` web app under the same name until the Server version changes. After a redeploy of the same version a browser can keep showing the old page until a hard reload. It matters during development and for a patched build with an unchanged version. **Closed 7 December 2026:** fixed at the product owner's request. The address of every script and stylesheet of the Console now also carries the file's time of last change, so a rebuilt file is fetched on a normal load and an unchanged one stays cached. The change is in the Console's shared code and holds for all its pages, not only the store's; checked on the test Server, by the build's report. | reports 7 Dec (P3.9) |
| B53 | Two edge cases of the immediate release (A30), by the build's report. A member that passed the namespace check just before the release, and has not opened its lease yet, was to be refused with a message less clear than the usual "released" one; the product owner asked on 7 December 2026 for the same plain message, with a test. Reproducing it showed a defect: while the namespace was `RELEASING` and the drop had not started, such a member was not refused at all and got a write lease on the released namespace, failing only later with "dataset does not exist". Fixed in P7.1a, by the build's report: opening a write, read or query lease checks the tree record and refuses when the run namespace is no longer open, and the message says that a Data Store admin released it by force and when. Left as it is: a member that already holds its lease keeps it, and the drop waits for it. The same race for a Dataset SQL `INSERT` was a second gap, since such statements took a path of their own that skipped the check: an `INSERT` prepared before the release and run after it still wrote its rows. Fixed too, with a test of three cases (out of `run.*`, into `run.*`, and `INSERT … VALUES`). With several datasets held by writers, the background drop waits up to the lock timeout for each, so it can take longer than one timeout; the sweeper may finish the release first, which does no harm. | report 7 Dec |
| B48 | A connector that works with the caller's own credentials is refused as a replica source only when its `library.json` says `replicable: false`. The Server cannot tell a per-user OAuth2 connection apart, so a connector without the flag is not caught. | report 6 Dec (P3.7, decision C) |
| B10 | The replica refresh window uses the Server's time zone. | dev 57.4 |
| B11 | An expired scratch namespace cannot be created again by its creator until maintenance has dropped it. | dev 41.3 |
| B12 | In the `KEPT` state, *Extend retention* extends only the kept temporary data, not the retention of `RETAINED` datasets that follows. | dev 47.5 |
| B13 | `TIME`, `SMALLINT` and `TINYINT` results of dataset SQL are refused. | dev 8.2 |
| B14 | With the store switched off, the permission branch `data_store_*` and the maintenance task type are still shown. A malformed REST body answers `400`, not `503`. | dev 17.2, 24.3, 25.2 |
| B15 | An unknown value of the job's keep switch counts as `NEVER`; the warning goes to the Server log, not the job log. | dev 37.4 |

### B.2 Differences between the databases

| # | Behaviour | Source |
|---|---|---|
| B16 | SQL Server: a string field in a key or index is `NVARCHAR(450)`. Longer values are refused. A key of several string fields is limited to 850 characters together. Removing the key leaves the column bounded. | dev 62 |
| B17 | SQL Server: "a" and "a " (trailing space) are the same key. PostgreSQL and Oracle keep them apart. | dev 63.1 |
| B18 | SQL Server: the store does not start unless snapshot isolation or read committed snapshot is on for its database. Checked at start only. | dev 63.4 |
| B19 | Sorting is by code point on SQL Server and Oracle, and by the database collation on PostgreSQL. | dev 63.3 |
| B20 | The SQL function lists differ. SQL Server has only `CONCAT` and `LOG10` beyond the portable set and cannot parse `DATEADD`, `DATEDIFF`, `DATEPART`. Oracle has no `LEFT`, `RIGHT`, `REPEAT`, `SPLIT_PART`, `LOG10`. | dev 21.2, 40.2 |
| B21 | Oracle: an `INSERT` that meets another transaction's uncommitted key waits without a bound. See C2. | dev 43.1 |
| B22 | Row-lock waits on keyed writes are bounded by `datastore.query.timeout` on PostgreSQL and by `datastore.lockTimeout` on Oracle. | dev 43.3 |
| B23 | Oracle: a run schema of another user counts 0 towards the licence size and the kept-bytes budget. LOBs are not counted in the kept-bytes budget. | dev 35, 37.3, 39.2 |
| B24 | Oracle bulk load is a JDBC batch, not direct path. | dev 19.3, 53.2 |

### B.3 Limits of the current design

| # | Behaviour | Source |
|---|---|---|
| B44 | SQL Server: widening an indexed column that is not a string (integer to long, a decimal) fails; the database refuses the change while the index exists. | dev 22.3, F5 |
| B25 | Index changes block writers. `CREATE INDEX CONCURRENTLY` on PostgreSQL was offered and not taken. | dev 22.2 |
| B26 | Reads through REST `/records` hold no lease, so a concurrent drop or alter does not wait for them. | dev 23.2 |
| B27 | The REST rate limiter counts in memory per node, not across a cluster. | dev 23.3 |
| B28 | An API token never reaches `MANAGE`: it cannot create namespaces or datasets. A key in a URL cannot contain `/`. | dev 23.4 |
| B29 | Upload sessions: no quota applies, chunk retries are not idempotent, and a session left `COMMITTING` by a crashed node is dropped only after `datastore.rest.uploadTtl`. | dev 48.3 to 48.5, 49.2 |
| B30 | Publish into a shared namespace is not checked against quotas, and its copy has no statement timeout. | dev 42.4, 38.2 |
| B31 | Row counts in the *Data* tab and for a rows quota are an exact `COUNT(*)`, which can be slow on large tables. `row_count_estimate` is not maintained. | dev 42.3, 47.4, 24.4 |
| B32 | Retention deletes rows in no order and does not update the row estimate. | dev 24.4 |
| B33 | After a worker or node crash a tree's tables are released after about 90 seconds (three heartbeats plus a sweep). No target was set. | dev 34.4, gate P2 |
| B34 | Force release of a run namespace, extending its retention and publish after the run have no REST route; the JSF *Data* tab calls the service methods. The routes come with P7.1 (see C9). | dev 34.5, 38.3, §14.14 |
| B35 | The store part of a configuration import is applied last and is not rolled back if the Server's transaction fails later. A replica schedule is skipped on import when the target has no such group. | dev 17.3, 57.3 |
| B36 | A replica group with secure parameters gets a new identity when the master password changes. Without a master password a secure parameter is refused. | dev 55.5 |
| B37 | Purge of a replica group drops members one by one. A purged group that still has a schedule is loaded again by it. | dev 59.7 |
| B38 | `byte_count` of a replica snapshot is not computed. | dev 56.3 |
| B39 | Tables created while the tablespace fallback was active stay in default storage. The catalog does not record a table's tablespace. On SQL Server the start check only verifies that the filegroup exists. | dev 54.2, 54.3 |
| B40 | Field string length is stored in the schema but sets the column type only for SQL Server key and index fields. | dev 13.2, 62 |
| B41 | `allowSchemaUpgrade` adds nullable fields only; D49 also allows fields with a default. | dev 19.2 |
| B42 | The storage limit is checked at write start and before each commit, not for `DELETE`. | dev 19.4 |
| B43 | The cause of a namespace left `KEPT` after a failed refresh was never proven. A recovery step now releases it. | dev 60.5 |

---

## C. Put off on purpose

| # | Work | Planned for | Source |
|---|---|---|---|
| C1 | Guard against overlapping maintenance runs (D61). Marked in the code. | Before release | dev 50, §14.16 item 6 |
| C2 | A bound for the Oracle `INSERT` that waits on an uncommitted key (D57). Options: lock the table first, or a watchdog that aborts the connection. | Oracle declared supported | dev 43.1, §14.16 item 7 |
| C3 | Replica permissions, the licence count `maxDataStoreReplicas`. Built in P3.7 on 6 December; the gate passed (D23). | P3.7 | dev 55.4, 68 to 72 |
| C4 | Read access of the run user to the connection's sandbox for database replicas. "Library configuration changed" as a reason for a full refresh. Built in P3.7 on 6 December; the gate passed (D23). | P3.7 | dev 65.4, 60.3, 69 |
| C5 | REST for replicas, including the refresh history and the list of discarded ports for `JOB` groups. Built in P3.8; the gate passed (D26). One field of the refresh history stays empty (C20). | P3.8 | dev 59.2, 64.2 |
| C6 | Xero as the second connector. The demo company allows 1,000 calls a day (see E4). | P3.10, gates P3 and P4 | §14.16 item 1 |
| C7 | Resolving `${…}` in identity and projection values; how a `.wsrc` stores a `latest` reference. | P4 | dev 55.2, 55.3 |
| C8 | Rules 2 and 4 of §8.7. A catalog of delta batches, so that they are kept by age. | P5 | dev 59.4, 60.2 |
| C9 | The *Data* tab of the execution history as a Vue component in place of the JSF tab. Decided 6 December 2026: it is package P7.6, built right after the REST of P7.1 and before the other pages. The build flag `-PbranchId=master` falls away then. | P7.6 | dev 47.2, 2.2, §14.14 |
| C10 | CTL functions `storeAsOf` and `storeState` for replicas (they return null and `ACTIVE`). | No phase named | dev 59.3 |
| C11 | REST `Prefer: respond-async`. | No phase named | dev 23.5 |
| C12 | Designer: a description for the job key `datastore_keep_namespace`; the execution-properties documentation. | No phase named | dev 37.2 |
| C13 | The two store task types have no icon, and `datastore_maintenance` has no detail page. | A GUI package | dev 57.2 |
| C14 | Oracle direct-path load, `NOLOGGING` and parallel DML: only if a profile on an Enterprise database shows a gain. | No phase named | dev 53.2, 34.3 |
| C16 | Four SQL compiler items left over from P0 and never built: boolean results in the select list on Oracle and SQL Server, binary literals, `SUM` of integers overflowing on SQL Server, and the review of implicit casts that can block an index. Tracked by deviation 66. | No phase named | gate P0, F8, dev 66 |
| C17 | Own handling of timestamp change columns for further source databases whose types depend on the session's time zone, where the wall-clock opt-in (B45) is not enough. Snowflake `TIMESTAMP_LTZ` is the first candidate. | When a customer needs it | reports 6 Dec |
| C15 | The throughput benchmark script still targets the P0 graphs and needs four changes to run again. | No phase named | gate P1 |
| C18 | Hold replica refreshes back until the Server can run jobs. A schedule that fires while the Server is still starting fails its refresh and leaves an exception in the Server log; the retry recovers, so only the log is affected. Open. **Closed 7 December 2026:** fixed before the P3 gate. A refresh that fires while the Server is starting waits up to 10 minutes for the job executor before it runs its job; unit-tested, by the build's report. | No phase named | dev 67 |
| C19 | `StoreOperation WAIT_FRESH` can report a replica as fresh when its data may not be served: it checks only the `INCOMPATIBLE` state, not the mark on the snapshot, so after a failed rebuild the read that follows is refused. **Closed:** fixed before P3.8. A group whose current snapshot is marked not served, or that is `INCOMPATIBLE`, is never fresh; `WAIT_FRESH` requests the rebuild as "Refresh now" does, and a rebuild that does not commit fails the step with the stored reason. Tested on PostgreSQL, Oracle and SQL Server, by the build's report. | Before P3.8 | dev 75 |
| C20 | A member's validation result is not recorded during a refresh, so the `validation` field of the refresh history in REST is always empty. The Replicas page will show no validation result until this is built. To do: write the result (shrink check, schema hash, counts) when the refresh validates a member. Open. | No phase named | dev 77 |
| C21 | The `data-store` web app is not in the published web-apps bundle. The test WAR gets the app added after the build, without a change to `build.gradle`, because the Gradle step that copies locally built web apps would remove the others. A release build needs the app in the bundle. Open. | Before release | report 7 Dec (P3.9) |
| C22 | Found in passing and not touched: an existing URL mapping of the Data Sets page points to a file name that does not exist. Outside the store; to be reported to the owners of that page. | No phase named | report 7 Dec (P3.9) |
| C23 | A library cannot suggest a schedule for the full refresh of new replicas: the defaults of a capability know the freshness target, the hard expiry, the schedule and the number of refreshes at a time, and ignore any other key without a warning. The Xero library gives its suggestion (weekly) as text for the administrator. To do: add the full-refresh schedule to the defaults, taken over when a replica is created. Open. | No phase named | dev 79 |
| C24 | Nothing in the product drops a namespace yet: no REST, SOAP or MCP route and no Console action; the service method has no caller. When the route is added (the Console's namespace actions of P7), a namespace that still has replicas must be refused with `409` and a message in plain words, and a test must check it. The service refuses already, and the store's REST layer maps that refusal to `409`. | P7 | dev 80 |
| C25 | The sandbox file listing of the Server REST API (CLO-38128) is on a branch of its own from `master`, pushed, without the Replicas page picker; the pull request is not open yet. Its contract text differs slightly from the one on the Data Store branch (the example no longer names the Data Store), so a later merge of the two can conflict in the OpenAPI file. The integration test of the route was not run on that branch. | With the next merge of `master` | report 7 Dec |
| C26 | Setting a quota on an existing namespace from the Console (§10.6 lists it among the namespace actions). No service method does it; a quota is set only when a scratch namespace or a run's tree is created. Put off by decision (A32); deviation 81. | No phase named | dev 81, A32 |
| C27 | The integration tests of the store are heavier than they need to be. The P3 gate ran 130 tests in 38 classes in 40 minutes on PostgreSQL, about 27 of them in the replica classes, and started hundreds of runs on the Server: each replica refresh is two runs, and many tests install the test library and define a replica of their own. Four points were passed to the build on 7 December 2026, at the product owner's request: install the test library once per class where a test needs no version of its own; remove or merge two likely overlaps (the limit of one refresh at a time is tested in the library test, the scheduling test and the cluster test; the first replica refresh test of P3.2a looks covered by the library test); run only the classes a package touches and the full suite at the phase gate, with the Data Manager tests at phase gates only; mark the slow timer tests so that a package run can leave them out. No criterion of §11 may lose its test. The overlaps come from names, counts and timings, not from reading each test, and the build is to confirm them. Its answer is to come. | Before the P7 gate (suggested) | review 7 Dec |

---

## D. Not tested

### D.1 Current phase

| # | Gap | Source |
|---|---|---|
| D1 | **Closed.** P3.6 gate on the plain WAR, PostgreSQL and Oracle: passed, by the build's report; its tests are part of the replica gate that has passed since (D23, D24, D26). | dev 65.1 |
| D2 | Database replica whose connection file holds `${…}` references. | report 6 Dec |
| D3 | Column lookup on the Server for a database replica: covered only by the gate test of D1, which passed. | report 6 Dec |
| D4 | A database replica on the obfuscated WAR. Column types are found by reflection, so obfuscation can break it. Not part of the P3 gate by decision (A28); stays open. | dev 65.2 |
| D5 | The delta bound with Server and worker in different time zones: built on 6 December and tested on PostgreSQL, Oracle and SQL Server as sources. The replica gate has passed on later commits (D24, D26). | dev 65.5 |
| D25 | **Closed 6 December 2026.** An Oracle test run was stopped part-way during P3.7b and was suspected of leaving test tables in the Oracle test database. A check showed it left none. One older leftover, a complete test catalog of 17 tables from 4 December, was dropped with the product owner's consent. | dev 76 |
| D22 | MySQL and MariaDB as sources of a database replica with a date or timestamp change column: unit-tested only, no such server was available. Not verified: that the driver accepts the bound as written, that the highest value reads back correctly, and how the driver reads the columns of a query source (with default settings it may run the whole query to do so). MariaDB's own driver is not bundled. Carried through the P3 gate as not verified (A28). | report 6 Dec |
| D21 | The wall-clock opt-in for timestamp change columns (B45) can be tested only by forcing its path against PostgreSQL. No Snowflake, SAP HANA or DB2 source is available for testing, and it is not known which of their drivers accept the JDBC timestamp escape the bound is written with. | reports 6 Dec |
| D6 | The replica gate tests were not run again after the rollback refusal was added in P3.5; the live suites cover it. | report 6 Dec |
| D7 | The P3 work on a cluster. The last cluster runs were at the P2 gate; every P3 run used a single node, and no cluster test covers replicas. **Closed 7 December 2026** for PostgreSQL: the P3 gate ran a two-node cluster with a new cluster test for replica schedules, and it passed (D29). The cluster on Oracle was not run at this gate. | F12 |
| D31 | P7.1b, by the build's report: the catalog routes for P7.2 (namespace and dataset lists with search, dataset and namespace actions, the leases a truncate or drop would wait for, schema versions and the `.fmt` download), the cut result of `/query` (`maxRows`, `readOnly`, `truncated`) and the fallback for purged run records (A31). The new and changed test classes pass, with 5 live tests. **Not yet run on the rig.** The full store run first had 2 failures in the Spring wiring test, caused by P7.1a: the background release needs the Server's thread pool, which that test's context did not define. Fixed in the test only; the product code is unchanged. On the combined branch (P7.1b, the two refusal fixes of B53 and this test fix) the store tests and the REST tests of the Data Store then had no failure: 90 classes and 734 tests, 233 of them live on PostgreSQL, with one tablespace test skipped for a reason the log does not give. The query box's path runs outside a job tree, so the "released" refusal of B53 does not apply to it. The three points of A32 are built on top: their new live tests pass (last write 3 of 3, catalog browser 6 of 6); a broad store run on PostgreSQL had 765 tests with 5 failures, two of them the wiring test already fixed and three in tests the change itself broke, which were corrected and pass on re-run (41 of 41). **Not checked live:** the Oracle and SQL Server parts of the patch, of the estimate query and of the skipped update; only tests that compare the generated SQL text cover them. To come: the run on the rig of P7.1a and P7.1b together with the new REST gate test of the catalog browser, the upgrade of the store database to the new patch, and both Selenium tests of the pages; that run was in progress when this was written. | report 7 Dec |
| D30 | P7.1a, the REST routes for a root run's namespace, on PostgreSQL, by the build's report. First run on the rig: 20 of 21 tests passed, among them the existing run namespace and publish tests and the Selenium test of the *Data* tab. The failing one released a namespace while a member was writing; the request stayed open for two minutes, because the release waited for the writer. The release was then changed by decision (A30): 150 unit and live tests passed after the change, none failed. New live tests show that a write in progress commits or rolls back as a whole before its table is dropped, and that the sweeper finishes a namespace left in `RELEASING` after the lock timeout. The REST test now expects the release to answer within 10 s, a second release to answer `409`, and the state to reach `RELEASED` once the writer stops. The follow-up for the late member of B53 is built: its new live test fails on the old code and passes now, and 194 tree, lease and read tests of the store passed on PostgreSQL. The `INSERT` gap of B53 is fixed with its test; the full run then had 227 tests with one failure in the new test's own set-up, and after that was corrected only its class was re-run (11 of 11). **To come:** the run on the rig after the release change, together with P7.1b (D31). Not run: Oracle and SQL Server. | reports 7 Dec |
| D29 | **Closed 7 December 2026.** The P3 gate passed and the product owner accepted it, by the build's report. PostgreSQL 18.6 only (A28). Single node with the store on: 130 tests, 4 skipped, none failed, including the live Xero test and the sandbox file listing test. Store switched off: 3 of 3. Selenium on headless Firefox: the Replicas page 5 of 5 and the *Data* tab of the execution history 2 of 2; that test was written at P2 and ran now for the first time at a gate. Two-node cluster: the cluster tests of P1 and P2 and the failover test passed (the work of a killed node was released 89 s later), and the new test for replica schedules passed: each firing ran one refresh, on one node, with no overlap. Unit and frontend tests: no failure that `master` does not also have. One test was fixed during the gate (it compared a fixed timestamp with the real clock); no product defect was found. Every error line of the logs was accounted for, by the report; about 109 of them are an existing ERROR line of the Server about a library sandbox not found. **Not verified, and still open:** Oracle at the final commit, also for the cluster and the Xero tests; the obfuscated WAR, also with a database replica (D4); live SQL Server (D15); MySQL and MariaDB as sources (D22); the load benchmark; the web app in the release bundle (C21). Carried open: deviations 22, 40, 50 (C1), 66, 77 and 79. | P3 gate report, 7 Dec |
| D28 | **Closed 7 December 2026.** P3.10, the reference Xero library (contacts by delta with an overlap of 15 minutes, invoices and invoice lines as a group, Profit and Loss as a full-only replica), by the build's report. Unit tests passed 10 of 10. Tests against a local stand-in for Xero passed 3 of 3 on a Server with PostgreSQL. The live test against the Xero demo company passed on the third run, with 14 of the 1,000 daily calls: the full loads, the overlap, a removed invoice line leaving the replica, a voided invoice shown as voided. The first two live runs failed on the cleanup of the test, not on the library; the first met a `500` that came from the test's own script (C24). The test connects with its own Xero application that needs no browser consent, and with write access to invoices; the library itself asks for read access only. One voided test invoice stays in the demo company until its regular reset. Not run: the Xero tests on a Server with Oracle or SQL Server. | reports 7 Dec, dev 80 |
| D27 | **Closed 7 December 2026.** P3.9, the Replicas page with the preview, and P3.9b, the Create form, under one gate on the plain WAR, by the build's report; the product owner accepted the gate. The replica integration tests passed 43 of 43 on PostgreSQL and on Oracle, and the REST gate test 4 of 4. The Selenium test of the page passed 5 of 5 on PostgreSQL only, as decided: admin, reader, a user who may read nothing, Create, and the fit at 1280 px. Frontend unit tests passed. The gate found a real fault with the layout rule: the overview table did not fit at 1280 px; fixed. One rerun tested an old page, because the script that builds the WAR carried on after a failed frontend build; the script now stops. Checked by hand only: dialogs at a height of 800 px. Not run: the page on Oracle or SQL Server, the gate on SQL Server (D15) and on the obfuscated WAR (D4). | reports 7 Dec |
| D26 | **Closed 7 December 2026.** P3.8, REST for replicas, on the plain WAR, PostgreSQL and Oracle, by the build's report: the 39 existing replica gate tests passed and the new REST gate test passed 4 of 4. The gate found two faults, both fixed: the new controller was not registered with the store's REST servlet, and a gate test defined a delta replica without its full-refresh schedule. The last REST gate run used the WAR of the commit before, as only the test changed after it. The live suite passed on PostgreSQL, Oracle and SQL Server except one fault in the new REST live test; after its fix that test passed 7 of 7 on each, and the full suite was not repeated. Not run: the gate on SQL Server (D15) and on the obfuscated WAR (D4). | report 7 Dec |
| D24 | **Closed 6 December 2026.** P3.7b, the fix of deviation 73 (A25, A26): the full replica gate passed 39 of 39 on PostgreSQL and Oracle, with a new gate test for a marked replica that is not served, and the live suite passed on PostgreSQL, Oracle and SQL Server, by the build's report. Not run: the gate on SQL Server (D15) and on the obfuscated WAR (D4). | report 6 Dec |
| D23 | **Closed 6 December 2026.** P3.7 gate on the plain WAR, PostgreSQL and Oracle. Two runs passed 37 of 38: the first failure was in the setup of the new security test, the second a real gap (a default reader could not find the replica's namespace through REST, B47). With P3.7b the full replica gate passed 39 of 39 on both databases, by the build's report. | reports 6 Dec |

### D.2 Standing gaps

| # | Gap | Source |
|---|---|---|
| D8 | A tablespace other than the default on PostgreSQL and Oracle. Only SQL Server ran with a real second filegroup. | dev 54.1, §14.16 item 8 |
| D9 | `datastore.run.schema` pointing at another user's schema on Oracle: never run. | dev 54.5 |
| D10 | The Selenium test of the *Data* tab is written and has never run. The tab's buttons were never clicked; their service methods are tested. First run on 6 December 2026, on headless Firefox against the P3.7 build: both methods passed, none skipped (report of the testing session; the store was probably the Oracle one, the PostgreSQL store was not run). A review found the two methods cover only the read-only view: no action, no released or failed run, no user without admin rights, no child run. They are not extended on the JSF tab; the scenarios are tested on the Vue tab of P7.6 (C9), as §14.14 lists them. Until then the actions have no test at the page level. | dev 47.6, gate P2, report 6 Dec, §14.14 |
| D11 | The Data Manager integration suite has not run since the P1 gate (3 December). The code it covers has not changed since. | gates P1, P2, F11 |
| D12 | Licence limits and refusals on a deployed Server. Every deployment so far had a licence without limits; refusals are unit-tested. | gates P0, P1 |
| D13 | The Designer was compiled, never run against the store. | gates P0, P1 |
| D14 | Oracle as the Server's system database. In every Oracle run the system database was PostgreSQL. | gate P2 |
| D15 | SQL Server: never deployed as a Server's store database; the gate tests on the plain WAR have not run on it. A run with read committed snapshot only (snapshot isolation off) is missing. | dev 63.5, 64.5 |
| D16 | Maintenance at its default interval of 5 minutes. The gate tests use their own schedule of 3 to 5 seconds. | gate P2 |
| D17 | Throughput figures: measured with core and worker on one machine, and the Oracle figures on a free edition on a remote host. The SQL Server figures were measured in process and are not comparable. | gates P0, dev 53.3, 61.3 |
| D19 | Recovery of an interrupted swap while a lock is held has no test on any database. | dev 43, F9 |
| D20 | No test shows that a slow dataset SQL statement is cancelled by `datastore.query.timeout`; only the setting of the timeout is asserted. | F3 |
| D18 | 37 unit tests in the touched modules fail on master as well and were left as they are. The Server's unit suite skipped 25 tests at P2 against 18 before; the reason is not recorded. | gates P0 to P2 |

---

## E. Specification changes owed

The specification was brought in step with the build through P2 (deviations 1 to 53) and holds D62 (deviation 54). That sync was not checked again entry by entry for this register.

| # | Change | Source |
|---|---|---|
| E1 | §8.2 to §8.5: replica definition and identity as built. Secure values in the identity, `latest`, the capability check at install. | dev 55.1 |
| E2 | §8.4: the replica subgraph's contract (`REPLICA_MODE`, `REPLICA_STATE`, `REPLICA_LAST_REFRESH`, `replicaResult`, `replicaState`); schedules, the pending queue and its limits, window and retry rules; the library version named at refresh start. | dev 56.1, 57.1, 58.1 |
| E3 | §8.6, §8.7, §8.10: the consumer contract (`maxStaleness`, `onStale`, `waitTimeout`), group pinning, rollback, purge, snapshot retention. Delta refresh: the mode decision and its reason, the reconcile schedule, `delta.key` as the dataset key, `COPY_AND_SWAP` and `IN_PLACE`, five tables per delta snapshot. | dev 59.1, 60.1 |
| E4 | §8.12: the Xero daily limit is 1,000 calls for the demo company, not 5,000. The app is a web app with a refresh token. | report 5 Dec |
| E5 | §8.13: replica groups as built. Adding and removing members, changing settings, retention for the whole group, one statement reads one snapshot, the removed-member behaviour (B1). | dev 64.1 |
| E10 | §8.11: the delta bound. It is read at the source without a time zone; which source databases have their own handling; the wall-clock opt-in `delta.changeColumnType=WALL_CLOCK` and its minimum overlap of one hour (B46); what stays refused (B45). | reports 6 Dec |
| E6 | §8.11: database replicas as built. `delta.changeColumn` and `delta.overlap` are source parameters (the spec has them under `refresh.delta`), what counts as a changed result set, the check before each refresh, catalog patch 0015, the decisions on schema reading, change-column types and connection parameters. | dev 65.3 |
| E7 | SQL Server, in §5 and §12 (D60): bounded strings in keys and indexes, binary collation, snapshot reads and the start check, the tablespace key verified with a second filegroup. §5.5 still says SQL Server was not run live. | dev 61 to 63 |
| E8 | §12: D58 has no day in its date. D57 names PostgreSQL and Oracle only; the bounded waits now run on SQL Server too. | §12, F9 |
| E9 | §14: the plan for P3 against what was built (package order, P3.5 and P3.6 additions), and §14.16 items 1 and 5, which have moved on. | §14 |
| E11 | §8.3 and §8.8: replica security as built in P3.7. Default readers worked out at each access check (B47), `MANAGE` for every change and `READ` for a refresh, the checks of the run user, the `replicable` flag in `library.json` (B48), the licence limit counted per replica, the configuration fingerprint and what it leaves out, an uninstalled library marking its replicas `INCOMPATIBLE`, and the added rules of A27. §8.3, §8.4 and §8.6: the snapshot mark of A25 and what it means for reads, rollback, `onStale` and pinned job trees. §8.10: `pause` and `resume` as service methods. | dev 68 to 74 |
| E12 | §8.10 and §10.6 as built in P3.9 and P3.9b: the Create form and the admin-only route that lists the libraries and their replicable connectors with their parameters (secure values never returned); *Edit* also changing the settings of one replica; the list shortened to two columns while the detail is open; the page reloading while a replica refreshes. §10.3: the optional `policyFiltered` flag of the records answer and its meaning (B51). | reports 7 Dec, dev 78 |
| E13 | Brought in step on 7 December 2026: D64 and D65, the *Data* tab of a dataset and its query box (§10.6), the P7 additions to the REST API (§10.1), the release and publish routes (§7.4, §7.6, §7.13), the P7 criteria (§11) and the P7 plan (§14.14), and the state of P3 and P7. Still owed: §10.1 marks the cut result of `/query` and the catalog, access and storage routes as planned, and the immediate answer of `release` as being built; each needs its as-built text when its package passes. Also owed once built: the last-write column and the estimated row count of the dataset list (A32), and the missing quota action (C26). §14.6 still asks every gate for Oracle and the obfuscated WAR, while the P3 gate ran without them by decision (A28). | reports 7 Dec |

---

## F. Cleared up on 6 December

The build answered these from the code and tests as they are. Points that stay open have moved to the lists above.

| # | Point | Answer | Now |
|---|---|---|---|
| F1 | Field defaults on write; the description of a job-created dataset (dev 14) | Done and tested. | Closed |
| F2 | System columns in dataset SQL (dev 18) | Done: left out of `*`, readable and filterable when named. | Closed |
| F3 | `datastore.query.timeout` on dataset SQL (dev 18) | Applied on the leased read, the proxied read and `INSERT … SELECT`. | Closed; test gap D20 |
| F4 | `rowAudit` with `createIfMissing` (dev 20) | Done and tested. | Closed |
| F5 | SQL Server: widening an indexed column (dev 22) | Not done for columns that are not strings. | B44 |
| F6 | `CHAR_LENGTH` on Oracle (dev 40) | Not resolved: refused on Oracle. | A17 |
| F7 | Bulk load on Oracle and SQL Server (dev 10) | Done. SQL Server uses bulk copy; Oracle uses JDBC batches of 50,000 rows and has no sink class of its own. | Closed |
| F8 | SQL compiler items left for P1.8 | Named parameters are done. Four others were never built. | C16 |
| F9 | Bounded lock waits on SQL Server (dev 43) | Covered by the same live tests as the other databases. | Closed; D19, E8 |
| F10 | Acceptance of the P0 gate | Not recorded in the report. Accepted on 2 December 2026, confirmed by the product owner. | Closed (A24) |
| F11 | Data Manager integration suite since the P1 gate | Not run. | D11 |
| F12 | P3 work on a cluster | Not run. | D7 |
