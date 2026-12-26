# Lab 04 – Implementing Dependency Injection and IoC

## 1. Context

If `OrdersController` creates its own inventory lookup, pricing rule, and data store, the controller is tightly coupled to those concrete classes. A warehouse change then forces a controller change. Unit tests also need the real implementations.

**Tight coupling** means a class constructs or hard-codes the types it depends on. **Dependency inversion** says high-level policy should depend on abstractions. The controller should depend on `IOrderService`, not on `OrderService`.

**Inversion of Control (IoC)** means the framework, not the controller, creates the objects. **Dependency Injection (DI)** is the technique that supplies those objects, usually through the constructor.

ASP.NET Core includes a built-in IoC container:

1. Register services in `Program.cs` with `builder.Services.AddScoped<IOrderService, OrderService>()`.
2. Ask for `IOrderService` in the controller constructor.
3. The runtime creates `OrderService` and injects it when a request needs the controller.

Constructor injection makes dependencies visible and replaceable. The controller can be tested with a fake `IOrderService`.

In this lab the order API reads `ORD-1001` through `IOrderService`. The controller no longer owns the sample data.

## 2. Goal

Create a .NET 10 Web API named `OrderDiApi`.

When the API is running:

- `GET http://localhost:5083/api/orders/ORD-1001` returns the Northwind Retail order with total `32.08`.
- The controller receives `IOrderService` through constructor injection.
- `IOrderService` is registered in `Program.cs`.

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
mkdir C:\LearnPath\Module02\Lab04
cd C:\LearnPath\Module02\Lab04
dotnet new webapi -n OrderDiApi -f net10.0 --use-controllers
cd OrderDiApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderDiApi.http
```

### Step 2 – Create the model and service contract

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderDiApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

Create `Services\IOrderService.cs`:

```csharp
using OrderDiApi.Models;

namespace OrderDiApi.Services;

public interface IOrderService
{
    OrderResponse? GetById(string orderId);
}
```

Create `Services\OrderService.cs`:

```csharp
using OrderDiApi.Models;

namespace OrderDiApi.Services;

public sealed class OrderService : IOrderService
{
    private static readonly Dictionary<string, OrderResponse> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Completed", 32.08m)
    };

    public OrderResponse? GetById(string orderId)
    {
        return Orders.TryGetValue(orderId, out OrderResponse? order) ? order : null;
    }
}
```

### Step 3 – Inject the service into the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderDiApi.Models;
using OrderDiApi.Services;

namespace OrderDiApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
    {
        _orderService = orderService;
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        OrderResponse? order = _orderService.GetById(orderId);
        return order is null
            ? NotFound(new { message = $"Order {orderId} was not found." })
            : Ok(order);
    }
}
```

The controller never writes `new OrderService()`. The container supplies the dependency.

### Step 4 – Register the service in Program.cs

```csharp
using OrderDiApi.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();

app.MapControllers();
app.Run();
```

`AddScoped` creates one `OrderService` per HTTP request. Lab 05 compares lifetimes in more detail.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5083
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5083/api/orders/ORD-1001
curl.exe -i http://localhost:5083/api/orders/ORD-9999
```

## 6. Expected Output

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

```text
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"message":"Order ORD-9999 was not found."}
```

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm `ORD-9999` returns 404.
3. Comment out `builder.Services.AddScoped<IOrderService, OrderService>();`, rebuild, and run. The API must fail when the controller is requested because `IOrderService` is not registered. Restore the registration and rebuild.
4. Confirm `OrdersController` has no `new OrderService()` call.
