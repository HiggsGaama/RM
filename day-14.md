---
layout: default
title: Day 14 - Serilog Structured Single-Line JSON Logging & Correlation
---

[Index](index.md) | [Previous](day-13.md) | [Next](day-15.md)

# Day 14: Serilog Structured Single-Line JSON Logging & Correlation

In modern cloud platforms running on Kubernetes or containerized PaaS, logs are not viewed by developers opening `.txt` files on individual servers. Logs are shipped in real time by daemons (FluentBit, Vector, Logstash) to centralized aggregators (Elasticsearch, OpenSearch, Azure Monitor, Datadog, AWS CloudWatch).

If your services output plain text logs with multi-line stack traces, log shippers break them into fragmented, unsearchable records. Today's drill configures **Serilog** in a .NET 8 Web API to emit **Single-Line Compact JSON**, enriched with ambient **Correlation IDs**, machine names, and structured request properties.

---

## 1. First-Principles Concept Breakdown

### The Fallacy of String Interpolation in Logging
Consider this standard logging call:
```csharp
// ❌ THE ANTI-PATTERN: String Interpolation
_logger.LogInformation($"User {userId} processed subscription {subId} in {ms}ms");
```
- **Why this fails at cloud scale**:
  1. The string is evaluated immediately, creating heap allocations for interpolated strings on every log statement.
  2. The log aggregator receives an opaque, unstructured text blob. You cannot run a query like `WHERE subId = 'sub-prod-01' AND ms > 500` without writing brittle, CPU-intensive Regular Expressions across petabytes of logs.

### Semantic / Structured Logging
With structured logging, you preserve parameter semantics:
```csharp
// ✅ THE ARCHITECTURAL STANDARD: Message Templates
_logger.LogInformation("User {UserId} processed subscription {SubscriptionId} in {DurationMs}ms", userId, subId, ms);
```
- **What happens under the hood**:
  1. The message template string is a static format string.
  2. Serilog extracts `{UserId: 42, SubscriptionId: "sub-prod-01", DurationMs: 142}` as distinct JSON key-value properties.
  3. The log aggregator indexes these fields as first-class typed attributes, enabling microsecond analytical queries and automated anomaly alerting.

### The Single-Line JSON Requirement in Containers
When an exception occurs, default .NET console loggers emit multi-line output:
```text
fail: Microsoft.AspNetCore.Diagnostics.ExceptionHandlerMiddleware[1]
      An unhandled exception has occurred while executing the request.
      System.InvalidOperationException: Database timeout
         at CloudApi.Services.QueryAsync() in Program.cs:line 45
         at CloudApi.Controllers.AuditController.Get() in Audit.cs:line 20
```
- **The Fragmentation Bug**: Container runtimes (containerd/Docker) capture standard output line by line. The log shipper reads the above block as **5 distinct, unrelated log lines**, losing context and severing stack traces from the originating HTTP request.
- **The Compact JSON Solution**: By using `Serilog.Formatting.Compact.CompactJsonFormatter`, the entire log event—including full stack traces and contextual tags—is serialized onto **one single line of JSON**:
```json
{"@t":"2026-11-26T06:25:00.123Z","@m":"An unhandled exception occurred","@l":"Error","@x":"System.InvalidOperationException: Database timeout\n   at CloudApi...","CorrelationId":"7a83d3e8e124","SourceContext":"CloudApi.GlobalExceptionHandler"}
```

### Contextual Enrichment via `LogContext`
Rather than manually logging `correlationId` in every single `LogInformation` call, Serilog provides **`LogContext`**:
Using an ambient `AsyncLocal<T>` store, middleware pushes properties into the context:
```csharp
using (LogContext.PushProperty("CorrelationId", correlationId))
{
    await _next(context); // Every log statement inside this call automatically includes CorrelationId!
}
```

---

## 2. Hands-On Lab: Configuring Production Serilog Compact JSON

We will build an executable .NET 8 Web API that replaces default console logging with Serilog emitting compact single-line JSON enriched with Correlation IDs.

### Step 1: Scaffold Project & Add Serilog Packages
```bash
dotnet new webapi -controllers -n Day14_SerilogStructuredLogging
cd Day14_SerilogStructuredLogging
dotnet add package Serilog.AspNetCore --version 8.0.0
dotnet add package Serilog.Formatting.Compact --version 3.0.0
dotnet add package Serilog.Sinks.Console --version 5.0.1
```

### Step 2: Implement Correlation Middleware with `LogContext`
Create `EnrichmentMiddleware.cs`:

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Serilog.Context;

namespace Day14_SerilogStructuredLogging;

public class EnrichmentMiddleware
{
    private readonly RequestDelegate _next;

    public EnrichmentMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Extract or mint correlation ID
        string correlationId = context.Request.Headers.TryGetValue("X-Correlation-ID", out var incoming)
            ? incoming.ToString()
            : Guid.NewGuid().ToString("N");

        context.TraceIdentifier = correlationId;

        // Safely append to response headers
        context.Response.OnStarting(() =>
        {
            context.Response.Headers["X-Correlation-ID"] = correlationId;
            return Task.CompletedTask;
        });

        long startTimestamp = Stopwatch.GetTimestamp();

        // PUSH PROPERTIES TO AMBIENT LOGCONTEXT:
        // Every log emitted within this request scope will automatically inherit these properties!
        using (LogContext.PushProperty("CorrelationId", correlationId))
        using (LogContext.PushProperty("ClientIp", context.Connection.RemoteIpAddress?.ToString() ?? "unknown"))
        using (LogContext.PushProperty("UserAgent", context.Request.Headers.UserAgent.ToString()))
        {
            await _next(context);

            TimeSpan duration = Stopwatch.GetElapsedTime(startTimestamp);
            Serilog.Log.Information(
                "Handled HTTP {HttpMethod} {RequestPath} with status {HttpStatusCode} in {ElapsedDurationMs:F2}ms",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                duration.TotalMilliseconds);
        }
    }
}
```

### Step 3: Implement Demo Controller `AuditOperationsController.cs`
Create `AuditOperationsController.cs`:

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;

namespace Day14_SerilogStructuredLogging;

[ApiController]
[Route("api/v1/[controller]")]
public class AuditOperationsController : ControllerBase
{
    private readonly ILogger<AuditOperationsController> _logger;

    public AuditOperationsController(ILogger<AuditOperationsController> logger)
    {
        _logger = logger;
    }

    [HttpPost("trigger-scan")]
    public IActionResult TriggerScan([FromBody] ScanRequest request)
    {
        // Notice: We do NOT need to pass CorrelationId manually! It is automatically enriched from LogContext!
        _logger.LogInformation("Processing compliance audit scan for tenant {TenantId} across {CloudCount} subscriptions", 
            request.TenantId, request.SubscriptionCount);

        if (request.SubscriptionCount > 500)
        {
            _logger.LogWarning("Tenant {TenantId} requested high-volume scan ({Count} subscriptions). Quota threshold nearing.", 
                request.TenantId, request.SubscriptionCount);
        }

        return Ok(new
        {
            Status = "Queued",
            ScanId = Guid.NewGuid(),
            EstimatedCompletionUtc = DateTime.UtcNow.AddMinutes(5)
        });
    }
}

public record ScanRequest(string TenantId, int SubscriptionCount);
```

### Step 4: Configure `Program.cs` with Serilog Bootstrap
Replace `Program.cs` with the production Serilog setup:

```csharp
using System;
using Day14_SerilogStructuredLogging;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Serilog;
using Serilog.Events;
using Serilog.Formatting.Compact;

// 1. Configure Early Bootstrap Logger (Catches startup crashes!)
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .WriteTo.Console(new CompactJsonFormatter())
    .CreateBootstrapLogger();

try
{
    Log.Information("Starting Cloud Platform API Host bootstrap...");

    var builder = WebApplication.CreateBuilder(args);

    // 2. Replace default logging provider with Serilog
    builder.Host.UseSerilog((context, services, configuration) => configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .Enrich.WithProperty("Application", "CloudAuditPlatform")
        .Enrich.WithProperty("Environment", context.HostingEnvironment.EnvironmentName)
        .WriteTo.Console(new CompactJsonFormatter())); // Emit single-line compact JSON!

    builder.Services.AddControllers();
    builder.Services.AddEndpointsApiExplorer();

    var app = builder.Build();

    // 3. Register Enrichment Middleware early
    app.UseMiddleware<EnrichmentMiddleware>();

    app.UseRouting();
    app.UseAuthorization();
    app.MapControllers();

    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Host terminated unexpectedly during startup.");
}
finally
{
    Log.Information("Shutting down host and flushing logs...");
    Log.CloseAndFlush();
}
```

### Step 5: Test and Inspect JSON Log Output
Run the application:

```bash
dotnet run
```

Send a test request via `curl`:

```bash
curl -i -k -X POST "https://localhost:7001/api/v1/auditoperations/trigger-scan" \
  -H "Content-Type: application/json" \
  -H "X-Correlation-ID: audit-trace-uuid-8899" \
  -d '{"tenantId":"corp-enterprise-us","subscriptionCount":750}'
```

### Expected Single-Line JSON Log Output (Terminal stdout)
Every log line emitted to `stdout` is a clean, single-line JSON document perfectly structured for ingestion:

```json
{"@t":"2026-11-26T06:26:12.451Z","@m":"Processing compliance audit scan for tenant corp-enterprise-us across 750 subscriptions","@i":"a7d8e20f","TenantId":"corp-enterprise-us","SubscriptionCount":750,"CorrelationId":"audit-trace-uuid-8899","ClientIp":"::1","UserAgent":"curl/8.4.0","Application":"CloudAuditPlatform","Environment":"Development","SourceContext":"Day14_SerilogStructuredLogging.AuditOperationsController"}
{"@t":"2026-11-26T06:26:12.455Z","@m":"Tenant corp-enterprise-us requested high-volume scan (750 subscriptions). Quota threshold nearing.","@i":"b8e9f31a","@l":"Warning","TenantId":"corp-enterprise-us","Count":750,"CorrelationId":"audit-trace-uuid-8899","ClientIp":"::1","UserAgent":"curl/8.4.0","Application":"CloudAuditPlatform","Environment":"Development","SourceContext":"Day14_SerilogStructuredLogging.AuditOperationsController"}
{"@t":"2026-11-26T06:26:12.460Z","@m":"Handled HTTP POST /api/v1/auditoperations/trigger-scan with status 200 in 11.24ms","@i":"c9f0a42b","HttpMethod":"POST","RequestPath":"/api/v1/auditoperations/trigger-scan","HttpStatusCode":200,"ElapsedDurationMs":11.24,"CorrelationId":"audit-trace-uuid-8899","ClientIp":"::1","UserAgent":"curl/8.4.0","Application":"CloudAuditPlatform","Environment":"Development"}
```

Notice how `CorrelationId: "audit-trace-uuid-8899"` was automatically enriched on all controller logs without the controller ever touching the header or correlation parameter!

---

## 3. Verification Checklist
- [ ] Understand why string interpolation in logging destroys searchability and generates GC heap allocations.
- [ ] Configure `Serilog.Formatting.Compact.CompactJsonFormatter` to prevent multi-line stack trace fragmentation.
- [ ] Use `LogContext.PushProperty` inside middleware to enrich all scoped logs with `CorrelationId`.
- [ ] Verify that container stdout prints single-line JSON records containing `@t`, `@m`, and custom properties.

---

[Index](index.md) | [Previous](day-13.md) | [Next](day-15.md)
