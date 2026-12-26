# Lab 03 – Implementing Custom Middleware

## 1. Context

Northwind Retail support staff need a correlation ID on every order request. If a store reports a failed lookup, operations can search logs for that ID and see the full request path. Putting that logic in every controller would duplicate code and drift over time.

**Custom middleware** is a class or inline component that runs in the request pipeline. It can read the request, add headers, log information, and then call the next component.

A conventional middleware class has:

- A constructor that receives `RequestDelegate next`
- An `InvokeAsync(HttpContext context)` method

`Program.cs` registers the class with `app.UseMiddleware<CorrelationIdMiddleware>()`.

Middleware is the right place for cross-cutting work: correlation IDs, request timing, and tenant headers. Business rules such as pricing still belong in services and controllers.

In this lab the middleware reads `X-Correlation-ID` if the caller sent one. If the header is missing, the middleware creates a new ID. It stores the ID for the request, writes it to the response, and logs it.

## 2. Goal

Create a .NET 10 Web API named `CorrelationApi`.

When the API is running:

- A request without `X-Correlation-ID` receives a generated correlation ID in the response header.
- A request with `X-Correlation-ID: NW-ORDER-1001` receives the same value back.
- `GET /api/orders/ORD-1001` still returns the order JSON.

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
mkdir C:\LearnPath\Module02\Lab03
cd C:\LearnPath\Module02\Lab03
dotnet new webapi -n CorrelationApi -f net10.0 --use-controllers
cd CorrelationApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\CorrelationApi.http
```

### Step 2 – Create CorrelationIdMiddleware.cs

```csharp
public sealed class CorrelationIdMiddleware
{
    public const string HeaderName = "X-Correlation-ID";
    private readonly RequestDelegate _next;
    private readonly ILogger<CorrelationIdMiddleware> _logger;

    public CorrelationIdMiddleware(RequestDelegate next, ILogger<CorrelationIdMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        string correlationId = context.Request.Headers[HeaderName].FirstOrDefault()
            ?? Guid.NewGuid().ToString("N");

        context.Items[HeaderName] = correlationId;
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[HeaderName] = correlationId;
            return Task.CompletedTask;
        });

        _logger.LogInformation("Correlation {CorrelationId} for {Method} {Path}",
            correlationId, context.Request.Method, context.Request.Path);

        await _next(context);
    }
}
```

The middleware stores the ID in `HttpContext.Items` so later components can read it. `OnStarting` writes the response header before the body is sent.

### Step 3 – Create the order controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace CorrelationApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId)
    {
        string? correlationId = HttpContext.Items[CorrelationIdMiddleware.HeaderName]?.ToString();
        return Ok(new
        {
            orderId,
            customerName = "Northwind Retail",
            status = "Completed",
            total = 32.08m,
            correlationId
        });
    }
}
```

### Step 4 – Replace Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.UseMiddleware<CorrelationIdMiddleware>();
app.MapControllers();

app.Run();
```

Register the middleware before `MapControllers` so every order request receives a correlation ID.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5082
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5082/api/orders/ORD-1001
curl.exe -i -H "X-Correlation-ID: NW-ORDER-1001" http://localhost:5082/api/orders/ORD-1001
```

## 6. Expected Output

The first response includes a generated header similar to:

```text
HTTP/1.1 200 OK
X-Correlation-ID: 3f1c0a8e2b7d4c9a8f1e2d3c4b5a6978

{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08,"correlationId":"3f1c0a8e2b7d4c9a8f1e2d3c4b5a6978"}
```

The generated value changes on every request. The second response must echo the supplied ID:

```text
HTTP/1.1 200 OK
X-Correlation-ID: NW-ORDER-1001

{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08,"correlationId":"NW-ORDER-1001"}
```

## 7. Verification

1. Call the endpoint without a correlation header. Confirm the response contains `X-Correlation-ID` and the same value in the JSON body.
2. Call the endpoint with `X-Correlation-ID: NW-ORDER-1001`. Confirm both the header and JSON contain `NW-ORDER-1001`.
3. Confirm the API console logs the correlation ID.
4. If the response header is missing, the middleware is registered after the response has started or is not registered at all. Place `UseMiddleware<CorrelationIdMiddleware>()` before `MapControllers`.
