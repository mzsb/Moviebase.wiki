Since the SQL Server running with Docker proved to be memory-intensive and would have hindered efficient development, I decided to use the [SQLite In-Memory Database](https://www.sqlite.org/inmemorydb.html), which is recommended for testing purposes. Although this means that the stored data won't persist between two runs, I thought it would be sufficient for implementing the data access layer in a [test assignment](https://github.com/SecretControlGPS/csharp-recruitment-task).

The change was quite simple. 

It was enough to replace the database provider with the [SQLite NuGet package](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.Sqlite/).

Create a migration

`dotnet ef --startup-project ../Moviebase.API/ migrations add Initial`

and update the connection string.

`"ConnectionStrings": {
  "DefaultConnection": "Data Source=:memory:"
}`

With some aesthetic changes, [testing](https://github.com/mzsb/Moviebase/blob/4260b0b700035ece22f37332257b90f2587c7b20/Moviebase.API/Controllers/TestController.cs#L12) the new solution was also successful.

### [Next Page](https://github.com/mzsb/Moviebase/wiki/Integration)