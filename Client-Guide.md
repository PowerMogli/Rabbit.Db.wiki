# [[Attributes]]
Learn how to use and what values you can provide to each.

# [[Entity]]
Learn what this class is for and what andvantages you get.

# [[NotifiedEntity]]
Learn why and when to use this [[Entity]]-Extension.

# [[EntityCollection]]
Learn when and why you should use this collection.

# [[DbSession]]
Learn why this is the heart of RabbitDB.

# [[Stored Procedures]]
Learn hot to use stored procedures with RabbitDB.

# [[Custom Mapping]]
Learn how to take the advantage of using your own mappings.

# **Pay attention**
Change tracking is a costly operation when you load a lot of entities and your POCO class uses [[Entity]].
To avoid change tracking in [[EntityCollection]] and [[Entity]] (just for data loading) do this:
```csharp
// disables change tracking
DbSession.Configuration.AutoDetectChangesEnabled = false;
```
If you now try to call `PersistChanges()` on [[Entity]] or [[EntityCollection]] you will get an exception thrown at you :). Be warned!!