# Lab 11 – Managing Application Configuration and Options Pattern

## 1. Context

Northwind Retail tax rate, store name, and order limits should not be hard-coded in controllers. ASP.NET Core configuration reads values from `appsettings.json`, environment variables, and command-line arguments. Later sources override earlier ones.

The **Options pattern** binds a configuration section to a strongly typed class:

```csharp
builder.Services.Configure<StoreOptions>(builder.Configuration.GetSection("Store"));
```

A controller then asks for `IOptions<StoreOptions>` instead of reading raw keys such as `Store:TaxRate`. Strong typing catches missing properties at startup when you add validation.

`IOptions<T>` is a singleton snapshot. `IOptionsSnapshot<T>` reloads per request when the configuration provider supports reload. This lab uses `IOptions<T>` because the values come from `appsettings.json` and stay stable for the process.

In this lab the order total is calculated with a configured tax rate. Changing `appsettings.json` changes the API result after restart.

## 2. Goal

Create a .NET 10 Web API named `OrderConfigApi`.

When the API is running with tax rate `0.08`:

- `GET /api/orders/ORD-1001` returns subtotal `29.70`, tax `2.38`, and total `32.08`.
- The store name in the response is `Northwind Retail`.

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
mkdir C:\LearnPath\Module02\Lab11
cd C:\LearnPath\Module02\Lab11
dotnet new webapi -n OrderConfigApi -f net10.0 --use-controllers
cd OrderConfigApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderConfigApi.http
```

### Step 2 – Add configuration values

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
  "Store": {
    "StoreName": "Northwind Retail",
    "TaxRate": 0.08,
    "Currency": "USD"
  }
}
```

### Step 3 – Create the options class and models

Create `Options\StoreOptions.cs`:

```csharp
namespace OrderConfigApi.Options;

public sealed class StoreOptions
{
    public const string SectionName = "Store";

    public string StoreName { get; set; } = string.Empty;
    public decimal TaxRate { get; set; }
    public string Currency { get; set; } = "USD";
}
```

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderConfigApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string StoreName,
    string Currency,
    decimal Subtotal,
    decimal Tax,
    decimal Total);
```

### Step 4 – Create the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;
using OrderConfigApi.Models;
using OrderConfigApi.Options;

namespace OrderConfigApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly StoreOptions _store;

    public OrdersController(IOptions<StoreOptions> storeOptions)
    {
        _store = storeOptions.Value;
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        const decimal subtotal = 29.70m;
        decimal tax = Math.Round(subtotal * _store.TaxRate, 2, MidpointRounding.AwayFromZero);
        decimal total = subtotal + tax;

        return Ok(new OrderResponse(orderId, _store.StoreName, _store.Currency, subtotal, tax, total));
    }
}
```

`29.70 * 0.08 = 2.376`, which rounds to `2.38`. The total is `32.08`.

### Step 5 – Replace Program.cs

```csharp
using OrderConfigApi.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.Configure<StoreOptions>(
    builder.Configuration.GetSection(StoreOptions.SectionName));

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 6 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5090
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5090/api/orders/ORD-1001
```

Stop the API. Change `TaxRate` in `appsettings.json` to `0.10`, start the API again, and repeat the GET.

## 6. Expected Output

With tax rate `0.08`:

```json
{"orderId":"ORD-1001","storeName":"Northwind Retail","currency":"USD","subtotal":29.70,"tax":2.38,"total":32.08}
```

With tax rate `0.10`, tax becomes `2.97` and total becomes `32.67`.

## 7. Verification

1. Confirm the first response uses store name `Northwind Retail` and total `32.08`.
2. Confirm the controller reads `IOptions<StoreOptions>` and does not hard-code `0.08`.
3. Change `TaxRate` to `0.10`, restart, and confirm tax `2.97` and total `32.67`.
4. Restore `TaxRate` to `0.08`.
