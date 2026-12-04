# 6. Namespaces


Every dataset name is scoped by a namespace. The **namespace** is the unit of isolation, ACL and lifecycle.

| Kind | Name | Created by | Lifetime | Visibility |
|---|---|---|---|---|
| **Shared** | `crm`, `finance`, … (admin-chosen) | Admin, or a user with `data_store_create` | Until dropped | ACL |
| **Run** | Addressed as `run`, stored as `run_<rootRunId>` | Automatically, on first use within a job tree | Tree lifetime ([§7](07-run-namespaces.md#7-run-scoped-namespaces)) | The tree's runs while it runs. Afterwards, kept data is read-only for users who may see the root run in the execution history, and for admins ([§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace)). |
| **Scratch** | Chosen by the creator, e.g. `tmp_<rootRunId>` | A job (`StoreOperation CREATE_NAMESPACE`) or a user, with `data_store_create` | Its TTL, at most `datastore.scratch.maxTtl` | ACL set at creation; the creator is `ADMIN` |
| **Replica** | `replica` (system-owned), or a shared namespace chosen per replica | Replica manager | Replica retention ([§8.7](08-replicas.md#87-retention)) | ACL on the replica |
| **Foreign** | `dm` | System | Mirrors DM | DM ACL mapped to `READ` |
| **Staged** | `staged` (internal, not addressable by name) | Wrangler conversion | LRU and idle TTL ([§9.6](09-wrangler.md#96-staged-file-datasets-excel-and-csv-lookups)) | Re-checked against the original file or snapshot on every use ([§9.5](09-wrangler.md#95-lookups), [§9.6](09-wrangler.md#96-staged-file-datasets-excel-and-csv-lookups)) |

Addressing: `namespace.dataset` everywhere (components, REST, SQL). `run.x` always means the caller's own tree. An unqualified name is an error. There is no search path, so a temporary table never silently shadows a shared one.

Names are unique ignoring case. One more kind exists in the catalog and is never listed or addressable, not even by an admin: `UPLOAD`, with the reserved name `_uploads`, which holds the tables of REST upload sessions ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)).

## 6.1 Linking a namespace to a sandbox (D24)

**D24 (decided, Q3). Namespaces have their own ACL, plus an optional link.** An admin can link a shared or scratch namespace to **one** sandbox or Wrangler workspace. The link adds grants derived from that sandbox's permissions, so teams organised by sandbox don't administer permissions twice.

| Linked permission | Derived namespace grant |
|---|---|
| Sandbox `read` | `READ` |
| Sandbox `write` | `WRITE` + `MANAGE` |
| Sandbox `execute` | None. Running jobs does not imply data access. |
| Sandbox owner, or the permission `sandbox_unlimited_access` | `WRITE` + `MANAGE` |
| Workspace `VIEWER` | `READ` |
| Workspace `EDITOR` | `WRITE` + `MANAGE` |
| Workspace admin | `WRITE` + `MANAGE` |

Rules for links:

- `ADMIN` on a namespace (grants and policies) is never derived. It comes only from an explicit grant or `data_store_admin`.
- **Derived grants are evaluated at check time, not copied.** A change to the sandbox's permissions applies to the namespace immediately. Removing the link removes the derived grants.
- The effective permission is the union of explicit and derived grants. Row policy applies on top of either, as always.
- **Names stay global.** A link does not make `ns.dataset` resolve differently per sandbox. For portability between dev, test and prod, jobs use parameters (`${CRM_NS}.customers`).
- **Deleting the sandbox drops the link, never the namespace.** Store data is not deleted as a side effect. The namespace is reported as unlinked.
- **Configuration export and import** (the server config JAXB model, as for DM data sets) carries namespace definitions, explicit grants and the link by sandbox code. Data is never exported. As built, this covers shared namespaces only, and only with "export all" and "import all": there is no checkbox in the Server Console and no include value in REST for the store yet (left to P7). The store part of an import is applied last and is not rolled back if the Server's own transaction fails afterwards.
- **Wrangler convenience.** A workspace's linked namespace is offered as the default target namespace in Wrangler. This only suggests a target; it does not change name resolution.

## 6.2 Catalog model

```mermaid
erDiagram
  NAMESPACE ||--o{ DATASET : contains
  NAMESPACE ||--o{ GRANT : "has"
  DATASET ||--o{ GRANT : "narrows"
  DATASET ||--|{ SCHEMA_VERSION : "versioned by"
  DATASET ||--o{ PHYSICAL_TABLE : "points to (current + staged)"
  DATASET ||--o{ ROW_POLICY : "filtered by"
  DATASET ||--o| REPLICA_DEF : "may be"
  DATASET ||--o{ DATASET_INDEX : "indexed by (D49)"
  PHYSICAL_TABLE ||--o{ LEASE : "in use by (D32)"
  NAMESPACE ||--o{ TREE_PIN : "pins for its tree (D32)"
  REPLICA_GROUP ||--|{ REPLICA_DEF : "refreshes together (D45)"
  REPLICA_DEF ||--o{ REFRESH_RUN : "history"
  REPLICA_DEF ||--o{ SNAPSHOT : "retains"
  NAMESPACE {
    long id
    string name
    string description "optional (D43)"
    string description_source "USER or AUTO"
    string kind "SHARED SCRATCH RUN REPLICA FOREIGN STAGED"
    timestamp expires_at "SCRATCH only"
    string linked_sandbox "optional, D24"
    long root_run_id "RUN only"
    string state "ACTIVE DRAINING RELEASING KEPT RETAINED_ONLY RELEASED"
    timestamp release_after
    string tree_sandbox "RUN only, tree record (D30)"
    string tree_job_file "RUN only"
    long tree_user_id "RUN only"
    timestamp tree_started_at "RUN only"
    timestamp tree_finished_at "RUN only"
    string tree_outcome "RUN only: OK FAILED"
  }
  LEASE {
    long dataset_id
    long table_id
    string kind "READ APPEND UPSERT BULK_LOAD"
    long run_id
    long root_run_id
    string node_id
    timestamp issued_at
    timestamp heartbeat_at
  }
  TREE_PIN {
    long namespace_id
    long dataset_id
    long table_id
  }
  DATASET {
    long id
    string name
    string description "optional (D43)"
    string description_source "USER or AUTO"
    string lifetime "PERSISTENT TEMPORARY RETAINED"
    string key_fields "optional"
    boolean row_audit "D47"
    string retention_field "optional, D48"
    string retention_delete_after "optional, D48"
    int current_schema_version
    long current_table_id
    long row_count_estimate
  }
  DATASET_INDEX {
    long dataset_id
    string fields "in order"
    boolean is_unique
  }
  PHYSICAL_TABLE {
    long id
    string physical_name "DS_000184"
    string state "STAGED ACTIVE RETIRED DROPPED"
  }
  REPLICA_DEF {
    string source_kind "CONNECTOR JOB DATABASE FILE"
    string source_ref
    string param_hash
    long group_id "always set; a group of one unless D45 applies"
    string output_ports "this member's ports of the replica subgraph (D45)"
    string freshness_policy
    string retention_policy
  }
  REPLICA_GROUP {
    long id
    string refresh_job "replica subgraph, optional (D40)"
    string replica_state "opaque, from the last committed refresh (D40)"
    string schedule_policy
    long current_snapshot_no "one number across the members"
  }
  SNAPSHOT {
    long table_id
    timestamp as_of
    long rows
    string kind "FULL DELTA"
    long batch_no "DELTA only, D29"
  }
```

**The catalog as built (P1 and P2).** The diagram shows the model. The tables differ from it in these points:

- **Names.** Catalog tables are `<prefix>cat_<name>` (`DS_cat_namespace`, `DS_cat_dataset`, `DS_cat_physical_table`, `DS_cat_lease`, …), with unquoted names. The patch table is `<prefix>schema_patches`.
- **`GRANT.level`** is stored as `access_level`, because `LEVEL` is a reserved word in Oracle.
- **Tables added:** `cat_row_policy_principal` (the users and groups a policy is limited to), `cat_audit` (the store audit), `cat_upload_session` (REST upload sessions).
- **`cat_dataset`, added columns:** `state` (`ACTIVE`, `CHANGING`, `SWAPPING`), `changing_since`, `swap_from_table_id` and `swap_to_table_id` for write coordination and the two-phase swap on Oracle; `retained_for`, `keep_on_failure` and `publish_to` for run datasets ([§7](07-run-namespaces.md#7-run-scoped-namespaces)).
- **`cat_namespace`, added columns:** `keep_switch`, `draining_since`, `drain_warned_at`, and the quota of the namespace.
- **`cat_physical_table.schema_name`** (D56): the database schema the table is in, empty for the store's own schema ([§7.11](07-run-namespaces.md#711-physical-storage)).
- **`LEASE.kind`**: `BULK_LOAD` is kept as an alias of `APPEND`.
- **`DATASET.row_count_estimate`** is not maintained. Where a row count is shown or checked it is an exact `COUNT(*)`.

Store patches so far: the catalog of P1, then `0004_run_lifetimes`, `0005_keep_switch`, `0006_publish_to`, `0007_quotas`, `0008_table_schema`, `0009_table_schema_backfill` (programmatic, repeatable after a failure) and `0010_upload_sessions`.

A dataset points to a **current physical table**. All atomic operations work by moving that pointer:

- publish
- full replica refresh
- schema migrations that need a rewrite

**Pin scope (D32, proposed).** How long a reader keeps one version depends on the caller:

| Caller | The pointer is resolved | Held until |
|---|---|---|
| A job in a tree | Once per **tree**, at the first read of the dataset by any member. The pin is stored with the tree's namespace record, which is created for this purpose even if the tree never writes `run.*`. | The tree is released |
| REST or MCP | Once per request. A paged read returns a snapshot token with the first page, and later pages present it ([§10.1](10-components-and-apis.md#101-rest-for-applications-d34)). | The token expires |
| A statement outside any tree | Once per statement | The statement ends |

Two children of one jobflow therefore read the same version of a dataset, even if a publish or a refresh happens between them. A member that wants the newest version asks for it explicitly (`StoreReader` attribute `repin`).

Dropping a dataset deletes its tree pins and drops its tables at once: a pin cannot outlive its dataset.

## 6.3 Descriptions (D43)

**D43 (proposed). Every namespace and every dataset has an optional `description`.** It says in plain words what a dataset holds, or what a namespace is used for, so that someone who finds it later understands its purpose without tracing who created it, how and when.

- Plain text, up to 1000 characters. It is not part of the schema, so changing it creates no schema version.
- It can be set at creation and changed later by anyone with `MANAGE`:
  - `StoreOperation` `CREATE` and `CREATE_NAMESPACE`, and `StoreWriter` `createIfMissing`, have a `description` attribute
  - REST accepts it on create and on `PATCH`, and the Server Console edits it in place
  - a field's own description already travels in the CloverDX metadata and is kept with the schema version
- It is shown wherever a name is listed: the Server Console, the Designer dataset picker, REST (`/namespaces`, `/datasets/…/schema`) and MCP `store_list` and `store_schema`. For an AI assistant choosing a dataset, the description is the main clue.
- Configuration export and import carry it ([§6.1](#61-linking-a-namespace-to-a-sandbox-d24)).

**Defaults.** When the creator gives no description, the store writes one only where it knows something a reader could not easily find out, and only for objects that live long enough to be found by someone else. A generated text is marked `description_source = AUTO`; the first edit by a user makes it `USER`, and the store never overwrites a `USER` text.

| Object | Default when none is given |
|---|---|
| Shared namespace | None. The Server Console asks for one on creation and shows namespaces without a description in a filter, but does not require it. |
| Shared dataset created by a job (`createIfMissing`, publish to a new name) | Stored: *Created by `<component>` in `<sandbox>/<job file>`*. A dataset created by publish takes the description of the run dataset it came from, if that had one. |
| Shared dataset created in the Server Console or through REST | None |
| Run namespace | Nothing stored. Where it is listed, the text is composed from the tree record (job, user, start time, D30), which is always current. |
| Run dataset, `TEMPORARY` | None. It lives for minutes and is seen in the context of its run. |
| Run dataset, `RETAINED` | Stored, as for a shared dataset created by a job. It outlives the run and may be read days later. |
| Scratch namespace | Stored: *Scratch space of `<sandbox>/<job file>`, run `<id>`* when a job created it. None when a user created it. |
| Replica | Stored: the connector's `description` from `library.json` plus its identity parameters, for example *Reads one Salesforce object (OBJECT=Account)*. For a `DATABASE` replica: the connection name and the table or the query's first line. |
| Staged dataset | Stored: the URL of the file it was staged from |
| Foreign (`dm`) dataset | Nothing stored. The Data Manager data set's own description is shown. |

Publishing into an existing dataset never changes its description.

---

← [5. Architecture](05-architecture.md) · [Index](README.md) · [7. Run-scoped namespaces](07-run-namespaces.md) →
