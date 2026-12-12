# CEMS Deployment Standard Operating Procedure

Use this for a planned, approved release. It does not cover outages or incidents; see `docs/Recovery-and-Incident-Response.md`.

| Stage | Operator action | Required handoff information |
| --- | --- | --- |
| Approve | Confirm change owner, reviewer, target, and deployment window | Approval, release commit, artifact SHA-256 |
| Preflight | Confirm SQL target identity, migration state, protected configuration, service principal and recovery point | Configuration/privilege references, backup decision and recovery owner |
| Change | Apply reviewed migration with the deployment principal; promote the approved Release artifact | Ordered steps, command/environment, change record |
| Verify | Check startup, public catalog, Organizer/Participant workflows, role permissions and persisted records | Smoke-test outcomes, schema version, correlation IDs |
| Respond | If promotion fails, decide rollback, redeploy, recovery or escalation | Trigger, responsible operator, preserved evidence and communications |

## Build the Release package

From the solution root, after `dotnet test` passes:

```cmd
dotnet publish .\src\CampusEvents\CampusEvents.csproj -c Release -o .\artifacts\CampusEvents-Release
tar -cf .\artifacts\CampusEvents-Release.tar -C .\artifacts\CampusEvents-Release .
certutil -hashfile .\artifacts\CampusEvents-Release.tar SHA256
```

`artifacts/` is ignored by Git. Never commit the package, database files or secrets.

## Go / no-go checks

Stop the release if any answer is "no":

- The tests passed for this exact code.
- The package checksum matches the recorded one.
- The target database is confirmed and a recovery point exists.
- Migrations are reviewed and applied by the migration identity, not the app's runtime identity.
- `ASPNETCORE_ENVIRONMENT=Production` and the connection string come from the host's protected settings.
- Development seeding is not used on the host.

## Release record

| Item | Lesson 9 value |
| --- | --- |
| Source | Branch `lesson-09`, on top of commit `4e63f62f44728505758c24f2a1c633cf0f6a105f` (Lesson 9 commit pending) |
| SDK / target | .NET SDK 10.0.405, `net10.0` |
| Package | `artifacts\CampusEvents-Release.tar` |
| SHA-256 | `d4f925bf40e737dd2f738f265c2e2f37c4295c2854848b17f2e99ac6e43955f2` |
| Tests | 79 discovered, 79 passed, 0 failed, 0 skipped (LocalDB) |
| Package audit | No vulnerable packages after updating Identity to 10.0.16 |
| Migrations | `InitialCemsCatalog`, `AddIdentityAuthentication`, `AddParticipantRegistrations`, `EnforceCategoryNameUniqueness` |
| CI run | NOT EXECUTED (repository not on GitHub yet) |
| Target host | Pending (Lesson 10) |
| Go / no-go | Not taken; no deployment in Lesson 9 |

## Lesson 10: deploying to MonsterASP.NET

The host is MonsterASP.NET (site `site116911`, `https://cems-sassaafras.runasp.net`) with a MonsterASP.NET SQL Server 2025 database. Lesson 10's Azure App Service steps are replaced by the steps below.

### One-time setup (done in Lesson 10)

1. In the MonsterASP.NET control panel, create the website (empty, "My own application"), turn on WebDeploy under Deploy > Visual Studio access, download the publish profile, and turn on HTTPS.
2. Create an MSSQL database (SQL Server 2025, collation `SQL_Latin1_General_CP1_CI_AS`) and turn on remote access under Users and remote.
3. Review the idempotent migration script, then apply the migrations from a developer machine with the live connection string set for that terminal only (commands in `README.md`). Clear the setting and close the terminal afterwards.
4. Load the starting data: run the app once locally in Development with its connection pointed at the live database. This creates the roles, the Organizer and Administrator accounts, the categories and the sample events. Change the seeded passwords on the live site afterwards (`OPS-SEED`).
5. Add the GitHub repository secrets `PRODUCTION_CONNECTION_STRING`, `MSDEPLOY_USER` and `MSDEPLOY_PASSWORD`.

### Each release

1. Merge the reviewed change into `main` and push. CEMS CD starts by itself (or use Run workflow).
2. The CI job must pass: build, all tests, publish and SHA-256.
3. The deploy job checks the SHA-256, uploads with Web Deploy (`-enableRule:AppOffline` takes the site offline during the copy) and loads `/Events`.
4. If the change includes a migration, apply it before step 1 (see `README.md`).
5. Smoke-test the live site: catalog, Details, sign-in, register and cancel, Organizer events, admin pages.

If a deploy fails, re-run the last green CEMS CD run, or follow `docs/Recovery-and-Incident-Response.md`.

## Release record (Lesson 10)

| Item | Lesson 10 value |
| --- | --- |
| Source | `main` at `2d6c9f4fa9c23180bd6eed18fa68286a116bf01e` (Lesson 10: Align CI and CD workflows with lesson); earlier CD run at `bae2206c2aedc1d578f7eedc911954ba8ea713c0` |
| SDK / target | .NET SDK 10.0.x on GitHub Actions `windows-2025`, `net10.0` |
| Package | `cems-release.zip`, built by CEMS CI and uploaded as artifact `cems-release-<commit>` |
| SHA-256 | Recorded in `cems-release.sha256` and in the CEMS CI run summary; checked again by the deploy job before upload |
| Tests | Full test project passed in CEMS CI (results artifact `cems-test-results-<run id>`) |
| Migrations | `InitialCemsCatalog`, `AddIdentityAuthentication`, `AddParticipantRegistrations`, `EnforceCategoryNameUniqueness`, applied to the live database before the first deploy |
| CI run | CEMS CI passed |
| CD run | CEMS CD passed (CI job and deploy job) for `bae2206` and `2d6c9f4` |
| Target host | MonsterASP.NET, `https://cems-sassaafras.runasp.net` (HTTPS on) |
| Smoke test | Catalog with sample events, Details 404 for an unknown event, generic 500 error page, signed-out `/Admin` to Login, Participant register/sign-in, register and cancel, Organizer create, edit, publish and cancel, foreign Organizer 404, Admin Cancel and role grant, search and paging, second desktop browser: all as expected |
| Go / no-go | Go. Open items: one SQL login for migrations and runtime (`OPS-SQL`); seeded accounts use Development passwords (`OPS-SEED`) |
