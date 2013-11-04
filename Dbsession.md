# Info
`DbSession` is probably the most important class in the eco-system of RabbitDB. It is the entry point for you to execute all database queries. But you don´t have to use `DbSession` if you decide to use [[EntityCollection]] or [[Entity]].

# Construction
```csharp
using (DbSession dbSession = new DbSession(@"YourConnectionString", DbEngine.MySql))
{
    ...
}
// or with SQL Server by default
using (DbSession dbSession = new DbSession(@"YourConnectionString"))
{
    ...
}
// or to uses registered connection string and DbEngine for types namespace
using (DbSession dbSession = new DbSession(typeof(this))) 
{
    ...
}
```
# Transactional execution support
```csharp
using (DbSession dbSession = new DbSession(typeof(Program)))
{
    using (IDbTransaction transaction = dbSession.BeginTransaction(IsolationLevel.ReadUncommitted))
    {
       try
       {
          ...
          transaction.Commit();
       }
       catch
       {
          // Logging
          ... 
          transaction.Rollback();
       }
    }
}
```
# Command execution
```csharp
// to fetch a scalar value
var scalarValue = dbSession.GetScalarValue<int>("SELECT ProductID FROM Products WHERE Name=@name", new { name = "Herbie" });
// execute any command without expectations to return a value
dbSsession.ExecuteCommand("UPDATE Posts SET IsActive=@0 WHERE Title=@1 and Id=@2", true, "Mark", 3);
// fetch all table entries for given type
var entitySet = dbSession.GetEntitySet<Post>();
// fetch a set of values (without arguments)
var titles = dbSession.GetEntitySet<string>("SELECT Title FROM Posts");
// fetch for a set of entities with anonymous arguments
var entitySet = dbSession.GetEntitySet<Post>("SELECT * FROM Posts WHERE Title=@title OR Id=@id", new { title = "Mark", id = 5 });
// the same but without anonymous arguments
var entitySet = dbSession.GetEntitySet<Post>("SELECT * FROM Posts WHERE Title=@0 OR Id=@1", "Mark", 5);
// fetch your entities by using lambda expressions
var entitySet = dbSsession.GetEntitySet<Post>(post => post.Id == 4 || post.IsActive);
// fetch your entity by primary key
var entity = dbSession.GetEntity<Post>(6);
// fetch all entities which fulfill the lambda expression criteria
var entity = dbSession.GetEntity<Post>(post => post.Title == "Mark" && post.Id == 6); 
// and by definition of custom specific constants (like DateTime, etc.)
var entity = dbSession.GetEntity<Post>(post => post.CreatedOn >= DateTime.Now);
// fetch a single value
var value = dbSession.GetValue<int>("SELECT COUNT(*) FROM Posts");
```
# Special feature
```csharp
// Multiple results - no problem
var sql = @"SELECT * FROM Posts WHERE Type=@Type AND IsActive=@Active;
            SELECT * FROM Users WHERE Id=@Id;";

var multiSet = dbSession.ExecuteMultiple(sql, new { Id = 1, Type = PostType.Post, Active = true });
var posts = multiSet.Read<Post>();
var users = multiSet.Read<Users>();
```