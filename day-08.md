---
layout: default
title: Day 08 - Scaffold .NET 8 Web API & Clean Controller Routing
---

[Index](index.md) | [Previous](day-07.md) | [Next](day-09.md)

# Day 08: Scaffold .NET 8 Web API & Clean Controller Routing

In enterprise cloud platform engineering, the RESTful HTTP API is the front door of your services. While Minimal APIs are popular for micro-proxies and lightweight endpoints, large enterprise platforms rely on **Controller-Based Architectures** for complex domain aggregates, rich model binding, standardized filter pipelines, and automated OpenAPI documentation.

Today's drill covers the creation of a clean .NET 8 Web API project, structuring maintainable controller route hierarchies (`api/v1/[controller]`), understanding `[ApiController]` conventions, and enforcing robust HTTP verb semantics and status codes.

---

## 1. First-Principles Concept Breakdown

### The ASP.NET Core Request Pipeline & Kestrel Architecture
In modern cloud deployments (Kubernetes, Azure Container Apps, AWS ECS), ASP.NET Core runs on **Kestrel**, a cross-platform, asynchronous, non-blocking I/O web server built on top of socket and libuv primitives.
- **Edge vs. Reverse Proxy**: While Kestrel can be exposed directly to the Internet, enterprise platform architectures invariably deploy it behind an Application Gateway, Ingress Controller (Envoy, NGINX), or Reverse Proxy (YARP, Cloudflare).
- **Endpoint Routing Engine**: In .NET 8, routing is handled in two stages:
  1. `UseRouting()`: Inspects the incoming URL and HTTP verb against registered route templates to select the endpoint.
  2. `UseEndpoints()` / `MapControllers()`: Executes the selected controller action and invokes its filter pipeline.

```
Incoming HTTP Request
      │
      ▼
┌──────────────┐
│   Kestrel    │ (Socket listening, TLS termination/passthrough)
└──────┬───────┘
       ▼
┌──────────────┐
│  Middleware  │ (Authentication, Correlation, Logging, Exception Handling)
└──────┬───────┘
       ▼
┌──────────────┐
│ Endpoint     │ (Route matching: "api/v1/auditreports/{id:guid}")
│ Routing      │
└──────┬───────┘
       ▼
┌──────────────┐
│ Action Filter│ (Model validation, Authorization checks)
└──────┬───────┘
       ▼
┌──────────────┐
│  Controller  │ (Execute business logic -> Return ActionResult<T>)
└──────────────┘
```

### The `[ApiController]` Attribute Mechanics
Decorating a controller with `[ApiController]` enables several opinionated architectural conventions:
1. **Automatic Model Validation (HTTP 400)**: If `ModelState.IsValid` is false, ASP.NET Core automatically short-circuits the request and returns an RFC 7807-compliant HTTP 400 Bad Request containing validation errors. You never need to write `if (!ModelState.IsValid)` inside actions.
2. **Binding Source Inference**:
   - Complex parameters (e.g., `CreateAuditReportDto`) are automatically inferred as `[FromBody]`.
   - Route parameter names matching route template tokens (e.g., `id`) are inferred as `[FromRoute]`.
   - Primitives and query parameters are inferred as `[FromQuery]`.
3. **Problem Details for Error Status Codes**: Converts client error status codes (`4xx`) into standardized `ProblemDetails` responses.

### Route Templates & API Versioning Principles
- **Route Prefix Conventions**: Always namespace routes with explicit versioning: `[Route("api/v1/[controller]")]`. The `[controller]` token dynamically replaces the prefix with the controller class name minus the "Controller" suffix (e.g., `AuditReportsController` -> `api/v1/auditreports`).
- **Route Constraints**: Use inline type constraints (e.g., `{id:guid}`) so malformed non-GUID strings return HTTP 404 at the routing layer before ever hitting controller code or invoking database queries.
- **Action Return Types**: Use `ActionResult<T>` rather than plain `IActionResult`. `ActionResult<T>` preserves the return type metadata for Swagger / OpenAPI code generators while retaining the flexibility to return `NotFound()`, `BadRequest()`, or `CreatedAtAction()`.

---

## 2. Hands-On Lab: Building a Clean Controller Web API

We will build an executable .NET 8 Web API project modeling an enterprise Cloud Compliance Audit service.

### Step 1: Scaffold the Project
Execute the following commands in your shell:

```bash
dotnet new webapi -controllers -n CloudAuditApi
cd CloudAuditApi
```

### Step 2: Implement Domain Models & DTOs
Create a new file named `AuditModels.cs`:

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace CloudAuditApi;

public enum ComplianceStatus { Compliant, NonCompliant, PendingReview }

public record AuditReportDto(
    Guid Id,
    string SubscriptionId,
    string Environment,
    ComplianceStatus Status,
    DateTime CreatedAtUtc);

public record CreateAuditReportDto(
    [Required(ErrorMessage = "SubscriptionId is required.")]
    [RegularExpression(@"^[a-z0-9\-]{36}$", ErrorMessage = "SubscriptionId must be a valid 36-character UUID.")]
    string SubscriptionId,

    [Required]
    [RegularExpression(@"^(dev|staging|prod)$", ErrorMessage = "Environment must be 'dev', 'staging', or 'prod'.")]
    string Environment,

    [Required]
    ComplianceStatus Status);
```

### Step 3: Implement `AuditReportsController.cs`
Create a new file named `AuditReportsController.cs`:

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;

namespace CloudAuditApi;

[ApiController]
[Route("api/v1/[controller]")]
[Produces("application/json")]
public class AuditReportsController : ControllerBase
{
    // Thread-safe in-memory store simulating database persistence
    private static readonly ConcurrentDictionary<Guid, AuditReportDto> ReportsStore = new();

    static AuditReportsController()
    {
        // Seed initial audit report
        var seedId = Guid.Parse("11111111-1111-1111-1111-111111111111");
        ReportsStore[seedId] = new AuditReportDto(
            seedId,
            "sub-prod-eastus-00000000-0000-000000000001",
            "prod",
            ComplianceStatus.Compliant,
            DateTime.UtcNow.AddHours(-2));
    }

    /// <summary>
    /// Retrieves all audit reports filtered by environment.
    /// </summary>
    [HttpGet]
    [ProducesResponseType(typeof(IEnumerable<AuditReportDto>), StatusCodes.Status200OK)]
    public ActionResult<IEnumerable<AuditReportDto>> GetAll([FromQuery] string? env = null)
    {
        var query = ReportsStore.Values.AsEnumerable();
        if (!string.IsNullOrWhiteSpace(env))
        {
            query = query.Where(r => r.Environment.Equals(env, StringComparison.OrdinalIgnoreCase));
        }

        return Ok(query.OrderByDescending(r => r.CreatedAtUtc).ToList());
    }

    /// <summary>
    /// Retrieves a specific audit report by its unique GUID.
    /// </summary>
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(AuditReportDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public ActionResult<AuditReportDto> GetById([FromRoute] Guid id)
    {
        if (ReportsStore.TryGetValue(id, out var report))
        {
            return Ok(report);
        }

        return NotFound(new ProblemDetails
        {
            Status = StatusCodes.Status404NotFound,
            Title = "Audit Report Not Found",
            Detail = $"No audit report exists with ID '{id}'."
        });
    }

    /// <summary>
    /// Creates a new cloud compliance audit report.
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(AuditReportDto), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public ActionResult<AuditReportDto> Create([FromBody] CreateAuditReportDto dto)
    {
        // [ApiController] automatically verifies DataAnnotations and returns HTTP 400 if invalid!
        var newId = Guid.NewGuid();
        var newReport = new AuditReportDto(
            newId,
            dto.SubscriptionId,
            dto.Environment.ToLowerInvariant(),
            dto.Status,
            DateTime.UtcNow);

        ReportsStore[newId] = newReport;

        // Returns HTTP 201 Created with Location header pointing to GetById
        return CreatedAtAction(nameof(GetById), new { id = newId }, newReport);
    }
}
```

### Step 4: Configure `Program.cs`
Update `Program.cs` to set up controllers and JSON serialization:

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);

// Register controllers and swagger
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Step 5: Test the API with CLI Commands
Start the application:

```bash
dotnet run
```

In a separate terminal, test the endpoints using `curl`:

#### 1. Retrieve all audit reports:
```bash
curl -X GET "https://localhost:7001/api/v1/auditreports" -k
```

**Expected JSON Response (HTTP 200)**:
```json
[
  {
    "id": "11111111-1111-1111-1111-111111111111",
    "subscriptionId": "sub-prod-eastus-00000000-0000-000000000001",
    "environment": "prod",
    "status": 0,
    "createdAtUtc": "2026-11-26T04:00:00Z"
  }
]
```

#### 2. Create a new audit report:
```bash
curl -X POST "https://localhost:7001/api/v1/auditreports" \
  -H "Content-Type: application/json" \
  -d '{"subscriptionId":"12345678-1234-1234-1234-123456789abc","environment":"staging","status":1}' \
  -k -i
```

**Expected Response**:
```text
HTTP/1.1 201 Created
Location: https://localhost:7001/api/v1/AuditReports/c94b7e88-2f12-4c60-84a8-62d9620cb22f
Content-Type: application/json; charset=utf-8

{"id":"c94b7e88-2f12-4c60-84a8-62d9620cb22f","subscriptionId":"12345678-1234-1234-1234-123456789abc","environment":"staging","status":1,"createdAtUtc":"2026-11-26T06:05:00Z"}
```

#### 3. Test automatic validation failure (`[ApiController]`):
```bash
curl -X POST "https://localhost:7001/api/v1/auditreports" \
  -H "Content-Type: application/json" \
  -d '{"subscriptionId":"invalid-id","environment":"dev","status":0}' \
  -k -i
```

**Expected Response (HTTP 400 Bad Request)**:
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "SubscriptionId": [
      "SubscriptionId must be a valid 36-character UUID."
    ]
  }
}
```

---

## 3. Verification Checklist
- [ ] Understand why `[ApiController]` automatically generates HTTP 400 validation responses.
- [ ] Implement RESTful route template naming with `api/v1/[controller]` and route constraints (`{id:guid}`).
- [ ] Utilize `ActionResult<T>` to preserve OpenAPI schemas and return `CreatedAtAction` with `Location` headers.
- [ ] Verify that malformed route parameters (e.g. non-GUID strings) are rejected at the routing layer.

---

[Index](index.md) | [Previous](day-07.md) | [Next](day-09.md)
