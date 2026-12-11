# CEMS Recovery and Incident Response

## Outage and restore runbook

Use this when CEMS shows HTTP 500, loses its SQL connection, has a migration mismatch, or the Event catalog will not load.

1. **Check without changing anything.** Is the app running? Which release package is deployed (compare its SHA-256 with `docs/Operations-SOP.md`)? Which database is it connected to? What do the error logs say? Note the reference number from the error page.
2. **Check the database.** Can the host reach SQL Server (firewall, credentials, database name)? Compare `__EFMigrationsHistory` with the migrations in the release.
3. **Escalate.** The DBA/backup operator owns database access and restores. Diagnose with the least database privilege needed.
4. **Restore only with approval.** The DBA or host operator restores the backup into a **separate** database first.
5. **Check the restored copy:** sample Events, current Registrations and counts, Identity accounts and roles, Category links, and `__EFMigrationsHistory`. Treat restored data as sensitive.
6. **Switch over** only after the checks pass and the owner approves. Record what was restored and the recovery point.

Replacing the app package does not undo a migration or bring back deleted rows.

| Target | Value |
| --- | --- |
| RPO (most recent data the institution can lose) | BLOCKED—POLICY UNDECIDED |
| RTO (how long restoring service may take) | BLOCKED—POLICY UNDECIDED |
| Owner who sets them | Data/privacy owner with the DBA |

## Security incident playbook — Administrator self-grant and roster access

Scenario: an Administrator account grants itself Organizer access, then opens the registration list for an Event owned by another Organizer.

| Step | What happens | Owner |
| --- | --- | --- |
| Detect | The Organizer-grant security log line (action, actor ID, target ID, outcome, trace ID) and the roster request are noticed | Security/operations owner |
| Triage | Confirm whether the grant was expected | Security/identity authority |
| Contain | Remove the Organizer role; sign the account out (the old cookie keeps its roles until it expires or keys rotate); reset or disable the account if compromise is suspected | Application operator with security authority |
| Preserve | Keep the limited log metadata (no participant names or emails copied into notes) | Security/operations owner |
| Investigate | Who used the account, what was viewed, whether other roles were changed | Security/identity authority |
| Escalate | Decide whether participants must be told; this follows institutional policy, not the developer | Data/privacy owner |
| Recover | Restore normal access; confirm roles and logs | Application operator |
| Review | Record what happened and what to change (for example, block self-grants) | All owners |

## Rehearsal record

| Item | Status |
| --- | --- |
| Isolated backup and restore | NOT EXECUTED |
| Tabletop of the playbook | NOT EXECUTED |
| Related local observation | Lesson 9: with the database unreachable, `/Events` showed the generic error page (HTTP 500) with a reference number and no SQL details |
