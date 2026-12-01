# 13. Open questions

Audited 1 December 2026. Of 29 questions raised so far, none is open. Q20, Q24, Q27 and Q29 were decided on 1 December 2026, and the suggestions for Q21, Q22, Q25 and Q26 were accepted the same day.

## 13.1 Open

None. Every question raised so far has an answer.

## 13.2 Answered

*decided* means agreed with the product owner. *proposed* means the answer is the author's recommendation and still to be confirmed.

| # | Question | Answer | Status |
|---|---|---|---|
| Q1 | User-facing noun: *dataset* or something that does not collide with the Data Manager? | D3 | decided |
| Q2 | Licensing model: module flag, capacity or per replica? | D25 | decided |
| Q3 | Should shared namespaces be bound to sandboxes (default namespace, permission inheritance)? | D24 | decided |
| Q4 | Time-zone policy for `date`? | D26 | decided |
| Q5 | Can a job outside the ExecuteGraph tree join a run namespace with a root-issued token? | D20 | decided |
| Q6 | Tree outcome for retention: the root's status or the worst member status? | D21: worst member. D21 is replaced by D39, which keeps this answer and changes the default for keeping data. | decided; D39 proposed |
| Q7 | Embedded local store for offline Designer work? | D22 | decided |
| Q8 | Parameter-to-predicate pushdown in the first replica release? | No, identity-only matching first ([§8.3](08-replicas.md#83-identity-and-parameters)). No decision number. | proposed |
| Q9 | Where are replicas defined? | D9: capability in `library.json`, instances in the catalog. D9 is replaced by D40, which keeps both places. | decided; D40 proposed |
| Q10 | Should recipe step prefixes be pushed into SQL for Wrangler step previews? | D27 (no) | decided |
| Q11 | Are CTL functions over the store wanted? | D28 | decided |
| Q12 | Should `SCD2` history for incremental replicas ("as of" reads) be in scope at all? | D29 (no SCD2; a change feed instead) | decided |
| Q13 | Per-principal replicas? | Not in the first release. Connectors using per-user credentials stay live ([§8.8](08-replicas.md#88-security)). No decision number. | proposed |
| Q14 | A connector parameter that still holds a `${…}` reference at conversion time: resolve it against the sandbox's parameters for matching, or always read such a source live? | D15 | decided |
| Q15 | Self-service replicas from Wrangler: may any Wrangler user holding `data_store_create` create an instance, or does an administrator approve it? | D16 | decided |
| Q16 | Default for unattended Wrangler runs over a stale replica: `USE_WITH_WARNING` or `REFRESH_AND_WAIT`? | D17 | decided |
| Q17 | Staged file datasets for main Excel/CSV sources as well, or only for lookup sources? | D18 | decided |
| Q18 | Should incremental refresh move from P5 into P3? | D19 (yes) | decided |
| Q19 | Data service requests using `run.*`? | D23 | decided |
| Q20 | Default of `datastore.lease.mode`: `ALL` (as D4 has it), or `SYSTEM_JOBS`, so that object ACL is a hard boundary unless a deployment opts out? The P0 throughput comparison of leased and proxied loads should inform this ([§5.3](05-architecture.md#53-data-plane-how-records-travel)). | `ALL`, as D4 has it (D31) | decided |
| Q21 | Above what table size should an admin choose `IN_PLACE` for an incremental replica, given the cost of one in-database copy per refresh on each of the three databases? A measurement, not a design choice. | Keep `COPY_AND_SWAP` as the default at every size and fix no row or byte threshold. Instead, the Replicas page shows the measured copy time of each refresh, and recommends `IN_PLACE` when the copy takes more than a quarter of the refresh interval or the extra table does not fit the storage quota. P3 measures the copy on the three databases to confirm that the rule is usable. (D35) | decided |
| Q22 | Is `OPT_IN` the right default for `substitution`, or should a new replica apply to all matching sources once the admin has seen the impact list? | Keep `OPT_IN`. A new replica should never change what an existing job reads without someone choosing it. `ALL_MATCHING` stays one click away for an admin who has seen the impact list. (D37) | decided |
| Q23 | How are Wrangler sources re-pointed when a library is upgraded and its sandbox code changes? | D38 as revised: sources and replicas that reference version `latest` (CloverDX 7.7) follow an upgrade by themselves; a fixed version is moved deliberately. | proposed |
| Q24 | API tokens for applications: a new store object, or an existing Server mechanism? | API tokens as an object of the store (D34, [§10.1](10-components-and-apis.md#101-rest-for-applications-d34)) | decided |
| Q25 | Should restarting a failed job let the new tree adopt the kept run namespace of the tree it came from? A restart always starts a new root today, so the restarted job cannot address the old tree's `run.*` data except read-only by name ([§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace)). | No, not in the first release. With D39 the data of a failed tree is dropped by default, so adoption would work only for jobs that set the keep switch. Where it was kept, the restarted job can read it read-only by the stored name, passed in as a job parameter. Revisit if restart-from-checkpoint becomes a product feature. (D39, [§7.7](07-run-namespaces.md#77-tree-outcome-and-keeping-data-for-debugging-q6)) | decided |
| Q26 | May a replica subgraph write to the store itself, instead of only emitting records for the store to apply? Emitting keeps validation, atomic swap and snapshots uniform. Writing directly would give the author full freedom and lose those guarantees. | No. The replica subgraph only emits records. Validation, the atomic swap, snapshots, pinning and replica groups (D45) all depend on the store applying the result. An author who needs full freedom writes an ordinary job that loads a shared dataset; that is a dataset with a schedule, not a replica. (D40) | decided |
| Q27 | Should dataset SQL also accept `UPDATE`, `DELETE`, `MERGE` and `CREATE TABLE … AS SELECT`? | No, not for now (D42, [§10.2](10-components-and-apis.md#102-sql-scope-d42)) | decided |
| Q28 | Functions in dataset SQL: the portable set plus an allow-list of the store database's own functions, or the portable set only? | The allow-list ([§10.2](10-components-and-apis.md#102-sql-scope-d42)) | decided |
| Q29 | Should one replica subgraph be able to feed a group of replicas that are refreshed and swapped together, for sources that deliver parent and child records in one response (Xero invoices and their lines, [§8.12](08-replicas.md#812-check-against-a-second-source-xero))? | Yes: D45 ([§8.13](08-replicas.md#813-replica-groups-d45)) | decided; the design of D45 is proposed |

---

← [12. Decision register](12-decisions.md) · [Index](README.md) · [14. Implementation plan for coding agents](14-implementation-plan.md) →
