TODO: page update is in progress

## About Release

In Linq To DB 6 we concentrated on refactoring of existing query parser, which architecture had no significant changes for more than 10 years, leading to multiple issues when you need to add new functionality or fix existing one. With this refactoring we plan to reach following goals:
- make code more clean and easy to understand;
- get rid of a lot of shortcuts and workarounds;
- fix performance issues with old parser implementation;
- fix long standing issues in query parsing and generation;
- prepare grounds for future improvements.

Doing such refactorings could introduce regressions, so we urge you to try it early and report any issues you discovered.

## API Removals/Changes

As part of work on this release we removed or changed some of existing APIs, which could require changes from you to use new version of `Linq To DB`.

- **(Preview 1)** ([#4332](https://github.com/linq2db/linq2db/pull/4332)) We removed context cloning functionality, which includes `IDataContext.Clone(bool)` and `IAsyncDbConnection.TryClone()` interface methods alongside with `ICloneable` interface implementation on `DataConnection`. This code was used by previous versions of `Linq To DB` as quite ugly workaround for design issues with complex queries translation. It was never intended for use by users and we don't plan to introduce any replacements.

## Target Frameworks Review

**(Preview 1)** ([PR #4370](https://github.com/linq2db/linq2db/pull/4370))

We are removing some old frameworks, and add new. New list of supported TFMs:

- `net462`: .NET Framework 4.6.2, which is an oldest suppored .NET Framework version. Replaces `net45`, `net46` and `net472` in previous releases
- `netstandard2.0`: to provide support for out-of-date runtimes and TFMs (`netstandard2.1` and `netcoreapp3.1` were removed)
- `net6.0`: as lowest supported .NET version
- `net8.0`: as latest supported .NET version

All listed above TFMs added to all binary nugets except `linq2db.Remote.Wcf` which currently supports only .NET Framework.

## Fixed Issues

Below is the list of known issues, fixed in this release (list is probably incomplete).

## New features

### New Query Parser

### F# Support Changes

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4362)

As a part of query parser refactoring we decided to move F# support code to separate library which has following benefits:

- support is not enabled by default for all users meaning it doesn't affect performance of non-F# code;
- new library use F# code instead of old approach with reflection and dynamic code where we need to access F#-specific functionality;
- it will allow us to extend F# support in future more easily.

For this release there is no functional changes to F# support, we just moved support code to separate library.

If you use `Linq To DB` with F# code, you shold add reference to `linq2db.FSharp` nuget and enable F# support in your database context:

```cs
using var db = new DataConnection(
  new DataOptions()
    .UseSqlServer(@"Server=.\;Database=Northwind;Trusted_Connection=True;")
    // enables F# Services for connection
    .UseFSharp());
```

## Database-specific Changes

### ClickHouse

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4452)

Dropped support for old versions (pre-`2.2.10`) of Octonica provider for TCP protocol. In any case we recommend to use latest version (currently `3.1.3`) as one having less compatibility issues with `Linq To DB`.
