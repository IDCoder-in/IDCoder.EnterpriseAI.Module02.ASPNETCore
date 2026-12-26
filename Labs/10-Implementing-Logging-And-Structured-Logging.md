# Lab 10 – Implementing Logging and Structured Logging

## 1. Context

When a store reports that order `ORD-1001` failed, operators need more than a generic error page. They need the order ID, the request path, and the outcome. ASP.NET Core logging writes those events through `ILogger`.

**Structured logging** stores named values instead of a single formatted sentence. This call:

```csharp
logger.LogInformation("Order {OrderId} returned {Status}", orderId, status);
```

keeps `OrderId` and `Status` as fields. A log system can then filter every event for `ORD-1001`. String concatenation loses that structure:

```csharp
logger.LogInformation("Order " + orderId + " returned " + status);
```

Log levels include `Trace`, `Debug`, `Information`, `Warning`, `Error`, and `Critical`. `appsettings.json` controls the minimum level.

In this lab the order API logs a structured event for every lookup. You will read those events in the console.

## 2. Goal

Create a .NET 10 Web API named `OrderLogApi`.

When the API is running:

- `GET /api/orders/ORD-1001` returns 200 and writes an Information log that includes `OrderId` `ORD-1001`.
- `GET /api/orders/ORD-9999` returns 404 and writes a Warning log that includes `OrderId` `ORD-9999`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module02\Lab10
cd C:\LearnPath\Module02\Lab10
dotnet new webapi -n OrderLogApi -f net10.0 --use-controllers
cd OrderLogApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderLogApi.http
```

### Step 2 – Set logging levels

Replace `appsettings.json` with:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "OrderLogApi": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

`OrderLogApi` Information logs remain visible. Framework request noise is reduced to Warning.

### Step 3 – Create the controller

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderLogApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderLogApi.Models;

namespace OrderLogApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(ILogger<OrdersController> logger)
    {
        _logger = logger;
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        _logger.LogInformation("Looking up order {OrderId}", orderId);

        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            _logger.LogWarning("Order {OrderId} was not found", orderId);
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        OrderResponse order = new("ORD-1001", "Northwind Retail", "Completed", 32.08m);
        _logger.LogInformation("Order {OrderId} returned {Status} with total {Total}", order.OrderId, order.Status, order.Total);
        return Ok(order);
    }
}
```

The placeholders `{OrderId}`, `{Status}`, and `{Total}` are structured fields.

### Step 4 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5089
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5089/api/orders/ORD-1001
curl.exe -i http://localhost:5089/api/orders/ORD-9999
```

Watch the first terminal. It is the API console.

## 6. Expected Output

HTTP responses:

```text
HTTP/1.1 200 OK

{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

```text
HTTP/1.1 404 Not Found

{"message":"Order ORD-9999 was not found."}
```

Console logs include lines similar to:

```text
info: OrderLogApi.Controllers.OrdersController[0]
      Looking up order ORD-1001
info: OrderLogApi.Controllers.OrdersController[0]
      Order ORD-1001 returned Completed with total 32.08
info: OrderLogApi.Controllers.OrdersController[0]
      Looking up order ORD-9999
warn: OrderLogApi.Controllers.OrdersController[0]
      Order ORD-9999 was not found
```

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm `ORD-9999` returns 404.
3. Confirm the console shows `Looking up order ORD-1001`.
4. Confirm the console shows a Warning for `ORD-9999`.
5. Change the `OrdersController` log call to string concatenation, rebuild, and notice that the message still prints but no longer uses named placeholders. Restore the structured version.
