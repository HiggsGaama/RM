---
layout: default
title: Day 25 - WebApplicationFactory In-Memory Integration Testing
---

[Index](index.md) | [Previous](day-24.md) | [Next](day-26.md)

# Day 25: WebApplicationFactory In-Memory Integration Testing

While unit tests verify isolated classes and algorithms, they operate blind to the real HTTP request pipeline: route template matching, model binding, custom middleware execution, JSON serializer settings, and dependency injection wiring.

Today's drill implements end-to-end integration testing in .NET 8 using **`WebApplicationFactory<TEntryPoint>`** (`Microsoft.AspNetCore.Mvc.Testing`). We will boot the entire ASP.NET Core API in memory using the cross-platform `TestServer`, override external cloud gateways in the DI container, and assert complete HTTP responses, headers, and RFC 7807 problem details.

---

## 1. First-Principles Concept Breakdown

### The Architecture of `WebApplicationFactory<TEntryPoint>`
`WebApplicationFactory` orchestrates an in-memory test host that mirrors the production Kestrel pipeline without opening physical OS network ports:
1. **In-Memory `TestServer`**: An HTTP server implementation that executes requests directly in-memory via delegates, avoiding TCP stack latency, port collisions in CI/CD, and firewall prompts.
2. **Real Middleware Execution**: The entire pipeline configured in `Program.cs` executes: `CorrelationIdMiddleware`, Routing, Model Validation, Controller Action, `GlobalExceptionHandler`, and JSON serialization.
3. **Dependency Injection Swapping**: Using `builder.ConfigureTestServices(services => ...)`, tests can surgically replace production cloud SDK clients with mock or stub services while leaving the rest of the application unchanged.

```
Integration Test (HttpClient)
       │
       ▼ [Direct in-memory dispatch]
┌──────────────────────────────────────────────┐
│ TestServer (WebApplicationFactory)           │
│  ├── CorrelationIdMiddleware                 │
│  ├── UseRouting & Endpoint Matching          │
│  ├── ApiKeyAuthFilter                        │
│  ├── Controller Action                       │
│  └── GlobalExceptionHandler                  │
└──────────────────────┬───────────────────────┘
                       ▼
          Overridden Test Services in DI
       (Mock<IAzureWasteAuditorService>)
```

### Exposing `Program` in .NET 8 Top-Level Statements
In .NET 8 projects using top-level statements, the compiler synthesizes an internal `Program` class. To make it visible to your test assembly without making internal code public, append this declaration to the bottom of `Program.cs`:
```csharp
public partial class Program { }
```
Alternatively, add `[assembly: InternalsVisibleTo("CloudGovernance.IntegrationTests")]` to your application's `.csproj`.

---

## 2. Hands-On Lab: Building In-Memory Integration Tests

We will create an executable xUnit test project that spins up `WebApplicationFactory<Program>`, overrides governance gateways, and verifies HTTP status codes, JSON response schemas, and `X-Correlation-ID` header round-trips.

### Step 1: Scaffold Project & Add Packages
```bash
dotnet new xunit -n Day25_IntegrationTests
cd Day25_IntegrationTests
dotnet add package Microsoft.AspNetCore.Mvc.Testing --version 8.0.0
dotnet add package FluentAssertions --version 6.12.0
```

### Step 2: Implement the Web API Application Under Test
Create `AppUnderTest.cs` (simulating the compiled Web API project):

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

namespace Day25_IntegrationTests;

// Domain Models
public record OrphanedResourceDto(string Id, string Name, decimal Cost);
public record OrphanedReportResponse(string SubscriptionId, int TotalDisks, decimal TotalCost);

// Service Port
public interface IGovernanceQueryService
{
    Task<OrphanedReportResponse> GetReportAsync(string subscriptionId);
}

// Controller
[ApiController]
[Route("api/v1/governance")]
public class TestGovernanceController : ControllerBase
{
    private readonly IGovernanceQueryService _service;

    public TestGovernanceController(IGovernanceQueryService service)
    {
        _service = service;
    }

    [HttpGet("orphaned-resources")]
    public async Task<IActionResult> GetOrphanedResources([FromQuery] string? subId)
    {
        if (string.IsNullOrWhiteSpace(subId))
        {
            return BadRequest(new ProblemDetails
            {
                Status = StatusCodes.Status400BadRequest,
                Title = "Missing Parameter",
                Detail = "Query parameter 'subId' is mandatory."
            });
        }

        var report = await _service.GetReportAsync(subId);
        return Ok(report);
    }
}

// Program Entry Point
public class Program
{
    public static void Main(string[] args)
    {
        CreateHostBuilder(args).Build().Run();
    }

    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.ConfigureServices(services =>
                {
                    services.AddControllers();
                    // Default registration (overridden in tests)
                    services.AddScoped<IGovernanceQueryService, DefaultGovernanceQueryService>();
                });
                webBuilder.Configure(app =>
                {
                    // Correlation ID Header middleware simulation
                    app.Use(async (context, next) =>
                    {
                        string correlationId = context.Request.Headers.TryGetValue("X-Correlation-ID", out var incoming)
                            ? incoming.ToString()
                            : Guid.NewGuid().ToString("N");

                        context.Response.Headers["X-Correlation-ID"] = correlationId;
                        await next();
                    });

                    app.UseRouting();
                    app.UseEndpoints(endpoints => endpoints.MapControllers());
                });
            });
}

public class DefaultGovernanceQueryService : IGovernanceQueryService
{
    public Task<OrphanedReportResponse> GetReportAsync(string subscriptionId) =>
        Task.FromResult(new OrphanedReportResponse(subscriptionId, 0, 0m));
}
```

### Step 3: Implement Custom Factory & Integration Tests
Create `GovernanceApiIntegrationTests.cs`:

```csharp
using System;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace Day25_IntegrationTests;

// Custom WebApplicationFactory swapping dependencies
public class GovernanceApiFactory : WebApplicationFactory<Program>
{
    public OrphanedReportResponse StubbedResponse { get; set; } = 
        new("sub-test-mocked-01", TotalDisks: 3, TotalCost: 215.50m);

    protected override void ConfigureWebHost(Microsoft.AspNetCore.Hosting.IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            // Remove existing service and replace with test stub
            services.AddScoped<IGovernanceQueryService>(_ => new StubGovernanceService(StubbedResponse));
        });
    }

    private class StubGovernanceService : IGovernanceQueryService
    {
        private readonly OrphanedReportResponse _response;
        public StubGovernanceService(OrphanedReportResponse response) => _response = response;
        public Task<OrphanedReportResponse> GetReportAsync(string subscriptionId) => Task.FromResult(_response);
    }
}

public class GovernanceApiIntegrationTests : IClassFixture<GovernanceApiFactory>
{
    private readonly HttpClient _client;
    private readonly GovernanceApiFactory _factory;

    public GovernanceApiIntegrationTests(GovernanceApiFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient(); // Creates in-memory client
    }

    [Fact]
    public async Task GetOrphanedResources_WithValidSubscription_Returns200AndJsonPayload()
    {
        // Arrange
        const string subId = "sub-test-mocked-01";

        // Act
        var response = await _client.GetAsync($"/api/v1/governance/orphaned-resources?subId={subId}");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        response.Content.Headers.ContentType?.MediaType.Should().Be("application/json");

        var payload = await response.Content.ReadFromJsonAsync<OrphanedReportResponse>();
        payload.Should().NotBeNull();
        payload!.SubscriptionId.Should().Be(subId);
        payload.TotalDisks.Should().Be(3);
        payload.TotalCost.Should().Be(215.50m);
    }

    [Fact]
    public async Task GetOrphanedResources_WhenSubIdOmitted_Returns400BadRequestProblemDetails()
    {
        // Act (Omit subId query parameter)
        var response = await _client.GetAsync("/api/v1/governance/orphaned-resources");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

        string rawJson = await response.Content.ReadAsStringAsync();
        rawJson.Should().Contain("Missing Parameter");
        rawJson.Should().Contain("Query parameter 'subId' is mandatory.");
    }

    [Fact]
    public async Task Request_WithCustomCorrelationHeader_EchoesCorrelationIdInResponse()
    {
        // Arrange
        const string testCorrelationId = "gateway-trace-uuid-999";
        var request = new HttpRequestMessage(HttpMethod.Get, "/api/v1/governance/orphaned-resources?subId=sub-01");
        request.Headers.Add("X-Correlation-ID", testCorrelationId);

        // Act
        var response = await _client.SendAsync(request);

        // Assert
        response.Headers.Contains("X-Correlation-ID").Should().BeTrue();
        response.Headers.GetValues("X-Correlation-ID").Should().ContainSingle().Which.Should().Be(testCorrelationId);
    }

    [Fact]
    public async Task GetInvalidRoute_Returns404NotFound()
    {
        // Act
        var response = await _client.GetAsync("/api/v1/nonexistent/endpoint");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.NotFound);
    }
}
```

### Step 4: Run the Integration Tests
Execute `dotnet test` in your shell:

```bash
dotnet test
```

### Expected Output
```text
Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     4, Skipped:     0, Total:     4, Duration: 215 ms
```

All 4 integration tests execute through the in-memory ASP.NET Core pipeline in ~200 milliseconds.

---

## 3. Verification Checklist
- [ ] Understand why `WebApplicationFactory<T>` tests the full middleware stack without socket overhead.
- [ ] Swap infrastructure dependencies using `builder.ConfigureTestServices()`.
- [ ] Assert status codes, content-type headers, and JSON deserialization contracts.
- [ ] Verify that request headers (e.g. `X-Correlation-ID`) round-trip through the middleware pipeline.

---

[Index](index.md) | [Previous](day-24.md) | [Next](day-26.md)
