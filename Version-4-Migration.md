- [Interceptors Migration](#migration-to-interceptors)
- [ADO.NET Interfaces Removal](#migration-from-adonet-interfaces)
- [Obsoleted code removal](##code-removals)

### T4 Changes

Due to changes to `DataConnection` API existing T4 models could produce compilation errors if stored procedures were generated for model. To resolve it you need to re-generate model using T4 templates.

### Migration to Interceptors

**IMPORTANT**: more interceptors will be added before final release

In v4 release we replace multiple existing events, delegates, properties and static settings that piled up along time with iterceptors infrastructure. Interceptor is an instance of class, that implements one or multiple interceptor interfaces with events. It is registered in `Linq To DB` (usually in `DataConnection` or `DataContext` instance) and called when one of events, defined on interceptor is triggered.

Supporting interceptors on `DataContext` level also allows user to use events, previously available only on `DataConnection` level.

#### Implemented interceptors

Interceptor interfaces:
```cs
// empty base interceptor marker interface
interface IInterceptor { }

// interceptor for command events
public interface ICommandInterceptor : IInterceptor
{
    /// <summary>
    /// Event, triggered after command prepared for execution with both command text and parameters set.
    /// </summary>
    /// <param name="eventData">Additional data for event.</param>
    /// <param name="command">Initialized command instance.</param>
    /// <returns>Returns command instance for execution.</returns>
    DbCommand CommandInitialized(CommandInitializedEventData eventData, DbCommand command);
}

public interface IConnectionInterceptor : IInterceptor
{
    /// <summary>
    /// Event, triggered before connection open.
    /// </summary>
    /// <param name="eventData">Additional data for event.</param>
    /// <param name="connection">Connection instance.</param>
    void ConnectionOpening(ConnectionOpeningEventData eventData, DbConnection connection);

    /// <summary>
    /// Event, triggered before asynchronous connection open.
    /// </summary>
    /// <param name="eventData">Additional data for event.</param>
    /// <param name="connection">Connection instance.</param>
    /// <param name="cancellationToken">Cancellation token.</param>
    Task ConnectionOpeningAsync(ConnectionOpeningEventData eventData, DbConnection connection, CancellationToken cancellationToken);

    /// <summary>
    /// Event, triggered after connection opened.
    /// </summary>
    /// <param name="eventData">Additional data for event.</param>
    /// <param name="connection">Connection instance.</param>
    void ConnectionOpened(ConnectionOpenedEventData eventData, DbConnection connection);

    /// <summary>
    /// Event, triggered after connection opened asynchronously.
    /// </summary>
    /// <param name="eventData">Additional data for event.</param>
    /// <param name="connection">Connection instance.</param>
    /// <param name="cancellationToken">Cancellation token.</param>
    Task ConnectionOpenedAsync(ConnectionOpenedEventData eventData, DbConnection connection, CancellationToken cancellationToken);
}
```

To simplify interceptor implementation following noop base classes added.
```cs
public abstract class CommandInterceptor : ICommandInterceptor
{
    public virtual DbCommand CommandInitialized(CommandInitializedEventData eventData, DbCommand command) => command;
}

public abstract class ConnectionInterceptor : IConnectionInterceptor
{
    public virtual void ConnectionOpened(ConnectionOpenedEventData eventData, DbConnection connection)
    {
    }

    public virtual Task ConnectionOpenedAsync(ConnectionOpenedEventData eventData, DbConnection connection, CancellationToken cancellationToken)
    {
        return Task.CompletedTask;
    }

    public virtual void ConnectionOpening(ConnectionOpeningEventData eventData, DbConnection connection)
    {
    }

    public virtual Task ConnectionOpeningAsync(ConnectionOpeningEventData eventData, DbConnection connection, CancellationToken cancellationToken)
    {
        return Task.CompletedTask;
    }
}
```

Interceptor instance registration:
```cs
// registration in DataContext
using (var ctx = new DataContext(...))
{
    ctx.AddInterceptor(interceptor);
}

// registration in DataConnection
using (var ctx = new DataConnection(...))
{
    ctx.AddInterceptor(interceptor);
}


// registration in DataConnection using fluent configuration
var builder = new LinqToDbConnectionOptionsBuilder()
    .UseSqlServer(connectionString)
    .WithInterceptor(interceptor);
var dc = new DataConnection(builder.Build());
```

#### Functionality, replaced by interceptors

##### DataConnection

```cs
// V3
public event Action<DataConnection, IDbConnection>? OnBeforeConnectionOpen;
// V4
IConnectionInterceptor.ConnectionOpening(...);

// V3
public event Func<DataConnection, IDbConnection, CancellationToken, Task>? OnBeforeConnectionOpenAsync;
// V4
IConnectionInterceptor.ConnectionOpeningAsync(...);

// V3
public event Action<DataConnection, IDbConnection>? OnConnectionOpened;
// V4
IConnectionInterceptor.ConnectionOpened(...);

// V3
public event Func<DataConnection, IDbConnection, CancellationToken, Task>? OnConnectionOpenedAsync;
// V4
IConnectionInterceptor.ConnectionOpenedAsync(...);

// V3
public IDataParameterCollection? LastParameters;
public  IDbCommand  Command;
// V4
ICommandInterceptor.CommandInitialized(...);
// for one-time interception following extensions could be used:
void OnNextCommandInitialized(this DataConnection dataConnection, Func<CommandInitializedEventData, DbCommand, DbCommand> onCommandInitialized);
void OnNextCommandInitialized(this DataContext dataContext, Func<CommandInitializedEventData, DbCommand, DbCommand> onCommandInitialized);
dataConnection.OnNextCommandInitialized((args, cmd) => { /**do something **/ return cmd; });
```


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