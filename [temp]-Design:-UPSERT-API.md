#### Changelog
- replaced `Insert*With` API with `Insert*(Iqueryable<cte>)`
- [pgsql] specificed pgsql support for designer APIs
- [pgsql] added `string conflictConstraint` parameter overload for `ON CONFLICT` clause
- [pgsql] added `RETURNING` APIs (both materialized and as subquery)
- corrected return type for `*WithOutput` APIs
- corrected type parameters naming
- [pgsql] added missing `IsertOrNothing*Output` APIs
- [mysql/mariadb] specified support by mariadb and/or mysql and added missing APIs
- added naming conventions

https://github.com/linq2db/linq2db/wiki/%5Btemp%5D-Design:-UPSERT-API/_history

#### Naming conventions

##### Type parameters
- `TTarget`: type of insert target table mapping
- `TSource`: type of insert source record (CTE, query or enumerable collection)
- `TOutput`: type of output clause record

##### Method naming components
- `Insert`  prefix: performs `INSERT` operation
- `InsertOrNothing` prefix: performs `INSERT ... ON CONFLICT NOTHING` operation
- `InsertOrUpdate` prefix: performs `INSERT ... ON CONFLICT UPDATE` operation
- `WithOutput` suffix: return data from `OUTPUT` clause
- `AsOutput` suffix: return operation with `OUTPUT` clause as selectable subquery

#### UPSERT (Firebird + SAP HANA) API
```cs
// upsert all target columns from object using match by PK
// returns number of inserted or updated records
// SUPPORT: FB, SAP HANA
int Upsert<TTarget>(this ITable<TTarget> table, TTarget obj);
// upsert all target columns from object using match by condition
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<TTarget>(this ITable<TTarget> table, TTarget obj, Expression<Func<TTarget, bool>> matchCondition);
// upsert all target columns from object using match by specific columns
// returns number of inserted or updated records
// SUPPORT: FB
int Upsert<TTarget, TMatch>(this ITable<TTarget> table, TTarget obj, Expression<Func<TTarget, TMatch>> matchSelector);
// upsert specified columns only using match by PK
// returns number of inserted or updated records
// SUPPORT: FB, SAP HANA
int Upsert<TTarget>(this ITable<TTarget> table, Expression<Func<TTarget>> sourceSelector);
// upsert specified columns only using match by condition
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<TTarget>(this ITable<TTarget> table, Expression<Func<TTarget>> sourceSelector, Expression<Func<TTarget, bool>> matchCondition);
// upsert specified columns only using match by specific columns
// returns number of inserted or updated records
// SUPPORT: FB
int Upsert<TTarget, TMatch>(this ITable<TTarget> table, Expression<Func<TTarget>> sourceSelector, Expression<Func<TTarget, TMatch>> matchSelector);
// upsert target table using data from subquery. Only columns, provided by subquery, are used for UPSERT operation
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<TTarget>(this ITable<TTarget> table, IQueryable<TTarget> source);

// upsert all target columns from object using match by PK
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<TTarget, TOutput>(this ITable<TTarget> table, TTarget obj, Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);
// upsert all target columns from object using match by specific columns
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<TTarget, TMatch, TOutput>(this ITable<TTarget> table, TTarget obj, Expression<Func<TTarget, TMatch>> matchSelector, Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);
// upsert specified columns only using match by PK
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<TTarget, TOutput>(this ITable<TTarget> table, Expression<Func<TTarget>> sourceSelector, Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);
// upsert specified columns only using match by specific columns
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<TTarget, TMatch, TOutput>(this ITable<TTarget> table, Expression<Func<TTarget>> sourceSelector, Expression<Func<TTarget, TMatch>> matchSelector, Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);

```

#### Insert API extension: `INSERT ... ON CONFLICT` and other missing functionality

```cs
// defines insert conflict action
enum ConflictAction
{
    // DB-specific replace strategy used (remove conflicting record and insert new)
    // SUPPORT: SQLite
    Replace,
    // Rollback current statement/transaction
    // SUPPORT: SQLite
    Rollback,
    // Aborts current statement and rollback statement changes
    // SUPPORT: SQLite
    Abort,
    // Aborts current statement but don't rollback changes, already made by current statement
    // SUPPORT: SQLite
    Fail,
    // Do nothing (ignores changes request) to current record and continue statement execution
    // SUPPORT: SQLite
    Ignore,
}

// THIS IS EXISTING API. WE JUST NEED TO IMPROVE CTE AS SOURCE SUPPORT
// FIX CTE SUPPORT: SQLite, postgresql
// SUPPORT WITHOUT CTE: mariadb, mysql
int Insert<TSource, TTarget>(this IQueryable<TSource> source,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter);
// multiple records insert
// SUPPORT: mariadb, mysql
int Insert<TSource, TTarget>(this IEnumerable<TSource> source,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter);
// SUPPORT: postgresql, mariadb
IEnumerable<TOutput> InsertWithOutput<TSource, TTarget, TOutput>(this IQueryable<TSource> source,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: mariadb
IEnumerable<TOutput> InsertWithOutput<TSource, TTarget, TOutput>(this IEnumerable<TSource> source,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);
// should we use AsOutput as queryable output suffix?
// SUPPORT: postgresql
IQueryable<TOutput> InsertAsOutput<TSource, TTarget, TOutput>(this IQueryable<TSource> sourceOrCte,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);


// (sqlite-only?) execute insert operation with specific conflict resolution action
// SUPPORT: SQLite
int InsertOrAction<TTarget>(this ITable<TTarget> target, ConflictAction action, Expression<Func<TTarget>> setter);

// (sqlite-only?) execute insert operation with CTE with specific conflict resolution action
// SUPPORT: SQLite
int InsertOrAction<TTarget, TSource>(this IQueryable<TSource> source, this ITable<TTarget> target, ConflictAction action, Expression<Func<TSource, TTarget>> setter);

// execute insert operation with no-op on conflict
// SUPPORT: SQLite, postgresql, mysql, mariadb
int InsertOrNothing<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter);
// SUPPORT: postgresql, mariadb
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with no-op on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrNothing<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns);
// SUPPORT: postgresql
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);

// SUPPORT: postgresql
int InsertOrNothing<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint);
// SUPPORT: postgresql
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with no-op on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrNothing<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition);
// SUPPORT: postgresql
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict
// SUPPORT: SQLite, postgresql
int InsertOrNothing<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrNothing<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns);
// SUPPORT: postgresql
TOutput? InsertOrNothingWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrNothing<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrNothing<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// TODO: InsertOrUpdate name conflicts with existing API?
// execute insert operation with update on conflict
// SUPPORT: SQLite, postgresql, mariadb, mysql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql, mariadb
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutputT, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict by constraint name used for conflict detection with update condition
// SUPPORT: postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTargetTTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget>(this ITable<TTarget, TOutput> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection and additional conflict condition with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(this ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict
// SUPPORT: SQLite, postgresql, mariadb, mysql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql, mariadb
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict with specific columns used for conflict detection with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict by constaint name used for conflict detection with update condition
// SUPPORT: postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, string conflictConstraint, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection and additional conflict condition with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<TTarget, TSource>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TTarget>> setter, Expression<Func<TTarget>> indexColumns, Expression<Func<TTarget, bool>> conflictCondition, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update, Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

```