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
- **Configuration export and import** (the server config JAXB model, as for DM data sets) carries namespace definitions, explicit grants and the link by sandbox code. Data is never exported. As built, this covers shared namespaces only, and only with "export all" and "import all": there is no checkbox in the Server Console and no include value in REST for the store yet (left to P7). The store part of an import is applied last and is not rolled back if the Server's own transaction fails afterwards. Dataset schemas, row policies and replicas are not carried; [§6.4](#64-definitions-as-files-d67) adds them (D67, *planned*).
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

## 6.4 Definitions as files (D67)

**D67 (*decided* 8 December 2026, *planned*). Everything a person decides about a shared namespace can be held as a text file in a sandbox, and a Server can take on the state that the file describes without touching the data.** It is planned as phase P10 ([§11](11-phasing.md#11-phasing), [§14.18](14-implementation-plan.md#1418-p10-definitions-as-files)).

**Why.** On a frozen production Server, whatever defines how the Server behaves arrives by a deployment from files under version control, and nobody changes it in place. A job meets this because it is a file in a sandbox. The store does not: datasets, row policies and replicas are created and edited live, and the catalog is their only copy. The configuration export ([§6.1](#61-linking-a-namespace-to-a-sandbox-d24)) carries only shared namespaces, explicit grants and the sandbox link.

**What is a definition, and what is not.**

| Part of the definition | Stays live, never in a file |
|---|---|
| Shared namespace: name, description, quota, the link to a sandbox | Data: rows, snapshots, delta batches, replica state |
| Dataset: fields and types, key, indexes, row audit, retention, description | The values of per-user attributes (D66) |
| Row policies | Operations: refresh now, pause and resume, roll back, purge, releasing a run namespace |
| Replicas and replica groups: source, parameters, schedule, window, freshness, retention, validation, substitution | Run, scratch, staged and upload namespaces and what they hold |
| The names of per-user attributes that the policies use (D66) | API tokens and the store's configuration keys |
| Explicit grants, as an optional part (see below) | |

**The file.**

- **One file per shared namespace,** in XML, kept in the sandbox the namespace is linked to. It is versioned, reviewed and deployed with the jobs that use the namespace.
- **One format in two places.** The file uses the same elements as the store part of the Server's configuration export. The export is extended to carry datasets, row policies and replicas in that form.
- **Differences between Servers are parameters.** A value that differs between development, test and production (a schedule, a refresh user, a quota) is written as `${NAME}` and resolved on each Server from the sandbox's parameters. A reference without a value refuses the whole file and names the parameter.
- **No secret is in the file.** A replica names its connection file, as today ([§8](08-replicas.md)).
- **Export writes the file.** A Console action and a REST route write the current definition of a namespace into its file, so a setup built and debugged on a development Server becomes text without retyping.

**Apply.**

- **Explicit, in two steps.** *Plan* compares the file with the catalog and lists what would be created, changed, left alone and refused. It changes nothing. *Apply* carries out that plan. Both are a REST route, a Console action and a job step, so a deployment pipeline decides when a definition takes effect. A change of the file alone changes nothing.
- **The same file gives the same state.** Applying a file twice changes nothing the second time. An apply that stops part-way reports where, and applying again continues.
- **Apply never loses data by itself.**
  - It creates what is missing and makes the changes that altering a dataset allows today, with the same waits for leases.
  - Dropping a field, a dataset or a replica, or changing a key, happens only when the file names the removal explicitly. The plan marks it as data loss.
  - An object that is in the catalog and not in the file is reported and left alone.
- **Row policies are applied whole.** For a dataset in the file, the policies in the file replace those in the catalog. The plan shows a removed or widened policy apart from other changes. A new dataset gets its policies before it can be read, and a policy that cannot be parsed refuses the file.
- **Replicas.** A change that needs a full reload (source, query, key) is marked in the plan. Apply changes the definition and starts no refresh.
- **The Server's configuration import uses the same rules.** It plans and applies; it does not overwrite. A checkbox in the Console and an include value in REST select the store part, which settles what §6.1 left to P7.

**Grants.** A linked namespace takes its grants from the permissions of its sandbox ([§6.1](#61-linking-a-namespace-to-a-sandbox-d24)), which each Server sets for itself, so a definition needs none. Explicit grants are an optional part of the file, and an apply can leave them out. A grant to a group that the Server does not know is reported in the plan and skipped.

**Locking a namespace.** An administrator can mark a shared namespace as changed only by apply, and a configuration key makes this the default for new namespaces of a Server.

- On a locked namespace, a change of definition is refused from every other way in: the Console, REST, the MCP tools, `StoreOperation`, and `StoreWriter` with `createIfMissing` when the dataset is missing. The message says that the namespace is changed by deployment and names its file.
- A job that uses `createIfMissing` for a dataset that exists runs as before, so the same job works on a development and a production Server.
- The lock does not touch the right-hand column of the table above: data, operations, working namespaces, tokens and attribute values stay as they are.
- The Console hides the actions the lock refuses and says why ([§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63)).
- Setting and removing the lock needs `data_store_admin` and is audited.

**Origin and drift.**

- **Origin.** A namespace records the file it was last applied from, the file's version (the sandbox's commit where the sandbox is under version control, otherwise a hash of the content), the user and the time. Each apply is one record in the store audit with the same facts and the list of changes.
- **Drift.** The Server compares three things: the catalog, the definition last applied, and the file as it is now. It shows a namespace as *in step*, *changed since the last apply* (someone changed the catalog) or *file not applied* (the file is newer). An administrator sees this in the namespace list and through REST, with the differences.

**Settled with the package (11 December 2026, approved by the product owner; planned as P10 after the P9 gate, [§14.18](14-implementation-plan.md#1418-p10-definitions-as-files)).**

- **The file** is `datastore/<namespace>.store.xml` in the linked sandbox. A namespace without a link is exported to, and applied from, a file named in the call. The elements follow the configuration export, in one XSD for both, and cover everything in the table above.
- **Who may plan and apply.** Both need `ADMIN` on the namespace, because a plan shows grants and row policies, which only an administrator of the namespace sees (D73). Creating a namespace that does not exist needs `data_store_admin`.
- **How a deployment pipeline calls them** (decided by the product owner). A new token level, `DEPLOY`, on named namespaces allows export, plan and apply there and nothing else: no reading or writing of rows. Only a `data_store_admin` creates such a token; it has the usual expiry, limits and audit. The job step (`StoreOperation` with `PLAN` and `APPLY`) is available beside it. A user login works and is not recommended.
- **Apply what was reviewed.** A plan has a fingerprint. Apply may take it and then refuses, with the differences, when the plan would now be another one.
- **A new replica starts paused** on a Server where it has never run, unless the file says otherwise. The plan says so.
- **Secrets stay on each Server.** For a replica whose secure parameters, or whose library's authorisation, are missing on this Server, the plan lists what has to be set here. Apply creates the replica paused with that note, and *Resume* is refused while one is missing.
- **Export of a value that came from a parameter** writes the reference when the catalog still holds the value it resolved to at the last apply, and otherwise the value; the export says which.
- **Renames.** A dataset or a field may carry its previous name. Apply renames when the old name exists and the new one does not; otherwise the hint is ignored. Without it a rename is a removal and an addition.
- **Attribute names** (D66). Attributes belong to the Server and a file to one namespace, so two files may name the same attribute. Apply declares what is missing and never changes or drops a declaration; a different description is reported. The lock of a namespace does not lock declarations.
- **An apply that stops part-way.** Each object is applied in a transaction of its own, in a fixed order: namespace, attribute declarations, datasets, policies with their dataset, replica groups, grants. A new dataset gets its policies in the same transaction, before it is visible.
- **Removing the lock** is an action of a `data_store_admin` in the Console and REST, confirmed and audited, so that an urgent fix stays possible. The drift then shows the namespace as changed.
- **Two switches for the whole Server,** both off by default: `datastore.definitions.lockNew` locks every new shared namespace; `datastore.definitions.deploymentOnly` refuses creating a shared namespace other than by apply.
- **The version of the file** is the sandbox's commit and whether the file differs from it, otherwise a hash of the content.
- **Later:** materialised queries (P5) and Wrangler's replica requests (P4) join the file when they exist.

---

← [5. Architecture](05-architecture.md) · [Index](README.md) · [7. Run-scoped namespaces](07-run-namespaces.md) →
