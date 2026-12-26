# Lab 13 – Implementing Role-Based Authorization

## 1. Context

Authentication answers "who is the caller?" **Authorization** answers "what is the caller allowed to do?" A store reader may look up `ORD-1001`. Only a store manager may create a new order.

Role-based authorization stores a role claim on the authenticated user. ASP.NET Core checks that claim with:

```csharp
[Authorize(Roles = "StoreManager")]
```

A caller who is authenticated but missing the role receives HTTP 403 Forbidden. A caller who is not authenticated still receives HTTP 401 Unauthorized.

This lab issues JWTs that include a role claim. The GET endpoint allows `StoreReader` or `StoreManager`. The POST endpoint allows only `StoreManager`.

## 2. Goal

Create a .NET 10 Web API named `OrderAuthzApi`.

When the API is running:

- A `StoreReader` token can call `GET /api/orders/ORD-1001` and receives 200.
- The same `StoreReader` token receives 403 on `POST /api/orders`.
- A `StoreManager` token can call both endpoints.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project and add the JWT package

```powershell
mkdir C:\LearnPath\Module02\Lab13
cd C:\LearnPath\Module02\Lab13
dotnet new webapi -n OrderAuthzApi -f net10.0 --use-controllers
cd OrderAuthzApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderAuthzApi.http
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.16
dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16
```

`Microsoft.Bcl.Cryptography` 10.0.16 pins a patched transitive dependency used by JWT authentication.

### Step 2 – Add JWT settings

Replace `appsettings.json` with:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Jwt": {
    "Issuer": "NorthwindRetail",
    "Audience": "NorthwindRetailClients",
    "SigningKey": "LearnPath-Module02-Lab13-Practice-Key-32b"
  }
}
```

### Step 3 – Create models and the token service

Create `Models\AuthModels.cs`:

```csharp
namespace OrderAuthzApi.Models;

public sealed record LoginRequest(string UserName, string Password);

public sealed record LoginResponse(string AccessToken, string TokenType, string Role);

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);

public sealed record CreateOrderRequest(
    string OrderId,
    string CustomerName,
    decimal Total);
```

Create `Services\TokenService.cs`:

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.Tokens;

namespace OrderAuthzApi.Services;

public sealed class TokenService
{
    private readonly IConfiguration _configuration;

    public TokenService(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public string CreateToken(string userName, string role)
    {
        string issuer = _configuration["Jwt:Issuer"]!;
        string audience = _configuration["Jwt:Audience"]!;
        string signingKey = _configuration["Jwt:SigningKey"]!;

        Claim[] claims =
        [
            new(JwtRegisteredClaimNames.Sub, userName),
            new(ClaimTypes.Name, userName),
            new(ClaimTypes.Role, role)
        ];

        SymmetricSecurityKey key = new(Encoding.UTF8.GetBytes(signingKey));
        SigningCredentials credentials = new(key, SecurityAlgorithms.HmacSha256);

        JwtSecurityToken token = new(
            issuer,
            audience,
            claims,
            expires: DateTime.UtcNow.AddMinutes(30),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

The role is stored as `ClaimTypes.Role` so `[Authorize(Roles = "...")]` can read it.

### Step 4 – Create the controllers

Create `Controllers\AuthController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderAuthzApi.Models;
using OrderAuthzApi.Services;

namespace OrderAuthzApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly TokenService _tokenService;

    public AuthController(TokenService tokenService)
    {
        _tokenService = tokenService;
    }

    [HttpPost("login")]
    public ActionResult<LoginResponse> Login(LoginRequest request)
    {
        (string Role, string Password)? account = request.UserName switch
        {
            "store.reader" => ("StoreReader", "Practice!1001"),
            "store.manager" => ("StoreManager", "Practice!1001"),
            _ => null
        };

        if (account is null || request.Password != account.Value.Password)
        {
            return Unauthorized(new { message = "Invalid user name or password." });
        }

        string token = _tokenService.CreateToken(request.UserName, account.Value.Role);
        return Ok(new LoginResponse(token, "Bearer", account.Value.Role));
    }
}
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using OrderAuthzApi.Models;

namespace OrderAuthzApi.Controllers;

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, OrderResponse> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Completed", 32.08m)
    };

    [HttpGet("{orderId}")]
    [Authorize(Roles = "StoreReader,StoreManager")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        return Orders.TryGetValue(orderId, out OrderResponse? order)
            ? Ok(order)
            : NotFound(new { message = $"Order {orderId} was not found." });
    }

    [HttpPost]
    [Authorize(Roles = "StoreManager")]
    public ActionResult<OrderResponse> Create(CreateOrderRequest request)
    {
        OrderResponse created = new(request.OrderId, request.CustomerName, "Received", request.Total);
        Orders[created.OrderId] = created;
        return Created($"/api/orders/{created.OrderId}", created);
    }
}
```

### Step 5 – Replace Program.cs

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using OrderAuthzApi.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<TokenService>();

string issuer = builder.Configuration["Jwt:Issuer"]!;
string audience = builder.Configuration["Jwt:Audience"]!;
string signingKey = builder.Configuration["Jwt:SigningKey"]!;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidateLifetime = true,
            ValidIssuer = issuer,
            ValidAudience = audience,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(signingKey)),
            RoleClaimType = System.Security.Claims.ClaimTypes.Role
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Step 6 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5092
```

In a second terminal, log in as each user and copy the tokens:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save each request body to a file, then post that file:

```powershell
@'
{"userName":"store.reader","password":"Practice!1001"}
'@ | Set-Content -Encoding ascii .\login-reader.json
@'
{"userName":"store.manager","password":"Practice!1001"}
'@ | Set-Content -Encoding ascii .\login-manager.json
curl.exe -s -X POST http://localhost:5092/api/auth/login -H "Content-Type: application/json" --data-binary "@login-reader.json"
curl.exe -s -X POST http://localhost:5092/api/auth/login -H "Content-Type: application/json" --data-binary "@login-manager.json"
```

Then call the order endpoints with each token:

```powershell
@'
{"orderId":"ORD-1004","customerName":"Northwind Retail","total":18.00}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i http://localhost:5092/api/orders/ORD-1001 -H "Authorization: Bearer READER_TOKEN"
curl.exe -i -X POST http://localhost:5092/api/orders -H "Authorization: Bearer READER_TOKEN" -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i -X POST http://localhost:5092/api/orders -H "Authorization: Bearer MANAGER_TOKEN" -H "Content-Type: application/json" --data-binary "@create-order.json"
```

## 6. Expected Output

- Reader GET returns HTTP 200 and total `32.08`.
- Reader POST returns HTTP 403.
- Manager POST returns HTTP 201 and the created order.

## 7. Verification

1. Confirm the reader can GET `ORD-1001`.
2. Confirm the reader receives 403 on POST.
3. Confirm the manager can POST and receives 201.
4. Call GET without a token. The API must return 401.
5. Confirm the login response for `store.reader` includes role `StoreReader`.
