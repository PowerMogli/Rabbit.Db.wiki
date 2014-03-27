# Info
The [Entity](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB.Entity/Entity/Entity.cs) class gives you some advantages over simple POCO classes.

# Advantages
* Extension methods (Load(), MarkForDeletion() and PersistChanges())
* Events for INSERT, DELETE and UPDATE
* No need of [[DbSession]]
* Change tracking (all changes to properties will be tracked)
  If the transaction fails, all internal change tracks will be rolled back.

# Usage
```csharp
class Post : Entity
{
    public int Id { get; set; }
    public int AuthorId { get; set; }
    public string Title { get; set; }
    public DateTime CreatedOn { get; set; }
    public PostType Type { get; set; }
    public int? TopicId { get; set; }
    public bool IsActive { get; set; }
}
```

## Loading
Before you try to load an entity with the extension method `Load()` you have to set your primary key(s).
```csharp
post.Id = 6; // Id is the primary key here
post.Load();
```
## Updating
If you change a property to an other value then the original one which was loaded, RabbitDB tracks this change and executes an update command by calling `PersistChanges()` on the entity.
```csharp
var post = new Post();
post.Id = 6;
post.Load();

post.AuthorId = 444; // this is a change
post.PersistChanges();
```
## Deleting
```csharp
var post = new Post();
post.Id = 6;
post.MarkForDeletion();
post.PersistChanges();
```
## Events
```csharp
var post = new Post();
post.EntityUpdated += (s, e) => { ... ; };
// or
post.EntityDeleted += (s, e) => { ... ; };
// or
post.EntityInserted += (s, e) => { ... ; };
```

## Pay attention
If you decide to inherit from `Entity` you have to register your connection string and the used `DbEngine`.
On the assumption you have your class in the namespace `MyCompany.Department.ModuleX`, this is the registration it has to look like:
```csharp
Registrar<string>.Register("MyCompany.Department.ModuleX.*", @"YourConnectionString");
Registrar<DbEngine>.Register("MyCompany.Department.ModuleX.*", DbEngine.SqlServer);
```
***NOTE***: ALL (besides loading) operations executed for [[Entity]] and even [[EntityCollection]] are executed in the context of a db transaction.