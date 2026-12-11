# CEMS Lesson 3 — Working Traceability Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001 | Events Index and retained Details | Search, category filter, page size and details links all work. | PARTIAL | Registration availability and Cancelled Details remain open |
| FR-SRH-001–002 | EventsController.Index | All 17 tests passed. Only published, upcoming events show, earliest first. | VERIFIED FOR LESSON SLICE | Retained baseline; record regression output |
| FR-SRH-003 | Details action and View | Details page opens. Missing and draft events show "Event Not Found" (404). Test passed. | VERIFIED FOR LESSON SLICE | Retained behavior requires observed evidence |
| FR-SRH-004 / FR-SRH-008 | Details scope | Not checked. | PARTIAL | Complete availability calculations and previously Published Cancelled-event Details visibility |
| FR-SRH-005–006 | Index predicates and GET form | Test passed. Searching "Library" or "Student Center" finds the right event. Category filter works. Searching "Movie" finds nothing (cancelled event stays hidden). Search and category work together. The form keeps what was typed. | VERIFIED FOR LESSON SLICE | Confirm intersection and public eligibility |
| FR-SRH-007 | Index empty state | Test passed. No matches shows a "no events" message. | VERIFIED FOR LESSON SLICE | Record response and visible message |
| FR-SRH-009 | Count, bounds, and navigation | Paging test passed for 10, 25 and 50 per page. Page shows "Showing 1–2 of 2 events." Page size choice is kept. | PARTIAL | Record range, links, and carried criteria |
| SRS §11 | Page normalization | Tests passed. Bad page numbers show page 1. Bad page sizes show an "Invalid Page Size" page (400). | VERIFIED FOR LESSON SLICE | Verify first, last, and empty page policies |
| NFR-PER-002 | Database query | The database does the filtering and paging. A page never has more events than chosen. | PARTIAL | No measured performance evidence yet |
| NFR-ACC-001–003 / NFR-COM-002 | Razor and site.css | Form boxes have labels. Tab key shows a blue outline. Page fits a phone screen. | VERIFIED FOR LESSON SLICE | Record actual accessibility and responsive observations |
| AC-001 / AC-010 | Catalog and automated checks | Builds, 17 tests pass, browser checks pass. | PARTIAL | Final-system acceptance remains open |

**Evidence context:** Run `dotnet build` and `dotnet test`, record the test results, and compare the manual inspector output with the expected scenarios. Both are necessary to evidence that requirements have been implemented and verified.
