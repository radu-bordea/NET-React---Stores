### Start Prject
- dotnet new sln
- dotnet new webapi -n API -controllers
- dotnet sln add API/
- dotnet run
- dotnet watch 

### certificates
- dotnet dev-certs --clean
- dotnet dev-certs --trust

### Install NuGet Gallery
- Microsoft.EntityFrameworkCore.Sqlite
- Microsoft.EntityFrameworkCore.Design // for migrations


### migrations
- dotnet tool install --global dotnet-ef --version 11.0.0
- dotnet tool list -g
- dotnet ef
- dotnet ef migrations add InitialCreate -o Data/Migrations
- dotnet ef database update
- dotnet ef database drop
- dotnet watch
- dotnet new list
- dotnet new gitignore

### folder structure command
- tree /F

### fix block Smart App Control
- Step 1. Check Smart App Control
Press the Windows key.
Search for Windows Security.
Open App & browser control.
Find Smart App Control settings.

- cd C:\stores\API
- dotnet ef migrations add InitialCreate -o Data/Migrations

