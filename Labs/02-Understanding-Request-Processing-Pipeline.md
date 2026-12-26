# Lab 02 – Understanding ASP.NET Core Request Processing Pipeline

## 1. Context

When a store system calls `GET /api/orders/ORD-1001`, the request does not jump straight into the controller. It travels through the **request processing pipeline**. Each component in that pipeline can inspect the request, change the response, or stop further processing.

The pipeline is a chain of **middleware**. Middleware is code that runs for every request. Typical components include exception handling, HTTPS redirection, routing, authentication, authorization, and endpoint execution.

Order matters. Authentication must run before authorization. Routing must identify the endpoint before the endpoint executes. If a middleware component does not call the next component, later components never run. That is called **short-circuiting**.

In `Program.cs`, `app.Use...` adds middleware. `app.MapControllers` adds endpoint execution. After `app.Run()`, Kestrel passes each request into that chain.

In this lab you will add two simple middleware components that write pipeline markers into the response headers. You will then call the order endpoint and read those headers to see that the request passed through the pipeline before the controller ran.

## 2. Goal

Create a .NET 10 Web API named `PipelineApi`.

When the API is running:

- `GET http://localhost:5081/api/orders/ORD-1001` returns HTTP 200 and the order JSON.
- The response includes header `X-Pipeline-Request: entered`.
- The response includes header `X-Pipeline-Response: completed`.
- The console log shows the request entering the first middleware, reaching the endpoint, and leaving through the second middleware.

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
mkdir C:\LearnPath\Module02\Lab02
cd C:\LearnPath\Module02\Lab02
dotnet new webapi -n PipelineApi -f net10.0 --use-controllers
cd PipelineApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\PipelineApi.http
```

### Step 2 – Create the order endpoint

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace PipelineApi.Controllers;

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
    public IActionResult GetById(string orderId)
    {
        _logger.LogInformation("Endpoint executing for {OrderId}", orderId);
        return Ok(new
        {
            orderId,
            customerName = "Northwind Retail",
            status = "Completed",
            total = 32.08m
        });
    }
}
```

### Step 3 – Replace Program.cs with an explicit pipeline

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

app.Use(async (context, next) =>
{
    app.Logger.LogInformation("Pipeline: request entered {Path}", context.Request.Path);
    context.Response.OnStarting(() =>
    {
        context.Response.Headers["X-Pipeline-Request"] = "entered";
        context.Response.Headers["X-Pipeline-Response"] = "completed";
        return Task.CompletedTask;
    });
    await next();
    app.Logger.LogInformation("Pipeline: response leaving with status {StatusCode}", context.Response.StatusCode);
});

app.Use(async (context, next) =>
{
    app.Logger.LogInformation("Pipeline: routing and endpoint middleware are next");
    await next();
});

app.MapControllers();

app.Run();
```

The first middleware runs on the way in, calls `next()`, then runs again on the way out. Response headers must be added before the body is written. `OnStarting` registers that work so both pipeline headers are present when Kestrel sends the response.

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

Start the API:

```powershell
dotnet run --urls http://localhost:5081
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5081/api/orders/ORD-1001
```

Watch the first terminal for the pipeline log lines. Stop the API with `Ctrl+C`.

## 6. Expected Output

The HTTP response includes:

```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-Pipeline-Request: entered
X-Pipeline-Response: completed

{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Completed","total":32.08}
```

The API console includes lines similar to:

```text
Pipeline: request entered /api/orders/ORD-1001
Pipeline: routing and endpoint middleware are next
Endpoint executing for ORD-1001
Pipeline: response leaving with status 200
```

## 7. Verification

1. Confirm HTTP 200 and total `32.08`.
2. Confirm both pipeline headers are present.
3. Confirm the console shows the request entering before the endpoint log, and the response leaving after the endpoint log.
4. Move `app.MapControllers()` above the first `app.Use` block, rebuild, and run again. The pipeline logs change because middleware order changed. Restore the original order before you finish.
