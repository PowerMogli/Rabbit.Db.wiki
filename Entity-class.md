# Info
The `Entity` class gives you some advantages over simple POCO classes.

# Advantages
* Extension methods (Load(), MarkForDeletion() and PersistChanges())
* Events for INSERT, DELETE and UPDATE
* No need of DbSession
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