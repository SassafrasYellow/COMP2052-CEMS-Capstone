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
