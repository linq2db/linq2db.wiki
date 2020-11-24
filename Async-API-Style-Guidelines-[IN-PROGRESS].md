There are six types of API methods that interact w/ a query in some form:

1. Regular query modifiers. These are identified as `IQueryable<TSource>` -> `IQueryable<TResult>` functions. Notable examples: `.Where()`, `.Select()`. We will not address these in this document, as there are no direct async concerns with these functions. 

#### example functions of this type:
- `.Select()`
- `.AsCte()` (x2)
- `.AsSubQuery()` (x2)
- `.FromSql()`
- `.GetTable()`

2. linq2db progression functions. These functions provide specific function chains to achieve a specific type of query modification. The most specific form of this is `.Merge()`, which begins a fluent-api chain of functions to fill in the necessary elements of the merge statement. We will not address these in this document, as there are no direct async concerns with these functions.

#### function groups of this type:
- `.Merge()`
- `.AsUpdatable()`/`.Set()`
- `.Into()`
- `.Value()`

3. Query completers that return a meaningful single value from the query itself. Notable examples: `.All()`, `.Any()`. For every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters except that it must also include a `CancellationToken token = default` parameter. The synchronous version will return `T`, and the asynchronous version will return `Task<T>`.

#### functions of this type:
| function | sync      | async           |
|------|-----|-----------------|
| `.Aggregate()` | :heavy_check_mark: |         :x:     |
| `.All()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Any()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Average()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Contains()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Count()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.ElementAt()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.ElementAtOrDefault()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.First()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.FirstOrDefault()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Last()` | :heavy_check_mark: |         :x:     |
| `.LastOrDefault()` | :heavy_check_mark: |         :x:     |
| `.LongCount()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Max()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Min()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Single()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.SingleOrDefault()` | :heavy_check_mark: | :heavy_check_mark: | 
| `.Sum()` | :heavy_check_mark: | :heavy_check_mark: | 

4. Query completers that return a single `int` containing the number of records that were impacted by the query. Notable examples: `.Insert()`, `.Delete()`. For every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters except that it must also include a `CancellationToken token = default` parameter. The synchronous version will return `int`, and the asynchronous version will return `Task<int>`.

#### functions of this type:
| function | sync      | async           |
|------|-----|-----------------|
| `int Delete<T>(this IQueryable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Delete<T>(this IQueryable<T> source, Expression<Func<T, bool>> predicate)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Insert<T>(this ITable<T> target, Expression<Func<T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Insert<T>(this IValueInsertable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Insert<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Insert<TSource, TTarget>(this ISelectInsertable<TSource, TTarget> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> insertSetter, Expression<Func<T, T>> onDuplicateKeyUpdateSetter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int InsertOrUpdate<T>(this ITable<T> target, Expression<Func<T>> insertSetter, Expression<Func<T, T>> onDuplicateKeyUpdateSetter, Expression<Func<T>> keySelector)` | :heavy_check_mark: | :heavy_check_mark: |
| `decimal InsertWithDecimalIdentity<T>(this ITable<T> target, Expression<Func<T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `decimal? InsertWithDecimalIdentity<T>(this IValueInsertable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `decimal? InsertWithDecimalIdentity<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `decimal? InsertWithDecimalIdentity<TSource, TTarget>(this ISelectInsertable<TSource, TTarget> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `object InsertWithIdentity<T>(this ITable<T> target, Expression<Func<T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `object InsertWithIdentity<T>(this IValueInsertable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `object InsertWithIdentity<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `object InsertWithIdentity<TSource, TTarget>(this ISelectInsertable<TSource, TTarget> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int InsertWithInt32Identity<T>(this ITable<T> target, Expression<Func<T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int? InsertWithInt32Identity<T>(this IValueInsertable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int? InsertWithInt32Identity<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int? InsertWithInt32Identity<TSource, TTarget>(this ISelectInsertable<TSource, TTarget> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `long InsertWithInt64Identity<T>(this ITable<T> target, Expression<Func<T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `long? InsertWithInt64Identity<T>(this IValueInsertable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `long? InsertWithInt64Identity<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `long? InsertWithInt64Identity<TSource, TTarget>(this ISelectInsertable<TSource, TTarget> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Merge<TTarget, TSource>(this IMergeable<TTarget, TSource> merge)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Update<TSource, TTarget>(this IQueryable<TSource> source, ITable<TTarget> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Update<T>(this IQueryable<T> source, Expression<Func<T, T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Update<T>(this IQueryable<T> source, Expression<Func<T, bool>> predicate, Expression<Func<T, T>> setter)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Update<T>(this IUpdatable<T> source)` | :heavy_check_mark: | :heavy_check_mark: |
| `int Update<TSource, TTarget>(this IQueryable<TSource> source, Expression<Func<TSource, TTarget>> target, Expression<Func<TSource, TTarget>> setter)` | :heavy_check_mark: | :heavy_check_mark: |


5. Query completers that return a collection. There are three sub-forms of this: 
   1) functions that take an `IQueryable<T>` and complete the query into a command to the db server, execute it, and return the collection (`.ToList()`, `.ToListAsync()`, etc.); and 
   2) functions that execute a query immediately and return a collection of values (`.Query()` and the like);
   3) functions that execute a meaningful query and return values as a by-product. These will generally be of the form `.XxxWithOutput()`.
   
#### functions of type i.
Since these functions operate directly on `IQueryable<T>`, it makes sense to keep all three versions of the enumerable separate. For `IAsyncEnumerable<T>`, since there is only one form of this collection (there is no `ListAsync<T>` type or similar). As such, there is only one function: `IQueryable<T>.ToAsyncEnumerable()`. 
For the others, these should use the same requirements as for 3: for every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters except that it must also include a `CancellationToken token` parameter.

| sync         | async             | async enumerable       |
|--------------|-------------------|------------------------|
| `.ToArray()` | `.ToArrayAsync()` | :x: |
| `.ToDictionary()` | `.ToDictionaryAsync()` | :x: |
| `.ToList()` | `.ToListAsync()`  | :x: |
| `.ToHashSet()` | :x:  | :x: |
| `.ToLookup()` | :x: | :x: |
|  :x:  |  :x:  | `.ToAsyncEnumerable()` |

(list still to be completed)

#### functions of type ii.
**BREAKING CHANGE** These functions should return `IQueryResult<T>`, which is defined below. This interface will provide the ability to translate the result into any of the three forms of collection: `IEnumerable<T>` (or similar), `Task<IEnumerable<T>` (or similar), or `IAsyncEnumerable<T>`. This would also make the existing `.QueryAsync()` an extension method that calls `.Query().ToEnumerableAsync()`.

```csharp
interface IQueryResult<T> : IEnumerable<T>
{
    IAsyncEnumerable<T> ToAsyncEnumerable();

    Task<IEnumerable<T>> ToEnumerableAsync();
    Task<List<T>> ToListAsync();
    Task<T[]> ToArrayAsync();
    // other ToXxxAsync() methods

    // T[] ToArray(); already included by means of IEnumerable<T>
    // List<T> ToList(); already included by means of IEnumerable<T>
}
```

functions of this type:
- `.Query()`
- `.QueryProc()`

(list still to be completed)
(`.QueryMultiple()` and `.QueryProcMultiple()` are included under 6.)

#### functions of type c)
**BREAKING CHANGE** These functions should return `IQueryResult<T>`, which is defined above.

functions of this type:
- `.InsertWithOutput()`
- `.DeleteWithOutput()`

(list still to be completed)

6. `.QueryMultiple()` Since this one method is different than all of the others, it will be handled differently.

Currently, there are both `.QueryMultiple()` and `.QueryMultipleAsync()` methods. Instead, we will use a single `.QueryMultiple()`, that does receive a `CancellationToken token`. This is slightly unusual, but there is a reason.
Instead of providing the `async` method, we use a traditional synchronous method that returns the type `T`.
Each property in the type is evaluated according to it's collection type.
   1. If it is a regular collection type (`T[]`, `List<T>`), then it is filled in before the call returns.
   2. If it is a Task collection type (`Task<T[]>`, `Task<List<T>>`), then the task is assigned, with the results of the task to be filled in when `await`-ed
   3. If it is an `IAsyncEnumerable<T>`, then the collection is assigned to an async enumerable that will be filled in asynchronously.

