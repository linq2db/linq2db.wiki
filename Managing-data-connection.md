# Managing data connection

To avoid collection leaks you should care about how you are creating and disposing connections. There are to ways to query to database:
* using `DataConnection` class. While using `DataConnection` you can make several queries in one physical database connection, so you do not have overhead on opening and closing database connection. You should follow few simple rules:
  * **always** dispose connection (it is recommended to use `using` c# statement);
  * query should be executed **before** `DataConnection` object is disposed. From version 1.8.0 we have introduced protection from wrong usage, and you will got `ObjectDisposedException` on breaking this rule.
* using `DataContext` class. `DataContext` manages connections by itself, so it opens & closes physical connection for **each** query! 
   * Be careful with `DataContext.KeepConnectionAlive` property, if you set it `true`, it would work the same way as `DataConnection`! So we do not recommend you to set this property to `true`

## Done right
```cs
using (var db = new DataConnection())
{
// your code here
}

public IEnumerable<Person> GetPersons()
{
    using (var db = new DataConnection())
    {
        return db.GetTable<Person>().ToList(); //Query executed
    }
}

public IEnumerable<Person> GetPersons()
{
    return new DataContext().GetTable<Person>().ToList(); //Query executed
}

public IQuerable<Person> GetPersons()
{
    return new DataContext().GetTable<Person>(); // Query is not executed but when would connection would be closed
}

public async Task<IEnumerable<Person>> GetPersons()
{
    using (var db = new DataConnection())
    {
        return await db.GetTable<Person>().ToListAsync(); //Query executed, await used
    }
}

```

## Done wrong
```cs
public IEnumerable<Person> GetPersons()
{
    using (var db = new DataConnection())
    {
        return db.GetTable<Person>(); //Query is not executed!
    }
}

var persons = GetPersons().ToList(); // Query executed, but DataConnection is already disposed, ObjectDisposedException would be thrown

public async Task<IEnumerable<Person>> GetPersons()
{
    using (var db = new DataConnection())
    {
        return db.GetTable<Person>().ToListAsync(); //no await
    }
}


var persons = await GetPersons(); // Query executed, but DataConnection is already disposed, ObjectDisposedException would be thrown!
```
