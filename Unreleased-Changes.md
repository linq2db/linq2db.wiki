This page contains changes and fixes that were not inluded in any release yet and available only through MyGet feed. 

[![MyGet](https://img.shields.io/myget/linq2db/vpre/linq2db.svg)](https://www.myget.org/gallery/linq2db)

# Will be included into next post-2.0 release

none yet

# Will be included into final release 2.0.0

- new `DataConnection.GetRegisteredProviders` method to return list of all registered data providers
- error in [(1099)](/linq2db/linq2db/issues/1099) fix (some cases not handled by previous fix)
- expose `SqlExtensions` class for provider developers
- xml documentation for TempTable API
- [CTE support](https://github.com/linq2db/linq2db/wiki/CTE)
- Fix to merge with empty local source with type != target type [(1153)](/linq2db/linq2db/issues/1153)