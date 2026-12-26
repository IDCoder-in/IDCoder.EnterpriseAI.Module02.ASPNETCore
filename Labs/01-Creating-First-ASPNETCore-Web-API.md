# Lab 01 – Creating Your First ASP.NET Core Web API

## 1. Context

Northwind Retail needs an HTTP API so store systems can read order `ORD-1001` without opening a console application. A **Web API** accepts HTTP requests and returns data, usually JSON. ASP.NET Core is the .NET framework for building that API.

An ASP.NET Core application starts in `Program.cs`. `WebApplication.CreateBuilder` loads configuration and prepares the dependency injection container. `builder.Services.AddControllers()` registers controller support. After `builder.Build()`, the application configures the request pipeline and maps endpoints. `app.Run()` starts Kestrel, the built-in web server.

A **controller** is a class that groups related HTTP endpoints. `OrdersController` can expose `GET /api/orders/ORD-1001`. The `[ApiController]` attribute enables API conventions such as automatic model validation. `[Route("api/[controller]")]` builds the route from the controller name.

This lab creates the first Northwind Retail order API. Later labs add pipeline behavior, security, and production features on top of the same HTTP model.

## 2. Goal

Create a .NET 10 ASP.NET Core Web API named `OrderApi`.

When the API is running, `GET http://localhost:5080/api/orders/ORD-1001` must return HTTP 200 and JSON for:

- Order ID `ORD-1001`
- Customer `Northwind Retail`
- Status `Completed`
- Total `32.08`

`GET http://localhost:5080/api/orders/ORD-9999` must return HTTP 404.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- A C# editor
- An HTTP client such as `curl.exe` or a browser

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module02\Lab01
cd C:\LearnPath\Module02\Lab01
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
```

`--use-controllers` creates a controller-based API. The template also adds OpenAPI support.

Delete the sample weather files so the project contains only the order API:

```powershell
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
```

### Step 2 – Create the order model

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerId,
    string CustomerName,
    string Status,
    decimal Total);
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderApi.Models;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, OrderResponse> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "CUST-01", "Northwind Retail", "Completed", 32.08m)
    };

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        if (!Orders.TryGetValue(orderId, out OrderResponse? order))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        return Ok(order);
    }
}
```

`[HttpGet("{orderId}")]` maps GET requests such as `/api/orders/ORD-1001`. `Ok` returns 200. `NotFound` returns 404.

### Step 4 – Replace Program.cs

Replace `Program.cs` with:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.MapControllers();

app.Run();
```

This lab listens on HTTP only, so HTTPS redirection is omitted. `MapControllers` adds the controller endpoints to the pipeline.

### Step 5 – Build

```powershell
dotnet build
```

The build must succeed with `0 Error(s)`.

## 5. Execution

From the `OrderApi` project folder, start the API:

```powershell
dotnet run --urls http://localhost:5080
```

Leave that terminal open. In a second terminal, call the endpoints:

```powershell
curl.exe -i http://localhost:5080/api/orders/ORD-1001
curl.exe -i http://localhost:5080/api/orders/ORD-9999
```

Stop the API with `Ctrl+C` in the first terminal when you finish.

## 6. Expected Output

The first request returns HTTP 200:

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"orderId":"ORD-1001","customerId":"CUST-01","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

The second request returns HTTP 404:

```text
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"message":"Order ORD-9999 was not found."}
```

JSON property names use camelCase by default.

## 7. Verification

1. Confirm the project builds.
2. Confirm `GET /api/orders/ORD-1001` returns 200 and total `32.08`.
3. Confirm `GET /api/orders/ORD-9999` returns 404.
4. Open `http://localhost:5080/openapi/v1.json` while the API is running. The document must include the orders route, shown as `/api/Orders/{orderId}`. HTTP routing is case-insensitive, so `/api/orders/ORD-1001` still works.
5. If the request fails to connect, the API is not running or the port is different. Restart with `--urls http://localhost:5080`.
