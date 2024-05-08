- [Dataprovider Changes](#Dataprovider-changes)

# Dataprovider-changes

## Oracle
OracleTools.DefaultBulkCopyType = BulkCopyType.ProviderSpecific;
OracleTools.DontEscapeLowercaseIdentifiers = true;

##SQLite

if you had code like this:

     SQLiteTools.GetDataProvider(ProviderName.SQLiteClassic)

switch to

     SQLiteTools.GetDataProvider(SQLiteProvider.System);