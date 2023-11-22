Apart from my university studies, I hadn't used Docker before, so setting up the database was an exciting task. For the task solution, I wanted to use SQL Server.

I created the container with the following code.

`docker run -it -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=TestPassword" -p 1433:1433 --name sql-server-2022 mcr.microsoft.com/mssql/server:2022-latest
`