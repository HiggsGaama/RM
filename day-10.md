---
layout: default
title: Day 10 - Wire DI Interfaces & IHttpClientFactory Typed Clients
---

[Index](index.md) | [Previous](day-09.md) | [Next](day-11.md)

# Day 10: Wire DI Interfaces & IHttpClientFactory Typed Clients

In distributed cloud architectures, microservices constantly communicate with external cloud APIs: Azure Resource Manager, Microsoft Graph, AWS IAM, or internal service meshes.

Historically, developers instantiated `new HttpClient()` inside using blocks, triggering **SNAT Port / Socket Exhaustion**, or registered a static `HttpClient` singleton, which suffered from **DNS Rotation Blindness**. Today's drill examines how .NET 8's `IHttpClientFactory` solves both problems, how to wire clean DI service interfaces, and how to implement **Typed HTTP Clients** with custom resilient delegating handlers.

---

## 1. First-Principles Concept Breakdown

### The Physical Reality of `HttpClient` Sockets
When an HTTP request is made in C#, the OS opens a TCP socket connection (assigning a local ephemeral port).
- **The `new HttpClient()` Socket Exhaustion Trap**: When a `using var client = new HttpClient()` block exits, the client is disposed, but the underlying OS socket is not immediately closed! The TCP stack transitions the socket into the `TIME_WAIT` state (lasting 120–240 seconds by default) to catch lagging network packets. Under high load (e.g. 2,000 req/sec), the OS exhausts all available ephemeral ports (SNAT port depletion), causing `SocketException: Only one usage of each socket address is normally permitted`.
- **The Static / Singleton Trap (DNS Blindness)**: If you keep a single `HttpClient` alive forever as a singleton, the TCP connection remains open indefinitely. If the downstream cloud service performs a DNS failover (e.g., Azure Traffic Manager or AWS Route 53 pointing to a new VIP), the application never re-resolves DNS and continues sending traffic to the defunct IP address.

### How `IHttpClientFactory` Solves Both Problems
Introduced in .NET Core 2.1 and refined in .NET 8, `IHttpClientFactory` decouples the `HttpClient` facade from the underlying connection management:
1. `HttpClient` instances are lightweight, ephemeral wrappers created on demand.
2. The factory manages a pool of **`HttpMessageHandler`** (specifically `SocketsHttpHandler`) instances.
3. Handlers are pooled with a default lifetime of **2 minutes**.
4. When a handler expires, it stops taking new requests; once existing requests drain, it is disposed, forcing the next request to create a fresh handler and re-resolve DNS.
5. Sockets are reused across requests, preventing `TIME_WAIT` exhaustion.

```
Application Code:  Injects Typed Client (Ephemeral)
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                   IHttpClientFactory                   │
│  Pools HttpMessageHandler (Lifetime: 2 mins)          │
└────────────────────────┬───────────────────────────────┘
                         ▼
┌────────────────────────────────────────────────────────┐
│                  SocketsHttpHandler                    │
│  Reuses physical TCP connections / Re-evaluates DNS    │
└────────────────────────────────────────────────────────┘
```

### The Three `HttpClient` Consumption Patterns
1. **Basic Client**: `_factory.CreateClient()` (Ad-hoc, strings scattered across codebase).
2. **Named Client**: `_factory.CreateClient("AzureClient")` (Better, but relies on magic strings).
3. **Typed Client (Architectural Standard)**: Encapsulates all HTTP logic inside a dedicated class that accepts `HttpClient` in its constructor:
```csharp
builder.Services.AddHttpClient<IAzureAuditorService, AzureAuditorService>(client =>
{
    client.BaseAddress = new Uri("https://management.azure.com/v1/");
    client.Timeout = TimeSpan.FromSeconds(5);
});
```

---

## 2. Hands-On Lab: Implementing Typed Clients & Mock Handlers

We will build an executable .NET 8 console application that wires two distinct domain interfaces:
1. `IAzureAuditorService`: Queries Azure resource topology.
2. `IGraphAuditService`: Queries Microsoft Graph directory security.

We will configure `IHttpClientFactory` with typed clients, default headers, and an intercepted `DelegatingHandler` that simulates external cloud responses.

### Step 1: Initialize Project & Add Packages
```bash
dotnet new console -n Day10_HttpClientArchitecture
cd Day10_HttpClientArchitecture
dotnet add package Microsoft.Extensions.Hosting --version 8.0.0
dotnet add package Microsoft.Extensions.Http --version 8.0.0
```

### Step 2: Implement `Program.cs`
Replace `Program.cs` with the following complete code:

```csharp
using System;
using System.Net;
using System.Net.Http;
using System.Net.Http.Json;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

namespace Day10_HttpClientArchitecture;

// 1. Domain DTOs
public record AzureSubscriptionSummary(string SubscriptionId, string State, int ResourceCount);
public record GraphSecurityScore(string TenantId, int CurrentScore, int MaxScore);

// 2. Service Interfaces
public interface IAzureAuditorService
{
    Task<AzureSubscriptionSummary> GetSubscriptionSummaryAsync(string subscriptionId, CancellationToken ct = default);
}

public interface IGraphAuditService
{
    Task<GraphSecurityScore> GetTenantSecurityScoreAsync(string tenantId, CancellationToken ct = default);
}

// 3. Typed Client Implementation: Azure Auditor
public class AzureAuditorService : IAzureAuditorService
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<AzureAuditorService> _logger;

    public AzureAuditorService(HttpClient httpClient, ILogger<AzureAuditorService> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }

    public async Task<AzureSubscriptionSummary> GetSubscriptionSummaryAsync(string subscriptionId, CancellationToken ct = default)
    {
        _logger.LogInformation("Calling Azure ARM API for subscription: {SubId}...", subscriptionId);
        var response = await _httpClient.GetAsync($"subscriptions/{subscriptionId}", ct);
        response.EnsureSuccessStatusCode();

        var result = await response.Content.ReadFromJsonAsync<AzureSubscriptionSummary>(cancellationToken: ct);
        return result!;
    }
}

// 4. Typed Client Implementation: Graph Auditor
public class GraphAuditService : IGraphAuditService
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<GraphAuditService> _logger;

    public GraphAuditService(HttpClient httpClient, ILogger<GraphAuditService> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }

    public async Task<GraphSecurityScore> GetTenantSecurityScoreAsync(string tenantId, CancellationToken ct = default)
    {
        _logger.LogInformation("Calling MS Graph Security API for tenant: {TenantId}...", tenantId);
        var response = await _httpClient.GetAsync($"security/scores/{tenantId}", ct);
        response.EnsureSuccessStatusCode();

        var result = await response.Content.ReadFromJsonAsync<GraphSecurityScore>(cancellationToken: ct);
        return result!;
    }
}

// 5. Custom DelegatingHandler Simulating Upstream Cloud Responses
public class SimulatedCloudApiHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        await Task.Delay(40, cancellationToken); // Simulate network latency

        string uri = request.RequestUri?.ToString() ?? string.Empty;

        if (uri.Contains("subscriptions/"))
        {
            var json = JsonSerializer.Serialize(new AzureSubscriptionSummary("sub-prod-eastus-01", "Enabled", 142));
            return new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(json, System.Text.Encoding.UTF8, "application/json")
            };
        }

        if (uri.Contains("security/scores/"))
        {
            var json = JsonSerializer.Serialize(new GraphSecurityScore("tenant-enterprise-core", 84, 100));
            return new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(json, System.Text.Encoding.UTF8, "application/json")
            };
        }

        return new HttpResponseMessage(HttpStatusCode.NotFound);
    }
}

// 6. Application Orchestrator
public class CloudAuditOrchestrator
{
    private readonly IAzureAuditorService _azureAuditor;
    private readonly IGraphAuditService _graphAuditor;
    private readonly ILogger<CloudAuditOrchestrator> _logger;

    public CloudAuditOrchestrator(
        IAzureAuditorService azureAuditor,
        IGraphAuditService graphAuditor,
        ILogger<CloudAuditOrchestrator> logger)
    {
        _azureAuditor = azureAuditor;
        _graphAuditor = graphAuditor;
        _logger = logger;
    }

    public async Task RunAuditAsync()
    {
        _logger.LogInformation("=== Initiating Federated Cloud Audit ===");

        var azureTask = _azureAuditor.GetSubscriptionSummaryAsync("sub-prod-eastus-01");
        var graphTask = _graphAuditor.GetTenantSecurityScoreAsync("tenant-enterprise-core");

        await Task.WhenAll(azureTask, graphTask);

        var azureSummary = await azureTask;
        var graphScore = await graphTask;

        _logger.LogInformation("-------------------------------------------------------------------");
        _logger.LogInformation(" AUDIT SUMMARY COMPLETED");
        _logger.LogInformation(" Azure Subscription : {SubId} | Status: {State} | Resources: {Count}", 
            azureSummary.SubscriptionId, azureSummary.State, azureSummary.ResourceCount);
        _logger.LogInformation(" MS Graph Security  : Tenant {Tenant} | Score: {Score}/{Max} ({Pct:P0})", 
            graphScore.TenantId, graphScore.CurrentScore, graphScore.MaxScore, (double)graphScore.CurrentScore / graphScore.MaxScore);
        _logger.LogInformation("-------------------------------------------------------------------");
    }
}

// 7. Host Configuration & Main
public static class Program
{
    public static async Task Main(string[] args)
    {
        var host = Host.CreateDefaultBuilder(args)
            .ConfigureServices((context, services) =>
            {
                // Register mock delegating handler
                services.AddTransient<SimulatedCloudApiHandler>();

                // Configure Typed Client for Azure Auditor
                services.AddHttpClient<IAzureAuditorService, AzureAuditorService>(client =>
                {
                    client.BaseAddress = new Uri("https://management.azure.com/v1/");
                    client.DefaultRequestHeaders.Add("User-Agent", "EnterpriseCloudAuditor-Azure/1.0");
                    client.Timeout = TimeSpan.FromSeconds(5);
                })
                .AddHttpMessageHandler<SimulatedCloudApiHandler>()
                .SetHandlerLifetime(TimeSpan.FromMinutes(5)); // Custom handler lifetime

                // Configure Typed Client for Graph Auditor
                services.AddHttpClient<IGraphAuditService, GraphAuditService>(client =>
                {
                    client.BaseAddress = new Uri("https://graph.microsoft.com/v1.0/");
                    client.DefaultRequestHeaders.Add("User-Agent", "EnterpriseCloudAuditor-Graph/1.0");
                    client.Timeout = TimeSpan.FromSeconds(5);
                })
                .AddHttpMessageHandler<SimulatedCloudApiHandler>();

                services.AddTransient<CloudAuditOrchestrator>();
            })
            .Build();

        var orchestrator = host.Services.GetRequiredService<CloudAuditOrchestrator>();
        await orchestrator.RunAuditAsync();
    }
}
```

### Step 3: Run the Program
```bash
dotnet run
```

### Expected Output
```text
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      === Initiating Federated Cloud Audit ===
info: Day10_HttpClientArchitecture.AzureAuditorService[0]
      Calling Azure ARM API for subscription: sub-prod-eastus-01...
info: Day10_HttpClientArchitecture.GraphAuditService[0]
      Calling MS Graph Security API for tenant: tenant-enterprise-core...
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      -------------------------------------------------------------------
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      AUDIT SUMMARY COMPLETED
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      Azure Subscription : sub-prod-eastus-01 | Status: Enabled | Resources: 142
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      MS Graph Security  : Tenant tenant-enterprise-core | Score: 84/100 (84%)
info: Day10_HttpClientArchitecture.CloudAuditOrchestrator[0]
      -------------------------------------------------------------------
```

---

## 3. Verification Checklist
- [ ] Understand why `new HttpClient()` leads to `TIME_WAIT` socket exhaustion.
- [ ] Understand why singleton `HttpClient` leads to DNS rotation blindness.
- [ ] Register typed HTTP clients using `services.AddHttpClient<TInterface, TImplementation>()`.
- [ ] Configure `BaseAddress`, `Timeout`, and custom `DelegatingHandler` pipelines on typed clients.

---

[Index](index.md) | [Previous](day-09.md) | [Next](day-11.md)
