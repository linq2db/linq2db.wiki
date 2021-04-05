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