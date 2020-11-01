#### Changelog
<details> 
<summary>Show</summary>
<p>

- replaced `Insert*With` API with `Insert*(Iqueryable<cte>)`
- [pgsql] specificed pgsql support for designer APIs
- [pgsql] added `string conflictConstraint` parameter overload for `ON CONFLICT` clause
- [pgsql] added `RETURNING` APIs (both materialized and as subquery)
- corrected return type for `*WithOutput` APIs
- corrected type parameters naming
- [pgsql] added missing `IsertOrNothing*Output` APIs
- [mysql/mariadb] specified support by mariadb and/or mysql and added missing APIs
- added naming conventions
- separate method groups visually and format APIs
- [pgsql] added missing enumerable source overrides
- [mssql] add `InsertWithOutputInto()`
- [access] add Access support info
- [db2] add DB2 LUW support info, add `InsertInto*` API to support insert into updatable CTE/Query
- [db2] add DB2 z/OS support info
- [db2] add DB2 iSeries support info (to not miss required APIs)
- [firebird] add Firebird insert support info
- [informix] add Informix insert support info

</p></details>

https://github.com/linq2db/linq2db/wiki/%5Btemp%5D-Design:-UPSERT-API/_history

#### References
- MS Access: [INSERT INTO](https://docs.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/insert-into-statement-microsoft-access-sql)
- DB2 LUW: [INSERT](https://www.ibm.com/support/knowledgecenter/SSEPGG_11.5.0/com.ibm.db2.luw.sql.ref.doc/doc/r0000970.html?pos=2)
- DB2 z/OS: [INSERT](https://www.ibm.com/support/knowledgecenter/SSEPEK_12.0.0/sqlref/src/tpc/db2z_sql_insert.html)
- DB2 iSeries: [INSERT](https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/db2/rbafzbackup.htm)
- Firebird: [INSERT + UPDATE OR INSERT](https://firebirdsql.org/en/reference-manuals/) (see 3.0 russian pdf for latest docs)
- Informix: [INSERT](https://www.ibm.com/support/knowledgecenter/SSGU8G_14.1.0/com.ibm.sqls.doc/ids_sqs_0861.htm)

#### Naming conventions and other notes

##### Type parameters
- `TTarget`: type of insert target table mapping
- `TSource`: type of insert source record (CTE, query or enumerable collection)
- `TOutput`: type of output clause record

##### Method naming components
- `Insert`  prefix: performs `INSERT` operation into table or view (`ITable<T>`)
- `InsertInto`  prefix: performs `INSERT` operation into select query or CTE (name?) (`IQueryable<T>`)
- `InsertOrNothing` prefix: performs `INSERT ... ON CONFLICT NOTHING` operation
- `InsertOrUpdate` prefix: performs `INSERT ... ON CONFLICT UPDATE` operation
- `WithOutput` suffix: return data from `OUTPUT` clause
- `AsOutput` suffix: return operation with `OUTPUT` clause as selectable subquery
- `WithOutputInto` suffix: insert data from `OUTPUT` clause directly into another table

##### CTE support
`IQueryable` data source could be subquery or CTE and not all databases support both of them with insert. Below we document support per-database (using latest version of DB).

|  Database   |       Subquery     |        CTE         |
|-------------|--------------------|--------------------|
| Access      | :heavy_check_mark: |         :x:        |
| DB2 LUW     | :heavy_check_mark: | :heavy_check_mark: |
| DB2 z/OS    | :heavy_check_mark: | :heavy_check_mark: |
| DB2 iSeries | :heavy_check_mark: | :heavy_check_mark: |
| Firebird    | :heavy_check_mark: | :heavy_check_mark: |
| Informix    | :heavy_check_mark: |         :x:        |
| MariaDB     | :heavy_check_mark: |         :x:        |
| MySQL       | :heavy_check_mark: |         :x:        |
| PostgreSQL  | :heavy_check_mark: | :heavy_check_mark: |
| Oracle      | :heavy_check_mark: | :heavy_check_mark: |
| SQLite      | :heavy_check_mark: | :heavy_check_mark: |
| SQL Server  | :heavy_check_mark: | :heavy_check_mark: |

#### Proposed APIs

##### Upsert operation

<details> 
<summary>Show</summary>
<p>

UPSERT operation provided by some databases and compared to INSERT OR UPDATE has less flexibility (like lack of separate insert and update setters).

###### Upsert by PK

```cs
// Firebird
// SAP HANA
int Upsert<TTarget>(
    this ITable<TTarget> table,
    TTarget obj);

// Firebird
// SAP HANA
int Upsert<TTarget>(
    this ITable<TTarget> table,
    Expression<Func<TTarget>> selector);

// SAP HANA
int Upsert<TTarget>(
    this IQueryable<TTarget> source,
    ITable<TTarget> table);

// Firebird
TOutput UpsertWithOutput<TTarget, TOutput>(
    this ITable<TTarget> table,
    TTarget obj,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);

// Firebird
TOutput UpsertWithOutput<TTarget, TOutput>(
    this ITable<TTarget> table,
    Expression<Func<TTarget>> sourceSelector,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);
```

###### Upsert by match condition

```cs
// SAP HANA
int Upsert<TTarget>(
    this ITable<TTarget> table,
    TTarget obj,
    Expression<Func<TTarget, bool>> matchCondition);

// SAP HANA
int Upsert<TTarget>(
    this ITable<TTarget> table,
    Expression<Func<TTarget>> sourceSelector,
    Expression<Func<TTarget, bool>> matchCondition);
```

###### Upsert by match columns

```cs
// Firebird
int Upsert<TTarget, TMatch>(
    this ITable<TTarget> table,
    TTarget obj,
    Expression<Func<TTarget, TMatch>> matchSelector);

// Firebird
int Upsert<TTarget, TMatch>(
    this ITable<TTarget> table,
    Expression<Func<TTarget>> sourceSelector,
    Expression<Func<TTarget, TMatch>> matchSelector);

// Firebird
TOutput UpsertWithOutput<TTarget, TMatch, TOutput>(
    this ITable<TTarget> table,
    TTarget obj,
    Expression<Func<TTarget, TMatch>> matchSelector,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);

// Firebird
TOutput UpsertWithOutput<TTarget, TMatch, TOutput>(
    this ITable<TTarget> table,
    Expression<Func<TTarget>> sourceSelector,
    Expression<Func<TTarget, TMatch>> matchSelector,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TOutput>> outputSelector);
```
</p></details>

Note that some of mentioned APIs already exist and we just need to improve generated SQL.

##### Insert operation

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query
- by result: output into another table

```cs
// Access
// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// Firebird
// Informix
// SQLite
// PostgreSQL
// MariaDB
// MySQL
// Oracle
// SQL Server
int Insert<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter);

// DB2 LUW
int InsertInto<TTarget>(
    this IQueryable<TTarget> target,
    Expression<Func<TTarget>> setter);

// Access
// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// Firebird
// Informix
// SQLite
// PostgreSQL
// MariaDB
// MySQL
// Oracle
// SQL Server
int Insert<TSource, TTarget>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter);

// DB2 LUW
int InsertInto<TSource, TTarget>(
    this IQueryable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter);

// informix-only. Probably doesn't make sense to implement without request
// Informix
int Insert<TSource, TTarget>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    string procedureOrFunctionName,
    bool procedure, // or function. it's matter
    ?[] parameters, // we use various types for parameters, not important for this document
    // note: would be nice to isolate this junk already in some custom struct (ObjectName)
    string? schema = null,
    string? database = null,
    string? server = null);

// SQLite
// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// PostgreSQL
// MariaDB
// MySQL
// Oracle
// SQL Server
int Insert<TSource, TTarget>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter);

// DB2 LUW
int InsertInto<TSource, TTarget>(
    this IEnumerable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter);

/** WithOutput **/

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// Firebird
// PostgreSQL
// MariaDB
// SQL Server
IEnumerable<TOutput> InsertWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IEnumerable<TOutput> InsertIntoWithOutput<TTarget, TOutput>(
    this IQueryable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// Firebird
// PostgreSQL
// MariaDB
// SQL Server
IEnumerable<TOutput> InsertWithOutput<TSource, TTarget, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IEnumerable<TOutput> InsertIntoWithOutput<TSource, TTarget, TOutput>(
    this IQueryable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// PostgreSQL
// MariaDB
// SQL Server
IEnumerable<TOutput> InsertWithOutput<TSource, TTarget, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IEnumerable<TOutput> InsertIntoWithOutput<TSource, TTarget, TOutput>(
    this IEnumerable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// PostgreSQL
IQueryable<TOutput> InsertAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IQueryable<TOutput> InsertIntoAsOutput<TTarget, TOutput>(
    this IQueryable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// PostgreSQL
IQueryable<TOutput> InsertAsOutput<TSource, TTarget, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IQueryable<TOutput> InsertIntoAsOutput<TSource, TTarget, TOutput>(
    this IQueryable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
// DB2 z/OS
// DB2 iSeries
// PostgreSQL
IQueryable<TOutput> InsertAsOutput<TSource, TTarget, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// DB2 LUW
IQueryable<TOutput> InsertIntoAsOutput<TSource, TTarget, TOutput>(
    this IEnumerable<TSource> source,
    IQueryable<TTarget> target,
    Expression<Func<TSource, TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** Into **/

// SQL Server
int InsertWithOutput<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    ITable<TTarget> outputTable);

// SQL Server
int InsertWithOutput<TTarget,TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    ITable<TOutput> outputTable,
    Expression<Func<TTarget, TOutput>> outputSelector);

// SQL Server
int InsertWithOutputInto<TSource,TTarget>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource,TTarget>> setter,
    ITable<TTarget> outputTable);

// SQL Server
int InsertWithOutputInto<TSource,TTarget,TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TSource,TTarget>> setter,
    ITable<TOutput> outputTable,
    Expression<Func<TTarget, TOutput>> outputSelector);

```
</p></details>

##### Insert or conflict action (SQLite only)

<details> 
<summary>Show</summary>
<p>

```cs
// defines insert conflict action
enum ConflictAction
{
    // DB-specific replace strategy used (remove conflicting record and insert new)
    Replace,
    // Rollback current statement/transaction
    Rollback,
    // Aborts current statement and rollback statement changes
    Abort,
    // Aborts current statement but don't rollback changes, already made by current statement
    Fail,
    // Do nothing (ignores changes request) to current record and continue statement execution
    Ignore,
}

int InsertOrAction<TTarget>(
    this ITable<TTarget> target,
    ConflictAction action,
    Expression<Func<TTarget>> setter);

int InsertOrAction<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    ConflictAction action,
    Expression<Func<TSource, TTarget>> setter);

int InsertOrAction<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    ConflictAction action,
    Expression<Func<TSource, TTarget>> setter);
```
</p></details>

##### Insert or nothing operation

<details>
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrNothing<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter);

// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrNothing<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter);

// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrNothing<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter);

/** WithOutput **/

// PostgreSQL
// MariaDB
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
// MariaDB
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
// MariaDB
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p></details>

##### Insert or nothing operation with explicit conflict columns

<details>
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrNothing<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns);

// SQLite
// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns);

// SQLite
// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
TOutput? InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
TOutput? InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p></details>

##### Insert or nothing operation with conflict constraint

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// PostgreSQL
int InsertOrNothing<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint);

// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint);

// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p></details>

##### Insert or nothing operation with explicit conflict columns with condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrNothing<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition);

// SQLite
// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition);

// SQLite
// PostgreSQL
int InsertOrNothing<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrNothingWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrNothingWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrNothingAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p></details>


##### Insert or update operation

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// SQLite
// PostgreSQL
// MariaDB
// MySQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

/** WithOutput **/

// PostgreSQL
// MariaDB
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
// MariaDB
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
// MariaDB
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with update condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with explicit conflict columns

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutputT, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with conflict constraint

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with explicit conflict columns and update condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with explicit conflict constraint and update condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTargetTTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target, Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source, ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this Enumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    string conflictConstraint,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with explicit conflict columns with condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget>(
    this ITable<TTarget, TOutput> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>

##### Insert or update operation with explicit conflict columns with condition and update condition

<details> 
<summary>Show</summary>
<p>

Variations:
- by source: single record source
- by source: cte/query data source
- by source: enumerable source
- by result: number of rows affected
- by result: output
- by result: output as query

```cs
// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

// SQLite
// PostgreSQL
int InsertOrUpdate<TTarget, TSource>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition);

/** WithOutput **/

// PostgreSQL
TOutput? InsertOrUpdateWithOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IEnumerable<TOutput> InsertOrUpdateWithOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

/** AsOutput **/

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TOutput>(
    this ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IQueryable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);

// PostgreSQL
IQueryable<TOutput> InsertOrUpdateAsOutput<TTarget, TSource, TOutput>(
    this IEnumerable<TSource> source,
    ITable<TTarget> target,
    Expression<Func<TTarget>> setter,
    Expression<Func<TTarget>> indexColumns,
    Expression<Func<TTarget, bool>> conflictCondition,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, TTarget>> update,
    Expression<Func<TSource, TTarget/*old*/, TTarget/*new*/, bool>> updateCondition,
    Expression<Func<TTarget, TOutput>> outputSelector);
```
</p>
</details>