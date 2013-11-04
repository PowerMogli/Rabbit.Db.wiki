# Info
`DbSession` is probably the most important class in the eco-system of RabbitDB. It is the entry point for you to execute all database queries. But you don´t have to use `DbSession` if you decide to use [[EntityCollection]] or [[Entity]].

# Usage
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
// or to uses registered connection string and DbEngine for types namespace. see [[Entity]]
using (DbSession dbSession = new DbSession(typeof(this))) 
{
    ...
}
```