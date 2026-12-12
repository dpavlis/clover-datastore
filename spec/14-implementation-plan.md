# 14. Implementation plan for coding agents


This chapter is the brief for the coding agents that implement the Data Store in the CloverDX product repository. It turns the phases of [§11](11-phasing.md#11-phasing) into work packages, says which model should take each, and defines the test gate that closes every phase.

It is a plan, not a design. Where it and chapters 1 to 13 disagree, the chapters win and the plan is corrected.

**Where the work stands (4 December 2026).** Step 0 and the phases P0, P1 and P2 are built and accepted. Everything is on the branch `CLO-37994-data-store`; nothing is pushed. P3 is next. The sections below are kept as the record of what was planned; each built phase has a paragraph on what was built besides. The deviation log was folded into chapters 5 to 12 on 4 December 2026, up to its entry 53.

## 14.1 How the work is organised

```mermaid
flowchart LR
  S0["Step 0<br/>Jira ticket, branch,<br/>test rig"] --> P0["P0<br/>work packages"] --> G0{{"Gate P0<br/>build, deploy, test, fix"}}
  G0 --> P1["P1"] --> G1{{"Gate P1"}}
  G1 --> P2["P2"] --> G2{{"Gate P2"}}
  G1 --> P3["P3"] --> G3{{"Gate P3"}}
  G3 --> P7["P7<br/>Console"] --> G7{{"Gate P7"}}
  G7 --> P8["P8<br/>Designer"] --> G8{{"Gate P8"}}
  G8 --> P4["P4"] --> G4{{"Gate P4"}}
  G2 --> P4
  G4 --> P5["P5"] --> G5{{"Gate P5"}}
  G3 -. "when asked for" .-> P6["P6<br/>MCP tools"] --> G6{{"Gate P6"}}
```

- **One orchestrating agent** owns the plan. It reads the spec, prepares each work package, hands it to a coding subagent, reviews the result, and runs the gates.
- **A work package** is one subagent run: a bounded change with its own unit tests, small enough to review in one sitting. The tables below give each package an id (`P1.4`), the place in the code, the spec sections that define it, and a model.
- **A gate** closes a phase. The Server is built from the branch, deployed, and tested against the exit criteria of [§11](11-phasing.md#11-phasing). Failures are debugged and fixed before the next phase starts ([§14.6](#146-the-phase-gate)).
- **Web pages follow one set of rules** in every phase ([§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63), D63). The orchestrator puts them into the brief of each work package that builds or reviews a page, and the gate checks them.
- P2 and P3 do not depend on each other ([§11](11-phasing.md#11-phasing)). They are built **one after the other, P2 first**, on the same branch, because both change the catalog and the maintenance task. Running them at the same time would need two branches and a merge of database patches.
- **The order after P3** (*decided* by the product owner on 6 December 2026): P7, then P8, then P4, then P5. P7 needs nothing from P4 or P5 ([§11](11-phasing.md#11-phasing)), and it gives the product owner a Console to work with and test the store before the Wrangler integration is built.
  - P8 is required since 8 December 2026 (D68); before, it was optional. It follows P7 and comes before P4, because it builds on the services behind the REST of P7.1 ([§14.15](#1415-p8-designer)).
  - P9, the values of row policies (D66, added 8 December 2026), is a package of its own after the P7 gate ([§14.17](#1417-p9-row-policy-values)). Its place relative to P8 and P4 is not decided.
  - P10, definitions as files (D67, *decided* 8 December 2026), is a package of its own after the P7 gate ([§14.18](#1418-p10-definitions-as-files)). Its place relative to P8, P9 and P4 is not decided.
  - P6 has no fixed place. It needs nothing from P4, P5 or P7 and can be built at any point after Gate P3, when the product owner asks for it.
  - The chapters below keep the order of the phase numbers.
  - After P4 the Console gets a second pass for what Wrangler adds to it: replica requests and their approval (P4.3) and staged file datasets (P4.5).

## 14.2 Inputs

The orchestrator needs all of these before Step 0. It stops and asks if one is missing.

| Input | Where | Note |
|---|---|---|
| This specification | This repository, `spec/` | Read chapters 1 to 13 in full once. The spec is self-contained (D46): no other design document is needed. Every subagent brief then names the sections it needs. |
| The product source | The CloverDX product repository, branch `master` | Read `AGENTS.md`, the rules under `.claude/rules/` and `cloveretl.server/src/integrationTest/AGENTS.md` first. The files `.ai/architecture.md`, `.ai/modules/server.md` and `.ai/conventions/*.md`, which an earlier version of this plan named, do not exist. On the feature branch, `.ai/modules/datastore.md` is the orientation file of the store (rule 12) and is read before any work on it. |
| Code references | [Appendix A](appendix-a-code-references.md) | The existing classes each piece follows. Check each path against the code. The appendix was written against an earlier `master`. |
| Design review | `review/2026-11-27-design-review.md` | Explains why D30 to D38 exist. |

**Status of the decisions.** D1 to D29 are *decided*. D30 to D49 are *proposed* in [§12](12-decisions.md#12-decision-register). D50 to D61 were decided by the product owner while P1 and P2 were built. For implementation, all of them are the baseline. An agent does not reopen a decision. If the code makes one impossible or clearly wrong, it stops that work package and reports ([§14.4](#144-rules-for-every-agent), rule 6).

## 14.3 Step 0: ticket, branch, test rig

Done once, in this order, before any product code changes.

**1. The Jira ticket exists.** It was created on 1 December 2026 in project `CLO`, issue type *New Feature*. The agent does not create another one.

| Key | Summary |
|---|---|
| `CLO-37994` | Data Store: managed datasets in the Server database for jobs, replicas and Wrangler |

**2. One sub-task per phase** exists under that ticket, nine in all. Each description is the phase's line from the diagram of [§11](11-phasing.md#11-phasing), what the phase needs, and a link to its section here.

| Key | Sub-task summary | Section |
|---|---|---|
| `CLO-37995` | Data Store P0: proof of concept | [§14.7](#147-p0-proof-of-concept) |
| `CLO-37996` | Data Store P1: store core | [§14.8](#148-p1-store-core) |
| `CLO-37997` | Data Store P2: run scopes | [§14.9](#149-p2-run-scopes) |
| `CLO-37998` | Data Store P3: replicas | [§14.10](#1410-p3-replicas) |
| `CLO-37999` | Data Store P4: Wrangler | [§14.11](#1411-p4-wrangler) |
| `CLO-38000` | Data Store P5: advanced | [§14.12](#1412-p5-advanced) |
| `CLO-38001` | Data Store P6: MCP tools | [§14.13](#1413-p6-mcp-tools) |
| `CLO-38002` | Data Store P7: Server Console pages | [§14.14](#1414-p7-server-console) |
| `CLO-38003` | Data Store P8: Designer (the ticket's title still says *dataset picker (optional)*) | [§14.15](#1415-p8-designer) |

Below, `<phase key>` stands for the key of the sub-task of the phase being built. A sub-task is moved to *In Progress* when its phase starts and is resolved only after its gate has passed and the product owner has accepted the gate report. Step 0 itself, and anything that belongs to no phase, is committed under the parent key alone. If more tickets are needed, the agent asks the product owner and does not invent a key.

**3. Create the branch** from the current `master` of the product repository:

```bash
git fetch origin
git switch -c CLO-37994-data-store origin/master
```

The name follows the existing branches: the key of the parent ticket, then a short lower-case description with hyphens. All phases are built on this one branch. If the working tree of the product repository has uncommitted changes, the agent does not stash or discard them. It works in a separate git worktree.

**4. Build the test rig** (work package `S0.1`, [§14.5](#145-test-environment)) and prove it with an unchanged `master` build: the Server starts, the login works, and one existing integration test class passes against it.

**5. Record the baseline.** Run the Data Manager unit and integration tests on the unchanged build and keep the result. P0 moves Data Manager code, and its gate compares against this baseline.

## 14.4 Rules for every agent

These go into every subagent brief, by reference to this section.

1. **`AGENTS.md` of the product repository applies**, with the two exceptions in rule 2. This covers style, the file header, minimal diffs, no new dependencies without a request, reuse before new helpers, and tests next to related tests.
2. **Commits.** `AGENTS.md` says never to commit without being asked. For this work the product owner's handover of this plan is the request: the orchestrator commits **on the feature branch only**, once per finished work package, after its checks pass. The message has the two-key form used in `git log`, parent first and the phase's sub-task second: `UPDATE: CLO-37994/<phase key> - <what changed>`, for example `UPDATE: CLO-37994/CLO-37996 - …` in P1. A subagent never commits. Nobody pushes, opens a pull request or merges without the product owner asking for it. The product owner confirmed this rule before Step 0. A package that belongs to no phase (a refactoring, a performance fix) is committed under the parent key alone.
3. **`AGENTS.md` asks for a plan before a large change.** This chapter is that plan for the feature. A subagent still starts each work package by listing the files it will touch and the public surfaces it changes, and the orchestrator checks the list against the package before coding starts.
4. **Scope.** A work package changes only what its row names. Something found on the way that belongs elsewhere is reported, not fixed.
5. **Compatibility surfaces are named in the commit message** when touched: `plugin.xml` entries, `IAuthorityProxy`, `ServerFacade`, REST and SOAP contracts, JAXB import and export, database patches, configuration keys, permissions (`Operation`), licence modules.
6. **Deviations.** If the code contradicts the spec, or a decision cannot be built as written, the agent stops the package, writes down what it found with file and line, proposes an alternative, and waits. The orchestrator collects these in the deviation log (`.doc/specifications/CLO-37994_Data-Store_deviations.md` in the product repository) and passes them to the product owner. The spec is then changed by pull request in this repository, never silently in code.
7. **Names in the spec are proposals** (routes, property keys, class names, table names). Use them unless a nearby convention in the code says otherwise, and log each rename as a deviation so the spec follows.
8. **Feature switch.** With `datastore.enabled=false` (the default), the Server must behave exactly as before the branch. Every phase gate re-checks this.
9. **Three dialects, two live databases.** Anything that produces SQL or DDL is written for PostgreSQL, Oracle and SQL Server from the start, behind the dialect layer. It is executed and tested on PostgreSQL 18.6 and, since the P2 gate, on Oracle (D60). For SQL Server the package has unit tests that check the generated SQL and DDL as text. Dialect-specific code that could not be run is marked in the code and listed in the gate report as *not verified against a live database*. Code for Oracle uses no syntax that needs release 23ai and no Enterprise Edition option; where one cannot be avoided, it goes to the deviation log.
10. **Licence checks.** Every entry point asks the store's licence gate ([§5.8](05-architecture.md#58-licensing)). No other code reads the licence, and no check is left out because the gate answers yes today.
11. **No secrets** in code, tests, logs or commits. Test credentials live in files outside the repository that the rig reads.
12. **Orientation files.** A phase that adds a subsystem adds or updates `.ai/modules/datastore.md`: short, factual, checked against the code.
13. **Report honestly.** A subagent's final message says what changed, which tests ran with their counts, what was not done, and what it is unsure of. `BUILD SUCCESSFUL` is not a test result for `integrationTest`; the counts in `cloveretl.server/build/test-results/integrationTest/TEST-*.xml` are.
14. **The shipped build is obfuscated.** Product code never finds a class, a package or a method by its name in a string: obfuscation renames them. This broke a Spring advice bound by package name and a method called by name. A test or an assertion that must also hold on the obfuscated WAR names no internal class either.
15. **Load speed is a requirement** (D59). A package that touches the write path runs the load benchmark before it is committed, and reports the figure next to the earlier one.
16. **No wait without a bound** (D57). A new statement that can wait for a database lock is bounded by `datastore.lockTimeout`, and is tried against a held lock on PostgreSQL and on Oracle. The JDBC query timeout does not end a lock wait on Oracle.

### Models

| Kind of work | Model | Why |
|---|---|---|
| Orchestration, gate runs, review of every package, debugging a failed gate | Opus | Needs the whole design in view |
| Concurrency, locking, lifecycle state machines, cluster behaviour, security and permissions, SQL compilation, refactoring existing Data Manager code, engine and worker contracts | Opus | A subtle mistake here passes unit tests and fails in production |
| Database patches, entities and DTOs, REST controllers over a finished service, component shells and `plugin.xml`, CTL functions, frontend pages, test rigs, test classes written from stated criteria, documentation | Sonnet | Well specified, follows an existing pattern named in the brief |

When a Sonnet package turns out to need a design choice the brief did not make, the subagent stops and reports. The orchestrator makes the choice or moves the package to Opus.

### What a brief contains

Each brief is self-contained, because the subagent sees nothing else:

- the package id and one sentence on the goal
- the spec sections to read (file and section number), and the decisions that bind it
- the existing code to follow, from the *Where* column and [Appendix A](appendix-a-code-references.md)
- what is in scope and what is explicitly not
- the tests to write and the commands to run them
- the definition of done, and the reminder of [§14.4](#144-rules-for-every-agent)

## 14.5 Test environment

Work package **`S0.1`** (Sonnet) builds this once. It lives outside the product source tree, or under a directory the product owner names, and is not committed with the feature.

| Part | Requirement |
|---|---|
| Server under test | A fresh Tomcat 11 installation that the product owner provides for this work, at a path given to the agent. The agent sets up its ports, workspace and system database, and may stop, redeploy and restart it at will. It never touches any other Tomcat or Server on the machine. |
| Build | `./gradlew -PbranchId=master :cloveretl.server:tomcatPlainWar` from the repository root produces `clover-plain.war` (check the output path the task reports, under `cloveretl.server/build/`). The flag `-PbranchId=master` is needed on a branch whose name carries a ticket key: without it the build looks for web apps versioned by that key in the artifact repository and fails. Engine plugins changed by a package are rebuilt by the same task; a frontend change needs the webapps built from local sources, not taken from the artifact repository (see the `collectWebappsFromSources` task in `cloveretl.server/build.gradle`), which is first needed in P3 for the Replicas page. The obfuscated WAR, the one that ships, is built by `tomcatWar`. |
| Deploy | A script: stop Tomcat, replace the deployed web application with the new WAR, start, wait until the login answers. Every gate uses the script, so a deployment is always the same steps. |
| Store database, PostgreSQL | PostgreSQL 18.6, in a fresh database named `cl_datastore` whose credentials the product owner provides. The account provided is the owner account. The DML-only worker account (D31) is a second role, `cl_datastore_worker`, created with the script below. Tests create what they need and remove it, so the database can be reused; nothing else may be stored in it. The store database is kept across deployments, so a test counts only what was written since it started. |
| Store database, Oracle | Oracle AI Database 26ai Free, its pluggable database, with an owner user and a worker user (see *The worker account on Oracle*). The gates run on it as on PostgreSQL (D60). There is no SQL Server instance. |
| System database | A second PostgreSQL database, `cl_server`, for the Server's system database and for the Data Manager. The Server integration tests and the Data Manager tests expect a PostgreSQL system database, and `cl_datastore` is reserved for store data. The same system database is used whichever store database a run tests. It is emptied at each deployment. |
| Two Servers on one Tomcat | The unchanged `master` build and the branch build run side by side from the one Tomcat installation, each with its own `CATALINA_BASE`, ports and schema of the system database. This lets a long baseline run on `master` while branch work is tested. |
| Cluster | A second node for the criteria that name another node or a failover (P1, P2): one more `CATALINA_BASE`, with its own ports, on the same system database. The two nodes run in different JVM time zones, which the date criterion of P1 needs, and both set `-Dhibernate.jdbc.time_zone=UTC`: without it, nodes in different time zones see each other as not running, an existing problem of the product. |
| Licence | The licence the development build already runs with, for a single node. No special licence is needed for the store: its licence gate answers "enabled" until the licence format has the Data Store properties ([§5.8](05-architecture.md#58-licensing)). The cluster needs a licence with clustering, which the build generates: `./gradlew :cloveretl.server.license:alternativeLicenses`. It expires and is then generated again; a licence file is never committed. |
| Data Manager tests | They need `-Pdatabase=postgresql` (the build defaults to another database, and the tests then skip without failing), the test installers enabled on an empty system database, and the test sandboxes under the Server's sandbox home. The suite takes hours, because each test runs three graphs in its setup. It was run for the P0 and P1 gates and left out of the P2 gate by the product owner's decision. |
| External source (P3, P4) | A Xero developer app and a Xero demo company for the reference library, with the OAuth2 credentials kept outside the repository. The product owner supplies them. There is no Salesforce testing. Xero limits calls per minute and per day, so the tests against it are few, run one at a time, and are not part of every gate re-run: they run once per gate, after everything else passes. |
| Logs | `all.log` of the Server under test is read after every gate run for errors, also when all tests pass. |

### The worker role

The worker account of the test database is the role `cl_datastore_worker`. It may log in, connect to `cl_datastore` and use the schema that holds the data tables, and nothing more. Rights on tables are not given here: the Server core grants `SELECT`, `INSERT`, `UPDATE` and `DELETE` table by table when it creates a data table, and never on a table with a row policy or on a catalog table ([§5.3](05-architecture.md#53-data-plane-how-records-travel)).

The script is run once, by a superuser or the owner of the database, connected to `cl_datastore`. The agent runs it if the account it was given may create roles; otherwise the product owner does. It assumes the data tables are in the schema `public`. The password is chosen by whoever runs it and is kept with the other credentials, outside the repository.

```sql
-- 1. The role: login only, nothing else
CREATE ROLE cl_datastore_worker
  LOGIN
  NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT NOREPLICATION NOBYPASSRLS
  CONNECTION LIMIT 50
  PASSWORD '<password>';

-- 2. Database: may connect, may not create schemas or temporary tables
REVOKE ALL ON DATABASE cl_datastore FROM cl_datastore_worker;
REVOKE TEMPORARY ON DATABASE cl_datastore FROM PUBLIC;
GRANT CONNECT ON DATABASE cl_datastore TO cl_datastore_worker;

-- 3. Schema: may see objects in it, may not create any
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON SCHEMA public FROM cl_datastore_worker;
GRANT USAGE ON SCHEMA public TO cl_datastore_worker;

-- 4. Limits for a session of this role
ALTER ROLE cl_datastore_worker SET statement_timeout = '0';
ALTER ROLE cl_datastore_worker SET idle_in_transaction_session_timeout = '10min';
```

- **No blanket grants.** `GRANT … ON ALL TABLES` and `ALTER DEFAULT PRIVILEGES` are never used for this role: either would also cover the catalog tables and the tables with a row policy.
- **`REVOKE TEMPORARY … FROM PUBLIC`** takes temporary tables from every role of the database except its owner. That is right for a database used only for these tests.
- **`CONNECTION LIMIT 50`** is a ceiling for the test setup. It must be at least `datastore.worker.pool.maxSize` times the number of workers.
- **Check.** The query below lists the role's table rights. It returns nothing before the Server has created a data table, and afterwards only data tables without a row policy. The worker account tests of `P0.7` run it and fail on any other row.

```sql
SELECT table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'cl_datastore_worker';
```

With a separate run schema (`datastore.run.schema`), the role also needs `USAGE` on that schema.

### The worker account on Oracle

On Oracle a schema is a user, so the two accounts are two users of the pluggable database:

- **The owner** holds the catalog and the data tables, and has a quota on its tablespace.
- **The worker** has `CREATE SESSION` and nothing else: no quota, no system privilege, no role. It reaches the data tables through the object grants the Server core gives table by table, as on PostgreSQL.

The check is the same in kind: the worker's object grants, read from the data dictionary, list only data tables without a row policy. Tests that need a second schema are skipped on this setup, because the owner cannot create a user.

### Kinds of test

Three kinds of test are used, all of them existing mechanisms:

| Kind | Where | Runs against |
|---|---|---|
| Unit tests | `<module>/src/test` or `<module>/test`, next to related tests | Nothing. `./gradlew :<module>:test --tests <class>` |
| Server integration tests | `cloveretl.server/src/integrationTest/java/com/cloveretl/server/datastore/` | The deployed Server. Both `-PincludePattern` and `--tests` are needed, and `-PserverUrl`. Cluster classes also need `-PexcludePattern=` and `-PtestEnvironment=cluster`. |
| Graph scenarios | `cloveretl.test.scenarios` (graphs and jobflows that use the new components) | The deployed Server, with `runTestScenarios --rerun -PtestTarget=server` |

Two more were added while P1 and P2 were built:

| Kind | What it is | Runs against |
|---|---|---|
| Live unit tests | Unit tests of the store's classes that talk to a real database. On PostgreSQL each test gets a schema of its own; on Oracle a table prefix of its own in the owner's schema. | The store database, without a Server |
| Load benchmark | The graphs of P0.6 under `cloveretl.test.scenarios/datastore/benchmark`: the same generated rows loaded through `DBOutputTable` and through the store, three runs each, interleaved, with a check that every run holds the same data | The deployed Server, on PostgreSQL and on Oracle |

The gate tests wait for the sweeper with a maintenance schedule of a few seconds that they create themselves, and pause the Server's own schedule meanwhile.

## 14.6 The phase gate

Every phase ends with the same procedure. The orchestrator runs it; it does not delegate the verdict.

1. **Merge `origin/master` into the branch** and resolve conflicts. Database patch numbers and `plugin.xml` are the usual places.
2. **Build** the WAR from a clean tree. All unit tests of the touched modules pass.
3. **Deploy** to the Server under test with the deploy script and restart it.
4. **Feature-off check** (rule 8): with the store disabled, the Server starts without store errors, and the baseline tests of Step 0 give the baseline result.
5. **Feature-on run** against PostgreSQL 18.6 and then against Oracle: the phase's integration tests and graph scenarios, then those of all earlier phases, single node and cluster. The text tests of the SQL Server dialect ran in step 2. These runs use the plain WAR.
6. **Obfuscated build** (D60): the smoke test on the obfuscated WAR, on both databases.
7. **Load benchmark** (D59), when the phase or a package since the last gate touched the write path.
8. **Exit criteria.** Each criterion of the phase in [§11](11-phasing.md#11-phasing) is mapped to at least one automated test that names it. The tables below give the mapping. A criterion that cannot be automated is tested by hand and the steps are written into the report.
9. **Debug and fix.** A failure is reproduced, its cause found in the code or in the spec, and fixed in a follow-up package with a regression test. Then the gate restarts from step 2. A failure caused by the spec goes to the deviation log and waits for the product owner.
10. **Report.** `.doc/specifications/CLO-37994_Data-Store_P<n>-gate.md` in the product repository: the commit tested, the test counts, each exit criterion with its test and result, the defects found and fixed, open deviations, and what was tested by hand.
11. **Stop.** The orchestrator hands the report to the product owner and does not start the next phase until told to. This is the point at which the product owner may ask for a push or a pull request.

A gate passes only when every criterion passes on PostgreSQL and on Oracle, the text tests for SQL Server pass, the feature-off check passes, the smoke test passes on the obfuscated WAR, and the logs show no new errors. The report lists what was not verified against a live SQL Server.

## 14.7 P0: proof of concept

Goal: prove the three risky mechanisms before the catalog is built. P0 code is kept where it is sound and replaced where the measurements say so.

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P0.1 | Extract the shared storage foundation from the Data Manager: dialect DDL, exception translation, patch runner. The Data Manager uses it afterwards and behaves as before. | `S/managedstorage/**`, from `S/datamanager/schema` | [§4](04-placement.md#4-placement-relative-to-the-data-manager), [§5.1](05-architecture.md#51-placement-in-the-codebase), D1 | Opus |
| P0.2 | Store configuration and data sources: the `datastore.*` keys, owner pool, worker pool that cannot be reached by JNDI name | `S/datastore/`, `config.properties`, worker configuration | [§5.3](05-architecture.md#53-data-plane-how-records-travel), [§5.7](05-architecture.md#57-configuration-proposed-keys), D31 | Opus |
| P0.3 | SQL compile spike: a dataset `SELECT` parsed and validated by Calcite and rendered for each database | `S/datastore/query/` | [§10.2](10-components-and-apis.md#102-sql-scope-d42), [§11.1](11-phasing.md#111-acceptance-statements) | Opus |
| P0.4 | Lease prototype: the engine contract, the lease executor in the worker, bulk load through the worker pool, and the proxied mode for comparison | `E/datastore/`, `IAuthorityProxy`, `ServerAuthorityProxy`, `ServerAuthorityProxyApiImpl` | [§5.3](05-architecture.md#53-data-plane-how-records-travel), D31, D32 | Opus |
| P0.5 | The acceptance model of [§11.1](11-phasing.md#111-acceptance-statements): the generator with a fixed seed, the reference results computed in Java, and the test that runs A1 to A8 on PostgreSQL and checks the SQL generated for Oracle and SQL Server as text. P1 reuses it. | `src/integrationTest/.../datastore/` | [§11.1](11-phasing.md#111-acceptance-statements) | Sonnet |
| P0.6 | Throughput measurement: a graph that loads a fixed data set through a lease and through proxied mode, on PostgreSQL, with the numbers written to the report | Test rig, `cloveretl.test.scenarios` | [§11](11-phasing.md#11-phasing) P0 | Sonnet |
| P0.7 | Worker account checks as integration tests: no DDL, no catalog tables, no grant on a table with row policy | `src/integrationTest/.../datastore/` | [§5.6](05-architecture.md#56-security), D31 | Sonnet |

**Gate P0.** Criteria of [§11](11-phasing.md#11-phasing) P0:

| Criterion | Tested by |
|---|---|
| Acceptance statements A1 to A8 | P0.5, executed on PostgreSQL, with the generated Oracle and SQL Server statements checked as text. In P0 the statements run through the compiler and the store's owner connection; components and REST come in P1. |
| A 10M-row load through a lease reaches at least half the rate of `DBOutputTable`; proxied mode measured | P0.6. The three loads run one after the other on the same worker, database and data, each three times, and the median is compared. |
| Output metadata per statement; `SELECT *` shows no system column; compile time and heap reported | P0.5 for the first two, a measurement in P0.3 for the third |
| Worker account restrictions | P0.7 |
| Worker pool not reachable by JNDI name (D31) | A graph with a DB connection naming the pool's JNDI name fails to open it |
| Data Manager test suite passes on the extracted layer | The Step 0 baseline, re-run. Same counts, no new failures. |

The P0 report also answers: is the lease model fast enough to keep, and did Calcite need workarounds for any dialect? A "no" changes P1 and goes to the product owner before P1 starts.

**Status: built and accepted.** The lease model is kept: the 10M-row lease ran at 3.50 times `DBOutputTable`, the proxied write at 3.42 times. Calcite needed corrections for every dialect, listed in [§10.2](10-components-and-apis.md#102-sql-scope-d42), and none changes P1.

## 14.8 P1: store core

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P1.1 | Catalog tables in the store database and their patches for three databases: namespace, dataset, schema version, physical table, grant, row policy, lease, tree pin | `web/WEB-INF/dbpatches/` (new directory, as `data_manager_db`), patch runner after `DataManagerDbSchemaUpdate` | [§5.4](05-architecture.md#54-where-the-catalog-lives), [§6.2](06-namespaces.md#62-catalog-model), D5 | Sonnet |
| P1.2 | Catalog service: shared namespaces, datasets, schema versions, the type model, descriptions with their defaults | `S/datastore/**`, `applicationContext-dataStore.xml` | [§5.5](05-architecture.md#55-type-model), [§6](06-namespaces.md#6-namespaces), [§6.3](06-namespaces.md#63-descriptions-d43), D43 | Opus |
| P1.3 | The licence gate: one class that every entry point asks for "enabled" and for the limits, answering yes and no limit for now; the optional limits enforced through it; the permissions `data_store_create` and `data_store_admin`, namespace ACL, sandbox link with grants evaluated at check time, configuration export and import | `LicenseModules`, `LicenseBean`, `Operation`, `S/datastore/`, `persistent/jaxb` | [§5.6](05-architecture.md#56-security), [§5.8](05-architecture.md#58-licensing), [§6.1](06-namespaces.md#61-linking-a-namespace-to-a-sandbox-d24), D24, D25 | Opus |
| P1.4 | Dataset versions: physical tables, the pointer swap including the recoverable two-phase swap on Oracle, the lease registry with heartbeat, truncate waiting for leases | `S/datastore/`, `S/managedstorage/` | [§5.4](05-architecture.md#54-where-the-catalog-lives), [§6.2](06-namespaces.md#62-catalog-model), D32 | Opus |
| P1.5 | Tree record and tree pins: one pointer resolution per tree, stored with the tree's namespace record, created even when the tree writes no `run.*` | `S/datastore/`, the start paths listed in Appendix A under *Root run id* | [§6.2](06-namespaces.md#62-catalog-model), [§7.2](07-run-namespaces.md#72-membership-and-identity), D30, D32 | Opus |
| P1.6 | Structured read: the filter in its text and JSON forms, the query builder, and row policies with their combination rules, applied below every scan | `S/datastore/` | [§10.3](10-components-and-apis.md#103-structured-read), [§5.6](05-architecture.md#56-security), D46 | Opus |
| P1.7 | Engine contract in final form, and `StoreReader` and `StoreWriter` with catalog metadata, the four write modes, the dataset key, `createIfMissing`, the rejected-record port, and the row audit columns filled per mode (D47) | `E/datastore/`, `cloveretl.component.commercial` and its `plugin.xml` | [§10.3](10-components-and-apis.md#103-structured-read), [§10.4](10-components-and-apis.md#104-writing) | Opus for the contract, Sonnet for the components |
| P1.8 | Result metadata mapped from the compiler's types, and full SQL: subqueries, common table expressions, window functions, set operations, the function allow-list per database with the *not portable* mark, `INSERT INTO … SELECT` executed in the database and refused on a replica; `StoreQuery` | `S/datastore/query/`, `cloveretl.component.commercial` | [§10.2](10-components-and-apis.md#102-sql-scope-d42), D42 | Opus |
| P1.9 | `StoreOperation` with `CREATE`, `DROP`, `TRUNCATE` and `ALTER` in the scope of D49 (declared indexes, allowed and forced schema changes), and the CTL functions `storeExists`, `storeRowCount`, `storeAsOf`, `storeState` | `cloveretl.component.commercial`, `cloveretl.ctlfunction.commercial` | [§10](10-components-and-apis.md#10-components-and-apis), [§10.8](10-components-and-apis.md#108-dataset-definition-and-its-changes), D28, D49 | Opus for `ALTER`, Sonnet for the rest |
| P1.10 | Public REST: the OpenAPI file first, the generated module, namespaces, schema, records, query; paging with a snapshot token, small writes with an idempotency key, one record by key, the store's API tokens and their limits | `web/WEB-INF/rest/data-store/v1/`, `S/api/restdatastore/v1`, `S/security/HttpAuthenticator` | [§10.1](10-components-and-apis.md#101-rest-for-applications-d34), D34 | Opus for tokens and authentication, Sonnet for the controllers |
| P1.11 | Maintenance task, first part: expired leases, expired snapshot tokens, repair of catalog rows against physical tables, and retention rules deleting in batches (D48) | `Task.TaskType.datastore_maintenance`, after `TaskProcessorDataManager` | [§5.4](05-architecture.md#54-where-the-catalog-lives), D32 | Sonnet |

Order: P1.1 → P1.2 → P1.3 and P1.4 → P1.5 and P1.6 → P1.7 → P1.8 and P1.9 → P1.10 → P1.11.

**Status: built and accepted on 3 December 2026.** Packages added on the way:

| Id | Work | Why |
|---|---|---|
| P1.6b | Four races in the catalog closed | Found in the review of P1.6 |
| P1.7a, P1.7b | P1.7 split into the engine contract and the components | Size |
| P1.10b | `PUT`, `PATCH` and `DELETE` of one record decide what the caller may see in the core, under the lock of the dataset row | Found in review |
| P1.12 | The gate tests | Written as a package of their own |
| After the gate | The product owner's five decisions (D50 to D54), then P1 on live Oracle with its fixes (packages ORA1 and ORA2, D57) | The gate's open questions; the Oracle database arrived during P2 |

**Gate P1.**

| Criterion of [§11](11-phasing.md#11-phasing) | Tested by |
|---|---|
| Acceptance statements A1 to A7 from REST and from a graph, without and with the row policy | The P0.5 test, extended to send each statement through REST `/query` and through a `StoreQuery` graph, as two users |
| Correlated subquery, CTE, window function and `UNION` give the same result on all three databases; `INSERT INTO … SELECT` moves no rows through the engine and is refused on a replica | One scenario with a stored expected result, run on PostgreSQL; the statements generated for Oracle and SQL Server are checked as text. Tracking shows zero records on the component's edges for the insert. The replica refusal is tested with a namespace of kind `REPLICA` created by the test, since replicas arrive in P3. |
| Every entry point asks the licence gate and refuses on no; `datastore.enabled=false` refuses on the deployed Server | Unit tests that replace the gate's answer, one per kind of entry point: each component, each REST route, each CTL function. A test that fails when a new entry point is added without the check. For the switch, an integration test against the Server started with the store disabled. |
| Linked namespace follows a sandbox permission change at once | Integration test: read succeeds, permission removed, the next read fails, with no restart and no wait |
| A date reads back as the same instant across JVM time zones | Cluster test with the two nodes started in different time zones |
| Truncate waits for a leased writer on another node; no new lease meanwhile (D32) | Cluster test |
| Two children of a jobflow read one version across a `REPLACE` (D32) | Jobflow scenario |
| Generated description, never overwriting a user's edit (D43) | Integration test |
| Function outside the allow-list refused by name; allowed dialect function marked *not portable* (D42) | Unit tests per dialect and one REST test |
| Row audit columns (D47); retention (D48); index after `REPLACE` and forced removal (D49); one record by key (D34) | One integration test each. The retention test sets a short maintenance interval and reads the dataset while the rule runs. |
| REST paging sees one version across a publish, an idempotency key writes once, a token limited to one namespace cannot read another (D34) | Integration tests. "Publish" here is a `REPLACE` write, since publish from a run namespace arrives in P2. |

## 14.9 P2: run scopes

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P2.1 | Run namespaces: the address `run`, membership by root run id on every start path, refusal without a run record, refusal in a data service tree | `S/datastore/`, `ServerAuthorityProxy`, start strategies of Appendix A | [§7.1](07-run-namespaces.md#71-requirements), [§7.2](07-run-namespaces.md#72-membership-and-identity), [§7.10](07-run-namespaces.md#710-data-service-requests-q19), D30 | Opus |
| P2.2 | Lifetimes `TEMPORARY` and `RETAINED`, the namespace state machine, detection that a tree has finished (events, daemon children, node failure), concurrency inside a tree | `S/datastore/`, `S/events/`, `LocalExecutionManager` | [§7.3](07-run-namespaces.md#73-dataset-lifetimes-inside-a-run-namespace), [§7.5](07-run-namespaces.md#75-namespace-lifecycle), [§7.6](07-run-namespaces.md#76-detecting-that-a-tree-has-finished), [§7.8](07-run-namespaces.md#78-concurrency-inside-a-tree) | Opus |
| P2.3 | Cleanup and the sweeper, physical storage of run tables, interplay with the purge of the execution history | Maintenance task, `S/datastore/` | [§7.5](07-run-namespaces.md#75-namespace-lifecycle), [§7.11](07-run-namespaces.md#711-physical-storage), D30 | Opus |
| P2.4 | Keep switch: the job configuration key `datastore_keep_namespace`, the server default, `retainOnFailure`, the `keptMaxBytes` budget | `E/jobconfig/PropertyKey`, `GraphConfigManager`, `S/datastore/` | [§7.7](07-run-namespaces.md#77-tree-outcome-and-keeping-data-for-debugging-q6), D39 | Sonnet |
| P2.5 | Publish: `publishTo` at creation, the swap that moves no rows, `StoreOperation PUBLISH` | `S/datastore/`, `cloveretl.component.commercial` | [§7.4](07-run-namespaces.md#74-publish-build-in-isolation-swap-atomically), D33 | Opus |
| P2.6 | Scratch namespaces: `CREATE_NAMESPACE`, `EXTEND_TTL`, `DROP_NAMESPACE`, expiry | `S/datastore/`, `StoreOperation` | [§7.9](07-run-namespaces.md#79-sharing-with-jobs-outside-the-tree-q5), D20 | Sonnet |
| P2.7 | Quotas for run and scratch namespaces | `S/datastore/` | [§7.12](07-run-namespaces.md#712-quotas) | Sonnet |
| P2.8 | *Data* tab in the execution history | Server Console, starting from `S/web/gui/ExecutionTreeController.java` | [§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history) | Sonnet |
| P2.9 | REST upload sessions | `S/api/restdatastore/v1` | [§10.1](10-components-and-apis.md#101-rest-for-applications-d34), D34 | Sonnet |
| P2.10 | Designer and local runs: the behaviour of the components outside a Server | `GuiAuthorityProxy`, `PrimitiveAuthorityProxy` | [§7.14](07-run-namespaces.md#714-designer-and-local-runs) | Sonnet |

**Gate P2.**

| Criterion of [§11](11-phasing.md#11-phasing) | Tested by |
|---|---|
| Daemon child, crash mid-run and cluster failover leave no orphan tables after one sweeper interval | Three tests. The crash kills the worker process; the failover stops a cluster node while its tree runs. Each then compares the catalog and the physical tables of the store database directly. |
| Default switch leaves nothing after failure; `ON_FAILURE` with a handled child failure keeps the data for `retainOnFailure` (D39) | Jobflow scenarios with a short `retainOnFailure` set for the test |
| Kept data beyond `keptMaxBytes` released oldest first | Integration test with a small budget |
| `run.*` in a data service tree refused, alternatives named | Integration test calling a data service |
| Scratch namespace dropped at TTL | Integration test with a short TTL |
| `run.*` without a run record refused, naming `saveRunRecord` (D30) | Graph scenario |
| *Data* tab lists the datasets and the switch value | Selenium test in `cloveretl.server.gui.test`, following the repository's Selenium conventions. It is written but could not run on the test setup, which has no Chrome; the tab was checked by hand on both databases. It is to be run once a browser is available. |
| History purge respects `RETAINED` and a running daemon member (D30) | Integration test that triggers the purge |
| Publish of a `publishTo` table moves no rows (D33) | On PostgreSQL: the physical table id before and after is the same table, and the statement log shows no row copy |
| Upload session invisible until commit, abandoned one dropped (D34) | Integration test |

**Status: built and accepted on 4 December 2026**, on PostgreSQL and Oracle. One defect of the product was found at the gate and fixed: a commit refused by a quota hung the run. Packages added on the way:

| Id | Work | Why |
|---|---|---|
| P2.3b | The schema of each physical table recorded in the catalog | D56 |
| ORA1, ORA2 | P1 on live Oracle; bounded lock waits; additions to the Oracle function list | D57, D60 |
| REF1 | The lease executors moved from the engine to the Server's worker library | D58 |
| PERF1 | Batches by size and the halving retry. The PostgreSQL lease had dropped to 0.72 times `DBOutputTable` since P1.7a, unnoticed because no gate after P0 ran the benchmark. | D59 |
| ORA3 | Oracle loads in batches of 50,000 rows | D59 |
| Obfuscated build | The smoke test on the obfuscated WAR and the two defects it found | D60 |
| Data tablespace (after the gate) | `datastore.data.tablespace` with its start check and fallback, the SQL Server filegroup clause, a test of a seven-digit table id | D62 |

Left open on purpose: the guard against overlapping maintenance runs (D61), and the Selenium test of the *Data* tab (first run on 6 December 2026, see [§14.16](#1416-to-settle) item 4).

## 14.10 P3: replicas

**Status: built and accepted on 7 December 2026**, on PostgreSQL, single node and two-node cluster. The product owner limited this gate: no Oracle, no obfuscated WAR, no load benchmark. What the gate did not verify is listed in the open items register.

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P3.1 | Catalog additions: replica group, replica definition, refresh run, snapshot. The connector capability read from `library.json`. Identity with parameters and library version, including `latest`. | Patches, `S/datastore/replica/`, `S/library/` | [§8.1](08-replicas.md#81-concept) to [§8.3](08-replicas.md#83-identity-and-parameters), D38, D45 | Opus |
| P3.2 | FULL refresh: the generated wrapper graph, the staged table, validation with `maxShrink`, the swap, the refresh task, schedules, the global and per-library concurrency limits | `S/datastore/replica/`, `Task.TaskType.datastore_replica_refresh` | [§8.4](08-replicas.md#84-refresh) | Opus |
| P3.3 | DELTA refresh through the paired replica subgraph: the contract (`REPLICA_MODE`, `REPLICA_STATE`, `replicaResult`, `replicaState`), tombstones, `delta.groupKey`, `maxGap` escalation, `IN_PLACE` and `COPY_AND_SWAP`, delta batches under retention | `S/datastore/replica/`, wrapper graph | [§8.4](08-replicas.md#84-refresh), D29, D35, D36, D40 | Opus |
| P3.4 | Freshness: replica states, `hardExpiry`, the consumer contract in `StoreReader`, snapshot pinning, rollback, retention; `StoreOperation REFRESH_REPLICA` and `WAIT_FRESH` | `S/datastore/replica/`, `cloveretl.component.commercial` | [§8.5](08-replicas.md#85-freshness-metadata) to [§8.9](08-replicas.md#89-replica-state), D35, D36 | Opus |
| P3.5 | Replica groups: one run feeding several replicas, one transaction for the swap, pinned together | `S/datastore/replica/` | [§8.13](08-replicas.md#813-replica-groups-d45), D45 | Opus |
| P3.6 | Database replicas: connection plus table or query, the generated `DBInputTable → StoreWriter` graph, `delta.changeColumn` | `S/datastore/replica/` | [§8.11](08-replicas.md#811-database-replicas-d44), D44 | Sonnet |
| P3.7 | Replica security and the licence limit `maxDataStoreReplicas`; library configuration change and library upgrade marking replicas `INCOMPATIBLE` | `S/datastore/replica/`, `S/library/LibraryManager` | [§8.3](08-replicas.md#83-identity-and-parameters), [§8.8](08-replicas.md#88-security), [§5.8](05-architecture.md#58-licensing), D38 | Opus |
| P3.8 | REST for replicas: list, detail, refresh, purge, pause, resume, snapshots. The list is filtered to what the caller can read, a reader gets the reduced row, and refresh reasons that name a member the caller cannot read are replaced ([§8.10](08-replicas.md#810-management-in-the-server-console-d41)). | OpenAPI file, `S/api/restdatastore/v1` | [§10](10-components-and-apis.md#10-components-and-apis), D41 | Sonnet |
| P3.9 | Replicas page in the Server Console, with the preview component for the first 100 rows of a replica ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages)) | `cloverdx.frontend/cloverdx.webapps/src/server/data-store/`, after `src/server/data-sets` | [§8.10](08-replicas.md#810-management-in-the-server-console-d41), [§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63), D41, D63 | Sonnet |
| P3.10 | Reference Xero library, written as the worked example for connector authors: *Contacts* with a delta and an overlap, *Invoices* and *Invoice lines* as a group with `delta.groupKey`, one report as a FULL-only replica | A library project, with its OAuth2 connection in the library configuration | [§8.2](08-replicas.md#82-two-layers-connector-capability-and-replica-instance), [§8.4](08-replicas.md#84-refresh), [§8.12](08-replicas.md#812-check-against-a-second-source-xero) | Opus |

Order: P3.1 → P3.2 → P3.4 → P3.3 → P3.5 and P3.6 → P3.7 → P3.8 → P3.9, with P3.10 started after P3.3 fixes the subgraph contract.

**Gate P3.** Each criterion of [§11](11-phasing.md#11-phasing) P3 gets one integration test or scenario that names it. Notes on the ones that need care:

| Criterion | Tested by |
|---|---|
| A failed refresh never changes what readers see; rollback for FULL and `COPY_AND_SWAP`; `IN_PLACE` reports none (D35) | A test connector whose failure point is set by a parameter: before load, mid load, at validation, at swap |
| Pinned run reads the same rows across an incremental refresh (D35) | Jobflow with a refresh triggered between two reads |
| `hardExpiry` and an unchanged source (D36); late-committed source row picked up (D36) | The first with a test connector and shortened intervals. The second with the test connector, where the test controls when the source row commits; the Xero subgraph is checked to re-read its overlap. |
| Connector without a subgraph runs as FULL; `FULL` answer to a `DELTA` request is swapped; `replicaState` stored only on commit (D40) | Test connector with each behaviour |
| Replicas page content; *Purge data* (D41) | Selenium test and the REST test of the same operations. The REST test also calls the list, the detail and *refresh* as two users, one who may run the connector and one who may not: the first sees the replica with the reduced row, the second gets an empty list and `404`. With a group of two members of which the first user can read one, a failure of the other member reaches that user without its name. |
| Library configuration change, and `latest` across an upgrade (D38) | Integration test that installs two versions of a test library |
| `maxShrink`; the deletes port and `maxGap`; `delta.groupKey`; a voided Xero invoice | Test connector for the first three. Xero for `delta.groupKey` (an invoice line removed in the demo company) and for the voided invoice. |
| Group refresh in one run and one transaction; failure of one member changes neither; one snapshot for both (D45) | Test connector with two output ports and a concurrent reader during the swap, for the failure cases. Xero *Invoices* and *Invoice lines* for the real case. |
| `maxConcurrentRefreshes: 1` per library | Two schedules that fire together; the refresh runs never overlap |
| Database replica from connection and table name; `delta.changeColumn` (D44) | Against a source table in one of the rig's databases |

A **test connector library** with switchable behaviour is part of P3.2 and is used by most of these tests. Tests that need Xero are skipped with a visible message when no credentials are configured, and the gate report lists them as not run. The gate does not pass until they have run once. They change data in the demo company (an invoice edited, a line removed, an invoice voided) and create what they change, so they can be repeated.

## 14.11 P4: Wrangler

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P4.1 | The hook `SourceReplicaProvider` and its Server implementation; `STORE_READER` emitted for a connector source | `E/wrangler`, `S/wrangler`, `WConnectorSource`, `JobModelConverter` | [§9.1](09-wrangler.md#91-what-the-code-does-today), [§9.2](09-wrangler.md#92-hook-point-sourcereplicaprovider) | Opus |
| P4.2 | Matching and substitution: identity match, projection containment, fixed version against `latest`, `OPT_IN` and `ALL_MATCHING` with the list of affected jobs | `S/wrangler`, `S/datastore/replica/` | [§9.3](09-wrangler.md#93-behaviour-per-usage), D37, D38 | Opus |
| P4.3 | Replica requests from Wrangler and approval by an admin | `S/wrangler`, REST, Replicas page | [§9.3](09-wrangler.md#93-behaviour-per-usage), D16 | Sonnet |
| P4.4 | Replica-fed previews and source browsing; relation to the existing preview cache | `WranglerManager`, `WorkspaceCacheProvider` | [§9.4](09-wrangler.md#94-previews-and-browsing), [§9.8](09-wrangler.md#98-relation-to-the-existing-preview-cache) | Opus |
| P4.5 | Staged file datasets for Excel and CSV, with the LRU budget and idle TTL, re-checked against the file on every use | `S/datastore/`, source conversion in `E/wrangler` | [§9.6](09-wrangler.md#96-staged-file-datasets-excel-and-csv-lookups) | Opus |
| P4.6 | Lookup index and `storeLookup`; the lookup step uses it above the in-memory limit with the same results as today | `cloveretl.lookup.commercial`, `WLookup` | [§9.5](09-wrangler.md#95-lookups) | Opus |
| P4.7 | `WStoreSource` and `WStoreTarget` | `E/wrangler/job/model` | [§9.7](09-wrangler.md#97-wrangler-targets) | Sonnet |
| P4.8 | Wrangler frontend: freshness shown on a source, the request for a replica, store sources and targets | `cloverdx.frontend/cloverdx.webapps` (Wrangler app) | [§9.3](09-wrangler.md#93-behaviour-per-usage), [§9.4](09-wrangler.md#94-previews-and-browsing) | Sonnet |

**Gate P4.**

| Criterion of [§11](11-phasing.md#11-phasing) | Tested by |
|---|---|
| Wrangler lookup parity suite | The suite of [§9.5](09-wrangler.md#95-lookups), written in P4.6 before the lookup step is changed and first run against the unchanged step to record today's results, duplicates and null keys included |
| Excel lookup over 1M rows in bounded heap | A job run on a worker with a fixed small heap. The file is generated by the test, not committed. |
| Recipe over a Xero replica equals the same recipe read live | Both outputs compared record by record |
| Requested replica stays live-read until approved (D16) | Integration test through the Wrangler API |
| Projection subset served with exactly those columns; fixed version not served by `latest` (D38) | Integration test |
| `OPT_IN` changes no existing job; `ALL_MATCHING` lists the jobs before saving (D37) | Integration test with existing Wrangler jobs created before the approval |

The gate also re-runs the existing Wrangler unit, integration and frontend tests. A Wrangler job that uses no store feature must produce the same graph as before the branch.

## 14.12 P5: advanced

P5 is a list of independent extensions: SQL join pushdown for lookups, Data Manager foreign datasets (`dm` namespace, [§4.3](04-placement.md#43-integration-points-with-the-data-manager)), the replica change feed (D29), JSON container types, materialised queries.

[§11](11-phasing.md#11-phasing) gives P5 no exit criteria. Before each item starts, the orchestrator writes its work packages and exit criteria in the style of this chapter, as a pull request to this repository, and the product owner approves them. Each item then has its own gate by [§14.6](#146-the-phase-gate). The order is the product owner's choice.

## 14.13 P6: MCP tools

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P6.1 | The tool group and its gate: the `ToolCategory`, the configuration switch, the endpoint, the permission `mcp_data_store`, the licence and enabled checks, the tools hidden where the gate refuses | `S/mcp/`, `McpAiAccessGuard`, `Operation`, following the Data Manager group | [§10.5](10-components-and-apis.md#105-mcp-tools) | Opus |
| P6.2 | Read tools: `store_list`, `store_schema`, `store_read`, `store_query`, `store_replica_status`, with their schemas, limits and `traceArguments` | `S/mcp/tool/descriptor/datastore`, `S/mcp/tool/catalog/datastore` | [§10.5](10-components-and-apis.md#105-mcp-tools), [§10.3](10-components-and-apis.md#103-structured-read) | Sonnet |
| P6.3 | Write tools: `store_insert`, `store_replica_refresh`, and their entry in the Designer's gated list | As P6.2, and `ToolConfirmation` and `McpToolNames` in `cloverdx.assistant.core` | [§10.5](10-components-and-apis.md#105-mcp-tools), D42 | Sonnet |

**Gate P6.** The MCP endpoint is called with a session token and a workstation id, as `AGENTS.md` of the product repository describes; a call without the token proves nothing about permissions.

| Criterion of [§11](11-phasing.md#11-phasing) | Tested by |
|---|---|
| Each read tool returns what REST returns to the same user, row policy included | Integration test that makes both calls and compares, as two users |
| Tools absent with the switch off or without `mcp_data_store`, and when the licence gate says no | Integration test of the tool list for the first two, a unit test with the gate's answer replaced for the third |
| `store_query` refuses an `INSERT`; both write tools gated | Integration test, and a unit test of the gated list |
| A cut result says how to continue | Integration test on the 100,000-row acceptance dataset |
| `store_replica_refresh` inside `minOnDemandInterval` | Integration test with the test connector |

The existing MCP tests that walk every tool (`ToolDescriptorTraceArgumentsTest`, `ToolSchemaClientCompatibilityTest`, `MCPServerTest`) must pass with the new tools.

## 14.14 P7: Server Console

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P7.1 | REST additions the pages need: grants, row policies, tokens, storage detail, with their permission checks. For P7.6 also the run namespace of a root run: its description, *release now*, *extend retention* and *publish* after the run, which are service methods only until then. The preview of P7.6 needs no new route: the structured read already reads a dataset of a `KEPT` or `RETAINED_ONLY` run namespace. OpenAPI first, then the generated client. | OpenAPI file, `S/api/restdatastore/v1` | [§10.6](10-components-and-apis.md#106-server-console-data-store-pages), [§5.6](05-architecture.md#56-security) | Opus |
| P7.2 | The *Data Store* menu entry and the catalog browser: namespace tree, dataset list, namespace and dataset actions | `cloverdx.frontend/cloverdx.webapps/src/server/data-store/`, the Console menu | [§10.6](10-components-and-apis.md#106-server-console-data-store-pages) | Sonnet |
| P7.3 | Dataset tabs *Data* (the first 1,000 rows on the preview component of P3.9, sorted and filtered in the browser, and the query box; D64) and *Schema* | As P7.2 | [§10.6](10-components-and-apis.md#106-server-console-data-store-pages), [§10.3](10-components-and-apis.md#103-structured-read) | Sonnet |
| P7.4 | Dataset tabs *Access* and *Storage* | As P7.2, after `DataSetPermissions.vue` | [§10.6](10-components-and-apis.md#106-server-console-data-store-pages), [§6.1](06-namespaces.md#61-linking-a-namespace-to-a-sandbox-d24), D32 | Sonnet |
| P7.5 | API tokens page | As P7.2 | [§10.6](10-components-and-apis.md#106-server-console-data-store-pages), D34 | Sonnet |
| P7.6 | The *Data* tab of the execution history as a Vue component, embedded in the execution detail as the Job Inspector tab is. It replaces the JSF tab of P2.8 with the same content and actions, and adds the preview of each dataset; the JSF include, its model class and its controller methods are removed. | `cloverdx.frontend/cloverdx.webapps`, `executions_right.xml`, `S/web/gui/ExecutionsController` | [§7.13](07-run-namespaces.md#713-visibility-in-the-execution-history) | Sonnet |

Order: P7.1, then P7.6, then P7.2 to P7.5. P7.1 is built in three parts (*decided* 7 December 2026), so that P7.6 can start early: **P7.1a**, the run namespace of a root run, then P7.6; **P7.1b**, the catalog routes and the cut result of `/query`; **P7.1c**, access and storage. P7.6 removes the JSF tab in the same package, with no time in which both tabs exist. The *Data* tab of the execution history comes first because it is the store's only page that exists already, and the product owner works with it while the rest is built (*decided* 6 December 2026).

Frontend packages follow the repository's frontend conventions: Vitest tests next to the components, texts through i18n, and no hand edits in `src/generated-api`.

**Gate P7.** The WAR is built with the webapps from local sources. Each criterion of [§11](11-phasing.md#11-phasing) P7 gets a Selenium test in `cloveretl.server.gui.test`, written by the repository's Selenium conventions, except:

| Criterion | Tested by |
|---|---|
| The *Data* tab of a 10M-row dataset makes one read of 1,000 rows | Selenium test that also reads the requests the page made; the dataset is generated in the store by `INSERT INTO … SELECT` |
| The query box | Selenium: a join, a 10M-row statement cut to 1,000 rows with the note, a syntax error with its position, the row policy. REST integration tests: `readOnly` refuses an `INSERT`, and a call without `maxRows` behaves as before. |
| A revoked token is refused | Selenium for the page, then a REST call with the revoked token |
| Derived grants follow the sandbox | Selenium, with the sandbox permission changed through the Server API between two loads |

**The *Data* tab of the execution history (P7.6)** has no criterion in [§11](11-phasing.md#11-phasing) beyond the one of P2. Its tests are split by level, and the Selenium test of P2 (`DataStoreExecutionsHistoryPageTest`, two methods, first run on 6 December 2026) is not extended on the JSF tab, because its page object goes with that tab.

| Scenario | Tested by |
|---|---|
| *Extend retention* moves the drop date; *publish* in each mode, and a refused target; *release now* on an open namespace | REST integration tests of the routes of P7.1, and one Selenium test per action on the Vue tab, with the confirmation |
| A user without `data_store_admin` sees the data and no action; a child run has no tab | REST integration test for the rights, Vitest for the component, one Selenium check of each |
| A released run with each of the three hints; a failed tree with `ON_FAILURE`; `RETAINED_ONLY`; a namespace that cannot be read | Vitest on the component with each answer of the route, and REST integration tests that produce the states with the jobflows of the test sandbox |
| Lifetime, rows, size and drop date of each dataset; the pinned replicas of a tree | Vitest, and one Selenium test that reads a whole row |
| The two scenarios of the P2 test | The same test methods on a new page object |

A Selenium test of the store must fail, not be skipped, when the gate's Server has the store switched on and offers no tab. The gate report gives the number of skipped tests.

The orchestrator also opens every page of the app once in a browser and looks at it against the rules of [§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63): layout at 1280 px, sorting and filters, wording, the four states, and error messages for a user without rights. This is written into the gate report as a manual check.

## 14.15 P8: Designer

Required since 8 December 2026 (D68). It follows P7 and comes before P4 ([§14.1](#141-how-the-work-is-organised)).

Before P8 starts, a graph that uses the store components is built and run from a Designer against the Server under test. Until then the Designer was only compiled against the store, and every store call is refused in a local run; the check shows where configuring by hand hurts most, and may reorder the packages.

The packages below were rewritten on 8 December 2026 for D68, *decided* the same day. P8.1 is settled by a look at the code: the Designer calls only the Server web service, so the catalog comes through new operations there.

| Id | Work | Where | Spec | Model |
|---|---|---|---|---|
| P8.1 | Web service operations for the Designer: namespaces and datasets with the caller's level, a dataset's fields, validation of a filter and of a statement, and the preview rows. Each calls the service behind the matching REST route | `cloveretl.server.ws`, `ServerFacade`, `cloveretl.gui.server` (`ServiceDelegate`, the runtime delegate) | [§10.7](10-components-and-apis.md#107-designer) | Opus |
| P8.2 | The dataset editor and the fields editor, modelled on the Data Manager's `dataSet` and `dataSetColumns` editors, and their use on the four components | `cloveretl.gui.commercial`, the components' `plugin.xml` | [§10.7](10-components-and-apis.md#107-designer) | Sonnet |
| P8.3 | Existing editors on the remaining attributes (sort, intervals, numbers, parameters, retention field), the attribute groups, and the components accepting the forms these editors write | `plugin.xml`, the four components | [§10.7](10-components-and-apis.md#107-designer) | Sonnet |
| P8.4 | The filter editor with *Validate*, and *Validate* with the dataset list for `StoreQuery` | `cloveretl.gui.commercial` | [§10.7](10-components-and-apis.md#107-designer), [§10.3](10-components-and-apis.md#103-structured-read), D42 | Opus |
| P8.5 | The preview: the action on the components and in the dataset editor, shown in the Designer's data viewer | `cloveretl.gui.commercial` | [§10.7](10-components-and-apis.md#107-designer) | Sonnet |
| P8.6 | Design-time checks of `StoreWriter`, metadata offered for its input, a dataset's schema saved as a metadata file | The component's `checkConfig`, `cloveretl.gui.commercial` | [§10.7](10-components-and-apis.md#107-designer) | Sonnet |
| P8.7 | The index editor and the form for the `definition` of `StoreOperation` | `cloveretl.gui.commercial` | [§10.7](10-components-and-apis.md#107-designer), [§10.8](10-components-and-apis.md#108-dataset-definition-and-its-changes) | Sonnet |

**Decided on 8 December 2026**, on the build's plan for the phase:

- The components accept the text forms of the sort and time interval editors beside their own, and the parameter editor of the store writes plain lines without changing the shared editor ([§10.7](10-components-and-apis.md#107-designer)).
- P8.7 stays in P8 and is done last.
- P8 is built on a branch of its own until the P7 gate is accepted, and is merged then.
- The product owner runs the two checks that need a running Designer: the graph built by hand before the phase, and the manual check at the gate.
- P8.1 and the components' parsing changes are built side by side; the editors follow one at a time, because they share the component descriptors.

The preview uses the Designer's grid data dialog, fed by a new web service operation.

**Gate P8.** Designer code is Eclipse PDE code and has weak automated coverage for dialogs. The logic behind the dialog (loading the tree, filling the attribute, mapping validation errors) is unit-tested in `cloveretl.gui/test`. The criteria of [§11](11-phasing.md#11-phasing) P8 are then checked by hand in a Designer started from the branch against the Server under test, and the steps and results are written into the gate report. If the agent cannot start a Designer, it says so, and the product owner runs this check.

## 14.16 To settle

Settled before Step 0: the commit rule, the Tomcat installation, and the PostgreSQL database with its two accounts. Still open:

| # | Item | Needed for |
|---|---|---|
| 1 | A Xero developer app, a demo company and its OAuth2 credentials | P3.10, gates P3 and P4 |
| 2 | Settled on 6 December 2026: after P3 come P7, P8 (required since 8 December 2026), P4 and P5; P6 when asked for ([§14.1](#141-how-the-work-is-organised)) | — |
| 3 | The lowest Oracle version the store supports, and a database of that version to test on | Before Oracle is declared supported |
| 4 | A browser on the test setup for the Selenium tests. Since 6 December 2026 the test setup has Firefox with a matching geckodriver, and the *Data* tab test of P2 ran on it and passed. Still open: Chrome, which the module uses by default, and the other Selenium tests of the module. | The *Data* tab test of P2, and gates P3 and P7 |
| 5 | A SQL Server database, or the decision to ship SQL Server as not verified | Before SQL Server is declared supported |
| 6 | The guard against overlapping maintenance runs (D61) | Before release |
| 7 | The bound for an Oracle `INSERT` that waits on an uncommitted key (D57) | Before Oracle is declared supported |
| 8 | A second tablespace on the PostgreSQL and the Oracle test database, to run `datastore.data.tablespace` (D62) with a tablespace that is not the default | Before the key is documented for customers |
| 9 | `datastore.run.schema` on Oracle: refuse the key at start, or document the `ANY` privileges it needs ([§7.11](07-run-namespaces.md#711-physical-storage)). A start check for the key on every database | Before Oracle is declared supported |

## 14.17 P9: row policy values

Added on 8 December 2026 (D66). A package of its own after the P7 gate: per-user attributes with scoped names, their right and REST routes, `system.today` and `system.now`, and the job that fills an attribute from a Data Manager data set ([§5.6](05-architecture.md#56-security)). Its exit criteria are in [§11](11-phasing.md#11-phasing). Before it starts, the orchestrator writes its work packages in the style of this chapter and settles the points that §5.6 leaves open; the product owner approves them. It has its own gate by [§14.6](#146-the-phase-gate).

**Work packages (approved by the product owner on 11 December 2026; built by 12 December 2026, gate report of that day; accepted by the product owner on 12 December 2026).** The points that §5.6 left open are settled there.

| # | Package |
|---|---|
| P9.1 | Catalog patch for attributes, values, generations, the right for a prefix and the token's prefix field, on the three databases; the attribute service with its limits, name rules and audit; the maintenance of deleted users and unused generations |
| P9.2 | The policy text: `user.attributes.<prefix>.<name>`, `system.today`, `system.now`; the refusal of an undeclared attribute; values read once per statement; generations in the REST cursor; the audit of creating and dropping a row policy |
| P9.3 | REST routes for declaring, values, replacing a mapping and the right for a prefix; the token's prefix field |
| P9.4 | `StoreOperation` `REPLACE_ATTRIBUTE` with its editor entry; the template job with a Data Manager reader |
| P9.5 | Console: the *Attributes* view with its actions, the attribute values in effective access, the prefix field of the token dialog |
| P9.6 | Documentation: the policy text, the `StoreOperation` page, the REST texts, the Console view |

Order: P9.1, then P9.2 and P9.3 side by side, then P9.4, P9.5 and P9.6. The gate runs the full store suite on PostgreSQL, the P9 tests also on Oracle and SQL Server, the page tests of the new view and the check of the obfuscated build.

## 14.18 P10: definitions as files

Added on 8 December 2026 (D67, *decided* the same day). A package of its own after the P7 gate: the definition file of a shared namespace, export, plan and apply, the namespace lock, origin and drift, and the same definitions in the Server's configuration export and import ([§6.4](06-namespaces.md#64-definitions-as-files-d67)). Its exit criteria are in [§11](11-phasing.md#11-phasing). Before it starts, the orchestrator writes its work packages in the style of this chapter and settles the points that §6.4 leaves open; the product owner approves them. It has its own gate by [§14.6](#146-the-phase-gate).

The order inside the package follows what depends on what: the file format with export first, then plan, then apply, then the lock, then origin and drift with their Console parts, and the configuration export and import last.

**Work packages (approved by the product owner on 11 December 2026; to start after the P9 gate).** The points that §6.4 left open are settled there.

| # | Package |
|---|---|
| P10.1 | The definition model, its XSD and parser with the parameters of the sandbox; export of a namespace to its file |
| P10.2 | Plan: created, changed, unchanged and refused; data loss, removed or widened policies and full reloads marked; missing secrets listed; the fingerprint |
| P10.3 | Apply, with the fingerprint check, new replicas paused, attribute declarations only added, optional grants; the `DEPLOY` token level |
| P10.4 | The lock: the check at every way in, the messages, the two switches, the Console hiding what is refused |
| P10.5 | Origin and drift |
| P10.6 | The Server's configuration export and import carry the definitions and follow the rules of apply |
| P10.7 | Documentation: the file, plan and apply, the lock, drift, the pipeline's token, the configuration export and import |

The gate needs two Servers: export on one, apply on the empty other. The second Server is a second Tomcat on the test rig with its own ports and its own system database, set up when the gate needs it (allowed by the product owner on 11 December 2026, by the build's report).

## 14.19 Changes from the review of 10 December 2026 (D69)

Added on 10 December 2026. The product owner's review of the Console pages and the Designer dialogs gave eleven packages, U1 to U11. Their content, the files and the tests are in [§15](15-ui-review.md), section 5; the answers to its questions are in section 4 and hold over the text of section 2.

| # | Package | Size |
|---|---|---|
| U1 | Console catalog: count tags in the namespace list and header; description on hover in the namespace, dataset and Replicas lists | Small |
| U2 | Console: multi-line description field in its three dialogs | Small |
| U3 | Console Replicas page: remove the duplicate *Preview* button; the running row in *Refresh history* | Small to medium |
| U4 | Console rows viewer: one scroll area, count wording | Small |
| U5 | Console rows viewer: folded query box in the shared viewer; the row-policy banner for a query result; 100 rows and *Load 100 more* up to 1,000 in every preview | Medium |
| U6 | Designer texts: messages with labels and without the prefix; a description for every store attribute; multi-line descriptions | Medium |
| U7 | Designer dataset dialog: facts as `Label: value`; count and hover in the catalog tree | Small |
| U8 | Designer preview: narrow row-number column; 100 more up to 1,000; *Preview* in the SQL dialog and the filter editor; the note on order | Medium |
| U9 | Designer indexes editor rebuilt; the field lists of the definition form | Medium |
| U10 | Standing rules: the web `AGENTS.md` follows §10.9; an `AGENTS.md` for the Designer dialogs follows §10.10 | Small |
| U11 | Library wizard: replica settings. A decision of its own; not started | Large |

- **U11 starts with two checks:** reproduce the "obsolete format" message the product owner saw when editing a library and find its cause; and confirm or rule out that the wizard drops a hand-written `replica` block of `library.json` on save. The design of the replica step follows only after that, with all capability fields of [§8.2](08-replicas.md). **Result, 10 December 2026, by the build's report (not checked here, not accepted):** the loss is confirmed. The wizard dropped the `replica` block whenever it was finished. It is fixed on the Data Store branch: the wizard carries each connector's `replica` block through and writes it back on save and export, with a regression test; unit tests pass. The obfuscated Designer build is not checked yet. The "obsolete format" message is most likely the editor fixing the library's subgraphs automatically, and blocks nothing. What is left of U11 is the replica step itself, which needs its decision.
- **Not decided:** whether U1 to U10 are a condition of the P8 gate or a round after it.
- A Designer dialog cannot be driven by the build; each Designer package writes down the steps of its manual check.

## 14.20 Changes from the review of 11 December 2026 (D71)

Added on 11 December 2026. The second review gave nine packages, V1 to V9. Their content, the files and the tests are in [§16](16-ui-review-2.md), section 5; the answers in its section 4 hold over the text of section 2.

| # | Package | Size |
|---|---|---|
| V1 | The look at a Server with D70, and the row menu of the three tables. Done by the build on 11 December 2026 (its report): the menu button drew as an empty square because of an icon the Console's font lacks; fixed, with a test for missing icons. Left of V1: the columns of the dataset table use the room of a wide window | Small |
| V2 | One confirmation component for the store: three parts, the name's look, no *Enter*, focus on *Cancel*; the twelve confirmations moved to it; every title names its object | Medium |
| V3 | The name's look in the other dialogs of the store | Small |
| V4 | Short facts first and the description cut to three lines with *Show all*: namespace header, dataset detail, replica *Overview* | Small |
| V5 | Dataset SQL on the Server: the SQL form of a name in the REST answers and the web service views; the syntax error without the token list, with the reserved-word hint | Medium |
| V6 | Clients of V5: the Console box and the Designer's SQL dialog write the SQL form; the warning where a reserved-word name is created | Small |
| V7 | Rows in the Designer: the estimate through the web service, in the detail of *Select Dataset*, the hover of the tree and the preview's info line | Small to medium |
| V8 | Maximise and *Open in a new window* for the dataset detail and the opened replica; the address follows the selection | Medium |
| V9 | Standing rules: the two `AGENTS.md` files follow §10.9 and §10.10 | Small |

V5 and V7 both change the web service types of the dataset list and are built together.

**As built on 11 December 2026** (by the build's reports; not accepted). All nine packages are merged into the Data Store branch: V5 to V7 in `ebf6d1e958e`, V1 to V4, V8 and V9 in `72d88faae54`. The tests that ran are in the register (D43, D44). Two choices of the build were decided by the product owner on 11 December 2026 (not built yet). *Roll back* of a replica is not destructive, because the newer snapshots are kept and a later refresh or another rollback undoes it: its confirmation has no red button and no line "cannot be undone", and says what readers will see and how it is undone. The notice on held token limits has the neutral look of information, not of a warning. One figure of [§16](16-ui-review-2.md) could not be met and is corrected there: with a long description the dataset list starts within the first half of the page at 1280 × 800, not the first third, because the namespace header alone takes 43% of that height.

---

← [13. Open questions](13-questions.md) · [Index](README.md) · [Appendix A: code references](appendix-a-code-references.md) →
