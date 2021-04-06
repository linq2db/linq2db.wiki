- [Interceptors Migration](#migration-to-interceptors)
- [ADO.NET Interfaces Removal](#migration-from-adonet-interfaces)
- [Obsoleted code removal](##code-removals)

### Migration to Interceptors

Set of existing events, properties and static settings were replaced with interceptors.
TODO:


### Migration from ADO.NET interfaces

`Linq To DB` replaced support of ADO.NET interfaces (listed below) with corresponding asbstract classes. Technically, even in v3 you can work with those interfaces only if they belong to class, inherited from corresponding abstract class.
- `IDataReader` and `IDataRecord` -> `DbDataReader` class
- `IDataRecord` -> `DbDataReader`
- `IDbCommand` -> `DbCommand`
- `IDbDataParameter` -> `DbParameter`
- `IDbConnection` -> `DbConnection`
- `IDbTransaction` -> `IDbTransaction`

In most of cases compiler will give you error if you try to pass interface instead of class, but there are several cases where you need to change your code.

##### MiniProfiler configuration
If you used `MiniProfiler` and confired unwrap expressions accoording to [these notes](https://github.com/linq2db/linq2db#miniprofiler) you need to replace interfaces to classes in `SetConvertExpression` calls:
```cs
// V3
MappingSchema.SetConvertExpression<ProfiledDbConnection,  IDbConnection> (db => db.WrappedConnection);
MappingSchema.SetConvertExpression<ProfiledDbDataReader,  IDataReader>   (db => db.WrappedReader);
MappingSchema.SetConvertExpression<ProfiledDbTransaction, IDbTransaction>(db => db.WrappedTransaction);
MappingSchema.SetConvertExpression<ProfiledDbCommand,     IDbCommand>    (db => db.InternalCommand);

// V4
MappingSchema.SetConvertExpression<ProfiledDbConnection,  DbConnection> (db => db.WrappedConnection);
MappingSchema.SetConvertExpression<ProfiledDbDataReader,  DataReader>   (db => db.WrappedReader);
MappingSchema.SetConvertExpression<ProfiledDbTransaction, DbTransaction>(db => db.WrappedTransaction);
MappingSchema.SetConvertExpression<ProfiledDbCommand,     DbCommand>    (db => db.InternalCommand);
```

##### Custom data reader expressions
If you had custom data reader expressions configured on data provider, you need to replace uses of `IDataReader` with `DbDataReader`
```cs
// V3
provider.SetProviderField<IDataReader, TimeSpan,DateTime>(
    (r,i) => r.GetDateTime(i) - new DateTime(1970, 1, 1));
// V4
provider.SetProviderField<DbDataReader, TimeSpan,DateTime>(
    (r,i) => r.GetDateTime(i) - new DateTime(1970, 1, 1));

// V3
provider.SetToType<IDataReader,sbyte,int>("INTEGER", (r, i) => unchecked((sbyte)r.GetInt32(i)));
// V4
provider.SetToType<DbDataReader,sbyte,int>("INTEGER", (r, i) => unchecked((sbyte)r.GetInt32(i)));

// V3
provider.SetField<IDataReader,long>((r,i) => r.GetInt64(i));
// V4
provider.SetField<DbDataReader,long>((r,i) => r.GetInt64(i));
```

### Code removals

- `bool Configuration.Linq.AllowMultipleQuery` setting removal: this setting had no effect in v3 already so you can just remove code that access it
- `Task DataConnection.CloseAsync(CancellationTask)` method removal: call parameter-less `CloseAsync()` method (close operation doesn't support cancellation)
- `Task DataConnection.DisposeAsync(CancellationTask)` method removal: call parameter-less `DisposeAsync()` method (dispose operation doesn't support cancellation)
- `DataTools.GetChar` field removal: use `Expression<>`-typed field `DataTools.GetCharExpression` instead (`GetChar` field wasn't used in v3 already)
- `OracleTools.DataReaderGetDecimal` field removal: this field wasn't used in v3 already so you can just remove code that access it
- `SqlServerTools.DataReaderGetMoney` field removal: this field wasn't used in v3 already so you can just remove code that access it
- `SqlServerTools.DataReaderGetDecimal` field removal: this field wasn't used in v3 already so you can just remove code that access it

#### Removal of `BulkCopy` helpers on `<DB>Tools` classes

Those methods were just opionated shortcuts to `DataConnection.BulkCopy` method and to fix your code you just need to call it instead.

<details> 
<summary>CLICK TO SEE MIGRATION CODE</summary>
<p>


```cs
// AccessTools.MultipleRowsCopy =>
// FirebirdTools.MultipleRowsCopy =>
// MySqlTools.MultipleRowsCopy =>
// OracleTools.MultipleRowsCopy =>
// PostgreSQLTools.MultipleRowsCopy =>
// SQLiteTools.MultipleRowsCopy =>
// SqlCeTools.MultipleRowsCopy =>
// SybaseTools.MultipleRowsCopy =>
dataConnection.BulkCopy(
  new BulkCopyOptions
  {
    BulkCopyType       = BulkCopyType.MultipleRows,
    MaxBatchSize       = maxBatchSize, // default was 1000
    RowsCopiedCallback = rowsCopiedCallback, // default was null
  }, source);

// DB2Tools.MultipleRowsCopy =>
// InformixTools.MultipleRowsCopy =>
dataConnection.BulkCopy(
  new BulkCopyOptions
  {
    BulkCopyType       = BulkCopyType.ProviderSpecific, // right, ProviderSpecific used
    MaxBatchSize       = maxBatchSize, // default was 1000
    RowsCopiedCallback = rowsCopiedCallback, // default was null
  }, source);

// DB2Tools.ProviderSpecificBulkCopy =>
dataConnection.BulkCopy(
  new BulkCopyOptions
  {
    BulkCopyType       = BulkCopyType.ProviderSpecific,
    BulkCopyTimeout    = bulkCopyTimeout, // default was null
    KeepIdentity       = keepIdentity, // default was false
    NotifyAfter        = notifyAfter, // default was 0
    RowsCopiedCallback = rowsCopiedCallback, // default was null
  }, source);

// OracleTools.ProviderSpecificBulkCopy =>
dataConnection.BulkCopy(
  new BulkCopyOptions
  {
    BulkCopyType       = BulkCopyType.ProviderSpecific,
    MaxBatchSize       = maxBatchSize, // default was null
    BulkCopyTimeout    = bulkCopyTimeout, // default was null
    NotifyAfter        = notifyAfter, // default was 0
    RowsCopiedCallback = rowsCopiedCallback, // default was null
  }, source);

// SqlServerTools.ProviderSpecificBulkCopy =>
dataConnection.BulkCopy(
  new BulkCopyOptions
  {
    BulkCopyType       = BulkCopyType.ProviderSpecific,
    MaxBatchSize       = maxBatchSize, // default was null
    BulkCopyTimeout    = bulkCopyTimeout, // default was null
    KeepIdentity       = keepIdentity, // default was false
    CheckConstraints   = checkConstraints, // default was false
    NotifyAfter        = notifyAfter, // default was 0
    RowsCopiedCallback = rowsCopiedCallback, // default was null
  }, source);
```

</p></details>