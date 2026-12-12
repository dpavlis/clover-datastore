# CloverDX Data Store — Placement, Run Scopes, Replicas and Wrangler Integration

**Status:** Design agreed · 9 November 2026. All 29 decisions in [§12](12-decisions.md#12-decision-register) are agreed with the product owner, and every question raised has a decision ([§13](13-questions.md#13-open-questions)). Ready for the P0 proof of concept.
**Under review · 27 November 2026.** A design review against the product source ([findings](../review/2026-11-27-design-review.md)) added decisions D30–D38 and open questions Q20–Q25. Issues #1 to #3 added D39–D42 and Q26–Q28; D39 replaces D21 and D40 replaces D9. Comments of 1 December added D43 and D44 and Q29, revised D38, settled Q28 and re-checked the phasing. The product owner then decided Q20, Q24, Q27 and Q29; Q29 added D45 (replica groups). The suggestions for Q21, Q22, Q25 and Q26 were accepted, so no question is open. A second round on 1 December made the spec self-contained (D46), specified the MCP tools, the Server Console pages and the Designer picker and placed them in new phases P6 to P8, replaced Salesforce by Xero as the tested source, and added the implementation plan ([§14](14-implementation-plan.md)). A comparison with the original *Dataset Store* document then added what it had and this spec lacked: row audit columns (D47), retention of rows (D48), declared indexes and the scope of `ALTER` (D49), REST access to one record by key, and the mapping of query results to metadata. All of D30–D49 are *proposed* and not yet agreed. D30–D33, D42 and D43 affect the P0 and P1 design.
**Self-contained (D46).** This spec began as an addition to *CloverDX Dataset Store — Technical Specification* (8 November 2026). Nothing here depends on that document any more, and it is not part of this repository: what was taken from it by reference is now defined in [§5.6](05-architecture.md#56-security), [§10.3](10-components-and-apis.md#103-structured-read), [§10.4](10-components-and-apis.md#104-writing) and [§11.1](11-phasing.md#111-acceptance-statements).
**In build · 4 December 2026.** Phases P0, P1 and P2 are built on a feature branch of the product and accepted by the product owner; P3 to P8 are not started ([§11](11-phasing.md#11-phasing), [§14](14-implementation-plan.md)). What the build changed in the design is written into chapters 5, 6, 7 and 10, in paragraphs marked *as built*, and recorded as decisions D50 to D62.
**In build · 11 December 2026.** Phases P0 to P3, P7 and P8 are built and accepted by the product owner. P8, the Designer, was accepted on 11 December 2026 after his check by hand, together with what followed from his two reviews of the pages and dialogs: D69 to D73 (chapters [15](15-ui-review.md) and [16](16-ui-review-2.md)). P9 is built and waits for acceptance (gate report of 12 December 2026); P10 follows it. The work packages of both were approved on 11 December 2026. P4, P5 and P6 are not started. The state per phase is in [§11](11-phasing.md#11-phasing); what is open, not tested or waiting is in the open items register of this repository. Decisions run to D73.
**Nature:** Design specification, kept in step with the build. For the phases that are built (P0 to P3, P7, P8), names, routes and property keys are the ones in the code. For the others they are proposals.
**Naming:** The feature was first called *Dataset Store*. It is renamed **Data Store** (D3). Its objects are still called *datasets*.

Conventions:

- **Dn**: a decision. [§12](12-decisions.md#12-decision-register) marks each one *decided* (agreed with the product owner) or *proposed* (the author's recommendation, still to be confirmed).
- **Qn**: a question raised during design. [§13](13-questions.md#13-open-questions) lists the open ones first, then the answered ones with the decision that answered each.
- Code references point into the CloverDX product source repository, not this one. `S/` = `cloveretl.server/src/main/java/com/cloveretl/server/`, `E/` = `cloveretl.engine/src/org/jetel/`.

## Chapters

- [1. Summary](01-summary.md)
- [2. Goals and non-goals](02-goals.md)
- [3. What exists today](03-existing-platform.md)
- [4. Placement relative to the Data Manager](04-placement.md)
- [5. Architecture](05-architecture.md)
- [6. Namespaces](06-namespaces.md)
- [7. Run-scoped namespaces](07-run-namespaces.md)
- [8. Replicas (shadow datasets)](08-replicas.md)
- [9. Wrangler integration](09-wrangler.md)
- [10. Components and APIs](10-components-and-apis.md)
- [11. Phasing](11-phasing.md)
- [12. Decision register](12-decisions.md)
- [13. Open questions](13-questions.md)
- [14. Implementation plan for coding agents](14-implementation-plan.md)
- [15. Changes from the review of the pages and dialogs](15-ui-review.md)
- [16. Changes from the second review of the pages and dialogs](16-ui-review-2.md)
- [Appendix A: code references](appendix-a-code-references.md)
