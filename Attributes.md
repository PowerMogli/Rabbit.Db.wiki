# Usage
```csharp
[Table("Posts")]
class Post
{
    [Column("NameOfYourColumn")]
    public int Id { get; set; }
}
```
# Attribute values
```csharp
[Table("NameOfYourTable", AlternativePKs = "FirstPK, SecondPK")]
[Column("NameOfYourColumn", AutoNumber = true, DbType = DbType.AnsiString, IsNullable = true, IsPrimaryKey = true, Size = 30)]
```
# Pay attention
## Convention over Configuration
All attributes are an _alternative_. If you name your class like your table and your properties like your columns you don´t have to use attributes _at all_.
## Alternative primary keys
If you use an alternative primary key all primary key information gathered from [ColumnAttribute](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB/Attributes/ColumnAttribute.cs) or through the [schema reader](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB/Schema/DbSchemaReader.cs) from database will be ignored.
## Flush all table information
Consider you changed your table (new schema, new columns, etc.). Then you can flush all table information by:
```csharp
DbSchemaAllocator.Flush();
// or only for a specific table
DbSchemaAllocator.Flush(tableName);
```