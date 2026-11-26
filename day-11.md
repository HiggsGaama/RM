---
layout: default
title: Day 11 - Correlation ID Middleware & Request Latency Logging
---

[Index](index.md) | [Previous](day-10.md) | [Next](day-12.md)

# Day 11: Correlation ID Middleware & Request Latency Logging

In modern cloud platforms, a single user transaction traverses dozens of microservices, gateways, asynchronous queues, and database engines. When a customer reports an intermittent HTTP 500 error or latency spike, troubleshooting without a universal **Correlation ID** is impossible.

Today's drill implements a production-grade ASP.NET Core middleware component that extracts or mints an `X-Correlation-ID` header, injects it into both the incoming request and outgoing response, attaches it to the ambient logging scope, and calculates zero-allocation request latency.

---

## 1. First-Principles Concept Breakdown

### The ASP.NET Core Middleware Pipeline (The Onion Model)
ASP.NET Core requests pass through a sequence of delegates (`RequestDelegate`):
```csharp
public delegate Task RequestDelegate(HttpContext context);
```
- Each middleware component has two execution phases: **Inbound** (before calling `await _next(context)`) and **Outbound** (after `await _next(context)` returns).
- **The Short-Circuit**: If a middleware writes directly to the response and declines to call `_next(context)`, the remaining pipeline is bypassed (e.g., authentication failure or rate limiting).

```
Incoming Request
      │
      ▼
┌───────────────────────────────┐
│ CorrelationIdMiddleware       │ Phase 1: Read/mint X-Correlation-ID
└─────────────┬─────────────────┘
              ▼
┌───────────────────────────────┐
│ Routing & Controller          │ Executes business logic
└─────────────┬─────────────────┘
              ▼
┌───────────────────────────────┐
│ CorrelationIdMiddleware       │ Phase 2: Compute latency & log metrics
└───────────────────────────────┘
      │
      ▼
Outgoing Response (With X-Correlation-ID header attached!)
```

### The Header Race Condition: `HttpResponse.OnStarting`
A classic junior developer pitfall is writing response headers *after* `_next(context)` completes:
```csharp
// ❌ FATAL RUNTIME CRASH:
await _next(context);
context.Response.Headers["X-Correlation-ID"] = correlationId; // THROWS EXCEPTION!
```
When downstream controller actions or view formatters flush their first bytes to the network socket, the HTTP response headers are frozen and sent over the wire. Modifying `Headers` after writing has started triggers:
```text
System.InvalidOperationException: Headers are read-only, response has already started.
```
To attach headers safely, middleware must hook into the **`context.Response.OnStarting`** callback during Phase 1.

### Zero-Allocation Timing in .NET 8
In legacy .NET, timing code often called `Stopwatch.StartNew()`, which allocates a `Stopwatch` class instance on the Gen 0 heap.
Under 20,000 req/sec, allocating a `Stopwatch` per request generates unnecessary GC pressure. In .NET 8, architects utilize the static zero-allocation API:
```csharp
long startTimestamp = Stopwatch.GetTimestamp();
// ... execute pipeline ...
TimeSpan elapsed = Stopwatch.GetElapsedTime(startTimestamp); // ZERO HEAP ALLOCATION!
```

---

## 2. Hands-On Lab: Custom Correlation ID Middleware

We will build an executable .NET 8 Web API with custom `CorrelationIdMiddleware` that:
1. Adopts upstream `X-Correlation-ID` or generates a new GUID.
2. Attaches the header to `HttpContext.Response` via `OnStarting`.
3. Binds the ID to `HttpContext.TraceIdentifier`.
4. Measures request duration using `Stopwatch.GetElapsedTime()` and logs latency.

### Step 1: Scaffold Project
```bash
dotnet new webapi -controllers -n Day11_CorrelationMiddleware
cd Day11_CorrelationMiddleware
```

### Step 2: Implement `CorrelationIdMiddleware.cs`
Create a new file named `CorrelationIdMiddleware.cs`:

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;

namespace Day11_CorrelationMiddleware;

public class CorrelationIdMiddleware
{
    public const string CorrelationHeaderKey = "X-Correlation-ID";
    private readonly RequestDelegate _next;
    private readonly ILogger<CorrelationIdMiddleware> _logger;

    public CorrelationIdMiddleware(RequestDelegate next, ILogger<CorrelationIdMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // 1. Extract existing header or generate a new unique correlation ID
        string correlationId;
        if (context.Request.Headers.TryGetValue(CorrelationHeaderKey, out var incoming) && 
            !string.IsNullOrWhiteSpace(incoming))
        {
            correlationId = incoming.ToString();
        }
        else
        {
            correlationId = Guid.NewGuid().ToString("N"); // Clean 32-char hex
        }

        // 2. Set ASP.NET Core internal TraceIdentifier
        context.TraceIdentifier = correlationId;

        // 3. Register callback to safely append header BEFORE response body begins flushing
        context.Response.OnStarting(() =>
        {
            if (!context.Response.Headers.ContainsKey(CorrelationHeaderKey))
            {
                context.Response.Headers.Append(CorrelationHeaderKey, correlationId);
            }
            return Task.CompletedTask;
        });

        // 4. Capture high-resolution timestamp (Zero-Allocation)
        long startTimestamp = Stopwatch.GetTimestamp();

        try
        {
            // 5. Invoke downstream middleware pipeline
            await _next(context);
        }
        finally
        {
            // 6. Calculate elapsed duration
            TimeSpan duration = Stopwatch.GetElapsedTime(startTimestamp);

            _logger.LogInformation(
                "HTTP {Method} {Path} responded {StatusCode} in {ElapsedMs:F2}ms [CorrelationId: {CorrelationId}]",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                duration.TotalMilliseconds,
                correlationId);
        }
    }
}

// Clean extension method for pipeline registration
public static class CorrelationIdMiddlewareExtensions
{
    public static IApplicationBuilder UseCorrelationId(this IApplicationBuilder app)
    {
        return app.UseMiddleware<CorrelationIdMiddleware>();
    }
}
```

### Step 3: Implement Test Controller `TelemetryController.cs`
Create `TelemetryController.cs`:

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace Day11_CorrelationMiddleware;

[ApiController]
[Route("api/v1/[controller]")]
public class TelemetryController : ControllerBase
{
    [HttpGet("ping")]
    public async Task<IActionResult> Ping()
    {
        // Simulate minor processing delay
        await Task.Delay(35);

        return Ok(new
        {
            Status = "Healthy",
            ServerUtc = DateTime.UtcNow,
            CorrelationId = HttpContext.TraceIdentifier
        });
    }
}
```

### Step 4: Configure `Program.cs`
Update `Program.cs` to register the middleware:

```csharp
using Day11_CorrelationMiddleware;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();

var app = builder.Build();

// CRITICAL: Register CorrelationIdMiddleware FIRST in the pipeline
app.UseCorrelationId();

app.UseRouting();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Step 5: Test and Verify with `curl`
Run the application:

```bash
dotnet run
```

In a separate terminal, execute test requests:

#### Test 1: Request WITHOUT Correlation ID (Middleware must mint a new one)
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/telemetry/ping"
```

**Expected Response Headers & Body**:
```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-Correlation-ID: 7a83d3e8e12443a7b51e04130f4cf58a

{"status":"Healthy","serverUtc":"2026-11-26T06:12:00Z","correlationId":"7a83d3e8e12443a7b51e04130f4cf58a"}
```

#### Test 2: Request WITH Upstream Correlation ID (Middleware must preserve it)
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/telemetry/ping" \
  -H "X-Correlation-ID: my-custom-gateway-trace-999"
```

**Expected Response Headers & Body**:
```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-Correlation-ID: my-custom-gateway-trace-999

{"status":"Healthy","serverUtc":"2026-11-26T06:12:05Z","correlationId":"my-custom-gateway-trace-999"}
```

**Terminal Server Logs**:
```text
info: Day11_CorrelationMiddleware.CorrelationIdMiddleware[0]
      HTTP GET /api/v1/telemetry/ping responded 200 in 37.42ms [CorrelationId: my-custom-gateway-trace-999]
```

---

## 3. Verification Checklist
- [ ] Understand the bidirectional Onion execution model of ASP.NET Core middleware.
- [ ] Use `context.Response.OnStarting` to avoid `InvalidOperationException` header crashes.
- [ ] Implement zero-allocation timing using `Stopwatch.GetTimestamp()` and `Stopwatch.GetElapsedTime()`.
- [ ] Verify that existing upstream `X-Correlation-ID` headers are honored while absent ones are minted.

---

[Index](index.md) | [Previous](day-10.md) | [Next](day-12.md)
