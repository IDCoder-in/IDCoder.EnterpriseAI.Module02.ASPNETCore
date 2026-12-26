# Lab 14 – Implementing API Versioning and OpenAPI

## 1. Context

Store clients cannot all upgrade on the same day. Version 1 of the order API returns a compact payload. Version 2 adds currency and a tax breakdown. **API versioning** lets both contracts run together.

Common versioning styles include:

- URL path: `/api/v1/orders/ORD-1001`
- Query string: `/api/orders/ORD-1001?api-version=1.0`
- Header: `api-version: 1.0`

This lab uses URL path versioning because it is easy to call with curl.

**OpenAPI** describes the HTTP contract: routes, parameters, and response shapes. ASP.NET Core can generate that document. Versioned APIs should publish a document per version so clients can see the correct contract.

In this lab you expose `ORD-1001` as v1 and v2, then download each OpenAPI document.

## 2. Goal

Create a .NET 10 Web API named `OrderVersionApi`.

When the API is running:

- `GET /api/v1/orders/ORD-1001` returns the compact order with total `32.08`.
- `GET /api/v2/orders/ORD-1001` returns the same order plus currency `USD` and tax `2.38`.
- `/openapi/v1.json` and `/openapi/v2.json` describe the matching versions.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project and add versioning packages

```powershell
mkdir C:\LearnPath\Module02\Lab14
cd C:\LearnPath\Module02\Lab14
dotnet new webapi -n OrderVersionApi -f net10.0 --use-controllers
cd OrderVersionApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderVersionApi.http
dotnet add package Asp.Versioning.Mvc --version 10.2.1
dotnet add package Asp.Versioning.Mvc.ApiExplorer --version 10.2.1
dotnet add package Asp.Versioning.OpenApi --version 10.2.3
```

### Step 2 – Create the models

Create `Models\OrderModels.cs`:

```csharp
namespace OrderVersionApi.Models;

public sealed record OrderV1Response(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);

public sealed record OrderV2Response(
    string OrderId,
    string CustomerName,
    string Status,
    string Currency,
    decimal Subtotal,
    decimal Tax,
    decimal Total);
```

### Step 3 – Create versioned controllers

Create `Controllers\OrdersV1Controller.cs`:

```csharp
using Asp.Versioning;
using Microsoft.AspNetCore.Mvc;
using OrderVersionApi.Models;

namespace OrderVersionApi.Controllers;

[ApiController]
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/orders")]
public class OrdersV1Controller : ControllerBase
{
    [HttpGet("{orderId}")]
    public ActionResult<OrderV1Response> GetById(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        return Ok(new OrderV1Response("ORD-1001", "Northwind Retail", "Completed", 32.08m));
    }
}
```

Create `Controllers\OrdersV2Controller.cs`:

```csharp
using Asp.Versioning;
using Microsoft.AspNetCore.Mvc;
using OrderVersionApi.Models;

namespace OrderVersionApi.Controllers;

[ApiController]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/orders")]
public class OrdersV2Controller : ControllerBase
{
    [HttpGet("{orderId}")]
    public ActionResult<OrderV2Response> GetById(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        return Ok(new OrderV2Response("ORD-1001", "Northwind Retail", "Completed", "USD", 29.70m, 2.38m, 32.08m));
    }
}
```

### Step 4 – Replace Program.cs

```csharp
using Asp.Versioning;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services
    .AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.AssumeDefaultVersionWhenUnspecified = false;
        options.ReportApiVersions = true;
        options.ApiVersionReader = new UrlSegmentApiVersionReader();
    })
    .AddMvc()
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'VVV";
        options.SubstituteApiVersionInUrl = true;
    })
    .AddOpenApi();

var app = builder.Build();

app.MapOpenApi().WithDocumentPerVersion();
app.MapControllers();
app.Run();
```

`UrlSegmentApiVersionReader` reads the version from `v1` or `v2` in the path. `AddOpenApi` here comes from `Asp.Versioning` and must run after API versioning. `WithDocumentPerVersion` publishes `/openapi/v1.json` and `/openapi/v2.json`.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5093
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5093/api/v1/orders/ORD-1001
curl.exe -i http://localhost:5093/api/v2/orders/ORD-1001
curl.exe -i http://localhost:5093/openapi/v1.json
curl.exe -i http://localhost:5093/openapi/v2.json
```

## 6. Expected Output

v1:

```json
{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

v2:

```json
{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","currency":"USD","subtotal":29.70,"tax":2.38,"total":32.08}
```

Both OpenAPI requests return HTTP 200 and JSON documents. The v1 document describes `/api/v1/orders/{orderId}`. The v2 document describes `/api/v2/orders/{orderId}`.

## 7. Verification

1. Confirm v1 returns total `32.08` and does not include `currency`.
2. Confirm v2 returns `currency` `USD`, tax `2.38`, and total `32.08`.
3. Confirm both OpenAPI documents return 200.
4. Call `/api/v3/orders/ORD-1001`. The API must not return the v1 or v2 payload.
5. Confirm the v1 OpenAPI document does not list the v2 tax fields as required v1 properties.
