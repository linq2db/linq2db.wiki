#### Changelog
- replaced `Insert*With` API with `Insert*(Iqueryable<cte>)`
- [pgsql] specificed pgsql support for designer APIs
- [pgsql] added `string conflictConstraint` parameter overload for `ON CONFLICT` clause
- [pgsql] added `RETURNING` APIs (both materialized and as subquery)
- correct return type for `*WithOutput` APIs

https://github.com/linq2db/linq2db/wiki/%5Btemp%5D-Design:-UPSERT-API/_history

#### UPSERT (Firebird + SAP HANA) API
```cs
// upsert all target columns from object using match by PK
// returns number of inserted or updated records
// SUPPORT: FB, SAP HANA
int Upsert<T>(this ITable<T> table, T obj);
// upsert all target columns from object using match by condition
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<T>(this ITable<T> table, T obj, Expression<Func<T, bool>> matchCondition);
// upsert all target columns from object using match by specific columns
// returns number of inserted or updated records
// SUPPORT: FB
int Upsert<T, TMatch>(this ITable<T> table, T obj, Expression<Func<T, TMatch>> matchSelector);
// upsert specified columns only using match by PK
// returns number of inserted or updated records
// SUPPORT: FB, SAP HANA
int Upsert<T>(this ITable<T> table, Expression<Func<T>> sourceSelector);
// upsert specified columns only using match by condition
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<T>(this ITable<T> table, Expression<Func<T>> sourceSelector, Expression<Func<T, bool>> matchCondition);
// upsert specified columns only using match by specific columns
// returns number of inserted or updated records
// SUPPORT: FB
int Upsert<T, TMatch>(this ITable<T> table, Expression<Func<T>> sourceSelector, Expression<Func<T, TMatch>> matchSelector);
// upsert target table using data from subquery. Only columns, provided by subquery, are used for UPSERT operation
// returns number of inserted or updated records
// SUPPORT: SAP HANA
int Upsert<T>(this ITable<T> table, IQueryable<T> source);

// upsert all target columns from object using match by PK
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<T, TOutput>(this ITable<T> table, T obj, Expression<Func<T/*old*/, T/*new*/, TOutput>> outputSelector);
// upsert all target columns from object using match by specific columns
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<T, TMatch, TOutput>(this ITable<T> table, T obj, Expression<Func<T, TMatch>> matchSelector, Expression<Func<T/*old*/, T/*new*/, TOutput>> outputSelector);
// upsert specified columns only using match by PK
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<T, TOutput>(this ITable<T> table, Expression<Func<T>> sourceSelector, Expression<Func<T/*old*/, T/*new*/, TOutput>> outputSelector);
// upsert specified columns only using match by specific columns
// returns single OUTPUT record, created using arbitrary expressions including old and new column values for affected record
// SUPPORT: FB
TOutput UpsertWithOutput<T, TMatch, TOutput>(this ITable<T> table, Expression<Func<T>> sourceSelector, Expression<Func<T, TMatch>> matchSelector, Expression<Func<T/*old*/, T/*new*/, TOutput>> outputSelector);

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
int Insert<TSource, TTarget>(this IQueryable<TSource> sourceOrCte,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertWithOutput<TSource, TTarget, TOutput>(this IQueryable<TSource> sourceOrCte,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);
// should we use AsOutput as queryable output suffix?
// SUPPORT: postgresql
IQueryable<TOutput> InsertAsOutput<TSource, TTarget, TOutput>(this IQueryable<TSource> sourceOrCte,  this ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter, Expression<Func<TTarget, TOutput>> outputSelector);


// (sqlite-only?) execute insert operation with specific conflict resolution action
// SUPPORT: SQLite
int InsertOrAction<T>(this ITable<T> target, ConflictAction action, Expression<Func<T>> setter);

// (sqlite-only?) execute insert operation with CTE with specific conflict resolution action
// SUPPORT: SQLite
int InsertOrAction<TTarget, TCte>(this IQueryable<TCte> cteSource, this ITable<TTarget> target, ConflictAction action, Expression<Func<TCte, TTarget>> setter);

// execute insert operation with no-op on conflict
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T>(this ITable<T> target, Expression<Func<T>> setter);
// execute insert operation with no-op on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns);
// SUPPORT: postgresql
int InsertOrNothing<T>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint);
// execute insert operation with no-op on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition);

// execute insert operation with CTE with no-op on conflict
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter);
// execute insert operation with CTE with no-op on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrNothing<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with no-op on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrNothing<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrNothingWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrNothingAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// TODO: InsertOrUpdate name conflicts with existing API?
// execute insert operation with update on conflict
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutputT, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict by constraint name used for conflict detection with update condition
// SUPPORT: postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T>(this ITable<T, TOutput> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with update on conflict with specific columns used for conflict detection and additional conflict condition with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
TOutput? InsertOrUpdateWithOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TOutput>(this ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<T/*old*/, T/*new*/, T>> update, Expression<Func<T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict by constraint name used for conflict detection
// SUPPORT: postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict with specific columns used for conflict detection with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);


// execute insert operation with CTE with update on conflict by constaint name used for conflict detection with update condition
// SUPPORT: postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, string conflictConstraint, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection and additional conflict condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TTarget, TOutput>> outputSelector);

// execute insert operation with CTE with update on conflict with specific columns used for conflict detection and additional conflict condition with update condition
// SUPPORT: SQLite, postgresql
int InsertOrUpdate<T, TCte>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition);
// SUPPORT: postgresql
IEnumerable<TOutput> InsertOrUpdateWithOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);
// SUPPORT: postgresql
IQueryable<TOutput> InsertOrUpdateAsOutput<T, TCte, TOutput>(this IQueryable<TCte> cte, ITable<T> target, Expression<Func<T>> setter, Expression<Func<T>> indexColumns, Expression<Func<T, bool>> conflictCondition, Expression<Func<TCte, T/*old*/, T/*new*/, T>> update, Expression<Func<TCte, T/*old*/, T/*new*/, bool>> updateCondition, Expression<Func<TTarget, TOutput>> outputSelector);

```