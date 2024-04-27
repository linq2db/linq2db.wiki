TODO: page update is in progress for Preview 1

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
- **(Preview 1)** [#4002](https://github.com/linq2db/linq2db/pull/4002) We replaced some provider configuration extensions for `DataOptions` with extensions having better name/parameters. For more details see [Unification of Database Configuration API](#unification-of-database-configuration-api) below
- **(Preview 1)** [#4002](https://github.com/linq2db/linq2db/pull/4002) We removed obsoleted APIs from `<DB>Tools` and unified `GetDataProvider`/`CreateDataConnection` APIs in those classes. For more details see [Changes to `DBTools` Classes](#changes-to-dbtools-classes) below
- **(Preview 1)** obsoleted T4 scaffold templates property `GenerateLinqToDBConnectionOptionsConstructors` removed. It was duplicating existing `GenerateDataOptionsConstructors` property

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

 - [#4284](https://github.com/linq2db/linq2db/issues/4284): `InvalidCastException` when parse complex query

## New features

### New Query Parser

Parser refactoring introduce a lot of improvements to LINQ handling and query generation, here we will try to mention most of the changes.

#### Changes to Parsing

TODO

#### Changes to Query Generation

##### Avoid parameters with implicit paging

Previously we always generated parameters by default for all paged queries if database supported parameters in paging clause. This makes sense for user-defined paging, but doesn't add any value for queries with paging generated as part of query translation logic where it always has same values.

Now we will use literals for such queries to avoid unnecessary parameters use:
- `(First|Single)[OrDefault][Async]` queries

```cs
var result = db.Table.Select(r => r.Field).Single();
```

```sql
-- OLD
SELECT t.Field FROM Table t LIMIT :take

-- NEW
SELECT t.Field FROM Table t LIMIT 2
```

##### Avoid pushing client-side values in final projection to server

If final query projection contains column which doesn't use server values/code, we don't try to convert it to query parameter anymore and set it's value on client during materialization. This has several benefints:
- we don't roundtrip column value to server and back
- we don't need to generate column typing code for databases that have issues with literals and parameters typing when they don't used in context where type could infered
- we don't risk to fail/loose data for types which doesn't support lossless round-tripping for some or all values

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

### Unification of Database Configuration API

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4002)

#### Changes to `DataOptions` Configuration API

To configure database provider for connection context using `DataOption` we had a set of methods like `Use<DB_NAME>(...)` with naming and set of parameters and overloads vary per database without any system. To address this issue we:
- introduced 4 overloads for databases with versioning support (per-provider or/and per-dialect)
- 2 overloads for databases without versioning (currently it is only `SQL CE`)
- added versioning support for databases that lacked it

API with 4 overloads:

```cs
// DB here is database provider name, e.g. MySql

// overloads without version parameters
UseDB(this DataOptions options, Func<DBOptions, DBOptions> optionSetter);
UseDB(this DataOptions options, string connectionString, Func<DBOptions, DBOptions> optionSetter);

// overloads with versioning parameters (dialect/provider)
// database provider could have only one versioning parameter if it doesn't have versioning for second
UseDB(
    this DataOptions                 options,
         DBVersion                   dialect          = DBVersion.AutoDetect,
         DBProvider                  provider         = DBProvider.AutoDetect,
         Func<DBOptions, DBOptions>? optionSetter     = null);
UseDB(
    this DataOptions                 options,
         string                      connectionString,
         DBVersion                   dialect          = DBVersion.AutoDetect,
         DBProvider                  provider         = DBProvider.AutoDetect,
         Func<DBOptions, DBOptions>? optionSetter     = null);
```

API with 2 overloads:

```cs
UseSqlCe(this DataOptions options, Func<DBOptions, DBOptions>? optionSetter = null);
UseSqlCe(this DataOptions options, string connectionString, Func<DBOptions, DBOptions>? optionSetter = null);
```

For most of cases migration to new API will not require changes to code, but if you used removed overload, you will need to update call to use new one.

#### Changes to Version Configuration

We adding provider/dialect versioning support for many providers that lacked it before.

New dialect configuration enums:

- `FirebirdVersion`
- `MySqlVersion`

New provider configuration enums:

- `AccessProvider`
- `InformixProvider`
- `MySqlProvider`
- `SQLiteProvider`
- `SapHanaProvider`
- `SybaseProvider`

We are open for adding more dialects and providers in future. If you want to propose dialect/provider, please fill-in corresponding feature request to issues.

#### Changes to `DBTools` Classes

Each database provider has utility class `<DB>Tools` where `DB` is provider name.

##### Obsoleted members removal

In previous releases we obsoleted bunch of methods and properties in those classes (e.g. global provider configuration options and `BulkCopy` methods) that duplicate existing functionality. In this release we are removing those APIs.

##### Unification of `*Tools` API

- all `Tools` classes now expose `AutoDetectProvider` option to globally enable or disable provider/dialect detection logic. This option is missing for SQL CE provider as it doesn't have versioning and thus detection logic. Note that we always recommend to specify provider and dialect explicitly to avoid incorrect detection if you don't need to work with dynamic environments.
- `*Tools.GetDataProvider` API signature changed to accept provider version/dialect enumerations where applicable.
- `*Tools.CreateDataConnection` API refactored to be 3 methods with
  - connection string or `DbConnection` or `DbTransaction` as first parameter
  - provider version/dialect enumerations as second parameter where applicable

Example (for SQL Server):

```cs
static class SqlServerTools
{
    // AutoDetectProvider property
    public static bool AutoDetectProvider { get; set; }

    // GetDataProvider API shape
    public static IDataProvider GetDataProvider(
        SqlServerVersion  version          = SqlServerVersion.AutoDetect,
        SqlServerProvider provider         = SqlServerProvider.AutoDetect,
        string?           connectionString = null);

    // CreateDataConnection API shape
    public static DataConnection CreateDataConnection(
        string            connectionString,
        SqlServerVersion  version  = SqlServerVersion.AutoDetect,
        SqlServerProvider provider = SqlServerProvider.AutoDetect);
    public static DataConnection CreateDataConnection(
        DbConnection      connection,
        SqlServerVersion  version  = SqlServerVersion.AutoDetect,
        SqlServerProvider provider = SqlServerProvider.AutoDetect);
    public static DataConnection CreateDataConnection(
        DbTransaction     transaction,
        SqlServerVersion  version  = SqlServerVersion.AutoDetect,
        SqlServerProvider provider = SqlServerProvider.AutoDetect);
}
```

#### Other Changes

- `MappingSchema.AddScalarType` and `MappingSchema.SetDataType` methods for value types (structs) now automatically add mapping for nullable version of type so you don't need to use two calls to map both nullable and non-nullable type. You still can do it if for some reason you want completely different mapping for nullable type (highly discouraged), but call for nullable type should go after call for non-nullable type to avoid it being overwritten
- database dialect detection now works with configuration that use external `DbConnection` or `DbTransaction` instance without connection string specified in configuration

## Database-specific Changes

### ClickHouse

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4452)

Dropped support for old versions (pre-`2.2.10`) of Octonica provider for TCP protocol. In any case we recommend to use latest version (currently `3.1.3`) as one having less compatibility issues with `Linq To DB`.

### Firebird

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4002), [#1024](https://github.com/linq2db/linq2db/issue/1024)

#### Dialect Selection

For a long time we generated Firebird SQL to be compatible with 2.5 release. To improve this situation we introduce `FirebirdVersion` dialect configuration enumeration which has 4 dialects currently:

- Firebird 2.5
- Firebird 3.0
- Firebird 4.0
- Firebird 5.0

Please inform use if you need to use older Firebird version (e.g. 2.1) or Dialect 1 databases, so we can add support for them.

#### Dialect-specific SQL Changes

- `3.0`+ : `bool` type mapped to `BOOLEAN` type by default. To use old mapping to `1`/`0` characters, use `2.5` dialect version or specify `DataType.Char` data type for boolean in your mapping
- `3.0`+ : instead of `TAKE/SKIP` paging clause `Linq To DB` will generate `OFFSET/FETCH` clause
- `3.0`+ : batch size for `BulkCopy` rised to 10Mb of generated SQL per batch instead of 64Kb for older versions
- `4.0`+ : enabled generation of `LATERAL` joins where applicable for better SQL
- `5.0`+ : rised limit of items in single `IN` predicate from 1 500 to 65 535 items
- `5.0`+ : added support for `WHEN NOT MATCHED BY SOURCE` `MERGE` operations
- `5.0`+ : added support for native `QUARTER` qualifier in `DatePart` functions

### MySQL/MariaDB

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4002)

#### Dialect Selection

To improve SQL generation for modern MySQL and MariaDB we introduce `MySqlVersion` dialect configuration enumeration which has 3 dialects currently:

- MySql 5.7 rolling release
- MySql 8.0 rolling release
- MariaDB 10/11 rolling release (we don't currently distinguish 10 vs 11 as MariaDB 11 doesn't have changes to SQL yet)

As side-effect it could result in unsupported SQL generation for older MySql versions (pre-5.7). If you need to work with older MySql servers, please inform us, so we can (re)add support for them.

#### Dialect-specific SQL Changes

- `MySQL8`/`MariaDB` : for those dialects we don't generate `FROM DUAL` fake source anymore for table-less queries with filter
- `MySQL8`/`MariaDB` : conversion to float/double now generates `CAST(? as DOUBLE/FLOAT)` instead of `CAST(? as DECIMAL(..))`
- `MySQL8` : enabled generation of `LATERAL` joins where applicable for better SQL
- `MySQL8`/`MariaDB` : enabled generation of `EXCEPT/INTERSECT ALL/DISTINCT` set operators instead of emulated SQL
- ALL: generation of non-standard `FLOAT(N)` type for column table creation removed. If you need such type for some reason you can create feature request and use `DbType="FLOAT(5)"` column mapping as workaround

### SAP HANA

**(Preview 1)** [PR](https://github.com/linq2db/linq2db/pull/4002), [#3154](https://github.com/linq2db/linq2db/issue/3154)

`LATERAL` joins generation enabled for provider to produce better SQL where applicable.

Please inform use if you need to use older (pre-HANA 2 SPS04) versions of SAP HANA, so we can add support for older versions.