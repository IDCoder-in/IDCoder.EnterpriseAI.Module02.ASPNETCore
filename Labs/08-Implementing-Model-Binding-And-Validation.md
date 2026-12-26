# Lab 08 – Implementing Model Binding and Validation

## 1. Context

Store systems send order data as route values, query strings, and JSON bodies. **Model binding** maps that HTTP input onto C# parameters and objects. ASP.NET Core can bind:

- Route values: `/api/orders/ORD-1001`
- Query strings: `/api/orders?customerName=Northwind%20Retail`
- JSON bodies: `{ "orderId": "ORD-1004", ... }`

Binding is not enough. A create request with a blank order ID or a negative total must be rejected before business logic runs. **Validation** checks the bound model. Data annotations such as `[Required]`, `[StringLength]`, and `[Range]` declare those rules on the request type.

With `[ApiController]`, an invalid model automatically returns HTTP 400 and a validation problem document. You do not write `if (!ModelState.IsValid)` for the common case.

In this lab Northwind Retail accepts a create-order request. Valid requests return 201. Invalid requests return 400 with the field errors.

## 2. Goal

Create a .NET 10 Web API named `OrderValidationApi`.

When the API is running:

- A valid `POST /api/orders` returns 201.
- A request with a blank `orderId` or a total of `0` returns 400.
- `GET /api/orders?customerName=Northwind Retail` returns matching orders.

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
mkdir C:\LearnPath\Module02\Lab08
cd C:\LearnPath\Module02\Lab08
dotnet new webapi -n OrderValidationApi -f net10.0 --use-controllers
cd OrderValidationApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderValidationApi.http
```

### Step 2 – Create the models

Create `Models\OrderModels.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace OrderValidationApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);

public sealed class CreateOrderRequest
{
    [Required]
    [StringLength(20, MinimumLength = 3)]
    public string OrderId { get; set; } = string.Empty;

    [Required]
    [StringLength(80, MinimumLength = 2)]
    public string CustomerName { get; set; } = string.Empty;

    [Range(0.01, 100000)]
    public decimal Total { get; set; }
}
```

`[Range(0.01, 100000)]` rejects a total of `0`. `[Required]` rejects a missing or blank name.

### Step 3 – Create the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderValidationApi.Models;

namespace OrderValidationApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly List<OrderResponse> Orders =
    [
        new("ORD-1001", "Northwind Retail", "Completed", 32.08m)
    ];

    [HttpGet]
    public ActionResult<IEnumerable<OrderResponse>> Search([FromQuery] string? customerName)
    {
        IEnumerable<OrderResponse> query = Orders;
        if (!string.IsNullOrWhiteSpace(customerName))
        {
            query = query.Where(order =>
                order.CustomerName.Contains(customerName, StringComparison.OrdinalIgnoreCase));
        }

        return Ok(query);
    }

    [HttpPost]
    public ActionResult<OrderResponse> Create([FromBody] CreateOrderRequest request)
    {
        OrderResponse created = new(request.OrderId, request.CustomerName, "Received", request.Total);
        Orders.Add(created);
        return Created($"/api/orders/{created.OrderId}", created);
    }
}
```

`[FromQuery]` binds `customerName` from the query string. `[FromBody]` binds the JSON body. `[ApiController]` validates `CreateOrderRequest` before `Create` runs.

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
dotnet run --urls http://localhost:5087
```

In a second terminal:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save each request body to a file, then post that file:

```powershell
curl.exe -i "http://localhost:5087/api/orders?customerName=Northwind%20Retail"
@'
{"orderId":"ORD-1004","customerName":"Northwind Retail","total":18.00}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5087/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
@'
{"orderId":"","customerName":"Northwind Retail","total":0}
'@ | Set-Content -Encoding ascii .\invalid-order.json
curl.exe -i -X POST http://localhost:5087/api/orders -H "Content-Type: application/json" --data-binary "@invalid-order.json"
```

## 6. Expected Output

The search request returns HTTP 200 and includes `ORD-1001`.

The valid POST returns HTTP 201 and:

```json
{"orderId":"ORD-1004","customerName":"Northwind Retail","status":"Received","total":18.00}
```

The invalid POST returns HTTP 400. The JSON body includes validation errors for `OrderId` and `Total`. A typical title is `One or more validation errors occurred.`

## 7. Verification

1. Confirm the query-string search returns `ORD-1001`.
2. Confirm a valid POST returns 201.
3. Confirm a blank `orderId` and total `0` return 400.
4. Confirm the 400 body names the invalid fields.
5. POST a request with `customerName` omitted. The API must return 400.
