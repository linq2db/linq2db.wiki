NOTE: This document will be updated with more details after each new new feature/fix added to v3.


Also check corresponding [milestone](https://github.com/linq2db/linq2db/milestone/11) and [roadmap](https://github.com/linq2db/linq2db/issues/1764).

#### SQL: MERGE Statement

[PR](https://github.com/linq2db/linq2db/pull/1512)

Pre-3.0 Merge API was introduced in linq2db 1.9.0 as a replacement for older API to provide full access to MERGE statement generation for all databases (which have support for MERGE statements) instead of older API, which had limited MERGE statement support with focus on SQL Server syntax. While it succeeded, it had major design issue - it was implemented as separate non-linq API with hidden dependencies on linq2db internals. As result it was impossible to use it with remote contexts and it started to interfere with improvements to main linq2db codebase.

This release resolves all those issues by integrating Merge API into existing linq-based infrastructure while preserving public API (so you don't need to change your code that calls Merge API methods). This allowed us:
- generate better SQL for MERGE in some cases (especially for MERGE SOURCE clauses)
- use MERGE over remote contexts

Also we replacing pre-1.9.0 legacy Merge API implementation to just forward calls to new API. This will give you better MERGE SQL generation for free and remove duplicate implementation of same functionality. Note that we don't plan to extend this API in any way, so if it doesn't provide some functionality - you should use main Merge API. Also don't forget that we have [article](https://linq2db.github.io/articles/sql/merge/Merge-API-Migration.html) with all information you need to convert your legacy Merge API calls to new API.

##### Known issues/regressions
Before version 3, call to merge API with empty client-side (enumerable) source for Oracle resulted in no-op operation (no query were sent to server) with 0 records affected result returned. Version 3 will throw exception, telling that empty enumerable source is not supported for Oracle provider. Tell us if it creates issues for you, so we can try to find solution or restore old behavior.

#### Remote Context
- now you can use Merge API over remote context ([#1512](https://github.com/linq2db/linq2db/pull/1512))
- fixed old standing issue with missing support for provider-specific data read logic ([#730](https://github.com/linq2db/linq2db/pull/730))
- fixed issue where concurrent calls to same queries over remote context could result in parameters corruption

##### Serialization
Serialization of values, sent over remote context, was improved to use conversions to/from string, defined in mapping schema. By default, remote context already supports propert roundtrip serialization for following types (including nullable variants for value types):
- `bool`
- `byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `decimal`, `float`, `double`
- `char`
- `DateTime`, `DateTimeOffset`, `TimeSpan`
- `Guid`
- `Binary` and `byte[]` binary types

for other types, it will ask mapping schema to provide conversion between value and string. Don't forget that you need to configure mapping schema on both client and server sides. For this we added additional constructor to `LinqService` that accepts `MappingSchema` object (or you can set it using `LinqService.MappingSchema` property) to specify mapping schema for server-side.

#### Various changes to API surface

- fixed typo in `MappingSchema` and `MappingSchemaInfo` classes method `GetEntites` name -> `GetEntities` ([#1275](https://github.com/linq2db/linq2db/issues/1275))
- removed `SqlServerTools.SetIdentityInsert` method (it wasn't working anyway, so hardly anyone will miss it)
- `MappingSchema.GetUnderlyingDataType` second parameter changed from `ref` to `out` to better reflect behavior of this method

#### Provider-specific changes

##### DB2
- re-enable parameters use in generated SQL

##### Oracle
- re-enable parameters use in generated SQL