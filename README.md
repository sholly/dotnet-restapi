dotnet restapi for sql and DBUP

https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-9.0&tabs=visual-studio-code


## Setting up the initial database migration via .NET EF Core: 

Using .NET CLI: 

The .csproj for the app has the EntityFrameworkCore packages installed, so not needed for this repo. 
```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
```
For this, there is a task 
```
dotnet tool install --global dotnet-ef
```

Now run the `dotnet ef` migration tool and bootstrap the database. 

Generate the Initial database migration code.  For this repo, the migration code has already been generated, but this would be needed for a greenfield project: 

`dotnet ef migrations add InitialCreate`

Use the database migration code to bootstrap the database and tables.  There is a devfile task for this step as well: 

`dotnet-ef database update`

The devfile has tasks for every step except the 'migrations add InitialCreate' step. 


