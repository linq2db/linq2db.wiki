# WARNING
This article creation is still in progress and could contain incorrect information

# Introduction

Some database servers provide functionality to quickly insert large amount of data into table. Downside of this method is that each server has it's own view on how this functionality should work and there is no standard interface to it.

# `BulkCopy` Overview

To leverage complexity of work with this operation, `LINQ To DB` provides `BulkCopy` method. There are several overrides of it, but all they do the same - take data and operation options, perform instert and return operation status. How insert operation performed internally depends on provider support level and provided options.

```cs
// DataConnectionExtensions.cs
BulkCopyRowsCopied BulkCopy<T>(this DataConnection dataConnection, BulkCopyOptions options, IEnumerable<T> source)
BulkCopyRowsCopied BulkCopy<T>(this DataConnection dataConnection, int maxBatchSize, IEnumerable<T> source)
BulkCopyRowsCopied BulkCopy<T>(this DataConnection dataConnection, IEnumerable<T> source)

BulkCopyRowsCopied BulkCopy<T>(this ITable<T> table, BulkCopyOptions options, IEnumerable<T> source)
BulkCopyRowsCopied BulkCopy<T>(this ITable<T> table, int maxBatchSize, IEnumerable<T> source)
BulkCopyRowsCopied BulkCopy<T>(this ITable<T> table, IEnumerable<T> source)
```

## Insert methods and support by providers

`LINQ To DB` allows you to specify one of four insert methods (or three, as Default is not an actual method):
- `Default`. `LINQ To DB` will choose method automatically, based on used provider. Which method to use for specific provider could be overriden using `<PROVIDER_NAME>Tools.DefaultBulkCopyType` property.
- `RowByRow`. This method just iterate over provided collection and insert each record using separate SQL `INSERT` command. Least effective method, but some providers support only this one.
- `MultipleRows`. Similar to `RowByRow`. Inserts multiple records at once using SQL `INSERT FROM SELECT` command. This one is faster than `RowByRow`, but available only for providers that support such `INSERT` operation. If method is not supported, LINQ To DB silently fallback to `RowByRow` implementation.
- `ProviderSpecific`. Most effective method, available only for few providers. Uses provider specific functionality, usually not based on `SQL` and could have provider-specific limitations, like transactions support. If method is not supported, LINQ To DB silently fallback to `MultipleRows` implementation.

Provider | RowByRow | MultipleRows | ProviderSpecific | Default 
---|---|---|---|---
Microsoft Access | Yes |  |  | 
IBM DB2 | Yes |  |  | 
Firebird | Yes |  |  | 
IBM Informix | Yes |  |  | 
MySql / MariaDB | Yes |  |  | 
Oracle | Yes |  |  | 
PostgreSQL | Yes |  |  | 
SAP HANA | Yes |  |  | 
Microsoft SQL CE | Yes |  |  | 
SQLite | Yes |  |  | 
Microsoft SQL Server | Yes |  |  | 
Sybase ASE | Yes |  |  | 

# Options

TODO: document BulkCopyOptions properties and support per-provider

# See Also

As an alternative to `BulkCopy`, [[Merge|Merge-API]] operation could be used. It allows more flexibility but not available for some providers and will be allways slower than `BulkCopy` with native provider support.