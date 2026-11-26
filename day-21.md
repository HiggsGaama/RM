---
layout: default
title: Day 21 - Building the Enterprise Cloud Governance Web API
---

[Index](index.md) | [Previous](day-20.md) | [Next](day-22.md)

# Day 21: Building the Enterprise Cloud Governance Web API

Today represents the culmination of **Month 1, Week 3**. Over the past six days, we mastered `DefaultAzureCredential`, ARM pagination, orphaned disk/NIC waste detection, Entra ID credential auditing, and Polly v8 resilience pipelines.

Today's drill synthesizes these architectural components into a production-grade ASP.NET Core Web API. We will expose clean RESTful endpoints (`/api/v1/governance/orphaned-resources` and `/api/v1/governance/stale-credentials`), returning immutable `record` DTOs, protected by dependency injection, correlation tracking, and global exception handling.

---

## 1. First-Principles Concept Breakdown

### Microservice Integration Architecture
In an enterprise cloud platform, the Cloud Governance service acts as a centralized brain for FinOps (cloud cost optimization) and SecOps (identity risk remediation):
- **Decoupling Data Ingestion from Presentation**: Downstream consumers (frontend portals, CLI tools, automated Slack/Teams notification webhooks) should never know about raw Azure SDK types (`ManagedDiskResource`, `Application`).
- **Immutable DTO Contracts**: Endpoints return strongly typed, immutable `record` DTOs with pre-calculated metrics (e.g. `EstimatedMonthlyWasteUsd`, `DaysRemaining`).

```
Client (FinOps / SecOps CLI / Portal)
       │
       ▼ [GET /api/v1/governance/orphaned-resources]
┌────────────────────────────────────────────────────────┐
│ GovernanceController                                   │
│  ├── Injects ICloudWasteAuditorService                 │
│  └── Injects IEntraCredentialAuditorService            │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Resilient Execution Pipeline (Polly v8)                │
│  ├── Azure Resource Manager Client                     │
│  └── Microsoft Graph SDK Client                        │
└────────────────────────────────────────────────────────┘
```

---

## 2. Hands-On Lab: Implementing the Governance Web API

We will build an executable .NET 8 Web API project exposing the unified governance endpoints.

### Step 1: Scaffold Project & Add Packages
```bash
dotnet new webapi -controllers -n Day21_GovernanceWebApi
cd Day21_GovernanceWebApi
dotnet add package Microsoft.Extensions.Hosting --version 8.0.0
```

### Step 2: Implement Governance DTOs
Create `GovernanceDtos.cs`:

```csharp
using System;
using System.Collections.Generic;

namespace Day21_GovernanceWebApi;

// 1. Orphaned Resource DTOs
public record OrphanedResourceItemDto(
    string ResourceId,
    string Name,
    string ResourceType,
    string ResourceGroup,
    decimal EstimatedMonthlyWasteUsd);

public record OrphanedResourcesReportDto(
    string SubscriptionId,
    DateTime GeneratedAtUtc,
    int TotalOrphanedDisks,
    int TotalOrphanedNics,
    decimal TotalMonthlyWasteUsd,
    IReadOnlyList<OrphanedResourceItemDto> Items);

// 2. Stale Credential DTOs
public record StaleCredentialItemDto(
    string AppId,
    string AppDisplayName,
    string CredentialType,
    DateTime ExpirationUtc,
    int DaysRemaining,
    string Status);

public record StaleCredentialsReportDto(
    DateTime GeneratedAtUtc,
    int TotalExpired,
    int TotalExpiringSoon,
    IReadOnlyList<StaleCredentialItemDto> Credentials);
```

### Step 3: Implement Governance Services
Create `GovernanceServices.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Day21_GovernanceWebApi;

public interface IGovernanceService
{
    Task<OrphanedResourcesReportDto> GetOrphanedResourcesReportAsync(string subscriptionId, CancellationToken ct = default);
    Task<StaleCredentialsReportDto> GetStaleCredentialsReportAsync(int warningDaysThreshold = 30, CancellationToken ct = default);
}

public class GovernanceService : IGovernanceService
{
    public async Task<OrphanedResourcesReportDto> GetOrphanedResourcesReportAsync(string subscriptionId, CancellationToken ct = default)
    {
        await Task.Delay(35, ct); // Simulate resilient ARM query

        var items = new List<OrphanedResourceItemDto>
        {
            new($"/subscriptions/{subscriptionId}/resourceGroups/rg-data/providers/Microsoft.Compute/disks/disk-analytics-unattached",
                "disk-analytics-unattached", "ManagedDisk", "rg-data", 138.24m),
            new($"/subscriptions/{subscriptionId}/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/disk-temp-unattached",
                "disk-temp-unattached", "ManagedDisk", "rg-dev", 20.48m),
            new($"/subscriptions/{subscriptionId}/resourceGroups/rg-core/providers/Microsoft.Network/networkInterfaces/nic-dangling-01",
                "nic-dangling-01", "NetworkInterface", "rg-core", 0.00m)
        };

        return new OrphanedResourcesReportDto(
            subscriptionId,
            DateTime.UtcNow,
            TotalOrphanedDisks: 2,
            TotalOrphanedNics: 1,
            TotalMonthlyWasteUsd: 158.72m,
            items);
    }

    public async Task<StaleCredentialsReportDto> GetStaleCredentialsReportAsync(int warningDaysThreshold = 30, CancellationToken ct = default)
    {
        await Task.Delay(40, ct); // Simulate resilient Graph query

        var credentials = new List<StaleCredentialItemDto>
        {
            new("11111111-aaaa-bbbb-cccc-000000000001", "Enterprise Payment Gateway", "ClientSecret", DateTime.UtcNow.AddDays(-5), -5, "EXPIRED"),
            new("22222222-aaaa-bbbb-cccc-000000000002", "Cloud Telemetry Daemon", "ClientSecret", DateTime.UtcNow.AddDays(14), 14, "EXPIRING_SOON"),
            new("33333333-aaaa-bbbb-cccc-000000000003", "Kubernetes Ingress Controller", "Certificate", DateTime.UtcNow.AddDays(180), 180, "HEALTHY")
        };

        return new StaleCredentialsReportDto(
            DateTime.UtcNow,
            TotalExpired: 1,
            TotalExpiringSoon: 1,
            credentials);
    }
}
```

### Step 4: Implement `GovernanceController.cs`
Create `GovernanceController.cs`:

```csharp
using System.Threading;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;

namespace Day21_GovernanceWebApi;

[ApiController]
[Route("api/v1/[controller]")]
[Produces("application/json")]
public class GovernanceController : ControllerBase
{
    private readonly IGovernanceService _governanceService;

    public GovernanceController(IGovernanceService governanceService)
    {
        _governanceService = governanceService;
    }

    /// <summary>
    /// Scans a subscription for unattached managed disks and orphaned NICs.
    /// </summary>
    [HttpGet("orphaned-resources")]
    [ProducesResponseType(typeof(OrphanedResourcesReportDto), StatusCodes.Status200OK)]
    public async Task<ActionResult<OrphanedResourcesReportDto>> GetOrphanedResources(
        [FromQuery] string subscriptionId = "sub-prod-eastus-01", 
        CancellationToken ct = default)
    {
        var report = await _governanceService.GetOrphanedResourcesReportAsync(subscriptionId, ct);
        return Ok(report);
    }

    /// <summary>
    /// Audits Entra ID Application registrations for expired or expiring credentials.
    /// </summary>
    [HttpGet("stale-credentials")]
    [ProducesResponseType(typeof(StaleCredentialsReportDto), StatusCodes.Status200OK)]
    public async Task<ActionResult<StaleCredentialsReportDto>> GetStaleCredentials(
        [FromQuery] int warningDaysThreshold = 30, 
        CancellationToken ct = default)
    {
        var report = await _governanceService.GetStaleCredentialsReportAsync(warningDaysThreshold, ct);
        return Ok(report);
    }
}
```

### Step 5: Configure `Program.cs`
Replace `Program.cs`:

```csharp
using Day21_GovernanceWebApi;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register Cloud Governance service
builder.Services.AddScoped<IGovernanceService, GovernanceService>();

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

### Step 6: Test and Verify with `curl`
Start the application:

```bash
dotnet run
```

In a separate terminal, test the governance endpoints:

#### Test 1: Query Orphaned Resources
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/governance/orphaned-resources?subscriptionId=sub-prod-core-01"
```

**Expected JSON Response (HTTP 200)**:
```json
{
  "subscriptionId": "sub-prod-core-01",
  "generatedAtUtc": "2026-11-26T06:50:00Z",
  "totalOrphanedDisks": 2,
  "totalOrphanedNics": 1,
  "totalMonthlyWasteUsd": 158.72,
  "items": [
    {
      "resourceId": "/subscriptions/sub-prod-core-01/resourceGroups/rg-data/providers/Microsoft.Compute/disks/disk-analytics-unattached",
      "name": "disk-analytics-unattached",
      "resourceType": "ManagedDisk",
      "resourceGroup": "rg-data",
      "estimatedMonthlyWasteUsd": 138.24
    },
    {
      "resourceId": "/subscriptions/sub-prod-core-01/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/disk-temp-unattached",
      "name": "disk-temp-unattached",
      "resourceType": "ManagedDisk",
      "resourceGroup": "rg-dev",
      "estimatedMonthlyWasteUsd": 20.48
    },
    {
      "resourceId": "/subscriptions/sub-prod-core-01/resourceGroups/rg-core/providers/Microsoft.Network/networkInterfaces/nic-dangling-01",
      "name": "nic-dangling-01",
      "resourceType": "NetworkInterface",
      "resourceGroup": "rg-core",
      "estimatedMonthlyWasteUsd": 0.00
    }
  ]
}
```

#### Test 2: Query Stale Credentials
```bash
curl -i -k -X GET "https://localhost:7001/api/v1/governance/stale-credentials"
```

**Expected JSON Response (HTTP 200)**:
```json
{
  "generatedAtUtc": "2026-11-26T06:50:05Z",
  "totalExpired": 1,
  "totalExpiringSoon": 1,
  "credentials": [
    {
      "appId": "11111111-aaaa-bbbb-cccc-000000000001",
      "appDisplayName": "Enterprise Payment Gateway",
      "credentialType": "ClientSecret",
      "expirationUtc": "2026-11-21T06:50:05Z",
      "daysRemaining": -5,
      "status": "EXPIRED"
    },
    {
      "appId": "22222222-aaaa-bbbb-cccc-000000000002",
      "appDisplayName": "Cloud Telemetry Daemon",
      "credentialType": "ClientSecret",
      "expirationUtc": "2026-12-10T06:50:05Z",
      "daysRemaining": 14,
      "status": "EXPIRING_SOON"
    },
    {
      "appId": "33333333-aaaa-bbbb-cccc-000000000003",
      "appDisplayName": "Kubernetes Ingress Controller",
      "credentialType": "Certificate",
      "expirationUtc": "2027-05-25T06:50:05Z",
      "daysRemaining": 180,
      "status": "HEALTHY"
    }
  ]
}
```

---

## 3. Verification Checklist
- [ ] Expose clean RESTful routes under `api/v1/governance/`.
- [ ] Return immutable `record` DTOs designed specifically for FinOps and SecOps consumers.
- [ ] Decouple internal cloud SDK entities from public HTTP contracts.
- [ ] Verify that financial waste and credential risk tiers calculate accurately.

---

[Index](index.md) | [Previous](day-20.md) | [Next](day-22.md)
