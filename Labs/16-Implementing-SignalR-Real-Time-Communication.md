# Lab 16 – Implementing SignalR Real-Time Communication

## 1. Context

A store dashboard should not poll every second to learn that `ORD-1001` changed from `Received` to `Packed`. **SignalR** keeps a connection open and pushes messages to connected clients.

A SignalR **hub** is the server endpoint. Clients connect to a hub URL such as `/hubs/orders`. The server can send a message to all clients with:

```csharp
await Clients.All.SendAsync("OrderUpdated", order);
```

The client registers a handler for `OrderUpdated` before it starts the connection.

SignalR can fall back across transports, but the programming model stays the same: connect, invoke hub methods, and handle server events. This lab uses a C# console client so the module stays in C#.

In this lab the API accepts a status update over HTTP, then the hub broadcasts the new order status to the connected console client.

## 2. Goal

Create two .NET 10 projects:

- `OrderHubApi`, the SignalR server on port `5095`
- `OrderHubClient`, a console client that prints live order updates

When both are running, `POST /api/orders/ORD-1001/status` with status `Packed` must cause the client to print the update.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

The version must start with `10.`. This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the API project

```powershell
mkdir C:\LearnPath\Module02\Lab16
cd C:\LearnPath\Module02\Lab16
dotnet new webapi -n OrderHubApi -f net10.0 --use-controllers
cd OrderHubApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderHubApi.http
```

SignalR server support is included in the ASP.NET Core shared framework. No extra server package is required.

### Step 2 – Create the hub and models

Create `Models\OrderModels.cs`:

```csharp
namespace OrderHubApi.Models;

public sealed record OrderResponse(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);

public sealed record UpdateStatusRequest(string Status);
```

Create `Hubs\OrderHub.cs`:

```csharp
using Microsoft.AspNetCore.SignalR;

namespace OrderHubApi.Hubs;

public sealed class OrderHub : Hub
{
    public override async Task OnConnectedAsync()
    {
        await Clients.Caller.SendAsync("Connected", Context.ConnectionId);
        await base.OnConnectedAsync();
    }
}
```

### Step 3 – Create the controller

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.SignalR;
using OrderHubApi.Hubs;
using OrderHubApi.Models;

namespace OrderHubApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, OrderResponse> Orders = new(StringComparer.OrdinalIgnoreCase)
    {
        ["ORD-1001"] = new("ORD-1001", "Northwind Retail", "Received", 32.08m)
    };

    private readonly IHubContext<OrderHub> _hubContext;

    public OrdersController(IHubContext<OrderHub> hubContext)
    {
        _hubContext = hubContext;
    }

    [HttpGet("{orderId}")]
    public ActionResult<OrderResponse> GetById(string orderId)
    {
        return Orders.TryGetValue(orderId, out OrderResponse? order)
            ? Ok(order)
            : NotFound(new { message = $"Order {orderId} was not found." });
    }

    [HttpPost("{orderId}/status")]
    public async Task<ActionResult<OrderResponse>> UpdateStatus(string orderId, UpdateStatusRequest request)
    {
        if (!Orders.TryGetValue(orderId, out OrderResponse? current))
        {
            return NotFound(new { message = $"Order {orderId} was not found." });
        }

        OrderResponse updated = current with { Status = request.Status };
        Orders[orderId] = updated;
        await _hubContext.Clients.All.SendAsync("OrderUpdated", updated);
        return Ok(updated);
    }
}
```

`IHubContext<OrderHub>` lets a controller publish hub messages without inheriting from `Hub`.

### Step 4 – Replace the API Program.cs

```csharp
using OrderHubApi.Hubs;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSignalR();

var app = builder.Build();

app.MapControllers();
app.MapHub<OrderHub>("/hubs/orders");
app.Run();
```

### Step 5 – Create the C# client

From `C:\LearnPath\Module02\Lab16`:

```powershell
dotnet new console -n OrderHubClient -f net10.0
cd OrderHubClient
dotnet add package Microsoft.AspNetCore.SignalR.Client --version 10.0.16
```

Replace `Program.cs` with:

```csharp
using Microsoft.AspNetCore.SignalR.Client;

HubConnection connection = new HubConnectionBuilder()
    .WithUrl("http://localhost:5095/hubs/orders")
    .WithAutomaticReconnect()
    .Build();

connection.On<string>("Connected", connectionId =>
{
    Console.WriteLine($"Connected to order hub as {connectionId}");
});

connection.On<OrderUpdate>("OrderUpdated", order =>
{
    Console.WriteLine($"Order {order.OrderId} is now {order.Status} for {order.CustomerName}. Total {order.Total}.");
});

await connection.StartAsync();
Console.WriteLine("Waiting for order updates. Press Enter to exit.");
Console.ReadLine();
await connection.DisposeAsync();

internal sealed record OrderUpdate(
    string OrderId,
    string CustomerName,
    string Status,
    decimal Total);
```

### Step 6 – Build both projects

```powershell
cd C:\LearnPath\Module02\Lab16\OrderHubApi
dotnet build
cd C:\LearnPath\Module02\Lab16\OrderHubClient
dotnet build
```

## 5. Execution

Start the API:

```powershell
cd C:\LearnPath\Module02\Lab16\OrderHubApi
dotnet run --urls http://localhost:5095
```

Start the client in a second terminal:

```powershell
cd C:\LearnPath\Module02\Lab16\OrderHubClient
dotnet run
```

In a third terminal, publish a status change:

Windows PowerShell can strip quotes from JSON passed directly to `curl.exe`. Save the request body to a file, then post that file:

```powershell
@'
{"status":"Packed"}
'@ | Set-Content -Encoding ascii .\update-status.json
curl.exe -i -X POST http://localhost:5095/api/orders/ORD-1001/status -H "Content-Type: application/json" --data-binary "@update-status.json"
```

## 6. Expected Output

The client prints a connection line and a waiting line. Those two lines can appear in either order:

```text
Connected to order hub as abc123
Waiting for order updates. Press Enter to exit.
```

After the POST, the client prints:

```text
Order ORD-1001 is now Packed for Northwind Retail. Total 32.08.
```

The POST returns HTTP 200 and:

```json
{"orderId":"ORD-1001","customerName":"Northwind Retail","status":"Packed","total":32.08}
```

## 7. Verification

1. Confirm the client prints a connection ID after start.
2. Confirm the POST returns 200 and status `Packed`.
3. Confirm the client prints the `OrderUpdated` message without polling.
4. POST status `Shipped` and confirm the client prints the second update.
5. Stop the client with Enter, then stop the API.
