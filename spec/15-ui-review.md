# 15. Changes from the review of the pages and dialogs (D69)

*Decided* by the product owner on 10 December 2026; not built. The product owner reviewed the Server Console pages and the Designer dialogs of the Data Store on a running Server and Designer and wrote 17 comments into 11 screenshots. This chapter turns the comments into rules and lists every place where each rule applies. The rules are in [§10.9](10-components-and-apis.md#109-rules-for-every-web-page-d63) and [§10.10](10-components-and-apis.md#1010-rules-for-every-designer-dialog-d69); the packages are in [§14.19](14-implementation-plan.md#1419-changes-from-the-review-of-10-december-2026-d69). The screenshots are named here by file name and are not part of this repository.

The chapter was written from the screenshots and the code by an agent and then reviewed. Its sections 2 and 3 keep the wording of the proposal; where a section says "see Qn", the answer in section 4 holds.

How to read it:

- Paths are relative to the root of the product repository, branch `CLO-37994-data-store`. Two prefixes are shortened:
  - `WEB/` = `cloverdx.frontend/cloverdx.webapps/src/`
  - `GUI/` = `cloveretl.gui.commercial/src/com/cloveretl/gui/commercial/`
- "Checked" means read in the code. Nothing was run: no build, no Server, no Designer. Where a statement is a conclusion from the code and not an observation, it says so.
- "Complies" means the place already follows the rule.

---

## 1. The comments as written

17 comments in 10 screenshots; one screenshot has none. Comments are copied letter by letter, with their spelling. Screenshots with several comments have one row per comment.

| Id | Screenshot | Where | Comment (verbatim) | Reading |
|---|---|---|---|---|
| R1 | `Console_1.jpg` | Console, catalog browser, header of the selected namespace (`NamespaceHeader.vue`) | "show how many (number) datasets are under this namespace; can share the same design as in the left side view/list" | The header shows the number of datasets, as the count tag of the group headers on the left (*Shared 1*, *Replicas 2*). |
| R2 | `Console_1.jpg` | Console, catalog browser, namespace list on the left (`NamespaceList.vue`), arrow at one namespace row | "indicate how many datasets are under each namespace" | Each namespace row shows its number of datasets. |
| R3 | `Console_1.jpg` | Console, catalog browser, written under the namespace list | "in this view, show description of namespace or dataset on hover" | Hovering a namespace or a dataset shows its description. Unsure what "this view" covers: see Q3. |
| R4 | `Console_1.jpg` | Console, catalog browser, *Data* tab of a dataset, the *SQL statement* box (`DatasetDataTab.vue`) | "make this foldable, folded by default... so save space (not always is needed “own” SQL)" | The SQL box is collapsed until the user opens it. |
| R5 | `Console_2.jpg` | Console, dialog *Edit the description of …* (`DescriptionDialog.vue`) | "Any description input widget should be presented as multi-line. If on separate dialog like here, make it occupy several lines; On bussier dialogs/pages, make it multiline, but initially occupy just one line/row unless the text in is already consist of several lines" | Meant generally ("any"). Every description field is a multi-line field. Alone in a dialog: several lines high. In a busy form: one line high, growing with the text. |
| R6 | `Console_3.jpg` | Console, Replicas page, *Refresh history* tab (`ReplicaRefreshes.vue`), arrow at the *Result* column | "Make sure  also currently running replica jobs are listed" | A refresh that is running now has a row in the history. "replica jobs" is read as refresh runs: see Q6. |
| R7 | `Console_4.jpg` | Console, Replicas page, header of the opened replica (`ReplicaDetail.vue`), arrow at the *Preview* button | "seems duplicate button/action" | The *Preview* button only opens the *Preview* tab, which is visible beside it. Remove one. |
| R8 | `Console_4.jpg` | Console, Replicas page, *Preview* tab, the count line (`DatasetRowsTable.vue`) | "says 51rows, but shows less than that.." | The line says 51 rows, fewer are visible. Cause not certain: see Q8. |
| R9 | `Console_4.jpg` | Console, Replicas page, *Preview* tab | "we should probably allow to run a SQL query on the dataset. still preview max 100 first rows. that SQL query config/input part should be foldable (folded by default)" | The replica preview gets the SQL box too, folded, with a result of at most 100 rows. Changes an earlier decision: see Q9. |
| R10 | `DesignerDialog_1.jpg` | Designer, component editor of `StoreQuery`, the error banner `[attribute = sqlQuery] - The SQL statement is not defined.` | "In these error messages, use primarily the attrib Labels (then id, no need to say attrib= if you use the label) - as user sees them in dialog" [unclear: the last characters of "label)" are covered by the component icon] | A message names an attribute by its label (*SQL query*), not by `attribute = sqlQuery`. "then id" is read as "the id may follow the label": see Q10. |
| R11 | `DesignerDialog_1.jpg` | Designer, component editor of `StoreQuery`, arrow at the label *On stale* | "For hover, put some explanations; do not repeat info which is already visible" | The hover text of an attribute label explains the attribute. Today it repeats the label. |
| R12 | `DesignerDialog_2.jpg` | Designer, *Select Dataset* dialog (`StoreDatasetDialog`), the text above the fields table | "Use format: / label of property: property value / each on own line / labels different font style than values" (four lines in the screenshot) | The facts of the selected dataset are shown as `Label: value`, one per line, labels in another font style. |
| R13 | `DesignerDialog_3.jpg` | Designer, *Edit SQL query* dialog of `StoreQuery` (`StoreQueryDialog`) | "There should also be Preview of the results - as in other dialogs;" [unclear: the text runs to the right edge of the image and ends with ";", so more words may be cut off] | The SQL dialog gets a *Preview* of the statement's result, as the dataset dialog has a *Preview* button. |
| R14 | `DesignerDialog_4.jpg` | Designer, *Indexes* dialog of `StoreWriter` (`StoreIndexesDialog`) | "This dialog is not intuitive enough. Says indexes; then each index has row with lable Fields adding new index means selecting fields and specifying the uniqueness of keys; should be done differently - the adding of new or editing should be intuitive flow Now, editing is done via “Choose” button at the bottom;" | Adding and editing an index must be one clear step: choose the fields, say whether it is unique. Not: add an empty row, then edit it in a box below. |
| R15 | `DesignerDialog_5.jpg` | Designer, preview of a dataset (`StorePreviewDialog`), arrow at the `#` column | "by default too wide column, …" (first half of one comment) | The row-number column is too wide when the viewer opens. |
| R16 | `DesignerDialog_5.jpg` | Designer, preview of a dataset | "… preview is max 100 rows; allow reading additional rows (by increments of 100) till max number 1000" (second half) | The preview starts with 100 rows and can load 100 more at a time, up to 1,000. |
| R17 | `DesignerDialog_6.jpg` | Designer, *Library Configuration* wizard, *Step 2 of 8: Select Data Source Connectors* | "Need to add replica configuration; could be separate dialog after this one or extending this if any connector is set as replicable" | The wizard lets the library author declare a connector as replicable and enter its replica capability ([§8.2](08-replicas.md)). |
| – | `DesignerDialog_7.jpg` | Designer, *Indexes* dialog with the error "Index 2: An index needs at least one field." while the table shows one row | (no annotation) | Taken as an illustration of R14: *Add* created an empty second index that shows as a blank row. |

---

## 2. The changes, by rule

### 2.1 An entry that stands for a set shows the size of the set (R1, R2)

**Rule.** Where a namespace is shown as an entry or a heading, the number of its datasets is shown with it.

**What changes.**

- Namespace list: a count tag after the name of every namespace, the same `CloverTag` the group header uses (`TableGroupHeaderRow.vue`).
- Namespace header: the same tag after the name and kind (`xero  Replica namespace  [3]`).
- The number is `datasetCount` of `GET /namespaces`. It is already delivered and already read by the page. It counts every dataset of the namespace, also those the user cannot read (`DataStoreService.NamespaceSummary`): see Q1.
- The count is reloaded after a dataset is dropped (the store reloads the namespaces already; to verify).
- Hover of the tag: "3 datasets" (the name of a control that shows only a number; allowed by the hover rule).

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, namespace list rows | `WEB/server/data-store/components/catalog/NamespaceList.vue` | No count. Group headers have one. |
| Console, namespace header | `WEB/server/data-store/components/catalog/NamespaceHeader.vue` | No count. |
| Console, datasets panel, empty state | `WEB/server/data-store/components/catalog/DatasetsPanel.vue` | Uses `datasetCount` to say "n datasets you cannot read". Complies. |
| Console, API tokens, namespace choice | `WEB/server/data-store/components/tokens/TokenCreateDialog.vue` | No count. Proposed: leave as is (a choice list, not a browser). |
| Designer, catalog tree of the dataset dialog and the SQL dialog | `GUI/datastore/StoreCatalogTree.java` (`label(NamespaceNode)`), `GUI/jface/dialogs/StoreCatalogViewer.java` | Label is `p8check (shared)`. Proposed: `p8check (shared, 7)`; the datasets are the node's children, so no Server change. With a filter the number stays the total. See Q2. |
| Designer, detail of a selected namespace | `GUI/datastore/StoreCatalogTree.java` (`detail(NamespaceNode)`) | No count. Add a line `Datasets: 7` (format of 2.9). |
| REST | `GET /namespaces` → `datasetCount` | Complies. |
| MCP `store_list` ([§10.5](10-components-and-apis.md)) | not found in the code of this branch | When built: return the count with each namespace. |

**Effort and risk.** Small. Risk: the count includes unreadable datasets, so it can differ from the rows listed (Q1).

**Test.** Unit: `catalogView.flow.spec.ts` (tag in row and header, value from `datasetCount`, 0 shown as 0). Selenium at 1280 px: the list still fits its column with a three-digit count. Designer: unit test of `StoreCatalogTree.label`; manual look at the tree.

### 2.2 The description of a namespace or dataset is one hover away (R3)

**Rule.** Wherever a namespace or a dataset is listed by name and its description is not shown in full, hovering the entry shows the description.

**What changes.**

- The hover of a row's name shows the full description, when the object has one and it is not fully visible in the row. No description: no hover text.
- The description stays visible where it is today (second line of a namespace row, *Description* column, header). The hover is an addition, so nothing is only in a hover (§10.9 *Hover*).
- A long name keeps its own hover (the full name) on the name; where both apply, the hover shows the name, an empty line, the description.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, namespace list | `WEB/server/data-store/components/catalog/NamespaceList.vue` | Description as a second line, cut. Hover only on that line and only when the text is longer than 28 characters (`tooltipIfCut`, a length test, not a test of what is cut). Hovering the name of a namespace shows no description. Does not comply. |
| Console, dataset list | `WEB/server/data-store/components/catalog/DatasetList.vue` | *Description* column, cut; hover on the cell by the same length test. Hovering the name shows nothing. Partly complies. |
| Console, Replicas list | `WEB/server/data-store/components/replicas/ReplicasList.vue` | No description anywhere in the row; a member's description is in the *Overview* tab only. Does not comply, if the rule is general (Q3). |
| Console, run *Data* tab, datasets of a run | `WEB/server/data-store/components/run/RunDatasets.vue` | Not checked in detail. To check in the package. |
| Designer, catalog tree in *Select Dataset* | `GUI/jface/dialogs/StoreCatalogViewer.java` | No tooltips. The description appears on the right after a click. Partly complies. |
| Designer, catalog tree in *Edit SQL query* | `GUI/jface/dialogs/StoreQueryDialog.java` | No tooltips and no detail pane: the description of a dataset cannot be seen in this dialog at all. Does not comply. |
| REST, MCP | `description` of namespaces and datasets | Complies (field delivered). |

**Effort and risk.** Small in the Console. Small in the Designer (a tooltip support on the tree viewer; the description is in `NamespaceNode` and `DatasetNode` already). Risk: none.

**Test.** Unit: flow specs check the tooltip text of a row with and without a description. Designer: unit test of the tooltip text function; manual hover check.

### 2.3 A description is edited in a multi-line field (R5)

**Rule.** Every field that edits a description is a multi-line field. Alone in a dialog it is several lines high. In a form with other fields it is one line high and grows with the text; it opens higher when the text already has several lines.

**What changes.**

- Console: a shared description field built on `CloverBaseTextArea` (`WEB/common/components/componentLibrary/input/CloverBaseTextArea.vue`). Two modes: `rows=4` for a dialog of its own; auto-grow from 1 to 6 lines for busy forms. The component has no auto-grow today; it is added in the store's own wrapper, not in the shared library, unless the Console team wants it there.
- *Enter* in the field makes a new line and does not submit the dialog (`CloverDialog` submits on *Enter* today; to test).
- Display: where the full description is shown (namespace header, dataset detail, replica overview, Designer detail pane) line breaks are kept. In a list row the description stays on one line.
- Designer: the attribute `description` of `StoreWriter` becomes the Designer's multi-line text type (`singleType name="multiline"`, used elsewhere in `cloveretl.component/plugin.xml`). In the definition form the description members become multi-line text boxes, 3 lines.
- To check before building: whether the Server accepts line breaks in a description and what the length limit is (REST validation, catalog column). Not checked.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, *Edit the description* of a namespace or dataset | `WEB/server/data-store/components/catalog/DescriptionDialog.vue` | One-line `CloverBaseTextBox`. Change to 4 lines. |
| Console, *Create namespace* | `WEB/server/data-store/components/catalog/NamespaceCreateDialog.vue` | One-line box. Change to growing field. |
| Console, *Edit replica*, description of each member | `WEB/server/data-store/components/replicas/ReplicaEditDialog.vue` | One-line box. Change to growing field. |
| Console, *Create replica* | `WEB/server/data-store/components/replicas/ReplicaCreateDialog.vue` | Has no description field. Nothing to change; whether it should have one is outside this review. |
| Designer, `StoreWriter` attribute *Description* | `cloveretl.component.commercial/plugin.xml` (`singleType name="string"`) | One line. Change. |
| Designer, definition form of `StoreOperation`: *Description* of CREATE, CREATE_NAMESPACE, *Add a field*, *Change … of a field*, *Set the description* | `GUI/datastore/StoreDefinition.java` (`Kind.TEXT`), `GUI/jface/dialogs/StoreSpecForm.java` | One-line `Text`. Change: a new member kind for long text. |
| Other free-text fields that are not descriptions (token name, row policy name) | – | Not covered by the comment. No change. |

**Effort and risk.** Small to medium. Risk: line breaks in places that print the description on one line (list rows, tree labels, MCP answers); they must collapse to a space there.

**Test.** Unit: the field's height for an empty text, a long one-line text, a three-line text; *Enter* does not submit. Selenium: the dialog fits 800 px height. Designer: `StoreDefinitionTest` for a description with a line break written to JSON and read back; manual check of the two editors.

### 2.4 One rows viewer, with the SQL box folded (R4, R9)

**Rule.** Every place that previews the rows of a dataset uses the same viewer. The viewer has an SQL box that is folded by default; opened, it runs one `SELECT` and shows the result in the same table under the same row limit.

**What changes.**

- The SQL box, its *Run* button, hint, error with position and the *not portable* tag move from `DatasetDataTab.vue` into the shared viewer (`WEB/common/components/dataStore/`), behind a fold: a line "SQL statement" with a chevron, closed by default. Closed, it takes one line.
- Opening the fold shows the box filled in with `SELECT * FROM namespace.dataset`. The fold state is kept while the page is open (per browser session), so a user who works with SQL does not reopen it for each dataset. See Q4.
- While a result is shown and the fold is closed, the line says so ("Showing the result of your statement") with *Back to the preview*; a result is never shown without a visible sign of where it came from.
- Replicas page: the *Preview* tab gets the folded box. A result follows the limits of 2.5, as every preview does: 100 rows first, more on request (Q7).
- The statement goes through `POST /query` with the row limit and the read-only switch, as today. Rights, row policies and the audit are unchanged.

**Conflict with an earlier decision.** [§10.6](10-components-and-apis.md) *Preview* (decided 6 December 2026) says: "Read-only. No filtering or editing. To filter or query, the user opens the dataset in the catalog browser." R9 changes this for the Replicas page. The reversal is confirmed (Q9).

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, catalog *Data* tab | `WEB/server/data-store/components/catalog/DatasetDataTab.vue` | SQL box always open, 4 lines high. Change: folded. |
| Console, Replicas page, *Preview* tab | `WEB/server/data-store/components/replicas/ReplicaDetail.vue` (uses `DatasetPreview.vue`) | No SQL box. Change: folded box. |
| Console, run *Data* tab, preview of a run dataset | `WEB/server/data-store/components/run/RunDatasets.vue` | No SQL box. Unsure whether a statement can name a kept run dataset. See Q5. |
| Designer, preview of a dataset | `GUI/jface/dialogs/StorePreviewDialog.java` | No SQL in the viewer; `StoreQuery` and its SQL dialog are the Designer's way to query. Proposed: no change. |
| B55 (1) in `OPEN-ITEMS.md` | – | The `/query` answer does not say that a row policy applied, so a result shows no banner. With the box in three places this gets more visible. Proposed: fix it in the same package. |

**Effort and risk.** Medium. Risk: the Selenium tests of the catalog *Data* tab type into the box and must open the fold first; the query box becomes reachable to every reader of a replica (same rights as in the catalog, so no new access).

**Test.** Unit: `catalogData.flow.spec.ts` and `datasetPreview.spec.ts` (folded by default, opens, runs, error position, back to preview, limit 100 on the replica tab). Selenium at 1280 px: catalog *Data* tab and replica *Preview* tab, folded and open.

### 2.5 Previews start small and can load more (R16)

**Rule.** A preview loads 100 rows first. The user can load 100 more at a time, up to 1,000. The viewer always says how many rows are loaded and whether there are more. The rule holds for every preview, in the Designer and in the Console, the catalog *Data* tab included (Q7).

**What changes in the Console (Q7).**

- The shared viewer loads 100 rows and offers *Load 100 more* until 1,000 rows are loaded or the data ends. The same holds for the result of a statement from the SQL box.
- The catalog *Data* tab no longer loads 1,000 rows at once. This changes D64. Its text filter and its sorting work on the rows loaded so far, and the lines above the table say so with the number loaded.
- As in the Designer, each step re-reads from the first row with the larger limit.

**What changes in the Designer (the comment).**

- The viewer opens with 100 rows, as today. A *Load 100 more* control loads the next 100, until 1,000 rows are loaded or the data ends. The info line says "100 rows loaded, more available" / "300 rows loaded, more available" / "1,000 rows loaded, the limit of the preview" / "87 rows, all".
- The Server operation behind it has a fixed limit today: `DataStoreDesignerViews.PREVIEW_ROWS = 100`, and the web service operation `getStorePreview` (`cloveretl.gui.server/src/com/cloveretl/gui/server/service/ServiceDelegate.java`) has no limit argument. It gets one: 100 to 1,000 in steps of 100, refused outside that range.
- Proposed: each step re-reads from the first row with the larger limit, in one statement. A dataset without a key has no stable order, so reading "rows 101 to 200" separately could repeat or skip rows.
- Each step is a read: it is counted against the user's limits and audited, as a preview is today.
- The Designer's viewer has a mechanism for data that arrives in parts (`setMoreDataAvailable`, `DialogLoadingHandler` in `cloveretl.gui/src/com/cloveretl/gui/dialog/GridViewDataDialog.java`; the footer "Loaded records: 10 | All records loaded" comes from it). `StorePreviewDataProvider` hands over everything at once and reports "no more". How the viewer asks for more was not traced; the package starts with that.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, preview from the dataset dialog and from *Preview data* on `StoreReader`, `StoreWriter`, `StoreQuery` | `GUI/jface/dialogs/StorePreviewDialog.java`, `GUI/datastore/StorePreview.java` (`ROWS = 100`), `GUI/datastore/StorePreviewDataProvider.java` | 100 rows, fixed. Change. |
| Server, Designer preview | `cloveretl.server/src/main/java/com/cloveretl/server/datastore/DataStoreDesignerViews.java` | 100 rows, fixed. Change. |
| Console, Replicas *Preview* tab and run *Data* tab | `WEB/common/components/dataStore/DatasetPreview.vue` (`rowLimit = 100`) | 100 rows, fixed, no "load more". Change (Q7). |
| Console, catalog *Data* tab | `WEB/server/data-store/components/catalog/DatasetDataTab.vue` (`ROW_LIMIT = 1000`) | 1,000 rows at once (D64). Change (Q7): 100 first, more on request; D64 is amended. |
| REST `GET …/records`, `POST /query` | – | Limit is a parameter. Complies. |
| [§10.7](10-components-and-apis.md) *Preview*, *Limits*: "100 rows … It is not an export." | – | The text changes to "100 rows, more on request up to 1,000". |

**Effort and risk.** Medium: a new argument through the web service (WSDL, generated classes, `ServiceDelegate`, runtime delegate, `ServerFacade`), which also needs the "older Server" case handled. Risk: an older Server without the argument; the Designer then offers 100 rows only.

**Test.** Unit: `DataStoreDesignerViewsTest` (limit honoured, refused above 1,000, `rowsCut`), `StorePreviewTest` (info line for each state). Integration: `CloverServerWSImplDataStoreDesignerTest`. Console: unit tests of the shared viewer for each state of the count line and for the filter on loaded rows; Selenium at 1280 px for *Load 100 more* on the catalog *Data* tab and the replica *Preview* tab. Manual in the Designer: a dataset of 250 rows and one of more than 1,000.

### 2.6 A count line says what is loaded, and every loaded row can be reached (R8)

**Rule.** The number above a table is the number of rows loaded into it. All of them can be reached by scrolling, and the table shows that it scrolls.

**What was found.** The line reads "51 rows shown" (`dataStorePreview.shown` in `WEB/common/locales/dataStorePreview.ts`). The table sits in a box of at most 60 rem with its own scrolling (`.dataset-preview__table` in `WEB/common/assets/scss/dataStore/_datasetPreview.scss`), inside a tab that scrolls too (`.detail__tab-content`). In the screenshot about 21 rows are visible, the last row is cut by the window edge and no scroll bar is drawn. Two explanations are possible and the code alone does not decide between them (Q8):

1. The rows are reachable, but the scroll bar is hidden until the user scrolls, so nothing shows that there is more.
2. The lower rows cannot be reached in this layout (two nested scroll areas with a hidden overflow).

**What changes.**

- Wording: "51 rows" when everything is loaded, "First 100 rows" when cut. The word "shown" is dropped, because it reads as "visible on screen".
- The table fills the height the tab has left and scrolls inside it; there is one scroll area, not two. The header row stays in place.
- The scroll bar of the table is always drawn when the rows do not fit.
- If explanation 2 is true, it is a defect and is fixed first.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, shared rows table (Replicas *Preview*, run *Data* tab, catalog *Data* tab, query result) | `WEB/common/components/dataStore/DatasetRowsTable.vue`, `DatasetPreview.vue`, `WEB/common/assets/scss/dataStore/_datasetPreview.scss` | As described. Change once, applies to all four. |
| Console, catalog *Data* tab count ("all 90 rows", "1,000 of about 2,400,000 rows") | `WEB/server/data-store/composable/useCatalogFormat.ts` (`previewCount`) | Says what is loaded against the total. Complies in wording; the line starts with a lower-case letter (see "not annotated" in the report). |
| Console, other tables with a filter ("12 of 240") | several | Complies (§10.9 *Filter*). |
| Designer, preview info line ("10 rows", "First 100 rows") | `GUI/datastore/StorePreview.java` (`infoLine`) | Complies; changes with 2.5. |

**Effort and risk.** Small. Risk: layout at small window heights.

**Test.** Selenium at 1280 × 800: on a replica with more rows than fit, scroll the table to its end and assert that the last row is visible and equals the last loaded record. Unit: wording of the count line.

### 2.7 One control for one action in one view (R7)

**Rule.** A view does not show two controls that do the same thing. A button that only switches to a tab of the same panel is not shown.

**What changes.** The *Preview* button in the header of the opened replica is removed. The *Preview* tab stays. The *Preview* entry in the row menu of the replicas table stays: it acts from another place (it opens the replica on that tab).

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, replica header | `WEB/server/data-store/components/replicas/ReplicaDetail.vue` (`replica-action-preview`), `WEB/server/data-store/composable/useReplicaActions.ts` | Button and tab do the same. Change. |
| Console, dataset detail in the catalog | `WEB/server/data-store/components/catalog/DatasetDetail.vue` | Tabs only. Complies. |
| Console, run *Data* tab | `WEB/server/data-store/components/run/RunDatasets.vue` | A *Preview* button per row opens a panel; there is no tab for it. Complies. |
| Designer, dataset dialog: *Preview* button; graph editor: *Preview data* | `GUI/jface/dialogs/StoreDatasetDialog.java`, `GUI/actions/StorePreviewAction.java` | Two places, two contexts. Complies. |

**Effort and risk.** Small. Risk: tests that click `replica-action-preview` (flow specs and the Selenium page test) must use the tab.

**Test.** Unit: `replicaPage.flow.spec.ts` (no button, tab opens the preview; a replica that cannot be previewed shows its reason in the tab). Selenium: header fits at 1280 px.

### 2.8 A list of runs includes the run in progress (R6)

**Rule.** A history of runs lists a run from the moment it starts, with a state that says it is running, and updates when it ends.

**What was found** (code only, not run).

- The Server inserts a refresh run with outcome `RUNNING` when a refresh starts (`cloveretl.server/src/main/java/com/cloveretl/server/datastore/replica/ReplicaCatalog.java`).
- The page has the label *Running* (`replicas.refresh.running` in `WEB/server/data-store/locales/replicas.ts`) and reloads the opened replica, with its history, while a listed replica is in state *Refreshing* (`schedulePoll` in `WEB/server/data-store/store/replicas.ts`).
- Not checked: whether the history route returns the `RUNNING` row or filters it out. No unit test of the page has a running row (`replicaPage.flow.spec.ts` has none).

So the rule may already hold. The comment says "make sure": the work is to prove it and to close the gaps below.

**What changes.**

- A test proves that a running refresh is the first row of the history, on the Server route and on the page.
- The running row shows: *Result* "Running" with the Console's progress mark; *Duration* "running for 2 minutes" instead of "–"; *Rows* empty; the link to the run when the run exists.
- A refresh that waits for a free slot (label *Waiting for a free slot* exists) is listed as waiting. To verify that such a state has a row.
- The reload while refreshing must not blank the table: `select()` sets the loading flag and the tab then shows only the loading animation. During a poll the old rows stay until the new ones arrive.
- After *Refresh now* the tab shows the new row without a manual reload (the store reloads after the call; to verify).

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Console, *Refresh history* tab | `WEB/server/data-store/components/replicas/ReplicaRefreshes.vue` | Probably lists it; unproven; gaps above. |
| Console, replicas table and replica header | `WEB/server/data-store/components/replicas/ReplicasList.vue`, `ReplicaStateTag.vue` | State tag *Refreshing*. Complies. |
| Console, replica *Overview*, last refresh | `WEB/server/data-store/components/replicas/ReplicaOverview.vue` | Not checked whether a running refresh is named there. To check. |
| Console, run *Data* tab, replicas a run read | `WEB/server/data-store/components/run/RunReplicas.vue` | Not checked. To check. |
| Console, catalog, datasets of a replica namespace (*Lifetime and state*: "Ready, Replica") | `WEB/server/data-store/components/catalog/DatasetList.vue` | Shows no refresh in progress. Proposed: out of scope; the Replicas page is the place for it. |
| Designer, catalog tree label of a replica dataset ("replica, snapshot …") | `GUI/datastore/StoreCatalogTree.java` | Shows the snapshot time only. Proposed: no change. |
| REST `GET /replicas/{id}/refreshes`; MCP `store_replica_status` | – | REST: to verify with the test above. MCP: not built on this branch. |

**Effort and risk.** Small if the route already returns the row; medium if the Server filters it. Risk: none.

**Test.** Integration: start a slow refresh, read the history, assert a `RUNNING` row. Unit: flow spec with a running row (labels, duration text, no blanking on poll). Selenium: optional.

### 2.9 Facts are shown as "Label: value", one per line (R12)

**Rule.** Where the properties of an object are shown as text, each is on its own line as `Label: value`, and the label has another font style than the value. No sentence that packs several properties into one line.

**What changes** in the *Select Dataset* dialog. Today (`StoreCatalogTree.detail`): a bold name, then lines without labels: "Shared dataset", the description, "Schema version 1, key sales_rep". Proposed:

```
p8check.ex_sales_by_rep            (bold, as today)
Kind: Shared dataset
Description: Example: revenue per sales rep, …
Schema version: 1
Key: sales_rep                     ("Key: none" without a key)
Snapshot: 2026-12-09 21:16         (replica only; "not loaded yet" without one)
```

- Labels in bold, values in the normal font, as the attribute labels of the component editor. The widget is a `StyledText`, so this needs style ranges only. See Q11 for the style.
- A namespace: `Kind`, `Description`, `Datasets` (2.1).
- A long description wraps under its label.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, detail of a dataset and of a namespace | `GUI/datastore/StoreCatalogTree.java` (`detail(…)`, record `Detail`), `GUI/jface/dialogs/StoreDatasetDialog.java` (`showDetail`) | Lines without labels, two facts in one line. Change. |
| Designer, preview info line ("First 100 rows; long values cut; Replica snapshot of …") | `GUI/datastore/StorePreview.java` (`infoLine`) | One line of phrases joined by ";". Unsure whether the comment covers it. See Q11. |
| Designer, result of *Validate* in the SQL dialog ("The statement is valid. Its result has the fields …") | `GUI/datastore/StoreValidation.java` | A sentence in the dialog's message area, which holds one message. Proposed: no change. |
| Designer, tree labels ("rows (replica, snapshot 2026-12-09 21:16:5…") | `GUI/datastore/StoreCatalogTree.java` (`label`) | A label of a tree node, not a list of facts. Proposed: shorten (drop the seconds), move the snapshot time to the hover (2.2). |
| Console, namespace header, dataset detail, run facts | `NamespaceHeader.vue`, `DatasetDetail.vue`, `RunFacts.vue` (`<dl>` with `<dt>`/`<dd>`) | Label above value, label in the secondary style. Complies in substance; the layout is the Console's. |
| Console, replica *Overview* | `ReplicaDetailItem.vue` | Label and value on one line, different styles. Complies. |
| Console, secondary lines of a namespace row ("expires in 6 days") | `NamespaceList.vue` | A compact list row. Proposed: exempt. |
| REST, MCP | – | Structured answers. Complies. |

**Effort and risk.** Small. Risk: none.

**Test.** Unit: `StoreCatalogTreeTest` (lines and label ranges for shared, replica, scratch, no key, no description). Manual: look at the dialog in the light and the dark theme.

### 2.10 A message names an attribute by its label (R10)

**Rule.** A message shown to the user names an attribute, field or option by the label the user sees, not by its id and not as `attribute = id`.

**What was found.**

- The prefix `[attribute = sqlQuery] - ` comes from the engine: `ComponentNotReadyException.getMessage()` (`cloveretl.engine/src/org/jetel/exception/ComponentNotReadyException.java`) puts it in front when the exception carries an attribute name.
- The four store components pass that full message on at design time: `status.addError(this, e.getAttributeName(), e.getMessage())` in `StoreReader`, `StoreQuery`, `StoreWriter` and `StoreOperation` (`cloveretl.component.commercial/src/com/opensys/cloveretl/component/`). A search found this pattern only in these four files of the two component modules. So in the component editor this is a defect of the store components, not of the Designer.
- The Designer's preview already strips the prefix (`StorePreview.componentMessage`).
- Several messages name ids or codes in their own text: "The key fields are used only with createIfMissing", "The value … of keepOnFailure is not true or false", "The mode … is not one of APPEND, UPSERT, DELETE and REPLACE". The dialog shows *Create if missing*, *Keep on failure*, *Append*.

**What changes.**

- Design-time checks of the four components give the message without the engine's prefix. The problem stays attached to its attribute, so the field keeps its error mark.
- The banner of the component editor shows `Label: message` for a problem that belongs to an attribute: "SQL query: The SQL statement is not defined." The label comes from the component's descriptor. The id follows only if the product owner wants it (Q10).
- Every message of the four components is reviewed once (about 55 places: `grep` for `ComponentNotReadyException(` and `status.add` in the files above and in `StoreRequests.java`, `StoreComponents.java`) and names attributes by label. Values that are typed as codes in the graph source (`APPEND`) are given as the label with the code in brackets on first use, or as the label only (Q10).
- At run time the same exception goes to the graph log with the engine's prefix. That is engine behaviour for every component and is not changed here.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, component editor banner and field marks of the four store components | files above; banner in `cloveretl.gui/src/com/cloveretl/gui/editors/component/ComponentFormEditor.java` | Prefix with id. Change. |
| Designer, definition form | `GUI/jface/dialogs/StoreSpecForm.java` | Uses `member.label()`. Complies. |
| Designer, problems of a definition written as JSON ("The member 'ttl' …") | `GUI/datastore/StoreDefinition.java` | Names JSON members. The user sees these names in the *JSON* tab, so they are the labels there. Proposed: keep. |
| Designer, indexes dialog ("Index 2: …") | `GUI/jface/dialogs/StoreIndexesDialog.java` | No ids. Complies; replaced by 2.12. |
| Designer, `storeLookup` (P4) | not built | The rule applies when built. |
| Console, errors of forms | `WEB/server/data-store/utils/replicaErrors.ts` and the dialogs | The Server's message is shown as it is. Whether Server messages name REST fields (`minOnDemandInterval`) where the form says *Shortest time between refreshes on request* was not checked in full. To sample in the package. See Q10. |
| REST, MCP | – | An API answer names API fields; that is correct there. No change. |

**Effort and risk.** Medium (many messages, tests assert their text). Risk: the banner change is in shared Designer code and shows for every component; if that is not wanted, the label is added in the store components' messages only (Q10).

**Test.** Unit: the components' tests (`StoreQueryTest` and the three others) assert messages without the prefix and with labels; `StoreDescriptorsTest` can assert that every attribute named in a message exists as a label in `plugin.xml`. Manual: the banner in the Designer.

### 2.11 Hover text explains; it does not repeat (R11)

**Rule.** The hover of an attribute label says what the attribute does and what its values mean. It does not repeat the label or anything else on screen. This is the *Hover* rule of §10.9, applied to the Designer.

**What was found.** The component editor builds the hover as `Label [id]` plus the attribute's description (`ComponentFormEditor.setTooltipForLabel`). The store attributes have no description, and the reader of `plugin.xml` (`cloveretl.gui/src/com/cloveretl/gui/model/descriptors/builder/ETLComponentDescriptorBuilder.java`) reads none for an attribute; descriptions are set only in code, for graph parameters and subgraph attributes. So the hover of *On stale* is "On stale [onStale]".

**What changes.**

- The descriptor reader accepts an optional description per attribute in `plugin.xml`.
- Each of the about 45 attributes of the four store components gets one: one to three sentences, with the meaning of each choice for an enumeration and the default. Draft for *On stale*, to be checked against [§8.6](08-replicas.md) by the builder: "What the read does when the replica's snapshot is older than *Max staleness*. *Fail*: the component fails. *Use with warning*: reads the snapshot and logs a warning. *Refresh and wait*: asks for a refresh and waits up to *Wait timeout*. Empty: the replica's own setting."
- The hover shows the description, then the id on a last line (the id is not on screen and is what the graph source and messages of the log use). The label is dropped from the hover. See Q12: this function is shared by all components.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, attribute labels of `StoreReader`, `StoreQuery`, `StoreWriter`, `StoreOperation` | `cloveretl.component.commercial/plugin.xml`; shared code named above | Label and id only. Change. |
| Designer, tooltips inside the store dialogs (6 places: graph-parameter check box, *Preview*, *Save Schema as Metadata…*, *Apply the component's fields…*, *Choose…*, *Validate*) | `GUI/jface/dialogs/Store*.java` | Each adds information. Complies. |
| Designer, members of the definition form | `GUI/jface/dialogs/StoreSpecForm.java` | Hints are shown beside the field; no hover. Complies. |
| Console | all pages | Bound by §10.9 *Hover* already. The length-based hover of 2.2 is the one weak spot found. |

**Effort and risk.** Medium: the texts are the work. Risk: a change to the shared hover format shows on every component (Q12).

**Test.** Unit: `StoreDescriptorsTest` asserts that every store attribute has a description and that none equals its label. Manual: hover in the Designer.

### 2.12 A list is edited one item at a time, in a step of its own (R14, `DesignerDialog_7.jpg`)

**Rule.** In an editor of a list, *Add* and *Edit* open the item, the user fills it in and confirms, and only then the list changes. The list never holds an empty or half-made item, and the columns are named after what the item is.

**What changes** in the *Indexes* dialog.

- The table lists the indexes: columns *Index fields* and *Unique* ("yes" or empty). The explanation above says what an index is for, in one line.
- Buttons: *Add…*, *Edit…*, *Remove*. A double click edits.
- *Add…* and *Edit…* open a dialog *Index*: the Designer's two-list field chooser (*Fields of the input* → *Index fields*, with the order buttons), and below it the check box *Unique: no two rows have the same values in these fields*. *OK* is enabled when at least one field is chosen.
- Without input metadata the *Index* dialog has a text field for the names instead of the chooser, with the note that says why (as today).
- A field typed by hand earlier that is not in the metadata is kept and marked, not dropped.
- The dialog refuses two indexes with the same fields in the same order.
- *Move Up* and *Move Down* are removed: the order of indexes has no meaning (Q13). The order of fields inside an index is set in the chooser.
- The text form of the attribute stays (`a,b;c UNIQUE`); the text is the truth ([§10.7](10-components-and-apis.md)).
- The helper `GUI/jface/dialogs/StoreListEditor.java` already has this shape (*Add…*, *Edit…*, *Remove*) and is used for lists in the definition form; the indexes dialog is rebuilt on it.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, `indexes` of `StoreWriter` | `GUI/jface/dialogs/StoreIndexesDialog.java`, `GUI/propertytoolkit/UIStoreIndexesPropertyToolkit.java` | *Add* makes an empty row; fields are typed or chosen in a box below. Change. |
| Designer, *Indexes* of CREATE in the definition form | `GUI/jface/dialogs/StoreSpecForm.java` (opens the same dialog) | Changes with it. |
| Designer, *Add an index* and *Drop an index* of ALTER; *Key* of CREATE; *Set the key* | `GUI/jface/dialogs/StoreSpecForm.java` (kind `FIELDS`: a text field with *Choose…*) | The same "type, or *Choose…*" pattern for one list of fields. Smaller problem: there is no empty row. Proposed: make *Choose…* the main way (the field read-only when metadata exist). See Q13. |
| Designer, lists of grants and of ALTER changes | `GUI/jface/dialogs/StoreListEditor.java` | *Add…* opens the item. Complies. |
| Designer, `keyFields` of `StoreWriter`, `fields` and `sort` of `StoreReader` | the Designer's key, two-list and sort editors | Complies. |
| Designer, parameters editor | `GUI/propertytoolkit/UIStoreParametersPropertyToolkit.java` | A name and value table. Not checked against the rule. To check. |
| Console | – | No page edits indexes today (the *Schema* tab shows fields and key). [§10.8](10-components-and-apis.md) says indexes can be set in the Console; if that is built, the rule applies. |
| REST, MCP | `indexes: [{ fields, unique }]` | Complies. |

**Effort and risk.** Medium. Risk: none for stored graphs, the text form is unchanged.

**Test.** Unit: `StoreIndexesValueTest`, `StoreIndexesEditorTextTest` (unchanged text form; duplicate refused; unknown field kept). Manual in the Designer: add, edit, remove; with and without input metadata; the case of `DesignerDialog_7.jpg` can no longer be produced.

### 2.13 A dialog that edits a read offers a preview of its result (R13)

**Rule.** Where the Designer edits what will be read (a dataset, a statement, a filter), the dialog has *Preview*, which shows the rows of the text as it stands in the dialog.

**What changes.**

- *Edit SQL query* gets a *Preview* button beside *Validate*. It runs the statement in the editor, not the saved one, with the component's *Query parameters*, and opens the preview viewer (2.5).
- An `INSERT` has no preview; the button says so.
- A statement with an error shows the error as *Validate* does (position, cursor).
- In a local project and against an older Server the button is disabled with the reason, as *Validate* is.
- The parts exist: `StorePreview.query(…)`, `StorePreviewSupport.previewer(component)`, `StorePreviewDialog.show(…)`.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, *Edit SQL query* | `GUI/jface/dialogs/StoreQueryDialog.java`, `StoreTextDialog.java`, `GUI/propertytoolkit/UIStoreQueryPropertyToolkit.java` | *Validate* only. Change. |
| Designer, filter editor of `StoreReader` | `GUI/jface/dialogs/StoreFilterDialog.java`, `GUI/propertytoolkit/UIStoreFilterPropertyToolkit.java` | *Validate* only. Proposed: the same *Preview*, with the filter in the editor and the component's other attributes. See Q14. |
| Designer, *Select Dataset* | `GUI/jface/dialogs/StoreDatasetDialog.java` | Has *Preview*. Complies. |
| Designer, fields and sort editors | – | The component's *Preview data* covers them. Proposed: no change. |
| Console, catalog *Data* tab | – | Complies. |
| Console, row policy dialog (a filter) and the statement of a database replica in *Create replica* | `RowPolicyDialog.vue`, `ReplicaCreateDialog.vue` | No preview of the rows. Outside the comment; listed for Q14. |

**Effort and risk.** Small. Risk: none.

**Test.** Unit: `StorePreviewTest` (statement from the dialog, parameters resolved, `INSERT` refused with its message). Manual in the Designer.

### 2.14 The row-number column is narrow (R15)

**Rule.** A column is as wide as its values need (§10.9 *Widths fit the value*, applied to the Designer's viewer).

**What was found.** The viewer gives every column the same share of the width, the `#` column included (`cloveretl.gui/src/com/cloveretl/gui/debugdata/table/viewer/DataRecordTableViewer.java`: `ColumnWeightData(weight, 60)`, unless the column has a width). `GridViewDataDialog.createColumnDescriptors` sets no width on the `#` column. With four data columns the `#` column takes a fifth of the window.

**What changes.** The `#` column gets a fixed width for five digits (about 50 px) and stays resizable.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, store preview | `GUI/jface/dialogs/StorePreviewDialog.java` (extends `GridViewDataDialog`) | Wide. Change. |
| Designer, other users of the same dialog: result view of the SQL query editor, data of a lookup table | `cloveretl.gui/src/com/cloveretl/gui/dialog/GridViewDataDialog.java` | The same code, so the same width. Fixing it in the shared dialog fixes all three. See Q15. |
| Designer, edge data viewer | `cloveretl.gui/src/com/cloveretl/gui/debugdata/table/DataRecordTablePage.java` | Builds its own columns. Not checked. |
| Console, rows table | `DatasetRowsTable.vue` | Has no row-number column. Nothing to do. |

**Effort and risk.** Small. Risk: a change in shared Designer code (Q15).

**Test.** Manual in the Designer. A unit test only if the width is set through the column descriptor (then: the descriptor of the `#` column has a width).

### 2.15 The library wizard declares the replica capability (R17)

**Rule.** What a library author must declare for a replica is entered in the Designer's library wizard, not by editing `library.json` by hand.

**What was found.**

- The capability is the optional `replica` object of a source connector in `library.json` ([§8.2](08-replicas.md)). The Server reads it (`cloveretl.server/src/main/java/com/cloveretl/server/library/ReplicaCapability.java`); its comment says the Designer and the engine ignore the block.
- The wizard reads `library.json` ignoring unknown members (`JsonUtils.fromJsonIgnoreUnknownProperties` in `cloveretl.gui/src/com/cloveretl/gui/wizard/library/LibraryGuiUtils.java`) and its model of a source connector (`cloveretl.gui/src/com/cloveretl/gui/library/GuiDataSource.java`) has no replica member.
- Conclusion from the code, not tried: when the wizard saves, a `replica` block written by hand is lost. If true, this is a defect today, whatever is decided about the new page. To confirm first. **Result, 10 December 2026, by the build's report (not checked here, not accepted):** the loss is confirmed. The wizard dropped the `replica` block whenever it was finished. It is fixed on the Data Store branch: the wizard carries each connector's `replica` block through and writes it back on save and export, with a regression test; unit tests pass. The obfuscated Designer build is not checked yet. The "obsolete format" message is most likely the editor fixing the library's subgraphs automatically, and blocks nothing.

**What changes** (a proposal for a design step; this is the largest item and is outside D68).

- Step 2 (*Select Data Source Connectors*): the empty pane on the right shows the selected connector, with a check box *Can be kept as a replica*.
- When at least one connector is marked, a new step follows: *Replica settings*. For each marked connector:

| Field | `library.json` | Editor |
|---|---|---|
| Refresh subgraph | `refreshJob` | A subgraph of the library, optional. Empty: the connector itself is run as a full load. |
| Ports | `ports.records`, `ports.deletes` | Two numbers, from the output ports of the refresh subgraph |
| Key fields | `delta.key` | Field chooser from the connector's output metadata |
| Parent key | `delta.groupKey` | The same chooser, optional |
| Longest gap for a delta | `delta.maxGap` | A number with a unit |
| Parameters | `parameters` | A table of the subgraph's public parameters, each *Identity*, *Projection* or *Volatile*; *Identity* when not set |
| Defaults for a new replica | `defaults` | Freshness target and hard expiry (number with unit), schedule, concurrent refreshes |
| Notes for administrators | `info` | Two multi-line texts: how changes are detected, how deletes are detected |

- The page checks what the Server checks (`ReplicaCapabilityValidator`), so a library that passes the wizard installs.
- The wizard keeps members of `library.json` it does not know.
- The step title counts the steps actually shown ("Step 3 of 9").
- Not allowed to be marked: a connector that uses the caller's own credentials ([§8.8](08-replicas.md)); the wizard cannot know this, so the page says it in its text.

**Where it applies.**

| Place | File | Today |
|---|---|---|
| Designer, library wizard | `cloveretl.gui/src/com/cloveretl/gui/wizard/library/LibraryWizardDataSourcesPage.java`, `LibraryExportWizard.java`, `wizardLibraryMessages.properties`; model in `cloveretl.gui/src/com/cloveretl/gui/library/` | No replica settings. |
| Console, *Create replica* | `WEB/server/data-store/components/replicas/ReplicaCreateDialog.vue` | Reads the capability; shows the `info` texts or not: not checked. |
| Spec | [§8.2](08-replicas.md), [§10.7](10-components-and-apis.md), [§14.15](14-implementation-plan.md) | The wizard is not mentioned. D68 covers the components only. A new decision and a new package are needed. |

**Effort and risk.** Large. The wizard is shared Designer code used by every library author. Risk: a wrong write of `library.json` breaks a library; the Server's validator and a round-trip test guard it.

**Test.** Unit: round trip of a `library.json` with a `replica` block through the wizard's model (nothing lost, nothing reordered that matters); the page's validation against the cases of the Server's validator tests. Integration: a library saved by the wizard installs and its connector can be replicated (the Xero example library of P3.10 as the reference). Manual in the Designer.

---

## 3. Proposed additions to the standing rules

### 3.1 Additions to §10.9 "Rules for every web page"

Each is a generalised comment. The wording is a proposal.

| Group in §10.9 | New rule | From |
|---|---|---|
| Words and values | **Counts.** An entry that stands for a set (a namespace, a group) shows the size of the set beside its name. | R1, R2 |
| Words and values, *Hover* | **Descriptions.** In a list of named objects, the hover of an entry shows the object's description when the row does not show it in full. | R3 |
| Words and values | **Facts as pairs.** Properties of an object are shown as label and value, one property per line or cell, the label in another style. | R12 |
| Words and values | **Messages use labels.** A message names a field by the label on the page, not by the name of an API field. | R10 |
| Tables | **Counts are of loaded rows.** The number above a table is the number of rows loaded. All of them can be reached, in one scroll area, with a visible scroll bar. | R8 |
| Tables | **Runs in progress.** A list of runs includes the run in progress, marked as running, and updates when it ends without blanking the list. | R6 |
| Layout and states | **Fold what is seldom used.** An optional input that most visits do not need (the SQL box) is folded by default and takes one line. | R4, R9 |
| Layout and states | **One control per action.** A view does not offer the same action twice; no button that only opens a tab of the same panel. | R7 |
| Forms and dialogs | **Descriptions are multi-line.** A description field is a multi-line field: several lines in a dialog of its own; one line that grows with the text in a busy form. | R5 |
| Forms and dialogs | **Lists are edited item by item.** *Add* and *Edit* open the item; the list changes on confirm and never holds an empty item. | R14 |
| Preview (in §10.6) | **One viewer.** Every preview uses the same viewer, with the same limits (100 rows, 100 more on request, up to 1,000) and the folded SQL box. | R4, R9, R16 |

The same lines go into `WEB/server/data-store/AGENTS.md`, which repeats §10.9 for the agents.

### 3.2 A rule list for Designer dialogs

The Designer has no such list; §10.9 says it binds web pages only, and B56 notes that the preview's gaps are "not violations" for that reason. Eight of the 17 comments are about the Designer, and five of them repeat a rule the Console already has (hover, plain messages, widths, preview limits, list editing). Proposed: a new **§10.10 "Rules for every Designer dialog of the Data Store"**, short, and an `AGENTS.md` beside the dialogs (`GUI/jface/dialogs/`) that repeats it. Draft:

1. **Labels, not ids.** Messages, hints and dialog texts name an attribute by its label. The id appears only in the hover of the label. (R10)
2. **Hover explains.** Every attribute has a description, shown as the hover of its label. A hover never repeats what is on screen. (R11)
3. **Facts as `Label: value`,** one per line, labels in bold. (R12)
4. **Plain words** for values, as in §10.9: durations, periods, dates, states, kinds. (Not annotated; see the note below.)
5. **Lists are edited item by item:** *Add…* and *Edit…* open the item; no empty rows. (R14)
6. **Preview wherever a read is edited,** with the common limits: 100 rows, more by 100 up to 1,000. (R13, R16)
7. **Widths fit the value:** a column or field is as wide as its values need. (R15)
8. **Descriptions are multi-line.** (R5)
9. **The description of a listed object is one hover away.** (R3)
10. **The text is the truth; Server projects only; a failure is a message, never an empty list.** (Already in §10.7; repeated so the list is complete.)
11. **Each rule has a check:** logic and texts in unit tests (`cloveretl.gui.commercial/test/…/datastore`), the look by hand in a running Designer, with the steps written into the gate report (as [§14.15](14-implementation-plan.md) *Gate P8*).

Note on rule 4. It comes from no comment. `DesignerDialog_1.jpg` shows the hint `PT10M` in *Wait timeout*, and the hints of *Retained for* and *Retention period* say "ISO 8601 duration such as P30D". The Console rule forbids this form on pages. Including rule 4 is a question (Q16).

---

## 4. Open questions for the product owner

All 19 questions were answered by the product owner on 10 December 2026; the answers are written into the rows. Only Q7 differs from the recommendation; sections 2, 3 and 5 follow the answers.

| # | Question | Recommendation |
|---|---|---|
| Q1 | R1, R2: `datasetCount` counts all datasets of the namespace, also those the user cannot read. Show that number, or the number the user can read? | Show `datasetCount`. The panel already says when some cannot be read. The readable number would need one call per namespace. **Answered 10 December 2026:** recommendation accepted. |
| Q2 | R1, R2: general or local? Should the Designer's catalog tree show the count too? Should other containers show counts (tabs: *Snapshots 3*, *Access 5*)? | Namespaces everywhere they are listed, Designer tree included. Tabs: no, not asked for. **Answered 10 December 2026:** recommendation accepted. |
| Q3 | R3: does "this view" mean the namespace list, or the whole page (dataset list too)? Should the Replicas list show a description on hover? Does the visible description line of a namespace row stay? | Whole page and the Replicas list; the visible line stays. **Answered 10 December 2026:** recommendation accepted. |
| Q4 | R4: should an opened SQL box stay open for the next dataset during the visit? | Yes, for the browser session; folded again on the next visit. **Answered 10 December 2026:** recommendation accepted. |
| Q5 | R9: also in the preview of a run dataset (run *Data* tab)? It is not known whether a statement can name a kept run dataset. | Only if `/query` can address it without new Server work; otherwise no box there. **Answered 10 December 2026:** recommendation accepted. |
| Q6 | R6: "replica jobs" is read as the refresh runs in *Refresh history*. Or is another list meant (the Server's execution history, the replicas table)? | As read. **Answered 10 December 2026:** recommendation accepted. |
| Q7 | R16 against D64 and §10.6: the Console's previews load 100 rows (Replicas, run *Data* tab) or 1,000 at once (catalog *Data* tab), with no "load more". R9 says "still preview max 100 first rows" for the Replicas page. Should the Console follow the Designer's new model (100, then 100 more, up to 1,000), keep its two fixed limits, or use 1,000 everywhere? | One model for all previews: 100 first, 100 more on request, up to 1,000; the catalog *Data* tab keeps loading 1,000 at once because its text filter works on the loaded rows (D64). This amends §10.6 and §10.7. **Answered 10 December 2026:** one model everywhere, the catalog *Data* tab included: 100 rows first, 100 more on request, up to 1,000. Consequence, to confirm when built: the catalog's text filter and sorting then work on the rows loaded so far, which changes D64 (1,000 at once). |
| Q8 | R8: were the missing rows reachable by scrolling, or not at all? The code allows both. | Decide by trying it at the start of the package; the changes of 2.6 cover both. **Answered 10 December 2026:** recommendation accepted. |
| Q9 | R9 reverses "Read-only. No filtering or editing. To filter or query, the user opens the dataset in the catalog browser" (§10.6 *Preview*, decided 6 December 2026). Confirm the reversal. | Confirm; with the box folded the tab still opens as a plain preview. **Answered 10 December 2026:** the reversal is confirmed. |
| Q10 | R10: (a) show the id after the label ("SQL query (sqlQuery): …") or the label only? (b) May the banner of the component editor change for all components (shared code), or only the store components' messages? (c) Coded values in messages: *Append* or `APPEND`? (d) Does the rule extend to Server messages shown in the Console? | (a) Label only; the id is in the hover. (b) Store components only now; the shared banner as a separate proposal to the Designer team. (c) The label, with the code in brackets where the user may type it. (d) Yes as a rule; fix the cases a sample finds. **Answered 10 December 2026:** fix it in the store components. The recommendations for (a), (c) and (d) are accepted. |
| Q11 | R12: which style for labels: bold, or the dimmed secondary colour? Does the format also apply to the preview's info line? | Bold, as attribute labels in the component editor. The info line stays a line of short phrases; it has no room for a list. **Answered 10 December 2026:** recommendation accepted. |
| Q12 | R11: the hover format is shared by all components. Change it for all (description first, id last, no label), or add descriptions to the store attributes and leave the format? | Add the descriptions now and leave the format; propose the format change to the Designer team. The repeat of the label then remains in every hover, including the store's: say so if that is not acceptable. **Answered 10 December 2026:** recommendation accepted: descriptions for the store attributes now, the shared hover format stays. |
| Q13 | R14: (a) remove *Move Up* and *Move Down* for indexes? (b) Apply the rule to the single field lists of the definition form (*Key*, *Add an index*)? | (a) Yes. (b) Yes, in the same package. **Answered 10 December 2026:** recommendation accepted. |
| Q14 | R13: "as in other dialogs": which dialogs were meant? Also add *Preview* to the filter editor? To the Console's row policy dialog and the database replica statement? | Read as the dataset dialog's *Preview*. Filter editor: yes. Console dialogs: not now. **Answered 10 December 2026:** recommendation accepted. |
| Q15 | R15: fix the `#` column in the shared viewer dialog (also changes the SQL editor's result view and the lookup data view) or only for the store preview? | In the shared dialog; it is an improvement for all three. **Answered 10 December 2026:** recommendation accepted. |
| Q16 | Not annotated: should the Designer follow the plain-words rule for durations and periods in hints and fields (`PT10M`, "ISO 8601 duration such as P30D")? §10.7 decided that the components accept both `10m` and `PT10M`. | Yes for hints and messages ("10 minutes; written 10m"); the accepted text forms stay. **Answered 10 December 2026:** recommendation accepted. |
| Q17 | R17: (a) Is the wizard work part of this round, or a package of its own with a decision of its own? (b) Which capability fields in the first version? (c) Confirm that the possible loss of a hand-written `replica` block on save is checked and fixed first. | (a) Its own package and decision. (b) All fields of §8.2, since a partial page would again force hand editing. (c) Yes, first. **Answered 10 December 2026:** recommendations (a), (b) and (c) accepted: a package and a decision of its own, all fields of §8.2, the possible loss checked first. The product owner reports that the Designer says something about an obsolete format when the library is edited, so the export could not be checked and the loss of the `replica` block is neither confirmed nor ruled out. The first step of U11 is therefore to reproduce that message and find its cause. The Designer's texts have such a message for a subgraph ("The subgraph was in obsolete format and was automatically fixed") and for graph parameters; none was found for the library file itself. Which one appeared is not known. **Result:** both checks are done; see 2.15. The loss was real and is fixed; the *Replica settings* step still needs its decision. |
| Q18 | B56 (the Designer preview: long values cannot be opened, dates in the Server's zone, no note on order and sorting) is still open and touches the same viewer as R15 and R16. Decide it with this round? | Yes: add the note on order to the info line now (small); the other two as accepted limits unless wanted. **Answered 10 December 2026:** recommendation accepted. |
| Q19 | Should a §10.10 for Designer dialogs be created (3.2)? | Yes. **Answered 10 December 2026:** recommendation accepted. |

---

## 5. Suggested work packages

Ordered so that small, certain changes come first and each package can be tested alone. Model sizes are not proposed here.

| # | Package | Comments | Modules | Size | Needs an answer to |
|---|---|---|---|---|---|
| U1 | Console catalog: count tags in the namespace list and header; description on hover in the namespace list, dataset list and Replicas list | R1, R2, R3 | `WEB/server/data-store/components/catalog/`, `…/replicas/ReplicasList.vue`, locales | Small | Q1, Q3 |
| U2 | Console: multi-line description field and its three uses; line breaks kept where the full description is shown | R5 | `WEB/server/data-store/components/catalog/`, `…/replicas/ReplicaEditDialog.vue` | Small | – |
| U3 | Console Replicas page: remove the duplicate *Preview* button; prove and complete the running row of *Refresh history* (Server test, page states, no blanking on poll) | R7, R6 | `WEB/server/data-store/components/replicas/`, `store/replicas.ts`; Server replica routes if the row is filtered | Small to medium | Q6 |
| U4 | Console rows viewer: one scroll area, count wording, the scroll-to-last-row Selenium check | R8 | `WEB/common/components/dataStore/`, `_datasetPreview.scss` | Small | Q8 |
| U5 | Console rows viewer: the folded SQL box in the shared viewer, used by the catalog *Data* tab and the replica *Preview* tab; row-policy banner for a query result (B55 (1)); 100 rows first and *Load 100 more* up to 1,000 in every Console preview, the catalog *Data* tab included (changes D64) | R4, R9 | `WEB/common/components/dataStore/`, `DatasetDataTab.vue`, `ReplicaDetail.vue`; `/query` answer for B55 (1) | Medium | Q4, Q5, Q7, Q9 |
| U6 | Designer texts: messages of the four components without the prefix and with labels; a description for every store attribute and its reading from `plugin.xml`; *Description* of `StoreWriter` and of the definition form as multi-line | R10, R11, R5 | `cloveretl.component.commercial`, `cloveretl.gui` (descriptor builder, hover), `GUI/datastore/StoreDefinition.java`, `StoreSpecForm.java` | Medium | Q10, Q12, Q16 |
| U7 | Designer dataset dialog: facts as `Label: value`; count and hover in the catalog tree, also in the SQL dialog | R12, R1–R3 | `GUI/datastore/StoreCatalogTree.java`, `GUI/jface/dialogs/StoreDatasetDialog.java`, `StoreCatalogViewer.java` | Small | Q2, Q11 |
| U8 | Designer preview: narrow `#` column; load 100 more up to 1,000 (web service argument, Server, viewer); *Preview* in the SQL dialog and the filter editor; the note on order (B56 (3)) | R15, R16, R13 | `cloveretl.server` (`DataStoreDesignerViews`, web service), `cloveretl.gui.server`, `cloveretl.gui` (shared viewer dialog), `GUI/` | Medium | Q7, Q14, Q15, Q18 |
| U9 | Designer indexes editor rebuilt on the list editor; the field lists of the definition form | R14 | `GUI/jface/dialogs/StoreIndexesDialog.java`, `StoreSpecForm.java`, `StoreListEditor.java` | Medium | Q13 |
| U10 | Standing rules: the additions to §10.9 and to the web `AGENTS.md`; §10.10 and an `AGENTS.md` for the Designer dialogs; §10.6 and §10.7 amended for the preview | section 3 | spec repository; two `AGENTS.md` files in the product repository | Small | Q19 |
| U11 | Library wizard: first confirm and fix the loss of the `replica` block; then the design and the *Replica settings* step | R17 | `cloveretl.gui` (`wizard/library`, `library`) | Large | Q17 |

Each package reports which rules it checked and how: unit tests for wording and logic, the Selenium check at 1280 px for pages, and for Designer dialogs a manual check in a Designer started from the branch, with the steps written down, since a running Designer cannot be driven by the build here.


---

← [14. Implementation plan](14-implementation-plan.md) · [Index](README.md) · [16. Changes from the second review](16-ui-review-2.md) →
