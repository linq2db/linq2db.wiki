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

## Fixed Issues

Below is the list of known issues, fixed in this release (list is probably incomplete).

## New features

### New Query Parser

