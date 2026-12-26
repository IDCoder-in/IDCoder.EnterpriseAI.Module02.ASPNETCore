# Lab 06 – Implementing Controllers and REST Endpoints

## 1. Context

Northwind Retail store systems need a small order resource they can list, read, create, and cancel. REST uses HTTP methods and resource URLs for that work:

- `GET /api/orders` lists orders.
- `GET /api/orders/ORD-1001` reads one order.
- `POST /api/orders` creates an order.
- `DELETE /api/orders/ORD-1001` cancels an order.

A controller maps those methods with `[HttpGet]`, `[HttpPost]`, and `[HttpDelete]`. Action results communicate the HTTP outcome: `Ok`, `Created`, `NotFound`, and `NoContent`.

REST also uses status codes correctly. A successful create returns `201 Created` and a `Location` header. A missing order returns `404`. A successful cancel returns `204 No Content`.

In this lab the API keeps orders in memory so you can focus on controller design. Later modules replace memory with a database.

## 2. Goal

Create a .NET 10 Web API named `OrderRestApi`.

When the API is running:

- `GET /api/orders` returns the seed order `ORD-1001`.
- `GET /api/orders/ORD-1001` returns that order.
- `POST /api/orders` creates `ORD-1004` and returns 201.
- `DELETE /api/orders/ORD-1004` returns 204.
- A missing order returns 404.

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
mkdir C:\LearnPath\Module02\Lab06
cd C:\LearnPath\Module02\Lab06
dotnet new webapi -n OrderRestApi -f net10.0 --use-controllers
cd OrderRestApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderRestApi.http
```

### Step 2 – Create the models

Create `Models\OrderModels.cs`:

```csharp
namespace OrderRestApi.Models;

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

### Step 3 – Create the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderRestApi.Models;

namespace OrderRestApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, OrderResponse> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Completed", 32.08m)
    };

    [HttpGet]
    public ActionResult<IEnumerable<OrderResponse>> GetAll()
    {
        return Ok(Orders.Values.OrderBy(order => order.OrderId));
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        return Orders.TryGetValue(orderId, out OrderResponse? order)
            ? Ok(order)
            : NotFound(new { message = $"Order {orderId} was not found." });
    }

    [HttpPost]
    public ActionResult<OrderResponse> Create(CreateOrderRequest request)
    {
        if (Orders.ContainsKey(request.OrderId))
        {
            return Conflict(new { message = $"Order {request.OrderId} already exists." });
        }

        OrderResponse created = new(request.OrderId, request.CustomerName, "Received", request.Total);
        Orders[created.OrderId] = created;
        return CreatedAtAction(nameof(GetById), new { orderId = created.OrderId }, created);
    }

    [HttpDelete("{orderId}")]
    public IActionResult Cancel(string orderId)
    {
        if (!Orders.Remove(orderId))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        return NoContent();
    }
}
```

`CreatedAtAction` returns 201 and a `Location` header that points to `GetById`.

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
dotnet run --urls http://localhost:5085
```

In a second terminal:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save the request body to a file, then post that file:

```powershell
curl.exe -i http://localhost:5085/api/orders
curl.exe -i http://localhost:5085/api/orders/ORD-1001
@'
{"orderId":"ORD-1004","customerName":"Northwind Retail","total":18.00}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5085/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i http://localhost:5085/api/orders/ORD-1004
curl.exe -i -X DELETE http://localhost:5085/api/orders/ORD-1004
curl.exe -i http://localhost:5085/api/orders/ORD-1004
```

## 6. Expected Output

`GET /api/orders` returns:

```json
[{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}]
```

`POST /api/orders` returns HTTP 201 and:

```json
{"orderId":"ORD-1004","customerName":"Northwind Retail","status":"Received","total":18.00}
```

`DELETE /api/orders/ORD-1004` returns HTTP 204 with an empty body. The following GET returns HTTP 404.

## 7. Verification

1. Confirm the list and get endpoints return `ORD-1001`.
2. Confirm POST returns 201 and the new order can be read.
3. Confirm DELETE returns 204 and the following GET returns 404.
4. POST the same `ORD-1004` twice before deleting it. The second POST must return 409 Conflict.
