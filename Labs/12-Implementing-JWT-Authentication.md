# Lab 12 – Implementing JWT Authentication

## 1. Context

The order API must know who is calling. **Authentication** proves identity. A JSON Web Token (JWT) is a signed token that carries claims such as the user name. The client sends the token in the `Authorization` header:

```text
Authorization: Bearer <token>
```

ASP.NET Core JWT bearer authentication:

1. Reads the token from the header.
2. Validates the signature, issuer, audience, and lifetime.
3. Creates a `ClaimsPrincipal` for the request.

`[Authorize]` rejects anonymous callers with HTTP 401. A login endpoint can issue a token after checking a user name and password. This lab uses an in-memory user so you can focus on token issue and validation. Production systems use a real identity store and never ship signing keys in source control.

The signing key in this lab is for local practice only.

## 2. Goal

Create a .NET 10 Web API named `OrderJwtApi`.

When the API is running:

- `POST /api/auth/login` with the practice credentials returns a JWT.
- `GET /api/orders/ORD-1001` without a token returns 401.
- The same GET with `Authorization: Bearer <token>` returns 200 and total `32.08`.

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
mkdir C:\LearnPath\Module02\Lab12
cd C:\LearnPath\Module02\Lab12
dotnet new webapi -n OrderJwtApi -f net10.0 --use-controllers
cd OrderJwtApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderJwtApi.http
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
    "SigningKey": "LearnPath-Module02-Lab12-Practice-Key-32b"
  }
}
```

The signing key must be long enough for HMAC SHA-256. Keep practice keys out of production.

### Step 3 – Create models and the token service

Create `Models\AuthModels.cs`:

```csharp
namespace OrderJwtApi.Models;

public sealed record LoginRequest(string UserName, string Password);

public sealed record LoginResponse(string AccessToken, string TokenType, int ExpiresInSeconds);

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

Create `Services\TokenService.cs`:

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.Tokens;

namespace OrderJwtApi.Services;

public sealed class TokenService
{
    private readonly IConfiguration _configuration;

    public TokenService(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public string CreateToken(string userName)
    {
        string issuer = _configuration["Jwt:Issuer"]!;
        string audience = _configuration["Jwt:Audience"]!;
        string signingKey = _configuration["Jwt:SigningKey"]!;

        Claim[] claims =
        [
            new(JwtRegisteredClaimNames.Sub, userName),
            new(ClaimTypes.Name, userName)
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

### Step 4 – Create the controllers

Create `Controllers\AuthController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderJwtApi.Models;
using OrderJwtApi.Services;

namespace OrderJwtApi.Controllers;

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
        if (request.UserName != "store.manager" || request.Password != "Practice!1001")
        {
            return Unauthorized(new { message = "Invalid user name or password." });
        }

        string token = _tokenService.CreateToken(request.UserName);
        return Ok(new LoginResponse(token, "Bearer", 1800));
    }
}
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using OrderJwtApi.Models;

namespace OrderJwtApi.Controllers;

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        return Ok(new OrderResponse("ORD-1001", "Northwind Retail", "Completed", 32.08m));
    }
}
```

### Step 5 – Replace Program.cs

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using OrderJwtApi.Services;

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
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(signingKey))
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

`UseAuthentication` must run before `UseAuthorization`.

### Step 6 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5091
```

In a second terminal:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save the login body to a file, then post that file:

```powershell
curl.exe -i http://localhost:5091/api/orders/ORD-1001
@'
{"userName":"store.manager","password":"Practice!1001"}
'@ | Set-Content -Encoding ascii .\login.json
curl.exe -i -X POST http://localhost:5091/api/auth/login -H "Content-Type: application/json" --data-binary "@login.json"
```

Copy the `accessToken` value from the login response, then call:

```powershell
curl.exe -i http://localhost:5091/api/orders/ORD-1001 -H "Authorization: Bearer PASTE_TOKEN_HERE"
```

## 6. Expected Output

The anonymous GET returns HTTP 401.

Login returns HTTP 200 and JSON that includes a long `accessToken` string, `tokenType` `Bearer`, and `expiresInSeconds` `1800`.

The authenticated GET returns HTTP 200 and:

```json
{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

## 7. Verification

1. Confirm the order endpoint returns 401 without a token.
2. Confirm login succeeds with `store.manager` / `Practice!1001`.
3. Confirm the order endpoint returns 200 when the bearer token is sent.
4. Login with a wrong password. The API must return 401.
5. Call the order endpoint with `Authorization: Bearer invalid`. The API must return 401.
