- [Dataprovider Changes](#Dataprovider-changes)

# Dataprovider-changes

## Oracle

replace

    OracleTools.DefaultBulkCopyType = BulkCopyType.ProviderSpecific;
    OracleTools.DontEscapeLowercaseIdentifiers = true;

with

    OracleOptions.Default = new OracleOptions() { DontEscapeLowercaseIdentifiers = true, BulkCopyType = BulkCopyType.ProviderSpecific };

##SQLite

if you had code like this:

     SQLiteTools.GetDataProvider(ProviderName.SQLiteClassic)

switch to

     SQLiteTools.GetDataProvider(SQLiteProvider.System);