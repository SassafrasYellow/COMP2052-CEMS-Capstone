## Lesson 2 — Relational Data and the Public Event Catalog

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001 | `EventsController.Index`, `Details`; Events Razor Views | The Events page lists events. Clicking a title opens its details. | PARTIAL | Public catalog and Details retrieval are implemented. Remaining acceptance behavior: search, Category filtering, pagination, and registration availability. |
| FR-SRH-001 / BR-EVT-005 | `EventsController.Index`; `Views/Events/Index.cshtml` | All 17 tests passed. Only the 2 published, upcoming events show. Draft, cancelled and past events are hidden. | VERIFIED | The public catalog query uses the Published/upcoming predicate. |
| FR-SRH-002 | `EventsController.Index` | Order test passed. Events show earliest first. | VERIFIED | chronological order and ID tie-breaker are implemented. |
| FR-SRH-003 | `EventsController.Details`; `Views/Events/Details.cshtml` | Details page opens from the list. A missing event and a draft event both show "Event Not Found" (404). Test passed. | VERIFIED | Details and controlled missing-resource response are implemented. |
| FR-SRH-004 | `Views/Events/Details.cshtml` | Details page shows title, description, status, category, location, times, organizer and capacity. | PARTIAL | Current availability requires the active-registration count. |
| FR-SRH-008 | Published-only `Details` query | Not checked. | DEFERRED | Remaining acceptance behavior: direct Details access to previously Published Cancelled Events with their cancelled status visible. |
| BR-EVT-001 / BR-EVT-003 / BR-EVT-004 | `ApplicationDbContext`; `InitialCemsCatalog` migration | The migration has the start-before-end rule, the capacity-above-zero rule, and the category and organizer links. | IMPLEMENTED—UNVERIFIED | Date, capacity, and Category constraints are mapped in the initial migration. |
| BR-CAT-001 | Category relational mapping | Not checked. | DEFERRED | Remaining acceptance behavior: case-insensitive Category-name uniqueness. |
| BR-CAT-002 | Event–Category restricted-delete mapping | The migration blocks deleting a category that events use. | VERIFIED | Restricted Category deletion is configured. |
| NFR-SEC-004–005 / NFR-ACC-002–003 / NFR-COM-002 | Configuration and 404 handling; `Views/Events`; `wwwroot/css/site.css` | No database details in project files. Error page shows no technical details. Tab key shows a blue outline. Page fits a phone screen with no sideways scrolling. | VERIFIED | Security, accessibility, and responsive behavior require environment-specific observations. |
| NFR-PER-001–002 | Composed public query in `EventsController.Index` | The database does the filtering and sorting. | PARTIAL | eligibility is evaluated in SQL, but result count remains unbounded in this lesson. |
| AC-001 / AC-005 / AC-008–011 / AC-013 | Relational models, queries, migrations, tests, and setup workflow | Builds, 17 tests pass, data stays after restarting the app, README has setup steps. | PARTIAL | Record requirements individually as their related workflows and checks are completed. |

**Evidence context:** Run `dotnet build` and `dotnet test`, record the test results, and compare the manual inspector output with the expected scenarios. Both are necessary to evidence that requirements have been implemented and verified.
