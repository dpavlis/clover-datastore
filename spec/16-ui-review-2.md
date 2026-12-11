# 16. Changes from the second review of the pages and dialogs (D71)

*Decided* by the product owner on 11 December 2026; built the same day, by the build's reports, and not accepted (see [§14.20](14-implementation-plan.md)). The product owner reviewed the Data Store pages of the Server Console a second time and wrote 9 comments into 6 screenshots; a tenth request, about the Designer, was given in words. This chapter turns them into rules and lists every place where each rule applies, as [chapter 15](15-ui-review.md) (D69) did for the first round. The rules are in [§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63) and [§10.10](10-components-and-apis.md#1010-rules-for-every-designer-dialog-d69); the packages are in [§14.20](14-implementation-plan.md#1420-changes-from-the-review-of-11-december-2026-d71). The screenshots are named by file name and are not part of this repository.

The chapter was written from the screenshots and the code by an agent and then reviewed. Sections 2 and 3 keep the wording of the proposal; where a section says "see Qn", the answer in section 4 holds.

How to read it:

- Paths are relative to the root of the product repository, branch `CLO-37994-data-store`, at commit `d582a057aea`. Two prefixes are shortened:
  - `WEB/` = `cloverdx.frontend/cloverdx.webapps/src/`
  - `GUI/` = `cloveretl.gui.commercial/src/com/cloveretl/gui/commercial/`
- "Checked" means read in the code. Nothing was run: no build, no Server, no Designer. Where a statement is a conclusion from the code and not an observation, it says so.
- "Complies" means the place already follows the rule.

---

## 1. The comments as written

10 comments: 9 in 6 screenshots, 1 in words. Comments are copied letter by letter, with their spelling.

| Id | Screenshot | Where | Comment (verbatim) | Reading |
|---|---|---|---|---|
| S1 | `API_tokens.jpg` | Console, API tokens page, 11 Dec 10:08 (`TokensView.vue`, `TokensList.vue`) | "ONLY revoke (as context menu works); no edit; no details; no showing the revoked; expired. this is missing from the work allegedly done before" | The page shows none of D70: no state filter, no detail panel, no way to change the limits, no visible row menu. Read as a report that D70 is missing, not as a new request. See 2.1. |
| S2 | `DataSet details.jpg` | Console, catalog browser, 11 Dec 09:59, the dataset table (`DatasetList.vue`) | "Still only contest menu - no “…” at the end of lines." | "contest" is read as "context". The rows have no visible menu button; the actions are reachable by right-click only. See 2.1. |
| S3 | `DataSet details.jpg` | Console, catalog browser, the detail of the opened dataset (`DatasetDetail.vue`) | "Allow the dataset details part to a) maximize - hide the namespace and other datasets info. b) “detachable” - open on separate screen to give it more space when more “exploration” needed" | The dataset detail can (a) take the whole page and (b) be opened in a window of its own. What "separate screen" means exactly: Q3. |
| S4 | `DataSet details2.jpg` | Console, catalog browser, header of a namespace with a ten-line description (`NamespaceHeader.vue`) | "Put Linked sandbox info first - one line. Put Description underneath, but show max 3 lines, the rest on hover and button/icon to “unfold” and show the whole description." | The short fact comes first on one line. The description is below it, cut after three lines, with the full text on hover and a control that unfolds it. |
| S5 | `DataSet details_SQL query.jpg` | Console, Replicas page, *Preview* tab, the SQL box with `SELECT * FROM p8rep.rows order by name desc` and a syntax error that lists parser tokens | "The “.rows” seems to cause the issue. Just preview (no SQL custom statement) works ok. So perhaps some parsing ??" | The statement the box itself suggested fails for the dataset named `rows`. Cause found: 2.4. The error text is a second problem: 2.5. |
| S6 | `Pop-up warning.jpg` | Console, confirmation *Drop the dataset p8check.ex_events*, arrow at the title | "Visually differentiate the dataset name from the rest. ON ALL DIALOGS, not just this one." | Meant generally. The name of the object a dialog is about looks different from the words around it. |
| S7 | `Pop-up warning.jpg` | Same dialog, arrow at the body text | "This should be better formatted - for easier readability. Emphasize the caviat - separate line,bold." | The body is one run of three sentences. The caveat ("This cannot be undone.") gets a line of its own, in bold. |
| S8 | `Pop-up warning.jpg` | Same dialog, arrow at the red *Drop dataset* button | "THIS MUST NOT BE DEFAULT ON ENTER !!" | Pressing *Enter* must not run the destructive action. |
| S9 | `Pop-up_warning_general comments.jpg` | Console, confirmation *Drop the namespace p8check* | "FOR ALL THESE WARNING OR CONFIRMATIONS: Formatt better. Visually differentiate the warning, the info part. Never make the button which is “destructive” as the default on ENTER" | S7 and S8 stated for every warning and confirmation: the information and the warning are told apart, and a destructive button is never the default. |
| S10 | (in words) | Designer, *Select Dataset* dialog (`StoreDatasetDialog`) | "for Designer - the dialog "Select Dataset" which shows details about particular dataset. If it does not cost too much to get the info, then show also the estimated number of rows in the particular dataset. Besides current name, description, etc.. If it costs, then allow to get the info (again, approx) via an action." | The detail of a dataset shows its estimated number of rows: always if cheap, otherwise on request. Cost found: 2.9. |

All nine written comments were readable. Two readings are not certain: "contest menu" (S2) and "separate screen" (S3).

---

## 2. The changes, by rule

### 2.1 What D70 asked for is in the code; the Server in the screenshots did not run it (S1, S2)

This section is a check, not a new specification. D70 ([§10.6](10-components-and-apis.md#106-server-console-data-store-pages) *API tokens*) stands as decided.

**What the code shows** (checked at `d582a057aea`).

| D70 item | In the code | File |
|---|---|---|
| State filter *Active*, *Expired*, *Revoked*, *All*, with counts; *Active* first | Present, as four chips above the table. Shown when the list is loaded and holds at least one token. | `WEB/server/data-store/views/TokensView.vue`, `store/tokens.ts` |
| Detail panel, opened by a click on a row | Present, as the right panel of the page: owner, access, each namespace on its own line, expiry, created, created by, state, both limits, last use. | `WEB/server/data-store/components/tokens/TokenDetail.vue` |
| *Revoke* and *Change limits* in the panel | Present, for a token that is still active. An expired or revoked token has neither. | `TokenDetail.vue`, `TokenLimitsDialog.vue`, `TokenDialogs.vue` |
| Row menu button | Requested from the table (`actionsMenu`) when at least one listed token can be revoked. Its column sticks to the right edge. | `TokensList.vue`, `WEB/server/data-store/assets/scss/_actions-column.scss` |
| Sticky menu column on the other tables | The same rule covers three tables: tokens, replicas, catalog datasets. | `_actions-column.scss` |
| The Console's minimum width of 1300 px lifted for the store's pages | Present (`body:has(clover-data-store) .container { min-width: 0 }`). | `WEB/server/data-store/assets/scss/main.scss` |

Nothing was found that would hide these at run time: no feature flag, no extra permission, no other route. The API tokens page is the `tokens` view of the one web app (`DataStoreApp.vue`), named by its host page.

**Why the screenshots do not show it** (a conclusion, with one observation that supports it).

- The screenshots were taken at 09:59 and 10:08 on 11 December. The commits that add the state filter, the panel and the limits dialog (`e84f1026b6a`) and merge them (`d582a057aea`) are dated 10:16 and 10:17 the same day.
- The row-menu fixes (`09c74d81d3d`, `851006958c4`, 10 December) are on the tokens branch. They are not ancestors of `f65d381964e`, the commit the demo WAR of 10 December was built from. They reached the main store branch only with the merge of 10:17.
- Observation: `API_tokens.jpg` shows "1,000 requests per minute". Commit `09c74d81d3d` changed that text to "1,000 per minute". So the Server in the screenshot ran code from before the first row-menu fix.
- `DataSet details.jpg` shows the D69 changes (count tags, the SQL fold, "rows loaded"), which fits a WAR built from `f65d381964e`.

So both comments most likely describe a Server that did not have the code yet. They are not proof that the code is wrong, and not proof that it is right: the build's own report says the tokens page "hasn't been seen in a browser yet".

**What remains uncertain about S2.** The fix makes the menu column stick to the right edge of a table that is wider than its box. Whether "wider than its box" was the reason the button was out of sight on the product owner's window is not proven. The screenshots are about 1,500 px wide (3,012 image pixels, read as a double-density screen), well above 1280 px, and the last column still has spare room in both tables. If the button was missing for another reason, the sticky column does not help. This must be looked at on a Server before anything else (V1).

**Tables with a row menu, and whether the fix covers them.**

| Table | File | Row menu | Covered by the sticky rule |
|---|---|---|---|
| API tokens | `TokensList.vue` (`tokens__table`) | Yes, when a token can be revoked | Yes |
| Replicas | `WEB/server/data-store/components/replicas/ReplicasList.vue` (`replicas__table`) | Yes, always | Yes |
| Catalog, datasets of a namespace | `WEB/server/data-store/components/catalog/DatasetList.vue` (`catalog__dataset-table`) | Yes, when the user may act on at least one dataset | Yes |
| Catalog, namespace list | `NamespaceList.vue` (`catalog__namespace-table`) | No menu and no right-click menu. The namespace actions are the menu button in the namespace header, visible in `DataSet details.jpg` at the top right. | Not needed. Whether a namespace row should have its own menu: Q2. |
| Run *Data* tab: datasets, replicas | `RunDatasets.vue`, `RunReplicas.vue` | No row menu; buttons in the row | Not needed |
| *Access* tab: grants, row policies | `AccessGrantsSection.vue`, `AccessPoliciesSection.vue` | No row menu; buttons in the row | Not needed |
| Refresh history, snapshots, schema, storage | `ReplicaRefreshes.vue`, `ReplicaSnapshots.vue`, `DatasetSchemaTab.vue`, `DatasetStorageTab.vue` | A search found no `actionsMenu` in them | Not needed |

The sticky rule names its three tables by class. A fourth table with a row menu would not get it. Proposed: one class for "a store table with a row menu", and a unit test that every `CloverTable` of the store with `actionsMenu` carries it.

**Effort and risk.** Small: a look at a running Server, and a fix only if the button is still missing. Risk: the cause is not the one assumed.

**Test.** By hand, on a Server built from `d582a057aea` or later, at the product owner's window width and at 1280 px: the menu button is visible in every row of the three tables without scrolling; the tokens page shows the chips, the panel, *Change limits* and *Revoke*. The Selenium tests of the three pages assert that the button of the first row lies inside the visible area of the page.

### 2.2 A detail can take the whole page, and can be opened in a window of its own (S3)

**Rule.** Where a page shows a list and the detail of one entry together, the detail has two controls: *Maximise*, which hides the list and everything else of the page until *Restore*, and *Open in a new window*, which opens the same detail alone in another browser window.

**What was found.**

- The dataset detail sits under the dataset list, at most 75 % of the height of the right side (`.catalog__dataset-detail` in `WEB/server/data-store/assets/scss/_catalog.scss`). Its header has only a close button (`DatasetDetail.vue`). In `DataSet details.jpg` the list above it shows three of five datasets.
- The catalog page reads one address parameter, `?namespace=` (`requestedNamespace` in `WEB/server/data-store/utils/catalogUtils.ts`). No address opens a dataset, and the address does not change when the user selects one.

**What changes.**

- *Maximise* in the header of the dataset detail, beside the close button. Maximised, the detail fills the page of the catalog: the namespace list, the namespace header, the filter and the dataset list are hidden. The header keeps the full name `namespace.dataset`, so the user still sees where they are. *Restore* brings the page back; so does *Esc*. Closing the detail also restores.
- The state is kept while the page is open. The next dataset opens in the normal layout.
- *Open in a new window* beside it. It opens the catalog address with the namespace and the dataset, and a mark that the detail starts maximised. For this the page reads a second parameter (`dataset`) and a third for the maximised start.
- The new window is an ordinary Console page: the same session, the same rights, the same REST calls. Each window loads its own data; nothing is shared between them.
- Tabs, the SQL box and its result work as before in both.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, catalog, dataset detail | `WEB/server/data-store/components/catalog/DatasetDetail.vue`, `DatasetsPanel.vue`, `views/CatalogView.vue`, `_catalog.scss` | Fixed share of the page. Change. |
| Console, Replicas page, detail of a replica | `WEB/server/data-store/views/ReplicasView.vue`, `ReplicaDetail.vue` | The right panel of a resizable layout: it can be widened by dragging, not maximised, and no address opens a replica. Does not comply, if the rule is general (Q3). |
| Console, API tokens, detail of a token | `TokensView.vue`, `TokenDetail.vue` | The same layout. The panel is a short list of facts with nothing to explore. Proposed: no change. |
| Console, run *Data* tab, preview of a run dataset | `WEB/server/data-store/components/run/RunDatasets.vue` | Lives inside the execution history, which is not the store's page. Proposed: no change; the catalog link of the run namespace leads to a page that has both controls. |
| Designer, preview and dialogs | `GUI/jface/dialogs/StorePreviewDialog.java` and others | Separate windows already; they can be resized and maximised by the window system. Complies. |

**Effort and risk.** Medium. Risk: the new window still shows the Console frame (menu and header), because the host page is the Console's; a window without the frame needs a host page of its own (Q3). A second address parameter must not open a dataset the user may not read (the page already handles a refused read).

**Test.** Unit: `catalogView.flow.spec.ts` (maximise hides the lists, restore and *Esc* bring them back, the address with `dataset` opens the detail, an unknown dataset shows the list with a message). Selenium at 1280 × 800: maximised, the rows table reaches the bottom of the window.

### 2.3 Short facts first; a long text is cut at three lines and can be unfolded (S4)

**Rule.** In a header or a list of facts, the short facts come first, on one line. A text that can be long, such as a description, is below them over the full width, shows at most three lines, and has a control that unfolds the whole text. The hover of the cut text shows the whole text.

**What was found.** The namespace header shows *Description* first and *Linked sandbox* beside it, in one wrapping row (`.catalog__namespace-facts`). The description keeps its line breaks (D69, 2.3) and has no limit of height, so ten lines push the dataset list down by ten lines. The store has a component that measures whether a text is cut (`WEB/server/data-store/components/CutText.vue`), for one line only.

**What changes.**

- Namespace header: first line *Linked sandbox*, and on the same line the other short facts the header has (*State*, *Expires* or *Data dropped*). Below, *Description*.
- The description shows three lines at most. When more is cut: *Show all* after it, which unfolds the text in place; *Show less* folds it again. The control is a text link with a chevron, reachable by keyboard.
- The hover of the cut text shows the whole description, with its line breaks. Unfolded, there is no hover.
- A description of three lines or fewer shows no control and no hover.
- "Three lines" counts the lines on screen: a long line that wraps counts as several.
- Folded again when another namespace or dataset is selected.
- This keeps the hover rule of §10.9: nothing is only in the hover, because the control shows the same text.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, namespace header | `WEB/server/data-store/components/catalog/NamespaceHeader.vue`, `_catalog.scss` | Description first, no limit. Change. |
| Console, dataset detail, facts under the name | `WEB/server/data-store/components/catalog/DatasetDetail.vue` | *Description* first, *Key* beside it, no limit. The same problem; here it takes height from the tabs. Change: *Key* first, description below, three lines. |
| Console, replica *Overview*, description of each member | `WEB/server/data-store/components/replicas/ReplicaOverview.vue` | Full text among other facts. Change, if the rule is general (Q4). |
| Console, API tokens detail | `TokenDetail.vue` | No long text. Complies. |
| Console, list rows (namespace list, dataset table, replicas table) | `NamespaceList.vue`, `DatasetList.vue`, `ReplicasList.vue` | One line, cut, full text on hover (D69, 2.2). Complies; a row has no unfold. |
| Console, description shown in a dialog while it is edited | `DescriptionDialog.vue` | An editing field. Not covered. |
| Designer, detail pane of *Select Dataset* | `GUI/datastore/StoreCatalogTree.java` (`Detail`), `GUI/jface/dialogs/StoreDatasetDialog.java` | `Description: …` is the second line and wraps without limit, above the other facts and the fields table. Not checked how a 1,000-character description looks. Proposed: the same order (short facts first, description last) and a limit of three lines with the rest in the hover; see Q4. |
| REST, MCP | – | The full text is delivered. Complies. |

A description may have up to 1,000 characters (`CatalogRules.MAX_DESCRIPTION_LENGTH`).

**Effort and risk.** Small. Risk: none.

**Test.** Unit: a shared component for a clamped text (two lines: no control; ten lines: three shown, *Show all* unfolds, hover holds the whole text). `catalogView.flow.spec.ts` for the order of the facts. Selenium at 1280 × 800: with a ten-line description the dataset list starts within the first half of the page, and *Show all* moves it down. (Corrected on 11 December 2026: the first third, as first written, cannot be met at this height, because the namespace header alone takes 43% of it.)

### 2.4 A statement the product writes always runs: names are quoted where SQL needs it (S5)

**Rule.** Wherever the product writes or suggests Dataset SQL, a namespace, dataset or field name that the SQL parser would not accept as written is put in double quotes. A user never gets an error from a statement they did not write.

**The cause** (checked).

- Dataset SQL is parsed by Calcite's standard parser (`StoreSqlCompiler.PARSER_CONFIG` in `cloveretl.server/src/main/java/com/cloveretl/server/datastore/query/StoreSqlCompiler.java`): double quotes for quoting, default conformance. The class comment says it: "Quoting is needed only for a name that is a reserved word or contains other characters than letters, digits and `_`."
- `ROWS` is a reserved word of that parser. So `p8rep.rows` cannot be parsed; `p8rep."rows"` can. That `ROWS` is reserved is known of the library and fits the message in the screenshot ("Encountered ". rows" at line 1, column 20"); it was not run.
- The Console writes the statement of the box without quotes: `` `SELECT * FROM ${dataset}` `` (`WEB/common/components/dataStore/DatasetQueryBox.vue`, twice). So the box suggested a statement that cannot run. The product owner only added `order by name desc`; the statement would have failed without it too.
- The plain preview works because it is a structured read ([§10.3](10-components-and-apis.md)), which takes the dataset name as a value and never parses it as SQL.
- The name rules do not know reserved words: `CatalogRules.checkName` (`cloveretl.server/src/main/java/com/cloveretl/server/datastore/catalog/CatalogRules.java`) accepts any name of letters, digits and `_`. Datasets named `rows`, `order`, `user`, `group`, `values` and fields named `date`, `time`, `year`, `value`, `position` can all be created, and each needs quotes in SQL.

**What changes.**

- The Server gets one function that says how a name is written in Dataset SQL: as it is, or in double quotes when it is a reserved word of the parser or is not a plain name. The list of reserved words comes from the parser itself, not from a copy.
- The Server hands the ready form to the clients, so that no client keeps a list of its own: a field such as `sqlName` beside `qualifiedName` of a dataset (`p8rep."rows"`) and beside the name of a field, in the REST answers and in the Designer's web service views. See Q5 for the alternative (always quote).
- Console: the box is filled in with `SELECT * FROM <sqlName>`.
- Designer, *Edit SQL query*: a double click inserts the SQL form of the namespace, dataset or field.
- A client that talks to a Server without the new field writes the plain name, as today.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, query box, first statement and the statement after a change of dataset | `WEB/common/components/dataStore/DatasetQueryBox.vue` (used by the catalog *Data* tab and the replica *Preview* tab) | Unquoted. Does not comply. |
| Designer, *Edit SQL query*, double click on a namespace, dataset or field | `GUI/jface/dialogs/StoreQueryDialog.java` (`insert(namespace.name())`, `insert(dataset.qualifiedName())`, `insert(field.field().name())`) | Unquoted. Does not comply. |
| Designer, filter editor of `StoreReader`, double click on a field | `GUI/datastore/StoreValidation.java` (`filterFieldName`) | Quotes a name that is not plain or is a keyword of the filter language. Complies. The filter language has its own small parser and keyword list (`StoreFilterParser`), so `rows` needs no quotes there. |
| Server, structured read and plain preview | `cloveretl.server/src/main/java/com/cloveretl/server/datastore/read/` | Names are values, not SQL text. Complies (a conclusion from the screenshot and the code). |
| Server, SQL the store sends to its own database | `StoreSqlCompiler.java`, `StoreSqlRenderer.java` | Physical names are quoted by the database dialect. Complies. |
| Server, statements a database replica sends to its source | `cloveretl.server/src/main/java/com/cloveretl/server/datastore/replica/ReplicaDatabaseSource.java` | Quoted with the source's own quote. Complies; it is not Dataset SQL. |
| Server, row policies | `read/StoreRowPolicies.java` | Not checked which language a policy's condition is stored and compiled in. To check in the package. |
| `StoreQuery`, `StoreWriter` with a statement, REST `POST /query` | – | The user's own text; the product writes none. The error text matters here: 2.5. |
| Examples in hints, messages and the specification | Console hint under the box; Designer hint of the SQL dialog; [§10.2](10-components-and-apis.md) | None says that a reserved word needs quotes. Add one sentence to the hint of the Designer's SQL dialog and to §10.2. |
| MCP `store_query`, `store_describe` | not found in the code of this branch | When built: `store_describe` returns the SQL form of the names. |
| Creating a namespace, dataset or field whose name is a reserved word | `CatalogRules.checkName`; Console *Create namespace*; Designer *Select Dataset* ("New dataset in the selected namespace"); `StoreWriter` with *Create if missing*; `StoreOperation` CREATE; replica members, whose names come from the source | Accepted without a word. See Q6. |

**Effort and risk.** Small in the Console and the Designer once the Server delivers the SQL form. Medium on the Server: one more member in the REST schema and in the web service types, with the "older Server" case. Risk: none for stored graphs; a statement that works today keeps working.

**Test.** Unit, Server: the function for a plain name, a reserved word in any case, a name with other characters; a statement built from its output parses, for every reserved word of the parser. Unit, Console: `datasetQuery.spec.ts` (the box of a dataset named `rows` holds `p8rep."rows"`). Unit, Designer: the inserted text for a reserved dataset and field name. By hand: the case of the screenshot runs.

### 2.5 A syntax error says what is wrong, not what the parser expected (S5)

**Rule.** The message of a statement that cannot be parsed gives the position, names what was found there, and says what to do when the store knows it. It does not list parser tokens. This is *Failures explain themselves* of §10.9, applied to SQL errors on every path.

**What was found.** `StoreSqlCompiler.parse` answers `"Syntax error: " + e.getMessage()` with Calcite's message, which lists every token the parser would have accepted: about 50 in the screenshot, among them `<BRACKET_QUOTED_IDENTIFIER>` and `<BIG_QUERY_BACK_QUOTED_IDENTIFIER>`. The same text goes to the Console box, to the Designer (*Validate*, preview, the component at run time), to REST `/query` and to the graph log. The Console box finds the position by searching the message for "line N, column M" (`DatasetQueryBox.vue`).

**What changes.**

- The message becomes: `Syntax error at line 1, column 20, near ". rows".`
- When the word at the position is a reserved word, a second sentence: `"rows" is a reserved word of Dataset SQL. As a name, write it in double quotes: "rows".`
- The list of expected tokens is dropped from the message. It stays available in the Server log at debug level.
- The words "line N, column M" stay in the message, so the position mark of the Console and the cursor of the Designer keep working. Better: the answer carries line and column as values of their own, and the clients stop reading them out of the text. The Designer's check already has them as values (`QueryCheck`); the REST error does not, as far as checked.
- The Console shows the position once. Today the message says "at line 1, column 20" and the line under it says "Position in the statement: line 1, column 20" again.
- Other messages of the compiler pass Calcite's text on unchanged too (`validationError`, last line: every validation error that is not "not found"). They were not read one by one. The package samples them: unknown field, wrong type, ambiguous name.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Server, parse error of Dataset SQL | `cloveretl.server/src/main/java/com/cloveretl/server/datastore/query/StoreSqlCompiler.java` (`parse`) | Calcite's text with the token list. Does not comply. One change covers every client. |
| Server, validation errors | the same file (`validationError`) | "Unknown dataset …" is the store's own text and complies. The rest is Calcite's text; to sample. |
| Server, filter errors | `read/StoreFilterParser.java` | The store's own messages with a character position. Complies, as far as read. |
| Console, query box | `WEB/common/components/dataStore/DatasetQueryBox.vue` | Shows the Server's text; position twice. Change the second point. |
| Designer, *Validate* and *Preview* in the SQL dialog; `StoreQuery` at design time and run time | `GUI/datastore/StoreValidation.java`, `GUI/jface/dialogs/StoreQueryDialog.java` | Show the Server's text. Change with the Server. |
| REST `POST /query`, MCP `store_query` | – | The same text. An application that shows it to its user gains the same. |

**Effort and risk.** Small. Risk: a test or a client that matches the old text.

**Test.** Unit: `StoreSqlCompiler` tests for a reserved word as a dataset, as a field, after a dot and alone; for a plain typing error (`SELEC`); no message contains `<` followed by capitals or "Was expecting". Unit, Console: the position is shown once.

### 2.6 The name of the object stands out (S6)

**Rule.** In the title and the text of a dialog, the name of the object the dialog is about (a namespace, a dataset, a replica, a token, a user, a sandbox, a row policy) has a look of its own, the same in every dialog.

**What was found.** Every dialog of the store builds its title and text as one string with the name filled in (`t("…", { name })`), so the name looks like the words around it. The Console's Data Manager shows how the Console does it elsewhere: the name is a slot of the text, in bold (`i18n-t` in `WEB/standalone/data-manager/components/configuration/basicSettings/DeleteDialog.vue`).

**What changes.**

- One small component for an object name, used wherever a dialog names its object. Proposed look: the name in a fixed-width font on a light grey ground, so that it stands out in a bold title and in plain text alike, and its start and end are clear (`p8check.ex_events`). Bold alone does not work in a title, which is bold already. See Q7.
- Titles and texts name the object through that component (a slot of the translated text), not inside the string.
- A long name wraps inside the dialog and is never cut.

**Where it applies.** Every dialog of the store that names an object. Checked in the four locale files (`WEB/server/data-store/locales/`).

| Dialog | Names | File |
|---|---|---|
| *Drop the dataset {name}*, *Empty the dataset {name}* | dataset | `CatalogDialogs.vue`, `CatalogConfirmDialog.vue` |
| *Drop the namespace {name}*, *Unlink {name} from its sandbox* | namespace, sandbox | `CatalogDialogs.vue` |
| *Edit the description of {name}* (namespace and dataset) | namespace or dataset | `DescriptionDialog.vue` |
| *Link {name} to a sandbox*, *Extend the expiry of {name}* | namespace | `NamespaceLinkDialog.vue`, `NamespaceExtendDialog.vue` |
| *Revoke the grant of {principal}*, the grant dialog | user or group, dataset | `AccessGrantsSection.vue`, `AccessGrantDialog.vue` |
| *Add a row policy to {name}*, *Drop the row policy {name}* | dataset, policy | `RowPolicyDialog.vue`, `AccessPoliciesSection.vue` |
| *Revoke the API token {name}?*, *Change the limits of {name}*, *Your new API token*, *Close without copying?* | token, owner | `TokenDialogs.vue`, `TokenLimitsDialog.vue`, `TokenSecretDialog.vue` |
| *Release the run namespace {name} now?*, *Extend the retention of {name}*, *Publish a dataset of {name}* | run namespace | `RunDataDialogs.vue`, `RunExtendDialog.vue`, `RunPublishDialog.vue` |
| *Purge data*, *Delete replica*, *Roll back*, *Refresh now*, *Edit replica* | replica | `ReplicaDialogs.vue`, `ReplicaConfirmDialog.vue`, `ReplicaRollbackDialog.vue`, `ReplicaRefreshDialog.vue`, `ReplicaEditDialog.vue` |

Found on the way: the five replica dialogs do not name the replica in the title at all, only in the text, and *Refresh now* and *Edit replica* were not checked for the text. §10.9 says a confirmation "names the object". Proposed: every title names its object.

Other places:

| Place | Today |
|---|---|
| Console, messages after an action ("The dataset … was dropped.") | Plain strings through the Console's message area. Whether the comment covers them: Q7. |
| Console, headers of pages and panels (namespace header, dataset detail, replica header, token panel) | The name is the heading, larger and bold. Complies. |
| Designer dialogs of the store | Titles checked name no object ("Data Store dataset", "Definition of …", "Indexes", "Retention period"). The detail pane shows the name in bold on a line of its own. Messages such as "Loading the fields of p8check.x..." name it inline. Proposed: no change now; a rule for §10.10 (section 3). The title of the preview dialog was not checked. |
| REST, MCP | Messages are plain text. Nothing to do. |

**Effort and risk.** Small to medium: about 25 texts change shape, and the tests that assert them. Risk: none.

**Test.** Unit: the flow specs of each dialog assert that the name is rendered by the name component. One test walks the locale files and fails when a dialog title or text holds `{name}` as plain text.

### 2.7 A confirmation tells apart what happens and what cannot be taken back (S7, S9)

**Rule.** A confirmation has three parts, each on its own: the title, which says the action and names the object; the information, which says what is lost or changed; the warning, on a line of its own and in bold, which says what cannot be undone. The body does not repeat the title.

**What was found.** The two confirmation components of the store (`CatalogConfirmDialog.vue`, `ReplicaConfirmDialog.vue`) take one `text` and show it as one paragraph. In `Pop-up warning.jpg` it reads: "Drop the dataset p8check.ex_events? Its rows, schema, description, grants and row policies are deleted. This cannot be undone." The first sentence repeats the title word for word.

**What changes.** One confirmation component for the whole store, with the parts as separate inputs. For the dialog of the screenshot:

```
Drop the dataset  p8check.ex_events                              [x]

Its rows, schema, description, grants and row policies are deleted.

(the list of runs the action waits for, where there is one)

(!) This cannot be undone.                      <- own line, bold, warning mark

                                          [ Drop dataset ]  [ Cancel ]
```

- Information: plain text. A list of several things that are lost may be a short bulleted list when it has more than four items; otherwise one sentence.
- Warning: bold, with the Console's warning mark, separated by space. The Console has a message component with a warning look (`CloverMessage`); it is used if it fits a dialog, otherwise a bold line.
- A confirmation that can be undone has no warning line and does not invent one. *Purge data* today says no "cannot be undone" although the data is gone until the next refresh; its warning would be "Jobs that read it meanwhile get no data."
- Each text is split in the locale files into `info` and `warning`.

**Where it applies.** Every confirmation of the store (all checked in the code):

| Confirmation | Opened from | Today's text has a caveat | File |
|---|---|---|---|
| Drop a dataset | Catalog, row menu | "This cannot be undone." | `CatalogDialogs.vue` |
| Empty a dataset | Catalog, row menu | "This cannot be undone." | `CatalogDialogs.vue` |
| Drop a namespace (two texts: shared, scratch with its datasets) | Catalog, header menu | "This cannot be undone."; "Only an empty namespace can be dropped." | `CatalogDialogs.vue` |
| Unlink a namespace from its sandbox | Catalog, header menu | "Users who reach it only through … lose their access." | `CatalogDialogs.vue` |
| Revoke a grant | *Access* tab | "They lose the access this grant gives." | `AccessGrantsSection.vue` |
| Drop a row policy | *Access* tab | "The users it applies to then see the rows it hid … This cannot be undone." | `AccessPoliciesSection.vue` |
| Revoke an API token (two texts) | Tokens page: row menu, panel | "This cannot be undone." | `TokenDialogs.vue` |
| Close the secret of a new token without copying | Tokens page | "it cannot be shown again" | `TokenSecretDialog.vue` |
| Release a run namespace now | Run *Data* tab | "This cannot be undone." | `RunDataDialogs.vue` |
| Purge the data of a replica | Replicas page | None marked | `ReplicaDialogs.vue`, `ReplicaConfirmDialog.vue` |
| Delete a replica | Replicas page | "This cannot be undone." | `ReplicaDialogs.vue` |
| Roll back a replica to a snapshot | Replicas page | None; has a choice of snapshot | `ReplicaRollbackDialog.vue` |

No confirmation was found for deleting a snapshot or removing a single item elsewhere; a search for further destructive buttons found only the row buttons of the *Access* tab, which open the confirmations above.

Other places:

| Place | Today |
|---|---|
| Console, forms with a warning inside (*Refresh now* with *Full*, *Edit replica*, *Change the limits*) | Hints under the fields. Not confirmations. Whether a hint that warns should get the same warning look: Q8. |
| Designer | No confirmation of a destructive action was found in the store's dialogs: the message boxes are information or errors with one *OK* button. `StoreOperation` with DROP, TRUNCATE or DROP_NAMESPACE is not confirmed at design time; it runs when the graph runs. Proposed: no dialog; the description of the attribute (D69, 2.11) carries the warning. Rule for §10.10 in section 3. |
| REST, MCP | An API does not confirm. MCP tools that write are marked as such ([§10.5](10-components-and-apis.md)). Nothing to do. |

**Effort and risk.** Small to medium. One component replaces two; 12 texts are split. Risk: tests that assert the old one-paragraph text.

**Test.** Unit: the component (title, information, warning in separate elements; no warning element when there is no warning; the body never starts with the title's words). The flow specs of the 12 confirmations. Selenium: each confirmation fits 800 px height with a list of ten waiting runs.

### 2.8 A destructive action never runs on Enter (S8, S9)

**Rule.** In a dialog whose confirming button destroys or revokes something, *Enter* does not confirm. When the dialog opens, the keyboard focus is on *Cancel*. The action runs only by a click on its button, or by *Enter* or *Space* after the user moved the focus to it.

**How the Console decides it today** (checked).

- The shared dialog `WEB/common/components/componentLibrary/dialog/CloverDialog.vue` puts the focus on the dialog itself when it opens and listens for keys on the whole document. On *Enter* it emits `submit`, unless the focus is in a multi-line field, on a button or on a link, or a drop-down is open.
- Both confirmation components of the store wire that event to the action: `@submit="emit('confirm')"`. So with the dialog just opened, *Enter* drops the dataset. This is what the product owner saw.
- The same wiring is in the Console's own delete dialogs outside the store (`WEB/standalone/data-manager/components/configuration/basicSettings/DeleteDialog.vue`, `WEB/standalone/wrangler/components/dialog/DeleteDialog.vue`). It is the Console's habit, not a slip of the store.

**What changes.**

- The one confirmation component of 2.7 does not listen to `submit`. It puts the focus on *Cancel* when it opens. *Enter* then presses *Cancel* (the shared dialog leaves *Enter* on a button to the browser). *Esc* closes, as today.
- The shared dialog is not changed. The fix is in one place of the store, and every confirmation of the table in 2.7 gets it by using the component.
- *Roll back* is its own dialog with a normal (not red) button and *Enter* confirms it once a snapshot is chosen. It changes what every reader gets. Proposed: treat it as destructive (Q9).
- Forms that create or save (*Create namespace*, *Edit the description*, *Create token*, *Change the limits*, *Extend*, *Link*, *Publish*, *Refresh now*) keep *Enter* as "confirm". They destroy nothing.
- The order of the buttons (the red button left of *Cancel*) is the Console's and stays.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, the 11 confirmations of 2.7 that use the two confirmation components | `CatalogConfirmDialog.vue`, `ReplicaConfirmDialog.vue` | *Enter* confirms. Does not comply. |
| Console, *Roll back* | `ReplicaRollbackDialog.vue` | *Enter* confirms. See Q9. |
| Console, *Close without copying?* (loses the secret of a new token) | `TokenSecretDialog.vue` | Uses the confirmation component, so *Enter* loses the secret. Fixed with the component. The secret dialog itself wires *Enter* to "close", which opens this question; to check that two presses of *Enter* cannot lose the secret. |
| Console outside the store (Data Manager, Wrangler delete dialogs) | named above | The same behaviour. Outside the store; a proposal to the Console team (Q9). |
| Designer | – | No destructive confirmation found (2.7). The Designer's message dialogs take the index of the default button, so the rule is easy to keep when one is added. Rule for §10.10. |

**Effort and risk.** Small. Risk: none; a user who relied on *Enter* must now click.

**Test.** Unit: the confirmation component (after opening, *Enter* does not emit `confirm`; the focus is on *Cancel*; a click on the red button confirms). The flow specs of drop, empty, revoke, release, purge, delete assert that *Enter* calls no API. A test that fails when a `CloverDialog` of the store has both a `destructive` button and a `submit` handler.

### 2.9 The Designer shows the estimated number of rows of a dataset (S10)

**Rule.** Where the Designer shows the facts of a dataset, it shows its number of rows as the Console's catalog does: an estimate, marked as one.

**What it costs** (checked).

- The Console's *Rows (est.)* is the database's own estimate from its statistics, never a count: `pg_class.reltuples` on PostgreSQL, `ALL_TABLES.NUM_ROWS` on Oracle, `sys.partitions` on SQL Server (`rowEstimatesSql` in `cloveretl.server/src/main/java/com/cloveretl/server/datastore/tree/StoreTreeSql.java`). One statement reads the estimates of all datasets of a namespace.
- Three special cases, decided in `DataStoreService.summaries`: a dataset with a row policy shows no number (the estimate would count rows the user may not see); a table without statistics that is small (up to a configured size) is counted exactly; a larger one without statistics shows no number.
- The Designer's catalog is loaded by `DataStoreDesignerViews.listNamespaces`, which calls `DataStoreService.listDatasetSummaries` for every namespace. That is the same call the Console's dataset list uses. It already returns the rows, whether they are exact, and the reason when hidden. The Designer view copies name, description, level and snapshot time and drops the rest.
- So the Server does this work today each time the Designer opens the dialog, and throws the result away. Showing the number costs no extra statement. What it needs is three optional members in the web service type of a listed dataset (`StoreDatasetInfo` in `cloveretl.gui.server/wsdl/CloverServerWS.wsdl` and the Server's copy): the rows, whether exact, why hidden.
- The operation for one dataset (`getStoreDataset`) does not read the storage figures. `DataStoreService.describeDataset` would, but it counts exactly, which can be slow on a large table. It is not needed: the list has the number.

**Recommendation: always shown, no action.** An action ("Estimate rows") would cost the user a click to get what the Server has already computed.

**What changes.**

- The detail of a dataset gets a line after *Key*, in the format of D69, 2.9:

```
Rows: about 2.4 million        (an estimate)
Rows: 15                       (counted)
Rows: not shown, a row policy filters this dataset
Rows: not known yet            (the database has no statistics)
```

- The wording and the rounding are the Console's (`rowsText` in `WEB/server/data-store/composable/useCatalogFormat.ts`), so both show the same words for the same dataset.
- A Server older than the new members sends none: the line is left out. An older Designer with a newer Server: the members are optional elements; that an older client ignores them is expected of the generated client and not checked.
- The number is as old as the load of the tree. The dialog loads the tree when it opens, so no refresh control is proposed.
- An estimate can be off: `DataSet details.jpg` shows "about 12" for a dataset whose *Data* tab says "All 15 rows". It follows the database's statistics (B31 and B32 in `OPEN-ITEMS.md` are about the same figure). The label says "about".

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, *Select Dataset*, detail of a dataset | `GUI/datastore/StoreCatalogTree.java` (`detail`), `GUI/jface/dialogs/StoreDatasetDialog.java` | Kind, description, schema version, key, snapshot. No rows. Change. |
| Designer, hover of a dataset in the catalog tree (*Select Dataset* and *Edit SQL query*) | `StoreCatalogTree.tooltip(DatasetNode, …)` | Description and snapshot. Proposed: add the rows line; the SQL dialog has no detail pane, so the hover is its only place. |
| Designer, tree label of a dataset | `StoreCatalogTree.label` | Name, "replica", snapshot. Proposed: no change; the label stays short. |
| Designer, info line of the preview ("First 100 rows; …") | `GUI/datastore/StorePreview.java` (`infoLine`) | Says what is loaded. The Console's *Data* tab says "100 of about 2,400,000 rows". Proposed: the same, where the number is known (Q10). |
| Designer, hover of a store component in the graph | – | Not found in the store's code; the standard hover of a component. No change. |
| Designer, detail of a namespace | `StoreCatalogTree.detail(NamespaceNode)` | Kind, description, number of datasets. Complies. |
| Server, Designer views | `cloveretl.server/src/main/java/com/cloveretl/server/datastore/DataStoreDesignerViews.java` (`DatasetView`), web service types, `cloveretl.gui/src/com/cloveretl/gui/plugin/runtime/DataStoreViews.java`, `cloveretl.gui.server/src/com/cloveretl/gui/server/runtime/AbstractServerRuntimeDelegate.java` | Drops the figure. Change. |
| Console, catalog | `DatasetList.vue` | Complies. |
| REST `GET /namespaces/{ns}/datasets`; MCP `store_list` | – | REST complies. [§10.5](10-components-and-apis.md) already asks `store_list` for the row count estimate. |

Size and last write are in the same summary and could be shown at the same price. Not asked for: Q10.

**Effort and risk.** Small to medium: the web service type and its generated classes on both sides, as for the preview limit of D69. Risk: none for an older Server.

**Test.** Unit, Server: `DataStoreDesignerViewsTest` (estimate, exact, row policy, no statistics). Unit, Designer: `StoreCatalogTreeTest` (the four wordings; no line from an older Server). Integration: `CloverServerWSImplDataStoreDesignerTest`. By hand in the Designer.

---

## 3. Proposed additions to the standing rules

### 3.1 Additions to §10.9 "Rules for every web page"

The wording is a proposal. The same lines go into `WEB/server/data-store/AGENTS.md`.

| Group in §10.9 | New rule | From |
|---|---|---|
| Layout and states | **A detail can have the page.** Where a list and the detail of one entry share a page, the detail can be maximised and can be opened in a window of its own. Each has an address. | S3 |
| Layout and states | **Short facts first.** In a header, short facts come first on one line. A text that can be long is below them, shows at most three lines, and can be unfolded in place; its hover shows the whole text. | S4 |
| Layout and states, extends *Destructive actions confirm* | **Confirmations have three parts.** The title says the action and names the object. The information says what is lost. The warning, what cannot be undone, is on a line of its own, in bold. The body does not repeat the title. | S7, S9 |
| Layout and states, extends *Destructive actions confirm* | **Never on Enter.** A destructive action is never the default: *Enter* does not confirm it, and the focus starts on *Cancel*. | S8, S9 |
| Words and values | **Names stand out.** In the title and the text of a dialog, the name of the object has a look of its own, the same everywhere. | S6 |
| Words and values, extends *Failures explain themselves* | **No parser output.** An error of a statement gives the position, what was found there and what to do. It never lists what a parser expected. | S5 |
| Tables | **The row menu is visible.** A table whose rows have actions shows the menu button in every row at every width; the right-click menu is an addition, never the only way. | S2 |
| Preview (in §10.6) | **Suggested statements run.** A statement the page fills in or suggests is valid for every name, with quotes where SQL needs them. | S5 |

### 3.2 Additions to §10.10 "Rules for every Designer dialog"

| # | New rule | From |
|---|---|---|
| 12 | **Inserted names are valid.** A name the Designer inserts into a statement or a filter is written as that language needs it, in quotes where needed. | S5 |
| 13 | **Rows with the facts.** The facts of a dataset include its number of rows, as the Console words it. | S10 |
| 14 | **A destructive button is never the default.** A dialog that confirms a destructive action has *Cancel* as its default button, and its warning on a line of its own. The store has no such dialog today. | S8, S9 |
| 15 | **Short facts first;** a description comes last and shows at most three lines, the rest in its hover. | S4 (if accepted for the Designer, Q4) |

Rule 1 of §10.10 (*Labels, not ids*) and *Plain words* already cover the error text of 2.5 on the Designer side; no new rule is needed there.

---

## 4. Open questions for the product owner

All 11 questions were answered by the product owner on 11 December 2026: every recommendation is accepted. The answers are written into the rows.

| # | Question | Recommendation |
|---|---|---|
| Q1 | S1, S2: the code has everything D70 asked for, and the Server in the screenshots most likely did not run it (2.1). Accept that the first step is a look at a Server built from `d582a057aea` or later, and that nothing is specified again until that look? | Yes. If the row menu is still missing there, it is a defect and is fixed before the other packages. **Answered 11 December 2026:** recommendation accepted. The look has since been done by the build (its report): a Server with D70 shows the state filter, the detail panel, *Change limits* and *Revoke*. The row-menu button was there but drew as an empty square, because the tables asked for an icon the Console's icon font does not have; fixed, with a test for missing icons. The tokens row menu now also offers *Details* and *Change limits*. |
| Q2 | S2: the namespace list has no row menu and no right-click menu; the namespace actions are behind the menu button of the namespace header. Should a namespace row get its own menu button too? | No. One place for the namespace actions is enough (§10.9 *One control per action*), and the list column is narrow. **Answered 11 December 2026:** recommendation accepted. |
| Q3 | S3: (a) Does "maximize" hide the namespace list on the left too, or only the namespace header and the dataset list? (b) Is "separate screen" a new browser window of the Console (with its menu and header), or a bare window with the detail only? (c) Should the Replicas page get both controls for the opened replica? (d) Should the address in the browser follow the selection, so that a link to a dataset can be sent to a colleague? | (a) Everything: the detail takes the whole page. (b) A new browser window of the Console page, opened maximised; a bare window needs a host page of its own and can follow if the frame disturbs. (c) Yes, the *Preview* tab has the same need. (d) Yes; it comes almost free with (b). **Answered 11 December 2026:** recommendation accepted. |
| Q4 | S4: (a) Is the rule general, so also the description in the dataset detail and in the replica *Overview*? (b) Do *State* and *Expires* go on the first line with *Linked sandbox*? (c) Should the Designer's detail pane follow (description last, three lines, rest on hover)? | (a) Yes. (b) Yes: all short facts on the first line. (c) Yes for the order; the three-line limit only if a long description is seen to push the fields table out of view. **Answered 11 December 2026:** recommendation accepted. |
| Q5 | S5: how does a client know that a name needs quotes? (a) The Server sends the SQL form of each name. (b) The clients always quote: `SELECT * FROM "p8rep"."rows"`. (c) Each client keeps a copy of the reserved words. | (a). It is always right and reads as a person would write it. (b) is the fallback if the extra member is not wanted: it needs no Server change but every suggested statement is full of quotes. Not (c): the copies drift. **Answered 11 December 2026:** recommendation accepted. |
| Q6 | S5: should creating a namespace, dataset or field with a reserved word as its name be refused, warned about, or left alone? Existing ones stay valid in any case, and a replica's names come from its source. | Warn, do not refuse: the *Create namespace* dialog, the Designer's "New dataset" field and the design-time check of `StoreWriter` and `StoreOperation` say "`rows` is a reserved word of Dataset SQL; in a statement it is written "rows"". A refusal would break libraries whose source has such names. **Answered 11 December 2026:** recommendation accepted. |
| Q7 | S6: (a) Which look for a name: fixed-width on a light grey ground, bold, or quotation marks? (b) "ON ALL DIALOGS": also the messages shown after an action ("The dataset … was dropped."), and names inside hints and empty states? | (a) Fixed-width on grey; it works inside a bold title. (b) Dialogs now, titles and texts. The messages after an action go through the Console's shared message area as plain text; changing that is a proposal to the Console team. **Answered 11 December 2026:** recommendation accepted. |
| Q8 | S7, S9: (a) May a list of what is lost be a bulleted list when long? (b) Should hints that warn inside forms (*Full* refresh, lowering a limit) get the same warning look? (c) *Purge data* has no "cannot be undone" today; which sentence is its warning? | (a) Yes, above four items. (b) Yes, where the hint tells of a loss; not for ordinary hints. (c) "All data is deleted now. Jobs that read it before the next refresh get no data." **Answered 11 December 2026:** recommendation accepted. |
| Q9 | S8: (a) Is *Roll back* destructive in this sense? (b) Should the same be proposed to the Console team for the delete dialogs of Data Manager and Wrangler, which also confirm on *Enter*? (c) Should the shared dialog itself get a switch "never submit on Enter"? | (a) Yes. (b) Yes, as a proposal; outside this work. (c) Not now; the store's one confirmation component is enough and touches no shared code. **Answered 11 December 2026:** recommendation accepted. |
| Q10 | S10: (a) Always shown, as recommended, or by an action? (b) Also size and last write, which cost nothing more? (c) Also in the preview's info line ("100 of about 2,400,000 rows")? | (a) Always. (b) Rows only, as asked; size and last write if wanted, in the same change. (c) Yes. **Answered 11 December 2026:** recommendation accepted. |
| Q11 | Not annotated (section 6): the dataset table cuts names and descriptions at a fixed width although the window has room. Fix with this round? | Yes, in V1: the limit was set for 1280 px and should give way on a wider window. **Answered 11 December 2026:** recommendation accepted. |

---

## 5. Suggested work packages

Ordered so that the check comes first and each package can be tested alone. Model sizes are not proposed here.

| # | Package | Comments | Modules | Size | Needs an answer to |
|---|---|---|---|---|---|
| V1 | Look at a Server built from `d582a057aea` or later: tokens page (chips, panel, limits, revoke) and the row menu of the three tables, at the product owner's width and at 1280 px. Fix what is still missing. One class and one test for "a table with a row menu". Columns of the dataset table use the room of a wide window. | S1, S2 | `WEB/server/data-store/assets/scss/`, the three list components, Selenium page tests | Small | Q1, Q2, Q11 |
| V2 | One confirmation component for the store: the three parts, the name component, no *Enter*, focus on *Cancel*. The 12 confirmations moved to it; texts split into information and warning; every title names its object. | S6, S7, S8, S9 | `WEB/server/data-store/components/` (the two confirmation components and their users), `locales/` | Medium | Q7, Q8, Q9 |
| V3 | The name component in the other dialogs of the store (forms that name an object in title or text). | S6 | `WEB/server/data-store/components/`, `locales/` | Small | Q7 |
| V4 | Short facts first and the clamped description with *Show all*: namespace header, dataset detail, replica *Overview*. | S4 | `NamespaceHeader.vue`, `DatasetDetail.vue`, `ReplicaOverview.vue`, a shared clamped-text component, `_catalog.scss` | Small | Q4 |
| V5 | Dataset SQL names and errors on the Server: the function for the SQL form of a name; `sqlName` in the REST answers and the web service views; the syntax error without the token list, with the reserved-word sentence and the position as values; a sample of the other compiler messages. | S5 | `cloveretl.server` (`datastore/query`, REST schema, `DataStoreDesignerViews`, web service types) | Medium | Q5, Q6 |
| V6 | Clients of V5: the Console box writes the SQL form and shows the position once; the Designer's SQL dialog inserts the SQL form; the reserved-word note where a name is created, if Q6 says so; one sentence in the hints and in §10.2. | S5 | `WEB/common/components/dataStore/DatasetQueryBox.vue`; `GUI/jface/dialogs/StoreQueryDialog.java`, `GUI/datastore/` | Small | Q5, Q6 |
| V7 | Rows in the Designer: three members through the web service; the *Rows* line in the detail and in the hover of the tree; the preview's info line. Shares the web service change with V5. | S10 | `cloveretl.server` (`DataStoreDesignerViews`, web service), `cloveretl.gui.server`, `cloveretl.gui` (`DataStoreViews`), `GUI/datastore/StoreCatalogTree.java`, `StorePreview.java` | Small to medium | Q10 |
| V8 | Maximise and *Open in a new window* for the dataset detail; the address parameters; the same for the opened replica if Q3 says so. | S3 | `WEB/server/data-store/views/`, `components/catalog/`, `components/replicas/`, `utils/catalogUtils.ts`, `_catalog.scss` | Medium | Q3 |
| V9 | Standing rules: the additions to §10.9, §10.10 and the two `AGENTS.md` files; §10.2 and §10.6 amended; a decision in §12 for this round. | section 3 | spec repository; `WEB/server/data-store/AGENTS.md`, the Designer dialogs' `AGENTS.md` | Small | – |

V5 and V7 both change the web service types of the dataset list; building them together saves one round of generated classes. Each package reports which rules it checked and how, as in chapter 15.

---

## 6. Seen in the screenshots, not annotated

Listed for a decision; none is part of the comments.

| Screenshot | What | Note |
|---|---|---|
| `DataSet details.jpg` | The dataset table cuts "ex_revenue_by_…" and the descriptions although the table has unused width on the right. | The cells are limited to 12 rem for 1280 px (`_catalog.scss`). Q11. |
| `DataSet details.jpg` | "All 15 rows. Sorting orders only the 15 rows loaded. The filter searches only the 15 rows loaded." | When all rows are loaded, the two notes say nothing: sorting and the filter cover the whole dataset. They belong only to a partial load. |
| `DataSet details.jpg` | *Rows (est.)* says "about 12"; the *Data* tab of the same dataset says "All 15 rows". | The estimate follows the database's statistics (2.9). Correct by design, but the two numbers stand on one screen. |
| `DataSet details.jpg` | The SQL box is open. D69 wants it folded by default. | Probably opened by the reviewer earlier in the visit; the fold state is kept for the session (D69, Q4). Not a defect if so. |
| `DataSet details.jpg` | In the rows table the headers are centred and the values are left-aligned; numbers are left-aligned too. | Minor. |
| `DataSet details_SQL query.jpg` | The position is given twice: in the message and in "Position in the statement: line 1, column 20". | In 2.5. |
| `DataSet details_SQL query.jpg` | The tab bar (*Overview*, *Refresh history*, *Snapshots*, *Preview*) is above the name of the replica and its *Refresh now* button. | Unusual order: the tabs look as if they were not about this replica. Could be an effect of how the image was cut. To look at on the Server. |
| `DataSet details_SQL query.jpg` | An orange round mark with an arrow at the right edge of the SQL box. | Not clear whether it belongs to the page, to the browser or to the annotation. Not found as a control in `DatasetQueryBox.vue`. |
| `Pop-up warning.jpg`, `Pop-up_warning_general comments.jpg` | The body starts with the words of the title. | In 2.7. |
| `Pop-up warning.jpg` | The dialog is as wide as its one long line. | Solved by the three parts of 2.7; the component gets a fixed width. |
| (code, not a screenshot) | The title of the token confirmation ends with "?" ("Revoke the API token {name}?"), as does the release of a run namespace; the other titles do not. | Make them alike in V2. |
| (code, not a screenshot) | *Purge data*, *Delete replica* and *Roll back* do not name the replica in the title. | In 2.6. |

---

← [15. Changes from the review of the pages and dialogs](15-ui-review.md) · [Index](README.md)
