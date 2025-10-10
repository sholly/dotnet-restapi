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

Now run the `dotnet ef` migration tool:

`dotnet ef migrations add InitialCreate`

`dotnet ef database update`


