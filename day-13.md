---
layout: default
title: Day 13 - Global IExceptionHandler & API Key Authentication Filter
---

[Index](index.md) | [Previous](day-12.md) | [Next](day-14.md)

# Day 13: Global IExceptionHandler & API Key Authentication Filter

In cloud platform engineering, two cross-cutting concerns must be bulletproof across all microservice endpoints: **centralized exception handling** and **non-interactive service-to-service authentication**.

Today's drill implements a production-grade .NET 8 Web API incorporating:
1. A global **`IExceptionHandler`** converting unhandled exceptions and domain errors into RFC 7807 Problem Details responses.
2. A declarative **API Key Authentication Filter** using constant-time cryptographic verification to secure private endpoints against timing side-channel attacks.

---

## 1. First-Principles Concept Breakdown

### Exception Flow in the ASP.NET Core Pipeline
When an exception is thrown inside a controller action or database call:
1. The call stack unwinds up through the middleware pipeline.
2. If `app.UseExceptionHandler()` is registered, it intercepts the exception before it terminates the Kestrel socket.
3. The exception is routed to registered **`IExceptionHandler`** implementations in the DI container.
4. The handler evaluates the exception type, logs diagnostic information, constructs a `ProblemDetails` payload, writes the HTTP response stream, and returns `ValueTask.FromResult(true)` to mark the exception as handled.

```
Controller Action (Throws DomainNotFoundException)
       │
       ▼ (Unwinds stack)
┌──────────────────────────────────────────────┐
│ UseExceptionHandler() Middleware             │
└──────────────────────┬───────────────────────┘
                       ▼
┌──────────────────────────────────────────────┐
│ GlobalExceptionHandler : IExceptionHandler   │
│ 1. Matches DomainNotFoundException -> 404     │
│ 2. Attaches CorrelationId                    │
│ 3. Writes RFC 7807 ProblemDetails to stream  │
│ 4. Returns true (Handled!)                   │
└──────────────────────────────────────────────┘
```

### The Timing Attack Threat: Constant-Time Comparison
When validating pre-shared API keys (e.g. `X-API-KEY: SEC-9988-ENTERPRISE-TOKEN`):
- **The Insecure Comparison**: Using standard `if (apiKey == expectedKey)` or `string.Equals()` executes an early-exit comparison: it checks characters one by one and halts on the first mismatching character.
- **The Attack (Timing Side-Channel)**: An attacker sends millions of requests measuring response latency with sub-microsecond precision. If character 1 matches, the check takes ~5 nanoseconds longer than if character 1 mismatches. By measuring latency deltas, the attacker can systematically deduce the key character-by-character.
- **The Architectural Fix**: Always use **`CryptographicOperations.FixedTimeEquals()`**. It executes in constant time regardless of where or whether characters match, eliminating timing leaks entirely.

---

## 2. Hands-On Lab: Implementing Global Exception Handling & API Key Filter

We will build an executable .NET 8 Web API demonstrating both architectural components.

### Step 1: Scaffold Project
```bash
dotnet new webapi -controllers -n Day13_SecurityAndExceptions
cd Day13_SecurityAndExceptions
```

### Step 2: Implement Domain Exceptions
Create a file named `DomainExceptions.cs`:

```csharp
using System;

namespace Day13_SecurityAndExceptions;

public class ResourceNotFoundException : Exception
{
    public ResourceNotFoundException(string message) : base(message) { }
}

public class InsufficientQuotaException : Exception
{
    public InsufficientQuotaException(string message) : base(message) { }
}
```

### Step 3: Implement `GlobalExceptionHandler.cs`
Create a file named `GlobalExceptionHandler.cs`:

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

namespace Day13_SecurityAndExceptions;

public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    private readonly IHostEnvironment _env;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger, IHostEnvironment env)
    {
        _logger = logger;
        _env = env;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        string correlationId = httpContext.TraceIdentifier;

        _logger.LogError(exception, 
            "Unhandled exception intercepted by GlobalExceptionHandler. CorrelationId: {CorrelationId}", 
            correlationId);

        // Map domain exceptions to appropriate HTTP status codes
        (int statusCode, string title, string type) = exception switch
        {
            ResourceNotFoundException => (
                StatusCodes.Status404NotFound, 
                "Resource Not Found", 
                "https://cloudplatform.enterprise/errors/not-found"),

            InsufficientQuotaException => (
                StatusCodes.Status422UnprocessableEntity, 
                "Quota Limit Exceeded", 
                "https://cloudplatform.enterprise/errors/quota-exceeded"),

            UnauthorizedAccessException => (
                StatusCodes.Status401Unauthorized, 
                "Unauthorized Access", 
                "https://cloudplatform.enterprise/errors/unauthorized"),

            _ => (
                StatusCodes.Status500InternalServerError, 
                "Internal Server Error", 
                "https://cloudplatform.enterprise/errors/internal-error")
        };

        var problemDetails = new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Type = type,
            Instance = httpContext.Request.Path,
            // Only expose internal exception message if not 500, or in Development environment
            Detail = (statusCode != 500 || _env.IsDevelopment()) 
                ? exception.Message 
                : "An unexpected error occurred. Please contact platform support referencing the correlation ID."
        };

        // Attach correlation metadata
        problemDetails.Extensions["correlationId"] = correlationId;
        problemDetails.Extensions["timestamp"] = DateTime.UtcNow;

        httpContext.Response.StatusCode = statusCode;
        httpContext.Response.ContentType = "application/problem+json";

        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);

        return true; // Marked as handled!
    }
}
```

### Step 4: Implement `ApiKeyAuthFilter.cs`
Create a file named `ApiKeyAuthFilter.cs`:

```csharp
using System;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.Extensions.Configuration;

namespace Day13_SecurityAndExceptions;

public class ApiKeyAuthFilter : IAsyncActionFilter
{
    public const string HeaderName = "X-API-KEY";
    private readonly string _expectedApiKey;

    public ApiKeyAuthFilter(IConfiguration configuration)
    {
        // Load expected pre-shared key from configuration
        _expectedApiKey = configuration["PlatformSecurity:ApiKey"] ?? "SEC-ENTERPRISE-KEY-998877665544";
    }

    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        if (!context.HttpContext.Request.Headers.TryGetValue(HeaderName, out var extractedKey) || 
            string.IsNullOrWhiteSpace(extractedKey))
        {
            context.Result = new UnauthorizedObjectResult(new ProblemDetails
            {
                Status = StatusCodes.Status401Unauthorized,
                Title = "Missing API Key",
                Detail = $"Mandatory authentication header '{HeaderName}' is missing from request."
            });
            return;
        }

        // CONSTANT-TIME COMPARISON: Prevent Timing Attacks!
        byte[] expectedBytes = Encoding.UTF8.GetBytes(_expectedApiKey);
        byte[] actualBytes = Encoding.UTF8.GetBytes(extractedKey.ToString());

        if (expectedBytes.Length != actualBytes.Length || 
            !CryptographicOperations.FixedTimeEquals(expectedBytes, actualBytes))
        {
            context.Result = new UnauthorizedObjectResult(new ProblemDetails
            {
                Status = StatusCodes.Status401Unauthorized,
                Title = "Invalid API Key",
                Detail = "The provided API Key is invalid or deactivated."
            });
            return;
        }

        // Key is valid; continue down pipeline
        await next();
    }
}
```

### Step 5: Implement `SecureAuditController.cs`
Create `SecureAuditController.cs`:

```csharp
using System;
using Microsoft.AspNetCore.Mvc;

namespace Day13_SecurityAndExceptions;

[ApiController]
[Route("api/v1/secure/audit")]
public class SecureAuditController : ControllerBase
{
    [HttpGet("status")]
    [ServiceFilter(typeof(ApiKeyAuthFilter))] // Protected by API Key!
    public IActionResult GetProtectedStatus()
    {
        return Ok(new
        {
            Status = "Authorized",
            Message = "Access granted to secure cloud audit metrics.",
            TimestampUtc = DateTime.UtcNow
        });
    }

    [HttpGet("test-error/{scenario}")]
    public IActionResult TriggerSimulatedError([FromRoute] string scenario)
    {
        throw scenario.ToLowerInvariant() switch
        {
            "notfound" => new ResourceNotFoundException("Resource 'vm-cluster-east-01' was not found."),
            "quota" => new InsufficientQuotaException("Subscription CPU quota limit (128 vCPUs) reached."),
            _ => new InvalidOperationException("Fatal unexpected database connection crash!")
        };
    }
}
```

### Step 6: Configure `Program.cs`
Update `Program.cs`:

```csharp
using Day13_SecurityAndExceptions;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

// Register global exception handler
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

// Register API Key Filter
builder.Services.AddScoped<ApiKeyAuthFilter>();

var app = builder.Build();

// CRITICAL: Activate ExceptionHandler middleware
app.UseExceptionHandler();

app.UseRouting();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Step 7: Test and Verify with `curl`
Start the application:

```bash
dotnet run
```

#### Test 1: Calling protected endpoint without API Key (Expect HTTP 401)
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/secure/audit/status"
```

**Expected Response**:
```text
HTTP/1.1 401 Unauthorized
Content-Type: application/problem+json; charset=utf-8

{"title":"Missing API Key","status":401,"detail":"Mandatory authentication header 'X-API-KEY' is missing from request."}
```

#### Test 2: Calling protected endpoint with VALID API Key (Expect HTTP 200)
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/secure/audit/status" \
  -H "X-API-KEY: SEC-ENTERPRISE-KEY-998877665544"
```

**Expected Response**:
```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"status":"Authorized","message":"Access granted to secure cloud audit metrics.","timestampUtc":"2026-11-26T06:20:00Z"}
```

#### Test 3: Triggering domain exception `ResourceNotFoundException` (Expect RFC 7807 404)
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/secure/audit/test-error/notfound"
```

**Expected Response**:
```json
{
  "type": "https://cloudplatform.enterprise/errors/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Resource 'vm-cluster-east-01' was not found.",
  "instance": "/api/v1/secure/audit/test-error/notfound",
  "correlationId": "0HN7382910F:00000001",
  "timestamp": "2026-11-26T06:20:05Z"
}
```

---

## 3. Verification Checklist
- [ ] Implement `IExceptionHandler` and register it using `services.AddExceptionHandler<T>()`.
- [ ] Understand why `app.UseExceptionHandler()` must be called early in the middleware pipeline.
- [ ] Prevent timing attacks by validating secrets with `CryptographicOperations.FixedTimeEquals()`.
- [ ] Verify that unhandled exceptions format correctly into RFC 7807 `application/problem+json` schemas.

---

[Index](index.md) | [Previous](day-12.md) | [Next](day-14.md)
