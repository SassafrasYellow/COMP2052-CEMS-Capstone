# CEMS Production Readiness

This register records operating decisions and checks that sit outside the SRS acceptance criteria. SRS requirement statuses stay in `docs/Project1-Traceability.md`.

Owners are written as roles. In this course the student fills the application roles; host, database and privacy roles belong to whoever approves the Lesson 10 environment.

## Operational control register

| Control ID | Owner | Environment and artifact | Check / observation | Status | Decision or next action |
| --- | --- | --- | --- | --- | --- |
| OPS-ACCOUNT | Application maintainer | `Program.cs` policy `account-post`; `AccountController` Login and Register POSTs; local Development run | Five wrong-password Login POSTs (with valid tokens) were allowed; the 6th and 7th returned HTTP 429 with "Too many attempts. Please try again later." and `Retry-After: 60`. Five Register POSTs were allowed; the 6th (valid new account) returned 429 and no account was created. After the window reset, an Administrator login worked. Seven repeat Event Register requests were not limited. | VERIFIED | Lab budget is 5 POSTs per minute per path and address. Identity lockout stays off (`lockoutOnFailure: false`, as inherited). Production uses the same budget (Lesson 10, no change). |
| OPS-HTTP-LOG | Application/host operator | `AddHttpLogging` with method, path, status and duration only; category `Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware` at Information in `appsettings.Development.json`; local console | On the local Development console the student saw three `StatusCode: 429` entries and one `StatusCode: 500` entry. Request bodies, headers, cookies and query strings are not enabled in the field list. | NOT VERIFIED | Local console only; the output was viewed, not captured, so no redaction test was recorded. Host sink, access and retention: BLOCKED—HOST NOT SPECIFIED. |
| OPS-SQL / OPS-PRIV | Deployment operator / DBA | MonsterASP.NET SQL Server 2025 database (Lesson 10) | MonsterASP.NET gives one SQL login per database. That login applied the four migrations and is the one in the app's live connection string. No separate runtime or migration principal exists. | NOT VERIFIED | Known gap: the app runs with the same rights as the migration login. A limited `cems_runtime` user could not be created on this host. |
| OPS-SECRETS | Host operator | GitHub repository secrets; `cems-cd.yml`; `appsettings.Production.json` written at deploy time | Tracked settings and workflow files contain no passwords or connection strings. The live connection string is the secret `PRODUCTION_CONNECTION_STRING`, written into `appsettings.Production.json` in the deploy folder only; the Web Deploy login is `MSDEPLOY_USER` / `MSDEPLOY_PASSWORD`. HTTPS was turned on in the MonsterASP.NET control panel and `https://cems-sassaafras.runasp.net` loads securely. | VERIFIED | Cookie, proxy and Data Protection key settings were not inspected on the host. |
| OPS-DATA | Data/privacy owner | Data inventory below; `AdminUsersController` security event | An Organizer grant wrote a log line naming the action, the acting user's ID (`seed-administrator-001`), the target user ID, the outcome and a trace ID. No names, emails or passwords appeared in it. | NOT VERIFIED | Retention and access to logs: BLOCKED—POLICY UNDECIDED. Removal and Administrator Cancel events are not logged (code not printed in the lesson). |
| OPS-SUPPLY | Release maintainer | NuGet audit; Release package | First audit found `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 10.0.13 (Moderate, GHSA-47j5-f64q-w7xc) and `Microsoft.Extensions.Identity.Core` 10.0.13 (Moderate GHSA-47j5-f64q-w7xc, High GHSA-fq9x-gv3c-8fxr). Updated `Microsoft.AspNetCore.Identity.EntityFrameworkCore` to 10.0.16 (patched version). Re-audit: no vulnerable packages in either project. Build: 0 warnings (was 8). Tests: 79 passed. Release SHA-256 `d4f925bf40e737dd2f738f265c2e2f37c4295c2854848b17f2e99ac6e43955f2`. | VERIFIED | `Microsoft.EntityFrameworkCore` now resolves to 10.0.16 while EF SqlServer and Design stay at 10.0.13; tests pass with this mix. |
| OPS-SEED | Application maintainer | Live database; `IdentitySeedData`, `DbInitializer` | Seeding only runs in Development, so the live database was seeded by running the app once locally in Development against it. The live Organizer and Administrator accounts therefore use the Development seed passwords. | NOT VERIFIED | Change both passwords on the live site, or delete the site, after grading. |
| OPS-RECOVERY | DBA/operations/security owner | `docs/Operations-SOP.md`, `docs/Recovery-and-Incident-Response.md` | Procedures written. No backup/restore rehearsal or tabletop was run. | NOT VERIFIED | RPO/RTO: BLOCKED—POLICY UNDECIDED. Rehearse in Lesson 10 or record as not executed. |
| OPS-TIME | Application maintainer / policy owner | `TimeProvider.GetLocalNow()` | The app uses the server's local time zone. No application time zone has been approved. | BLOCKED—POLICY UNDECIDED | The lesson describes a configured time zone but prints no code for it. |

## Configuration inventory

| Configuration or asset | Development source | Production owner or source | Required review |
| --- | --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | User secrets | GitHub secret `PRODUCTION_CONNECTION_STRING`, written to `appsettings.Production.json` at deploy time (Lesson 10) | Correct target, encrypted transport, least-privilege account |
| `SeedAccounts:*` | User secrets (Lesson 4) | Not deployed; live accounts were seeded once from a local Development run (`OPS-SEED`) | Seeding only runs in Development |
| `ASPNETCORE_ENVIRONMENT` | `launchSettings.json` (Development) | Not set on MonsterASP.NET, so ASP.NET Core uses its default, `Production` (the live site shows the generic error page) | Generic error page and no seeding in Production |
| Application time-zone identifier | None (server local time) | Policy owner | Same interpretation on every server; DST rules |
| Identity application cookie | Identity defaults | Application/deployment owner | Secure transport, `HttpOnly`, lifetime and renewal |
| ASP.NET Core Data Protection key ring | Local developer profile | Host security owner | Survives restart and is shared when multiple instances serve the same app |
| Proxy, TLS, ports, SQL network access | `http://localhost:5082` | Infrastructure operator | Only trusted forwarding sources; encrypted external traffic; restricted SQL access |

## Privilege matrix

| Authority | CEMS responsibility | Privileges that belong elsewhere |
| --- | --- | --- |
| Application runtime SQL principal | Execute the EF Core/Identity queries and writes required by normal requests | Server administration, schema migration, unrestricted `db_owner`, `sa` |
| Migration/deployment SQL principal | Apply reviewed EF Core migrations during authorized releases | Everyday web request processing |
| SQL Server instance administrator / DBA | Manage instance, provision protected accounts, coordinate backups and restore privileges | Automatic use as the application's connection identity |
| Identity/security authority | Approve privileged-user provisioning and role governance when independent separation is required | Automatic equivalence with CEMS Organizer or Administrator |
| Data/privacy owner | Approve access to registration information, retention, disclosure and incident decisions | Authority merely because a person knows the database password |

Known limitation: a CEMS Administrator can grant its own account Organizer access and then read another Organizer's registration list (checked in Lesson 8). This is allowed by the current rules but is not separation of duties.

## Participant data inventory

| Data or association | Used for | Ordinary authorized audience | Exposure and retention question |
| --- | --- | --- | --- |
| `ApplicationUser.DisplayName` and `Email` | Account display, sign-in, contact identity, registration roster | Account holder; permitted Organizer roster; relevant Administrator account workflow | Does any exported roster or test screenshot retain participant details? |
| Identity role membership and login state | Authorization and account governance | Server components and authorized role administrators | Who can inspect grants or diagnose rejected sign-ins? |
| `Event.OrganizerId` | Ownership and foreign-Event access decisions | Server authorization, approved management views | Are owner identifiers exposed in debug output or audit exports? |
| `Registration` user–Event association and timestamp | Current registration, capacity and My Registrations | Participant for own records; authorized Organizer oversight | What is the approved retention/deletion policy after an Event? |
| Administrator role-management actions | Privilege assignment | Authorized Administrators, incident reviewers | Who reviews self-grants and role removals? |
| SQL backups, exported diagnostics and student evidence | Recovery, operations and verification | Designated operators/reviewers | Where are copies stored, encrypted and eventually disposed of? |

Security-event fields: `occurred_at_utc | actor_user_id | action | target_type | target_id | outcome | request_or_trace_id`.

## Readiness decision

| Control | Responsible owner | Evidence/location | Decision or outstanding action |
| --- | --- | --- | --- |
| HTTP/account abuse control | Application maintainer | OPS-ACCOUNT above | Lab budget works locally; choose production budget in Lesson 10 |
| Application and SQL privileges | Deployment operator / DBA | Privilege matrix | Runtime vs migration users created in Lesson 10 |
| Authentication sessions and key ring | Host security owner | Configuration inventory | Pending host |
| Participant information | Data/privacy owner | Data inventory | Access and retention policy undecided |
| Database recovery | DBA/backup operator | Recovery document | Not rehearsed; RPO/RTO undecided |
| Incident response | Security/operations owner | Recovery document playbook | Written; not rehearsed |

Release decision (Lesson 10): deployed to MonsterASP.NET at `https://cems-sassaafras.runasp.net` through CEMS CD. Open items: one SQL login for migrations and runtime (`OPS-SQL`), Development seed passwords on the live accounts (`OPS-SEED`), and the policy and rehearsal items above.
