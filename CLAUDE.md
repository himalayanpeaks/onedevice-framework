# OneDevice.Framework

Base library for OneDevice device drivers: observable, validated parameters; polling data sources; connection-string parsing.
Lowest layer of the stack. Module, the protocol packages (IO-Link, CAN, ...), Agent, Portal and DeviceDescriptor all build on it.
Its public API, which those consumers rely on, is described in docs/API.md. Read that file before changing anything public.

## Layout (OneDevice.Framework/OneDevice.Framework.sln)
- `Base/`: `PropertyHandlers` (base class for every parameter/variable), `IParameter`, `IHasValidation`, validation and read-request event args.
- `Streaming/`: `PollingDataSource<T>` and options (2.5+ replacement for `DataTunnel`).
- `Connection/`: `ConnectionSettings`, `SerialPortSettings`, `TcpSettings` (2.5+ replacement for the validators).
- `Libs/`: obsolete since 2.5, to be removed in 3.0: `DataTunnel`, `IDataAnnouncer`, `IValidator`/`ValidatorFactory`, `RelayCommand`, `ValidatorViewModel`.
- `OneDevice.Framework.UnitTest`: xUnit tests, mirroring the folders above.

## Build and test
- .NET 10. `dotnet build OneDevice.Framework/OneDevice.Framework.sln` and `dotnet test OneDevice.Framework/OneDevice.Framework.sln`
- CI: `.github/workflows/dotnet-desktop.yml` builds, tests and packs on main/PRs. A version tag (`2.5.0` or `v2.5.0`) publishes to nuget.org via Trusted Publishing.
- Package validation is on. `dotnet pack` fails if the public API breaks compared to the baseline version in the csproj. Bump the baseline after each release.

## Conventions
- Changes to `PropertyHandlers` affect every variable in every consumer. Keep them backward compatible and covered by tests.
- New APIs go next to old ones; old ones get `[Obsolete]` with a pointer to the replacement and are removed only in a major version. The README "What's new / how to migrate" table lists these.
- UI helpers don't belong in the core framework (3.0 removes them).

## Keeping docs current
- After changing any public type, member, or package dependency/version, update docs/API.md in the same change (and the README migration table if something becomes obsolete).
- Before finishing a task, update "Current status" below.

## Current status
- 2.5.0 released: reject-based validation, `ReadFromDevice`, `PollingDataSource`, typed connection settings. Old APIs obsolete.
- Next major (3.0): remove obsolete APIs. Known gaps: see "Open issues" in docs/API.md.
