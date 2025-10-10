dotnet restapi for sql and DBUP

https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-9.0&tabs=visual-studio-code


## Setting up the initial database migration via .NET EF Core: 

Using .NET CLI: 
```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet tool install --global dotnet-ef
```

Now run the `dotnet ef` migration tool and bootstrap the database. 

Generate the Initial database migration code: 

`dotnet ef migrations add InitialCreate`

Use the database migration code to bootstrap the database and tables: 

`dotnet-ef database update`

The devfile has tasks for every step except the 'migrations add InitialCreate' step. 


