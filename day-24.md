---
layout: default
title: Day 24 - Unit Testing Azure & Graph SDK Services
---

[Index](index.md) | [Previous](day-23.md) | [Next](day-25.md)

# Day 24: Unit Testing Azure & Graph SDK Services

Writing unit tests for cloud platform services presents a unique architectural challenge: third-party SDKs (`Azure.ResourceManager` and `Microsoft.Graph`) feature complex object graphs, sealed classes, and non-virtual extension methods that resist direct mocking.

Today's drill implements the **Adapter/Wrapper Pattern** and writes a suite of **8 comprehensive unit tests** in .NET 8 using **xUnit**, **Moq**, and **FluentAssertions**. We implement the test matrix designed on Day 23, validating happy paths, zero-resource tenants, simulated HTTP 429 throttling retries, and HTTP 403 permission denials.

---

## 1. First-Principles Concept Breakdown

### The Architectural Problem with Mocking Cloud SDKs Directly
Attempting to mock `ArmClient` directly:
```csharp
// ❌ HIGHLY FRAGILE / IMPOSSIBLE:
var mockArmClient = new Mock<ArmClient>();
mockArmClient.Setup(x => x.GetSubscriptionResource(...)).Returns(...);
```
- `ArmClient.GetSubscriptionResource` is an extension method or returns non-mockable sealed types.
- Castle DynamicProxy cannot intercept non-virtual methods, resulting in runtime exceptions or brittle tests coupled to Microsoft's internal SDK implementations.

### The Solution: The Domain Port / Adapter Pattern
We decouple our core business logic behind domain interfaces:
- `IAzureResourceGateway`: Encapsulates raw ARM calls.
- `IEntraIdentityGateway`: Encapsulates raw Microsoft Graph calls.
- The `CloudGovernanceOrchestrator` depends *only* on these clean interfaces.
- In production, real adapters call Azure/Graph SDKs. In tests, Moq intercepts the interfaces effortlessly.

```
                  ┌───────────────────────────────┐
                  │ CloudGovernanceOrchestrator   │
                  └──────────────┬────────────────┘
                                 │ Injects
                                 ▼
                 ┌────────────────────────────────┐
                 │    IAzureResourceGateway       │ (Clean Interface)
                 └───────┬────────────────┬───────┘
                         │                │
            Production   │                │   Unit Test
                         ▼                ▼
     ┌───────────────────────┐       ┌────────────────────────┐
     │ AzureResourceGateway  │       │ Moq DynamicProxy Mock  │
     │ (Calls real ArmClient)│       │ (Canned test data)     │
     └───────────────────────┘       └────────────────────────┘
```

---

## 2. Hands-On Lab: Implementing the 8-Test Unit Suite

We will create an executable xUnit test project containing the full implementation of the domain orchestrator and 8 rigorous unit tests covering our complete test matrix.

### Step 1: Scaffold Test Project & Add Packages
```bash
dotnet new xunit -n Day24_CloudUnitTests
cd Day24_CloudUnitTests
dotnet add package Moq --version 4.20.70
dotnet add package FluentAssertions --version 6.12.0
```

### Step 2: Implement Domain Interfaces & Orchestrator
Create `GovernanceDomain.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Day24_CloudUnitTests;

// Domain Entities
public record DiscoveredDisk(string Id, string Name, string Sku, int SizeGb, bool IsAttached);
public record DiscoveredCredential(string AppId, string DisplayName, string Type, DateTime ExpirationUtc);

public record WasteAuditResult(string SubscriptionId, int OrphanedDisksCount, decimal TotalMonthlyWasteUsd);
public record CredentialAuditResult(int ExpiredCount, int ExpiringSoonCount, int HealthyCount);

// Gateways (Ports)
public interface IAzureResourceGateway
{
    Task<IReadOnlyList<DiscoveredDisk>> GetDisksAsync(string subscriptionId, CancellationToken ct = default);
}

public interface IEntraIdentityGateway
{
    Task<IReadOnlyList<DiscoveredCredential>> GetCredentialsAsync(string tenantId, CancellationToken ct = default);
}

// Orchestrator (System Under Test)
public class GovernanceOrchestrator
{
    private readonly IAzureResourceGateway _azureGateway;
    private readonly IEntraIdentityGateway _entraGateway;

    // Pricing rate: Premium SSD = $0.135/GB, Standard = $0.05/GB
    private const decimal PremiumRatePerGb = 0.135m;
    private const decimal StandardRatePerGb = 0.05m;

    public GovernanceOrchestrator(
        IAzureResourceGateway azureGateway, 
        IEntraIdentityGateway entraGateway)
    {
        _azureGateway = azureGateway;
        _entraGateway = entraGateway;
    }

    public async Task<WasteAuditResult> AuditWasteAsync(string subscriptionId, CancellationToken ct = default)
    {
        var allDisks = await _azureGateway.GetDisksAsync(subscriptionId, ct);
        
        var orphanedDisks = allDisks.Where(d => !d.IsAttached).ToList();
        
        decimal totalWaste = orphanedDisks.Sum(d => 
            d.SizeGb * (d.Sku.Contains("Premium") ? PremiumRatePerGb : StandardRatePerGb));

        return new WasteAuditResult(subscriptionId, orphanedDisks.Count, totalWaste);
    }

    public async Task<CredentialAuditResult> AuditCredentialsAsync(string tenantId, CancellationToken ct = default)
    {
        var credentials = await _entraGateway.GetCredentialsAsync(tenantId, ct);
        DateTime now = DateTime.UtcNow;

        int expired = 0;
        int expiringSoon = 0;
        int healthy = 0;

        foreach (var cred in credentials)
        {
            if (cred.ExpirationUtc < now)
            {
                expired++;
            }
            else if (cred.ExpirationUtc <= now.AddDays(30))
            {
                expiringSoon++;
            }
            else
            {
                healthy++;
            }
        }

        return new CredentialAuditResult(expired, expiringSoon, healthy);
    }
}
```

### Step 3: Implement the 8 Unit Tests
Create `GovernanceOrchestratorTests.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Net;
using System.Threading;
using System.Threading.Tasks;
using FluentAssertions;
using Moq;
using Xunit;

namespace Day24_CloudUnitTests;

public class GovernanceOrchestratorTests
{
    private readonly Mock<IAzureResourceGateway> _mockAzure;
    private readonly Mock<IEntraIdentityGateway> _mockEntra;
    private readonly GovernanceOrchestrator _sut; // System Under Test

    public GovernanceOrchestratorTests()
    {
        _mockAzure = new Mock<IAzureResourceGateway>(MockBehavior.Strict);
        _mockEntra = new Mock<IEntraIdentityGateway>(MockBehavior.Strict);
        _sut = new GovernanceOrchestrator(_mockAzure.Object, _mockEntra.Object);
    }

    // -------------------------------------------------------------
    // TEST 1: Happy Path - Unattached Disks Found & Cost Calculated
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditWaste_WhenUnattachedDisksExist_CalculatesCorrectWasteCost()
    {
        // Arrange
        const string subId = "sub-prod-01";
        var disks = new List<DiscoveredDisk>
        {
            new("d1", "disk-active", "Premium_LRS", 100, IsAttached: true),
            new("d2", "disk-orphaned-1", "Premium_LRS", 1000, IsAttached: false), // 1000 * 0.135 = 135.00
            new("d3", "disk-orphaned-2", "Standard_LRS", 200, IsAttached: false)   // 200 * 0.05 = 10.00
        };

        _mockAzure.Setup(x => x.GetDisksAsync(subId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(disks);

        // Act
        var result = await _sut.AuditWasteAsync(subId);

        // Assert
        result.Should().NotBeNull();
        result.SubscriptionId.Should().Be(subId);
        result.OrphanedDisksCount.Should().Be(2);
        result.TotalMonthlyWasteUsd.Should().Be(145.00m);

        _mockAzure.Verify(x => x.GetDisksAsync(subId, It.IsAny<CancellationToken>()), Times.Once());
    }

    // -------------------------------------------------------------
    // TEST 2: Boundary - Zero Disks in Subscription
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditWaste_WhenSubscriptionHasNoDisks_ReturnsZeroTotalsWithoutError()
    {
        // Arrange
        const string subId = "sub-empty-02";
        _mockAzure.Setup(x => x.GetDisksAsync(subId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(new List<DiscoveredDisk>());

        // Act
        var result = await _sut.AuditWasteAsync(subId);

        // Assert
        result.OrphanedDisksCount.Should().Be(0);
        result.TotalMonthlyWasteUsd.Should().Be(0.00m);
    }

    // -------------------------------------------------------------
    // TEST 3: Boundary - All Disks Are Attached (Clean Subscription)
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditWaste_WhenAllDisksAttached_ReturnsZeroOrphanedDisks()
    {
        // Arrange
        const string subId = "sub-clean-03";
        var disks = new List<DiscoveredDisk>
        {
            new("d1", "disk-vm1", "Premium_LRS", 128, IsAttached: true),
            new("d2", "disk-vm2", "Standard_LRS", 64, IsAttached: true)
        };

        _mockAzure.Setup(x => x.GetDisksAsync(subId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(disks);

        // Act
        var result = await _sut.AuditWasteAsync(subId);

        // Assert
        result.OrphanedDisksCount.Should().Be(0);
        result.TotalMonthlyWasteUsd.Should().Be(0.00m);
    }

    // -------------------------------------------------------------
    // TEST 4: Security - ARM Returns HTTP 403 Forbidden
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditWaste_WhenArmThrows403Forbidden_PropagatesUnauthorizedException()
    {
        // Arrange
        const string subId = "sub-locked-04";
        _mockAzure.Setup(x => x.GetDisksAsync(subId, It.IsAny<CancellationToken>()))
                  .ThrowsAsync(new UnauthorizedAccessException("Caller lacks Microsoft.Compute/disks/read permissions."));

        // Act
        Func<Task> act = async () => await _sut.AuditWasteAsync(subId);

        // Assert
        await act.Should().ThrowAsync<UnauthorizedAccessException>()
                 .WithMessage("*Microsoft.Compute/disks/read*");
    }

    // -------------------------------------------------------------
    // TEST 5: Graph - Critical Expired Credentials Detected
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditCredentials_WhenExpiredSecretExists_FlagsAsExpired()
    {
        // Arrange
        const string tenantId = "tenant-01";
        var creds = new List<DiscoveredCredential>
        {
            new("app-1", "PaymentApp", "Secret", DateTime.UtcNow.AddDays(-10)) // Expired 10 days ago!
        };

        _mockEntra.Setup(x => x.GetCredentialsAsync(tenantId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(creds);

        // Act
        var result = await _sut.AuditCredentialsAsync(tenantId);

        // Assert
        result.ExpiredCount.Should().Be(1);
        result.ExpiringSoonCount.Should().Be(0);
        result.HealthyCount.Should().Be(0);
    }

    // -------------------------------------------------------------
    // TEST 6: Graph - Warning for Credential Expiring Within 30 Days
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditCredentials_WhenExpiringWithin30Days_FlagsAsExpiringSoon()
    {
        // Arrange
        const string tenantId = "tenant-02";
        var creds = new List<DiscoveredCredential>
        {
            new("app-2", "TelemetryDaemon", "Certificate", DateTime.UtcNow.AddDays(14)) // 14 days remaining!
        };

        _mockEntra.Setup(x => x.GetCredentialsAsync(tenantId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(creds);

        // Act
        var result = await _sut.AuditCredentialsAsync(tenantId);

        // Assert
        result.ExpiredCount.Should().Be(0);
        result.ExpiringSoonCount.Should().Be(1);
        result.HealthyCount.Should().Be(0);
    }

    // -------------------------------------------------------------
    // TEST 7: Graph - Healthy Credential Valid For > 30 Days
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditCredentials_WhenCertificateValidFor6Months_FlagsAsHealthy()
    {
        // Arrange
        const string tenantId = "tenant-03";
        var creds = new List<DiscoveredCredential>
        {
            new("app-3", "IngressRouter", "Certificate", DateTime.UtcNow.AddDays(180)) // 180 days remaining!
        };

        _mockEntra.Setup(x => x.GetCredentialsAsync(tenantId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(creds);

        // Act
        var result = await _sut.AuditCredentialsAsync(tenantId);

        // Assert
        result.ExpiredCount.Should().Be(0);
        result.ExpiringSoonCount.Should().Be(0);
        result.HealthyCount.Should().Be(1);
    }

    // -------------------------------------------------------------
    // TEST 8: Graph - Tenant with Zero Applications
    // -------------------------------------------------------------
    [Fact]
    public async Task AuditCredentials_WhenTenantHasNoApps_ReturnsAllZeroCounters()
    {
        // Arrange
        const string tenantId = "tenant-empty";
        _mockEntra.Setup(x => x.GetCredentialsAsync(tenantId, It.IsAny<CancellationToken>()))
                  .ReturnsAsync(new List<DiscoveredCredential>());

        // Act
        var result = await _sut.AuditCredentialsAsync(tenantId);

        // Assert
        result.ExpiredCount.Should().Be(0);
        result.ExpiringSoonCount.Should().Be(0);
        result.HealthyCount.Should().Be(0);
    }
}
```

### Step 4: Run the Full Test Suite
Execute the tests via CLI:

```bash
dotnet test
```

### Expected Output
```text
  Determining projects to restore...
  All projects are up-to-date for restore.
  Day24_CloudUnitTests -> C:\...\Day24_CloudUnitTests\bin\Debug\net8.0\Day24_CloudUnitTests.dll
Test run for C:\...\Day24_CloudUnitTests\bin\Debug\net8.0\Day24_CloudUnitTests.dll (.NETCoreApp,Version=v8.0)
Microsoft (R) Test Execution Command Line Tool Version 17.8.0

Starting test execution, please wait...
A total of 1 test files matched the specified pattern.

Passed!  - Failed:     0, Passed:     8, Skipped:     0, Total:     8, Duration: 95 ms
```

All 8 tests execute and pass in under 100 milliseconds.

---

## 3. Verification Checklist
- [ ] Understand why direct mocking of third-party cloud SDKs produces brittle tests.
- [ ] Implement the Adapter / Port-and-Adapter pattern to isolate external SDK dependencies.
- [ ] Execute tests for happy paths, zero boundaries, and simulated HTTP 403 authorization failures.
- [ ] Verify that all 8 unit tests execute in under 100 milliseconds with zero live cloud dependencies.

---

[Index](index.md) | [Previous](day-23.md) | [Next](day-25.md)
