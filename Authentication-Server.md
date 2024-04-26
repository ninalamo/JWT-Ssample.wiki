## How to setup

### Dependencies (Nuget)
```
Microsoft.AspNetCore.Identity.EntityFrameworkCore
Microsoft.AspNetCore.Identity
Microsoft.EntityFrameworkCore.Design
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.VisualStudio.Azure.Containers.Tools.Targets
Swashbuckle.AspNetCore
```

### Appsettings

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=auth;User Id=sa;Password=someThingComplicated1234;TrustServerCertificate=True;MultiSubnetFailover=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Error",
      "Microsoft": "Warning"
    },
    "Debug": {
      "LogLevel": {
        "Default": "Information",
        "Microsoft.Hosting": "Trace"
      }
    },
    "EventSource": {
      "LogLevel": {
        "Default": "Warning"
      }
    }
  },
  "AllowedHosts": "*",
  "JWT": {
    "ValidAudience": "authserver",
    "ValidIssuer": "authserver",
    "Secret": "17CF4AC5-4DC6-4567-BCCE-BB6B668873B3"
  }
}

```

### Migration EF Core

```
Migration (project / folder scaffold are subject to change)
dotnet ef migrations add --project auth-server.service\auth-server.service.csproj --startup-project auth-server\auth-server.csproj --context auth_server.Identity.AuthContext --configuration Debug Initial --output-dir Migrations

Update Database
dotnet ef database update --project auth-server.service\auth-server.service.csproj --startup-project auth-server\auth-server.csproj --context auth_server.Identity.AuthContext --configuration Debug 20240426094836_Initial



https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli
```

## Suggestion
Instead of using directly IdentityServer and IdentityDbContext, make use of Onion Architecture to be able to test without worrying about database persistence.

