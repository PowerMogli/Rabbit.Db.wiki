# To use with [[Entity]] or [[EntityCollection]]
Consider class `Post` used here inherits from [[Entity]]
```csharp
Registrar<DbEngine>.Register("MyCompany.Department.ModuleX.*", DbEngine.SqlServer);
Registrar<string>.Register("MyCompany.Department.ModuleX.*", @"YourConnectionStringHere");

var post = new Post();
post.Id = 16;
post.Load(CustomMap);

static void CustomMap(Post entity, IDataReader dataReader)
{
    while (dataReader.Read())
    {
        entity.Id = (int)dataReader["Id"];
        entity.Title = (string)dataReader["Title"];
        entity.AuthorId = (int)dataReader["AuthorId"];
        entity.CreatedOn = (DateTime)dataReader["CreatedOn"];
        entity.IsActive = (bool)dataReader["IsActive"];
        entity.TopicId = (int)dataReader["TopicId"];
        entity.Type = (PostType)dataReader["Type"];
    }
}
```