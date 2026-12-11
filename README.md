# Campus Events Management System (CEMS)

CEMS is a server-rendered ASP.NET Core MVC/Razor application with Identity,
EF Core, SQL Server, project-owned CSS, and an xUnit test project.

## Repository layout

- `COMP2052 CEMS Capstone.slnx`: solution file
- `src/CampusEvents/`: MVC application
- `tests/CampusEvents.Tests/`: relational and authenticated HTTP tests
- `docs/Project1-Traceability.md`: requirements and acceptance record
- `docs/Production-Readiness.md`: operational controls and decisions
- `docs/Operations-SOP.md`: deployment procedure and release record
- `docs/Recovery-and-Incident-Response.md`: outage runbook and incident playbook
- `.github/workflows/cems-ci.yml`: GitHub Actions build, test and Release package

## Prerequisites and Development configuration

| Item | Version used |
| --- | --- |
| .NET SDK | 10.0.405 (`dotnet --info`) |
| Target framework | `net10.0` |
| EF Core packages | 10.0.13 (Identity 10.0.16) |
| EF Core tools | 10.0.13 (`dotnet ef --version`, pinned in `dotnet-tools.json`) |
| SQL Server | SQL Server 2025 Express LocalDB 17.0.1000.7, instance `(localdb)\MSSQLLocalDB` |

If LocalDB reports that the automatic instance is not created, run once:

```cmd
sqllocaldb create MSSQLLocalDB -s
```

From the solution root, restore the pinned EF tool:

```cmd
dotnet tool restore
```

Configure Development secrets (from the solution root). Use your own values; never commit them:

```cmd
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=CampusEventsDb;Trusted_Connection=True;MultipleActiveResultSets=true" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Email" "<organizer email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Password" "<organizer password>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Email" "<administrator email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Password" "<administrator password>" --project src\CampusEvents
```

Passwords need at least 8 characters with an uppercase letter, a lowercase letter and a digit. Seed accounts and sample Events are only created when running in Development.

## Database and application

From the solution root, in the terminal:

```cmd
dotnet ef migrations list --project src\CampusEvents --startup-project src\CampusEvents -- --environment Development
dotnet ef database update --project src\CampusEvents --startup-project src\CampusEvents -- --environment Development
dotnet build
dotnet run --project src/CampusEvents
```

Open `http://localhost:5082` and select Events. Stop the application with Ctrl+C.

To use HTTPS instead, trust the development certificate once, then use the `https` profile:

```cmd
dotnet dev-certs https --trust
dotnet run --project src/CampusEvents --launch-profile https
```

## Automated tests

From the solution root, run:

```cmd
dotnet test
```

The tests create and delete their own GUID-named LocalDB databases. Never point them at the Development or a deployed database. Expected result: 79 passed.

## Roles, error handling, and quality checks

Participant access follows account registration; Organizer and Administrator
privileges are assigned through protected administrative/development workflows.
Protected actions enforce server authorization and anti-forgery. The shared Error
page handles unexpected non-Development failures. Login and account creation
allow 5 POSTs per minute per address; more return HTTP 429.
Follow the project traceability record for browser, accessibility, security,
concurrency, and performance checks.

Supported browsers: current Chromium-based browsers were used for all checks; a
second desktop browser is still to be checked (see `docs/Project1-Traceability.md`).
The last-seat rule is checked by the automated test
`CompetingRequests_ForLastSeat_OnlyOnePersists`; the two-session SQL lock demo
from Lesson 7 has not been run.

If a restore or build reports a package vulnerability, inspect the advisory,
update the affected direct dependency to a compatible patched version, then
rebuild and retest:

```cmd
dotnet package list --project src\CampusEvents\CampusEvents.csproj --vulnerable --include-transitive
```

## Release and deployment

Publish with Release configuration and record the source commit, artifact checksum,
test results, and required host settings in `docs/Project1-Traceability.md`.
The steps are in `docs/Operations-SOP.md`; outages and incidents are in
`docs/Recovery-and-Incident-Response.md`; open operational decisions are in
`docs/Production-Readiness.md`.
Lesson 10 covers the approved host, schema migration, deployment and live verification.
