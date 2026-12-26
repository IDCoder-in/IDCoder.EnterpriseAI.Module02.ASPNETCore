# Lab 15 – Implementing Background Services

## 1. Context

Some Northwind Retail work should not wait for an HTTP request. A warehouse poller can refresh order status every few seconds. A receipt worker can process a queue after the API has already returned 202.

ASP.NET Core **hosted services** run inside the same process as the API. `BackgroundService` is the usual base class:

1. Register the worker with `builder.Services.AddHostedService<OrderStatusWorker>()`.
2. Implement `ExecuteAsync`.
3. Honor the `CancellationToken` so the worker stops when the host shuts down.

A background service must not use a scoped service directly, because a scope belongs to a request. If the worker needs scoped work, it creates a scope with `IServiceScopeFactory`. This lab keeps a singleton status store so the HTTP endpoint can read the latest worker result.

In this lab a worker marks `ORD-1002` as `Packed` after a short delay. The order endpoint shows the status change without a second client call to start the work.

## 2. Goal

Create a .NET 10 Web API named `OrderWorkerApi`.

When the API starts:

- `GET /api/orders/ORD-1002` first returns status `Received`.
- After the worker runs, the same GET returns status `Packed`.
- The console logs that the worker updated `ORD-1002`.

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
mkdir C:\LearnPath\Module02\Lab15
cd C:\LearnPath\Module02\Lab15
dotnet new webapi -n OrderWorkerApi -f net10.0 --use-controllers
cd OrderWorkerApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderWorkerApi.http
```

### Step 2 – Create the order store

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderWorkerApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

Create `Services\OrderStore.cs`:

```csharp
using OrderWorkerApi.Models;

namespace OrderWorkerApi.Services;

public sealed class OrderStore
{
    private readonly Dictionary<string, OrderResponse> _orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Completed", 32.08m),
        ["ORD-1002"] = new("ORD-1002", "Northwind Retail", "Received", 18.00m)
    };

    public OrderResponse? GetById(string orderId)
    {
        lock (_orders)
        {
            return _orders.TryGetValue(orderId, out OrderResponse? order) ? order : null;
        }
    }

    public bool TryUpdateStatus(string orderId, string status)
    {
        lock (_orders)
        {
            if (!_orders.TryGetValue(orderId, out OrderResponse? current))
            {
                return false;
            }

            _orders[orderId] = current with { Status = status };
            return true;
        }
    }
}
```

The lock protects the dictionary because the worker and HTTP requests can touch it at the same time.

### Step 3 – Create the background worker

Create `Workers\OrderStatusWorker.cs`:

```csharp
using OrderWorkerApi.Services;

namespace OrderWorkerApi.Workers;

public sealed class OrderStatusWorker : BackgroundService
{
    private readonly OrderStore _orderStore;
    private readonly ILogger<OrderStatusWorker> _logger;

    public OrderStatusWorker(OrderStore orderStore, ILogger<OrderStatusWorker> logger)
    {
        _orderStore = orderStore;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Order status worker started.");

        await Task.Delay(TimeSpan.FromSeconds(15), stoppingToken);

        if (_orderStore.TryUpdateStatus("ORD-1002", "Packed"))
        {
            _logger.LogInformation("Order {OrderId} status updated to {Status}", "ORD-1002", "Packed");
        }

        _logger.LogInformation("Order status worker finished.");
    }
}
```

The fifteen-second delay gives you time to read the original `Received` status.

### Step 4 – Create the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderWorkerApi.Models;
using OrderWorkerApi.Services;

namespace OrderWorkerApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly OrderStore _orderStore;

    public OrdersController(OrderStore orderStore)
    {
        _orderStore = orderStore;
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        OrderResponse? order = _orderStore.GetById(orderId);
        return order is null
            ? NotFound(new { message = $"Order {orderId} was not found." })
            : Ok(order);
    }
}
```

### Step 5 – Replace Program.cs

```csharp
using OrderWorkerApi.Services;
using OrderWorkerApi.Workers;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddHostedService<OrderStatusWorker>();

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
dotnet run --urls http://localhost:5094
```

Immediately, in a second terminal:

```powershell
curl.exe -i http://localhost:5094/api/orders/ORD-1002
```

Wait sixteen seconds, then call the same URL again:

```powershell
curl.exe -i http://localhost:5094/api/orders/ORD-1002
```

## 6. Expected Output

The first response includes:

```json
{"orderId":"ORD-1002","customerName":"Northwind Retail","status":"Received","total":18.00}
```

The second response includes:

```json
{"orderId":"ORD-1002","customerName":"Northwind Retail","status":"Packed","total":18.00}
```

The API console includes:

```text
Order status worker started.
Order ORD-1002 status updated to Packed
Order status worker finished.
```

## 7. Verification

1. Confirm the first GET returns status `Received`.
2. Confirm the later GET returns status `Packed`.
3. Confirm the console logged the worker update for `ORD-1002`.
4. Confirm `ORD-1001` still returns status `Completed`.
5. Stop the API with Ctrl+C and confirm the process exits without hanging.
