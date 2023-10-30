Linq To DB 6 is a most important release up to date, which concentrates on huge internal refactoring of more that 10 years old codebase with following goals:
- make code more clean and easy to understand
- get rid of a lot of shortcuts and worarounds
- fix performance issues with old query parser
- fix long standing issues in query parsing and prepare grounds for more fixes.

## API Removals/Changes

- [#4332](https://github.com/linq2db/linq2db/pull/4332): this PR removes `IDataContext.Clone(bool)` method, which was used by previous versions of `Linq To DB` to workaround design issues with complex queeries translation. It was never intended for use by users and we don't plan to reintroduce it.