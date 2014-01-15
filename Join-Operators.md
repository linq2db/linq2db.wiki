#### Simple Join On Single Column

C#

```c#
using (var db = new NorthwindDB())
{
	var query =
		from c in db.Category
		join p in db.Product on c.CategoryID equals p.CategoryID
		where !p.Discontinued
		select c;

	foreach (var category in query)
		Console.WriteLine(category.CategoryID);
}
```

SQL

```sql
SELECT
	[c].[CategoryID],
	[c].[CategoryName],
	[c].[Description],
	[c].[Picture]
FROM
	[Categories] [c]
		INNER JOIN [Products] [p] ON [c].[CategoryID] = [p].[CategoryID]
WHERE
	[p].[Discontinued] <> 1
```

#### Join On Multiple Columns

C#

```c#
using (var db = new NorthwindDB())
{
	var query =
		from c in db.Category
		join p in db.Product on c.CategoryID equals p.CategoryID
		where !p.Discontinued
		select c;

	foreach (var category in query)
		Console.WriteLine(category.CategoryID);
}
```

SQL

```sql
SELECT
	[c].[CategoryID],
	[c].[CategoryName],
	[c].[Description],
	[c].[Picture]
FROM
	[Categories] [c]
		INNER JOIN [Products] [p] ON [c].[CategoryID] = [p].[CategoryID]
WHERE
	[p].[Discontinued] <> 1
```