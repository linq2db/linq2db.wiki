This page contains changes and fixes that were not inluded in any release yet and available only through MyGet feed. 

[![MyGet](https://img.shields.io/myget/linq2db/vpre/linq2db.svg)](https://www.myget.org/gallery/linq2db)

# Will be included into next post-2.0 release

- updated schema provider to skip foreign keys that reference columns, not available in schema. Fixes Access schema provider failure, when JET provider fails to return columns for some system tables, but returns foreign keys with references to those columns ([#1164](https://github.com/linq2db/linq2db/issues/1164))

