This page contains changes and fixes that were not inluded in any release yet and available only through MyGet feed. 

[![MyGet](https://img.shields.io/myget/linq2db/vpre/linq2db.svg)](https://www.myget.org/gallery/linq2db)

# Will be included into next post-2.0 release

### Schema Provider

- Updated schema provider to skip foreign keys that reference columns, not available in schema. Fixes Access schema provider failure, when JET provider fails to return columns for some system tables, but returns foreign keys with references to those columns ([#1164](https://github.com/linq2db/linq2db/issues/1164))

### Oracle
- Added support for Oracle `NVARCHAR2` type ([#633](https://github.com/linq2db/linq2db/issues/633)). Note that default mapping will map `System.String` to VARCHAR type for backward compatibility. To use `NVARCHAR2` type, you need to specify proper type in your column mapping using `DataType.NVarChar` enumeration value or override default mapping for `System.String` in your MappingSchema:
```cs
// set default string mapping
MappingSchema.Default.SetDataType(
    typeof(string),
    new SqlDataType(DataType.NVarChar, typeof(string), 255));
```

### SAP HANA
- Fixed provider assembly discovery when referenced from GAC ([#239](https://github.com/linq2db/linq2db/issues/239))