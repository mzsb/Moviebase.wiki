Apart from my university studies, I hadn't used Docker before, so setting up the database was an exciting task. For the task solution, I wanted to use SQL Server.

I created the container with the following code.

`docker run -it -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=k%51Q9Xu6kNU" -p 1433:1433 --name sql-server-2022 mcr.microsoft.com/mssql/server:2022-latest
`

When running it, I received the following error message: __/opt/mssql/bin/sqlservr: This program requires a machine with at least 2000 megabytes of memory._

As a solution, I had to specify the available memory in a .wslconfig file.

`
[wsl2]
memory=2GB
[experimental]
autoMemoryReclaim=gradual
`

After this, the container was successfully created, and the SQL Server started running.
I successfully [tested](https://github.com/mzsb/Moviebase/blob/0e51fe2c3d6ffc363d4b0c22ae40b25641769f4e/Moviebase.API/Controllers/TestController.cs#L16C1-L16C1) with the following connection string.

`"ConnectionStrings": {
  "MoviebaseDb": "Server=localhost;Database=SalesDb;User Id=SA;Password=k%51Q9Xu6kNU;TrustServerCertificate=True"
}`

***

Unfortunately, maintaining the database in this way put a significant strain on my computer, which would have made development much more challenging. Therefore, despite the success, I decided to use [SQLite In-Memory Database](https://www.sqlite.org/inmemorydb.html) instead.

### [Next Page](https://github.com/mzsb/Moviebase/wiki/SQLite)
