# Campus Events Management System (CEMS)

CEMS is a server-rendered ASP.NET Core MVC/Razor web app. It uses Identity for
accounts, EF Core with SQL Server for data, its own CSS, and an xUnit test project.

## Repository layout

- `COMP2052 CEMS Capstone.slnx`: solution file
- `src/CampusEvents/`: the web app
- `tests/CampusEvents.Tests/`: database and HTTP tests
- `docs/Project1-Traceability.md`: requirements and test evidence

## Prerequisites and Development setup

- .NET SDK: 10.0.405
- Target framework: `net10.0`
- EF Core tools: 10.0.13
- SQL Server: SQL Server 2025 Express LocalDB (17.0.1000.7)

The app reads its database connection and the two starting accounts (Organizer
and Administrator) from user secrets, as set up in Lesson 4. From
`src/CampusEvents`, set them with your own values:

```cmd
cd src\CampusEvents
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<connection string>"
dotnet user-secrets set "SeedAccounts:Organizer:Email" "<organizer email>"
dotnet user-secrets set "SeedAccounts:Organizer:Password" "<organizer password>"
dotnet user-secrets set "SeedAccounts:Administrator:Email" "<administrator email>"
dotnet user-secrets set "SeedAccounts:Administrator:Password" "<administrator password>"
cd ..\..
```

Point the connection at a separate Development database, never a live one.

## Database and app

From the solution folder:

```cmd
cd src\CampusEvents
dotnet ef migrations list
dotnet ef database update
dotnet run
```

Stop the app with Ctrl+C, then go back to the solution folder:

```cmd
cd ..\..
```

Open the URL printed by the application and select Events.

If you want to use HTTPS run:

```cmd
dotnet dev-certs https --trust
```

once, from then on only this:

```cmd
dotnet run --project src/CampusEvents --launch-profile https
```

## Tests

From the solution folder:

```cmd
dotnet test .\tests\CampusEvents.Tests\CampusEvents.Tests.csproj
```

## Roles, errors and quality checks

Anyone who registers an account is a Participant. Organizer and Administrator
access is given by an Administrator (or by the Development setup). The server checks
the user's role and the security token on every protected action. If something
unexpected breaks outside Development, users see a plain error page. See the
traceability record for the browser, accessibility, security, concurrency and
speed checks.

Browsers: checked in a Chromium-based desktop browser, at desktop and 375 px phone
widths. A second desktop browser has not been checked yet.

Last-seat checks (two people trying to take the last place):

1. Automated: the test `CompetingRequests_ForLastSeat_OnlyOnePersists` sends two
   registrations for one remaining place. One succeeds and the other is told it's full.
2. Manual SQL lock check (Lesson 7): in one SQL session, run `BEGIN TRANSACTION` and
   `SELECT [Id], [Capacity] FROM [Events] WITH (UPDLOCK, HOLDLOCK) WHERE [Id] = <id>`.
   Register for that Event in a browser and see it wait. Run `COMMIT TRANSACTION` in
   the same session, then check the result and the count. Only use a throwaway
   database. Not done yet.

If dependency restore reports a vulnerability, inspect the package advisory. Update the affected direct dependency to a compatible patched version, then rebuild and retest.

```cmd
dotnet package update --vulnerable --project src/CampusEvents
```

## Release and deployment

Build a Release version and record the commit, the package checksum, the test
results and the settings the host needs in `docs/Project1-Traceability.md`.
Lesson 10 covers the host, the database update, deployment and checking the live site.

- [Production readiness](docs/Production-Readiness.md)
- [Operations SOP (release steps)](docs/Operations-SOP.md)
- [Recovery and incident response](docs/Recovery-and-Incident-Response.md)
