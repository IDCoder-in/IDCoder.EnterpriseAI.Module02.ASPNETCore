# Lab 07 – Implementing Minimal APIs

## 1. Context

Controllers are a good fit for large APIs with many actions, filters, and conventions. Some Northwind Retail endpoints are small: return one order, list catalog items, or accept a short create request. A **Minimal API** maps those endpoints directly in `Program.cs` with `MapGet`, `MapPost`, and related methods.

Minimal APIs still use the same ASP.NET Core host, dependency injection, model binding, and JSON serialization. They reduce ceremony when a feature does not need a controller class.

Route handlers can receive:
- Route values such as `orderId`
- Query values
- JSON bodies
- Services from dependency injection

`Results.Ok`, `Results.NotFound`, and `Results.Created` return the same HTTP outcomes as controller action results.

In this lab you rebuild the Northwind Retail order lookup as a Minimal API and add a create endpoint. The goal is to compare the programming model with the controller labs, not to replace controllers everywhere.

## 2. Goal

Create a .NET 10 Web API named `OrderMinimalApi`.

When the API is running:

- `GET /api/orders/ORD-1001` returns the Northwind Retail order with total `32.08`.
- `GET /api/orders/ORD-9999` returns 404.
- `POST /api/orders` creates `ORD-1004` and returns 201.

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

Minimal APIs do not need controllers. Create the project without `--use-controllers`:

```powershell
mkdir C:\LearnPath\Module02\Lab07
cd C:\LearnPath\Module02\Lab07
dotnet new webapi -n OrderMinimalApi -f net10.0
cd OrderMinimalApi
Remove-Item .\OrderMinimalApi.http
```

The default Minimal API template puts a weather sample in `Program.cs`. You will replace `Program.cs` in a later step.

### Step 2 – Create the models and store

Create `Models\OrderModels.cs`:

```csharp
namespace OrderMinimalApi.Models;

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

Create `Services\OrderStore.cs`:

```csharp
using OrderMinimalApi.Models;

namespace OrderMinimalApi.Services;

public sealed class OrderStore
{
    private readonly Dictionary<string, OrderResponse> _orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Completed", 32.08m)
    };

    public OrderResponse? GetById(string orderId)
    {
        return _orders.TryGetValue(orderId, out OrderResponse? order) ? order : null;
    }

    public bool TryAdd(OrderResponse order)
    {
        return _orders.TryAdd(order.OrderId, order);
    }
}
```

### Step 3 – Replace Program.cs

```csharp
using OrderMinimalApi.Models;
using OrderMinimalApi.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<OrderStore>();

var app = builder.Build();

app.MapGet("/api/orders/{orderId}", (string orderId, OrderStore store) =>
{
    OrderResponse? order = store.GetById(orderId);
    return order is null
        ? Results.NotFound(new { message = $"Order {orderId} was not found." })
        : Results.Ok(order);
});

app.MapPost("/api/orders", (CreateOrderRequest request, OrderStore store) =>
{
    OrderResponse created = new(request.OrderId, request.CustomerName, "Received", request.Total);
    if (!store.TryAdd(created))
    {
        return Results.Conflict(new { message = $"Order {request.OrderId} already exists." });
    }

    return Results.Created($"/api/orders/{created.OrderId}", created);
});

app.Run();
```

`OrderStore` is injected into each route handler. The handler does not construct the store.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5086
```

In a second terminal:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save the request body to a file, then post that file:

```powershell
curl.exe -i http://localhost:5086/api/orders/ORD-1001
curl.exe -i http://localhost:5086/api/orders/ORD-9999
@'
{"orderId":"ORD-1004","customerName":"Northwind Retail","total":18.00}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5086/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i http://localhost:5086/api/orders/ORD-1004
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

The POST returns HTTP 201 and:

```json
{"orderId":"ORD-1004","customerName":"Northwind Retail","status":"Received","total":18.00}
```

The following GET for `ORD-1004` returns HTTP 200.

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm `ORD-9999` returns 404.
3. Confirm POST returns 201 and the created order can be read.
4. POST `ORD-1004` a second time. The API must return 409 Conflict.
5. Confirm `Program.cs` maps routes with `MapGet` and `MapPost` and does not use a controller class.
