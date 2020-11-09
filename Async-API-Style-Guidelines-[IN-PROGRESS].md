There are six types of API methods that interact w/ a query in some form:

1. Regular query modifiers. These are identified as `IQueryable<TSource>` -> `IQueryable<TResult>` functions. Notable examples: `.Where()`, `.Select()`. We will not address these in this document, as there are no direct async concerns with these functions. 

#### l2db functions of this type:
- `.Select()`

(list still to be completed)

2. linq2db progression functions. These functions provide specific function chains to achieve a specific type of query modification. The most specific form of this is `.Merge()`, which begins a fluent-api chain of functions to fill in the necessary elements of the merge statement. We will not address these in this document, as there are no direct async concerns with these functions.

#### function groups of this type:
- `.Merge()`

(list still to be completed)

3. Query completers that return a meaningful single value from the query itself. Notable examples: `.All()`, `.Any()`. 
   For every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters 
   except that it must also include a `CancellationToken token` parameter. The synchronous version will return `T`, and the asynchronous version will return `Task<T>`.
#### functions of this type:
| sync      | async           |
|-----------|-----------------|
| `.All()`  | `.AllAsync()`   |
| `.Any()`  | `.AnyAsync()`   |

(list still to be completed)

4. Query completers that return a single `int` containing the number of records that were impacted by the query. Notable examples: `.Insert()`, `.Delete()`. 
   For every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters 
   except that it must also include a `CancellationToken token` parameter. The synchronous version will return `int`, and the asynchronous version will return `Task<int>`.

5. Query completers that return a collection. There are three sub-forms of this: 
   1) functions that take an `IQueryable<T>` and complete the query into a command to the db server, execute it, and return the collection (`.ToList()`, `.ToListAsync()`, etc.); and 
   2) functions that execute a query immediately and return a collection of values (`.Query()` and the like);
   3) functions that execute a meaningful query and return values as a by-product. These will generally be of the form `.XxxWithOutput()`.
   
#### functions of type i.
Since these functions operate directly on `IQueryable<T>`, it makes sense to keep all three versions of the enumerable separate. For `IAsyncEnumerable<T>`, since there is only one form of this collection (there is no `ListAsync<T>` type or similar). As such, there is only one function: `IQueryable<T>.ToAsyncEnumerable()`. 
For the others, these should use the same requirements as for 3: for every function there should be a sync version and an `async` version that adds `Async` to the method name. The `async` version must match the non-`async` version in parameters except that it must also include a `CancellationToken token` parameter.

| sync         | async             | async enumerable      |
|--------------|-------------------|-----------------------|
| `.ToList()`  | `.ToListAsync()`  | `.ToAsyncEnumerable()` |
| `.ToArray()` | `.ToArrayAsync()` |                        |

(list still to be completed)

#### functions of type ii.
**BREAKING CHANGE** These functions should return `IQueryResult<T>`, which is defined below. This interface will provide the ability to translate the result into any of the three forms of collection: `IEnumerable<T>` (or similar), `Task<IEnumerable<T>` (or similar), or `IAsyncEnumerable<T>`.

```csharp
interface IQueryResult<T> : IEnumerable<T>
{
    IAsyncEnumerable<T> ToAsyncEnumerable();

    Task<List<T>> ToListAsync();
    Task<T[]> ToArrayAsync();
    // other ToXxxAsync() methods

    // T[] ToArray(); already included by means of IEnumerable<T>
    // List<T> ToList(); already included by means of IEnumerable<T>
}
```

functions of this type:
- `.FromSql()`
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

