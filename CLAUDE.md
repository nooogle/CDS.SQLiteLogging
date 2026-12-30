# CLAUDE.md

SQLite-backed log storage for Microsoft.Extensions.Logging, plus WinForms log viewer controls
(`CDS.SQLiteLogging.Views`). `README.md` covers use and the options. Read `RELEASE.md` before releasing.

## Commands

```bash
dotnet build CDS.SQLiteLogging/CDS.SQLiteLogging.csproj
dotnet test --project CDS.SQLiteLogging.Tests/CDS.SQLiteLogging.Tests.csproj
dotnet test --project CDS.SQLiteLogging.Tests/CDS.SQLiteLogging.Tests.csproj --filter "FullyQualifiedName~<text>"
dotnet run --project ConsoleTest --framework net10.0
dotnet run --project Benchmarking -c Release --framework net10.0
```

`dotnet test` needs `--project` here; a bare path is an error. The views and `WinFormsTest` run only on Windows.

## Rules

- The library targets `net10.0`, `net8.0` and `net48`. SQLite comes from `System.Data.SQLite` on `net48` and
  `Microsoft.Data.Sqlite` on the others, chosen with `#if` and `using` aliases, so check all three when touching database
  code. The tests run on `net10.0` only.
- `BatchLogCache` runs the middleware (`LogPipeline`) on the caller's thread, so that `GlobalLogContext` is captured at the
  moment of the log call. Keep it there, and keep middleware quick. SQLite writes happen on one background thread.
- Take table and column names from `DatabaseSchema`, never from literals.
- `LiveId` identifies an entry in memory. `DbId` exists only once the entry has been inserted.
- Tests use MSTest with AwesomeAssertions, not FluentAssertions.
- Lay out controls and forms in standard `.Designer.cs` files, so they stay editable in the Visual Studio designer.
- British English in comments, docs and UI text. XML docs on all public members.
