# CEMS Lesson 4 — Working Traceability Evidence

| SRS reference | Implementation | Check | Result |
| --- | --- | --- | --- |
| UC-002, FR-ACC-001–002 | Register action and Identity store | Registration and duplicate email | Passed. A new account was created and stayed signed out with an "Account created" message. Using the same email again showed "already taken". A missing name, mismatched passwords and a weak password were all rejected. |
| FR-ACC-003–004 | Login and SignInManager | Valid and invalid credentials | Passed. Correct login worked. A wrong password and an unknown email both showed the same "Invalid login attempt." message. |
| FR-ACC-005, NFR-SEC-003 | Logout POST | Logout and CSRF protection | Passed. The Logout button signed the user out, and the Participant page then asked for login again. Logout and Register without the security token were rejected (400). |
| FR-ACC-006, BR-AUT-001, BR-AUT-004 | Protected endpoints | Anonymous and role access | Passed. The Participant page needs login. A normal account has no role labels and is blocked from the Organizer-only test page (test passed). The Organizer account shows the Organizer label, and the Administrator account shows the Administrator label. The Access Denied page returns 403. |
| FR-ACC-007 | Local return URL processing | Local and external return URL | Passed. After logging in from the Participant page, the user went back to it. A link to an outside website sent the user to the Events page instead. |
| NFR-SEC-001–002 | Identity configuration and roles | Migration and protected access | Passed. Identity stores and checks passwords. Password boxes are never refilled after an error. |
| NFR-SEC-004–005 | Secrets and safe error responses | Source review and UI errors | Passed. Account passwords are kept in user secrets, not in project files. Error pages show no technical details. |
| AC-002, AC-010 | Account and regression suites | HTTP, database and browser checks | Passed. All 25 tests passed using LocalDB test databases, and the browser checks passed. A normal user, the Organizer and the Administrator could all log in and open the Participant page. |

Migration upgrade: The migration only adds columns and tables; nothing is removed or renamed. The organizer kept ID seed-organizer-001, and its events still show "Campus Events Office" as organizer.
