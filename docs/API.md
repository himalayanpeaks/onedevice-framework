# OneDevice.Framework: public API summary

For consumers (DeviceDescriptor, Module, protocol packages, Agent, Portal). Keep this short; update it with every public API change.
Migration examples (old → new APIs) are in the README.

## Package
- NuGet `OneDevice.Framework`, net10.0, latest release 2.5.0. Versions come from git tags.
- Depends on: Microsoft.Extensions.Logging.Abstractions, Newtonsoft.Json, Serilog.

## Base (`OneDevice.Framework.Base`)
- `PropertyHandlers` (implements `INotifyDataErrorInfo`): base class for observable parameters.
  - `SetProperty<T>(ref field, value)`: raises `PropertyChanging`; if a handler calls `e.Reject(msg)` (or throws), the value is not stored, `PropertyValidationFailed` is raised and the error shows via `INotifyDataErrorInfo`. Otherwise stores the value and raises `PropertyChanged`. Returns whether it changed.
  - `ReadFromDevice<T>()`: asks `PropertyReadRequested` handlers for a live (hardware) value.
  - `GetProperty<T>(ref field)`: returns the backing field only.
  - `GetProperty<T>()` (no field): obsolete, use `ReadFromDevice<T>()`.
  - Events: `PropertyChanged`, `PropertyChanging`, `PropertyValidationFailed`, `PropertyReadRequested`.
- `IParameter : INotifyPropertyChanged, IHasValidation` (marker; `IHasValidation` exposes `PropertyChanging`).
- `PropertyValidationEventArgs` (`NewValue`, `IsRejected`, `ErrorMessage`, `Reject(msg)`), `PropertyValidationFailedEventArgs`, `PropertyValidationException`, `PropertyReadRequestedEventArgs`.

## Streaming (`OneDevice.Framework.Streaming`)
- `PollingDataSource<T> where T : class`: constructed with `Func<T?>` or `Func<CancellationToken, ValueTask<T?>>`, options and optional `ILogger`.
  - `Start()`, `StopAsync()`, `Latest`, `IsRunning`, events `DataReceived` and `Error`, `ReadAllAsync()` for `await foreach`. Dispose with `DisposeAsync`/`Dispose`.
- `PollingDataSourceOptions` (record): `Interval`, `ErrorRetryDelay` (1 s), `PublishOnlyChanges` (true), `ReaderBufferSize` (100), `StopTimeout` (5 s), `Name`.

## Connection (`OneDevice.Framework.Connection`)
- `ConnectionSettings` (abstract record): `TryParse(text, out settings, out error)` / `Parse(text)` returns serial or TCP settings.
- `SerialPortSettings(portName, baudRate?)`: example `"COM3;9600"`; supports Linux/macOS port names.
- `TcpSettings(host, port?)`: example `"192.168.1.10:502"`; host names, IPv6, port range checked.
- `ToString()` gives back the init string.

## Obsolete (removed in 3.0)
| Obsolete | Replacement |
|---|---|
| `DataTunnel<T>`, `IDataAnnouncer<T>`, `BaseDataForAnnouncement` (`Libs.Announcer`) | `PollingDataSource<T>` |
| `IValidator`, `ComportValidator`, `IpAddressValidator`, `ValidatorFactory` (`Libs.Validator`) | `SerialPortSettings`, `TcpSettings`, `ConnectionSettings.TryParse` |
| `RelayCommand`, `ValidatorViewModel` | CommunityToolkit.Mvvm |
| `PropertyHandlers.GetProperty<T>()` | `ReadFromDevice<T>()` |

## Open issues
- `PackageValidationBaselineVersion` is still 2.4.0 although 2.5.0 is released; the csproj comment says to bump it after each release.
- DeviceDescriptor still references OneDevice.Framework 2.4.0.
- `PropertyHandlers` logs through the static Serilog `Log`, while `PollingDataSource` takes an `ILogger` (Microsoft.Extensions.Logging). Two logging approaches in one package.
