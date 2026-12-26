# Lab 17 – Implementing Health Checks

## 1. Context

A load balancer or orchestrator needs a cheap way to ask whether the order API can take traffic. **Health checks** answer that question with endpoints such as `/health`.

ASP.NET Core health checks can report:

- **Liveness**: the process is running.
- **Readiness**: the process can serve requests, including dependencies.

`AddHealthChecks()` registers the health check service. `MapHealthChecks("/health")` exposes the endpoint. You can add custom checks for a dependency such as the in-memory order store used by Northwind Retail.

A healthy process returns HTTP 200 and a status such as `Healthy`. An unhealthy check returns HTTP 503.

This lab adds a liveness endpoint, a readiness endpoint, and a custom check that fails when the order store is marked unavailable.

## 2. Goal

Create a .NET 10 Web API named `OrderHealthApi`.

When the API is running:

- `GET /health/live` returns 200 and `Healthy`.
- `GET /health/ready` returns 200 while the order store is available.
- After `POST /api/admin/store/unavailable`, `GET /health/ready` returns 503.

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
mkdir C:\LearnPath\Module02\Lab17
cd C:\LearnPath\Module02\Lab17
dotnet new webapi -n OrderHealthApi -f net10.0 --use-controllers
cd OrderHealthApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderHealthApi.http
```

Health check services are included in the ASP.NET Core shared framework.

### Step 2 – Create the order store and health check

Create `Services\OrderStore.cs`:

```csharp
namespace OrderHealthApi.Services;

public sealed class OrderStore
{
    public bool IsAvailable { get; private set; } = true;

    public void MarkUnavailable()
    {
        IsAvailable = false;
    }

    public void MarkAvailable()
    {
        IsAvailable = true;
    }
}
```

Create `Health\OrderStoreHealthCheck.cs`:

```csharp
using Microsoft.Extensions.Diagnostics.HealthChecks;
using OrderHealthApi.Services;

namespace OrderHealthApi.Health;

public sealed class OrderStoreHealthCheck : IHealthCheck
{
    private readonly OrderStore _orderStore;

    public OrderStoreHealthCheck(OrderStore orderStore)
    {
        _orderStore = orderStore;
    }

    public Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult(_orderStore.IsAvailable
            ? HealthCheckResult.Healthy("Order store is available.")
            : HealthCheckResult.Unhealthy("Order store is unavailable."));
    }
}
```

### Step 3 – Create a small admin controller

Create `Controllers\AdminController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderHealthApi.Services;

namespace OrderHealthApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class AdminController : ControllerBase
{
    private readonly OrderStore _orderStore;

    public AdminController(OrderStore orderStore)
    {
        _orderStore = orderStore;
    }

    [HttpPost("store/unavailable")]
    public IActionResult MarkUnavailable()
    {
        _orderStore.MarkUnavailable();
        return Ok(new { available = false });
    }

    [HttpPost("store/available")]
    public IActionResult MarkAvailable()
    {
        _orderStore.MarkAvailable();
        return Ok(new { available = true });
    }
}
```

The admin endpoints exist only so you can flip readiness during the lab.

### Step 4 – Replace Program.cs

```csharp
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using OrderHealthApi.Health;
using OrderHealthApi.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddHealthChecks()
    .AddCheck<OrderStoreHealthCheck>("order-store", tags: ["ready"]);

var app = builder.Build();

app.MapControllers();
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false
});
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});

app.Run();
```

`Predicate = _ => false` makes `/health/live` succeed when the process is running, without executing dependency checks. `/health/ready` runs the `order-store` check.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5096
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5096/health/live
curl.exe -i http://localhost:5096/health/ready
curl.exe -i -X POST http://localhost:5096/api/admin/store/unavailable
curl.exe -i http://localhost:5096/health/ready
curl.exe -i http://localhost:5096/health/live
curl.exe -i -X POST http://localhost:5096/api/admin/store/available
curl.exe -i http://localhost:5096/health/ready
```

## 6. Expected Output

`/health/live` and the first `/health/ready` return HTTP 200 with body `Healthy`.

After the store is marked unavailable, `/health/ready` returns HTTP 503 with body `Unhealthy`. `/health/live` still returns HTTP 200.

After the store is marked available again, `/health/ready` returns HTTP 200.

## 7. Verification

1. Confirm `/health/live` returns 200 and `Healthy`.
2. Confirm `/health/ready` returns 200 before the store is marked unavailable.
3. Confirm `/health/ready` returns 503 after `POST /api/admin/store/unavailable`.
4. Confirm `/health/live` still returns 200 while readiness is failing.
5. Restore availability and confirm `/health/ready` returns 200 again.
