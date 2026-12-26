# Lab 05 – Understanding Singleton, Scoped and Transient Lifetimes

## 1. Context

After a service is registered, ASP.NET Core must decide how long that instance lives. The three built-in lifetimes are **singleton**, **scoped**, and **transient**.

- **Singleton**: one instance for the whole application. Use it for thread-safe caches, clocks, or configuration wrappers. Do not store per-request data in a singleton.
- **Scoped**: one instance per HTTP request. Use it for request-specific work such as a unit of work or an order lookup that depends on the current request.
- **Transient**: a new instance every time the container resolves the service. Use it for lightweight, stateless helpers.

A common defect is injecting a scoped service into a singleton. The scoped instance then lives too long and can leak request data across users. ASP.NET Core throws an error for that captive dependency in development.

In this lab each lifetime service returns a new GUID when it is created. The `/api/lifetimes` endpoint resolves every service twice in one request, then you call the endpoint a second time. The IDs show which instances were reused.

## 2. Goal

Create a .NET 10 Web API named `LifetimeApi`.

When the API is running, `GET http://localhost:5084/api/lifetimes` must show:

- The singleton ID stays the same within one request and across two requests.
- The scoped ID stays the same within one request and changes on the next request.
- The transient ID changes every time the service is resolved.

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
mkdir C:\LearnPath\Module02\Lab05
cd C:\LearnPath\Module02\Lab05
dotnet new webapi -n LifetimeApi -f net10.0 --use-controllers
cd LifetimeApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\LifetimeApi.http
```

### Step 2 – Create the lifetime services

Create `Services\LifetimeServices.cs`:

```csharp
namespace LifetimeApi.Services;

public interface ISingletonStamp
{
    Guid Id { get; }
}

public interface IScopedStamp
{
    Guid Id { get; }
}

public interface ITransientStamp
{
    Guid Id { get; }
}

public sealed class SingletonStamp : ISingletonStamp
{
    public Guid Id { get; } = Guid.NewGuid();
}

public sealed class ScopedStamp : IScopedStamp
{
    public Guid Id { get; } = Guid.NewGuid();
}

public sealed class TransientStamp : ITransientStamp
{
    public Guid Id { get; } = Guid.NewGuid();
}
```

Each service captures a GUID in its constructor. A new instance means a new GUID.

### Step 3 – Create the controller

Create `Controllers\LifetimesController.cs`:

```csharp
using LifetimeApi.Services;
using Microsoft.AspNetCore.Mvc;

namespace LifetimeApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class LifetimesController : ControllerBase
{
    private readonly ISingletonStamp _singletonFirst;
    private readonly ISingletonStamp _singletonSecond;
    private readonly IScopedStamp _scopedFirst;
    private readonly IScopedStamp _scopedSecond;
    private readonly ITransientStamp _transientFirst;
    private readonly ITransientStamp _transientSecond;

    public LifetimesController(
        ISingletonStamp singletonFirst,
        ISingletonStamp singletonSecond,
        IScopedStamp scopedFirst,
        IScopedStamp scopedSecond,
        ITransientStamp transientFirst,
        ITransientStamp transientSecond)
    {
        _singletonFirst = singletonFirst;
        _singletonSecond = singletonSecond;
        _scopedFirst = scopedFirst;
        _scopedSecond = scopedSecond;
        _transientFirst = transientFirst;
        _transientSecond = transientSecond;
    }

    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new
        {
            singleton = new { first = _singletonFirst.Id, second = _singletonSecond.Id },
            scoped = new { first = _scopedFirst.Id, second = _scopedSecond.Id },
            transient = new { first = _transientFirst.Id, second = _transientSecond.Id }
        });
    }
}
```

The controller asks for each service twice. That shows whether the container reused an instance during one request.

### Step 4 – Register the lifetimes in Program.cs

```csharp
using LifetimeApi.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<ISingletonStamp, SingletonStamp>();
builder.Services.AddScoped<IScopedStamp, ScopedStamp>();
builder.Services.AddTransient<ITransientStamp, TransientStamp>();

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
dotnet run --urls http://localhost:5084
```

In a second terminal, call the endpoint twice:

```powershell
curl.exe http://localhost:5084/api/lifetimes
curl.exe http://localhost:5084/api/lifetimes
```

## 6. Expected Output

The GUIDs change on every run. The pattern must match this sample:

First request:

```json
{
  "singleton": {
    "first": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "second": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
  },
  "scoped": {
    "first": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
    "second": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb"
  },
  "transient": {
    "first": "cccccccc-cccc-cccc-cccc-cccccccccccc",
    "second": "dddddddd-dddd-dddd-dddd-dddddddddddd"
  }
}
```

Second request:

```json
{
  "singleton": {
    "first": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
    "second": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
  },
  "scoped": {
    "first": "eeeeeeee-eeee-eeee-eeee-eeeeeeeeeeee",
    "second": "eeeeeeee-eeee-eeee-eeee-eeeeeeeeeeee"
  },
  "transient": {
    "first": "ffffffff-ffff-ffff-ffff-ffffffffffff",
    "second": "11111111-1111-1111-1111-111111111111"
  }
}
```

## 7. Verification

1. Call `/api/lifetimes` twice.
2. Confirm singleton `first` equals singleton `second` in both responses, and the singleton ID is unchanged across requests.
3. Confirm scoped `first` equals scoped `second` in each response, and the scoped ID changes between requests.
4. Confirm transient `first` differs from transient `second` in every response.
5. If scoped IDs stay the same across requests, the scoped service was registered as a singleton. Correct the registration and rebuild.
