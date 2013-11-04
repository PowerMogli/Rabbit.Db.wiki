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
[Table("NameOfYourTable", AlternativePKs = "FirstPK, SecondPK", ReadWithNolock = true)]
[Column("NameOfYourColumn", AutoNumber = true, DbType = DbType.AnsiString, IsNullable = true, IsPrimaryKey = true, Size = 30)]
```
# Pay attention
## Convention over Configuration
All attributes are an _alternative_. If you name your class like your table and your properties like your columns you don´t have to use attributes _at all_.
## Alternative primary keys
If you use an alternative primary key all primary key information gathered from [ColumnAttribute](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB/Attributes/ColumnAttribute.cs) or through the [schema reader](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB/Schema/DbSchemaReader.cs) from database will be ignored.
## ReadWithNolock
For massive accessed tables use `ReadWithNolock` to append `WITH (NOLOCK)` to the `SELECT *`-statements.