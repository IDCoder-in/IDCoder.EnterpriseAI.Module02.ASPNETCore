# Lab 09 – Implementing Global Exception Handling

## 1. Context

An order lookup can fail because the order is missing, the inventory service throws, or a programming error occurs. If each controller catches every exception, error responses become inconsistent and stack traces can leak to clients.

**Global exception handling** catches unhandled exceptions in one place and returns a safe HTTP response. ASP.NET Core supports this with:

- `IExceptionHandler` (.NET 8 and later)
- `UseExceptionHandler`
- Problem Details (`application/problem+json`)

`IExceptionHandler.TryHandleAsync` receives the exception and the current `HttpContext`. It can write a Problem Details body and return `true` to say the exception was handled.

Clients should see a stable error shape: status, title, and a trace identifier. They should not see internal exception messages in production. This lab returns a generic title for unexpected errors and a 404 Problem Details body when an order is missing.

## 2. Goal

Create a .NET 10 Web API named `OrderErrorApi`.

When the API is running:

- `GET /api/orders/ORD-1001` returns 200.
- `GET /api/orders/ORD-9999` returns 404 Problem Details.
- `GET /api/orders/fail` throws and returns 500 Problem Details without the raw exception text.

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
mkdir C:\LearnPath\Module02\Lab09
cd C:\LearnPath\Module02\Lab09
dotnet new webapi -n OrderErrorApi -f net10.0 --use-controllers
cd OrderErrorApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderErrorApi.http
```

### Step 2 – Create the model and controller

Create `Models\OrderResponse.cs`:

```csharp
namespace OrderErrorApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderErrorApi.Models;

namespace OrderErrorApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        if (string.Equals(orderId, "fail", StringComparison.OrdinalIgnoreCase))
        {
            throw new InvalidOperationException("Inventory lookup failed for the warehouse database.");
        }

        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            throw new OrderNotFoundException(orderId);
        }

        return Ok(new OrderResponse("ORD-1001", "Northwind Retail", "Completed", 32.08m));
    }
}

public sealed class OrderNotFoundException : Exception
{
    public OrderNotFoundException(string orderId)
        : base($"Order {orderId} was not found.")
    {
        OrderId = orderId;
    }

    public string OrderId { get; }
}
```

The controller throws instead of returning `NotFound`. The global handler turns that exception into HTTP 404.

### Step 3 – Create the exception handler

Create `Errors\OrderExceptionHandler.cs`:

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using OrderErrorApi.Controllers;

namespace OrderErrorApi.Errors;

public sealed class OrderExceptionHandler : IExceptionHandler
{
    private readonly IProblemDetailsService _problemDetailsService;
    private readonly ILogger<OrderExceptionHandler> _logger;

    public OrderExceptionHandler(
        IProblemDetailsService problemDetailsService,
        ILogger<OrderExceptionHandler> logger)
    {
        _problemDetailsService = problemDetailsService;
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "Unhandled exception for {Path}", httpContext.Request.Path);

        int status = exception is OrderNotFoundException
            ? StatusCodes.Status404NotFound
            : StatusCodes.Status500InternalServerError;

        string title = exception is OrderNotFoundException
            ? exception.Message
            : "An unexpected error occurred.";

        httpContext.Response.StatusCode = status;

        return await _problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Status = status,
                Title = title,
                Instance = httpContext.Request.Path
            }
        });
    }
}
```

The 500 title is generic. The original exception is logged on the server.

### Step 4 – Replace Program.cs

```csharp
using OrderErrorApi.Errors;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<OrderExceptionHandler>();

var app = builder.Build();

app.UseExceptionHandler();
app.MapControllers();
app.Run();
```

`AddProblemDetails` registers the Problem Details writer. `UseExceptionHandler` must run before the endpoints.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5088
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5088/api/orders/ORD-1001
curl.exe -i http://localhost:5088/api/orders/ORD-9999
curl.exe -i http://localhost:5088/api/orders/fail
```

## 6. Expected Output

`ORD-1001` returns HTTP 200 and total `32.08`.

`ORD-9999` returns HTTP 404 and a Problem Details body similar to:

```json
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.5","title":"Order ORD-9999 was not found.","status":404,"instance":"/api/orders/ORD-9999","traceId":"00-..."}
```

`/api/orders/fail` returns HTTP 500. The body title is `An unexpected error occurred.` The body must not contain `Inventory lookup failed`. The `traceId` value changes on every request.

## 7. Verification

1. Confirm `ORD-1001` returns 200.
2. Confirm `ORD-9999` returns 404 Problem Details.
3. Confirm `/api/orders/fail` returns 500 with the generic title.
4. Confirm the 500 response does not include the warehouse exception message.
5. Confirm the server console logged the original exception.
