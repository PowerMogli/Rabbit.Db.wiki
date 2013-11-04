# Info

[EntityCollection](https://github.com/PowerMogli/RabbitDB/blob/master/src/RabbitDB/Entity/EntityCollection.cs) is a collection of POCOs which uses the [[Entity]] class as items.

# When and why to use
* If you don`t wish to use [[DbSession]]
* If you want to persist changes (deletions, updates) in a single statement for all items in collection.
* If you want to delete all items in a single statement.
* If you want to find your entity in the collection by key more easily.
* If you want to have change tracking.

# Usage
```csharp
EntityCollection<Post> postCollection = new EntityCollection<Post>();
postCollection.LoadAll();
Post post = postCollection.FindByKey(16);
post.MarkForDeletion();
Post post2 = postCollection.FindByKey(1);
post2.Title = "New Title";
postCollection.PersistChanges();

// Or for faster deletion of all entities in collection
postCollection.DeleteAll();
```