# LINQ2DB1001: Use the `Sql.Window` API instead of the legacy `Sql.Ext` window functions

|            |                            |
|------------|----------------------------|
| Category   | Usage                      |
| Severity   | Info (configurable)        |
| Package    | [`linq2db.Analyzers`](https://www.nuget.org/packages/linq2db.Analyzers) |

## Cause

Code uses the legacy analytic / window-function API exposed through `Sql.Ext` (the `AnalyticFunctions` class), e.g. `Sql.Ext.RowNumber().Over().PartitionBy(...).OrderBy(...).ToValue()`.

## Rule description

The `Sql.Ext` analytic / window-function API is superseded by the newer, lambda-based **`Sql.Window`** API and is slated for removal in a future major release. Both currently produce the same SQL, so migration is behaviour-preserving.

A code fix is offered for mechanically-convertible chains; it rewrites the call to `Sql.Window` while **preserving your comments and formatting**.

## Example

```csharp
// Legacy Sql.Ext API (flagged)
var q = db.Orders.Select(o => new
{
    o.Id,
    RowNum = Sql.Ext.RowNumber().Over().PartitionBy(o.CustomerId).OrderBy(o.Date).ToValue(),
    RunningTotal = Sql.Ext.Sum(o.Amount).Over().PartitionBy(o.CustomerId).OrderBy(o.Date)
        .Rows.Between.UnboundedPreceding.And.CurrentRow.ToValue(),
});

// After the code fix — Sql.Window API
var q = db.Orders.Select(o => new
{
    o.Id,
    RowNum = Sql.Window.RowNumber(f => f.PartitionBy(o.CustomerId).OrderBy(o.Date)),
    RunningTotal = Sql.Window.Sum(o.Amount, f => f.PartitionBy(o.CustomerId).OrderBy(o.Date)
        .RowsBetween.Unbounded.And.CurrentRow),
});
```

The fix covers ranking, aggregates (including the `DISTINCT` modifier), statistical functions, `Lead`/`Lag`, value functions (`FirstValue`/`LastValue`/`NthValue`, `IGNORE NULLS`, `FROM FIRST/LAST`), Oracle `KEEP`, `Median`, `RatioToReport`, and windowed `PercentileCont`/`PercentileDisc`, along with `PartitionBy` / `OrderBy` / `ThenBy` (`Desc` and `NULLS` variants) and `ROWS`/`RANGE` frames.

## When no fix is offered

Some legacy shapes have no direct `Sql.Window` equivalent. These are still reported, but no automatic fix is offered — migrate them by hand:

- a plain aggregate with no `.Over()` (it is not a window function);
- the ordered-set *group* form (`PercentileCont`/`PercentileDisc` with `WITHIN GROUP` but no `.Over()`);
- `ListAgg` and the legacy `Filter` clause;
- a `DISTINCT` aggregate combined with `KEEP` (`Sql.Window`'s `KEEP` builder has no `.Distinct()` state, so the two cannot be combined);
- cases where the `Sql.Window` overload returns `double?` and the surrounding code uses an explicitly-typed slot that would not accept it.

## How to suppress or change severity

Set the severity in an `.editorconfig`:

```ini
# raise to a build warning
dotnet_diagnostic.LINQ2DB1001.severity = warning

# or silence it
dotnet_diagnostic.LINQ2DB1001.severity = none
```
