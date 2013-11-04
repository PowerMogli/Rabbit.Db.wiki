# Info
`DbSession` is probably the most important class in the eco-system of RabbitDB. It is the entry point for you to execute all database queries. But you don´t have to use `DbSession` if you decide to use [[EntityCollection]] or [[Entity]].

# Usage
```csharp
using (DbSession dbSession = new DbSession(@"YourConnectionString", DbEngine.MySql))
{
    ...
}
// or
using (DbSession dbSession = new DbSession(@"YourConnectionString")) // SqlServer by default
{
    ...
}
// or
using (DbSession dbSession = new DbSession(typeof(this))) // uses registered connection string and DbEngine for types namespace.
{
    ...
}
```