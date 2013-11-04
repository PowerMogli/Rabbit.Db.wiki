# Usage
```csharp
dbSession.ExecuteStoredProcedure("yourStoredProcedureName", new { pParam1 = "Fred", pParam2 = PostType.Page });

// or to receive your POCO with a stored procedure
YourPOCO poco = dbSession.ExecuteStoredProcedure<YourPOCO>("yourStoredProcedureName", new { pParam1 = "Fred", pParam2 = PostType.Page });
```
**Or if you have a stored procedure with a lot of parameters:**
```csharp
public class ExampleProcedure : SqlStoredProcedure
{
    public ExampleProcedure()
        : base("yourStoredProcedureNameHere") { }

    public string TicketID
    {
        get { return base.GetParameterValue<string>("@pTicketID"); }
        set { base.AddParameter("@pTicketID", value, DbType.AnsiString, 255, ParameterDirection.Output); }
    }
    
    public Guid ProcessGuid
    {
        get { return base.GetParameterValue<Guid>("@pProcessGuid"); }
        set { base.AddParameter("@pProcessGuid", value, DbType.Guid); }
    }

    ... // and much more properties
}

// Any where else

ExampleProcedure procedure = new ExampleProcedure();
procedure.TicketID = "TicketID_To_Work_With";
procedure.Execute();
```
**Or within a [[DbSession]]:**
```csharp
using (DbSession dbSession = new DbSession("YourConnectionStringHere", DbEngine.SqlServer))
{
    ExampleProcedure procedure = new ExampleProcedure();
    procedure.TicketID = "TicketID_To_Work_With";
    dbSession.ExecuteStoredProcedure(procedure);
}
```