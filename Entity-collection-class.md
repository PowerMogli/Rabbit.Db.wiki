# Info

`EntitCollection` is a collection of POCOs which use [[Entity class]].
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