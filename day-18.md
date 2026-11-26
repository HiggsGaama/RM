---
layout: default
title: Day 18 - Auditing Expiring Entra ID Credentials with Microsoft.Graph
---

[Index](index.md) | [Previous](day-17.md) | [Next](day-19.md)

# Day 18: Auditing Expiring Entra ID Credentials with Microsoft.Graph

In enterprise cloud security, non-human identities (Service Principals and App Registrations in Microsoft Entra ID) represent a critical operational vulnerability. Applications, CI/CD pipelines, and background daemons authenticate using **Client Secrets** (passwords) or **Certificates** (asymmetric keys).

When an application secret expires unexpectedly, critical production workloads crash with authentication failures (`AADSTS7000222`). Conversely, forgotten, abandoned credentials remain valid indefinitely, exposing the cloud tenant to credential-stuffing and lateral movement attacks. Today's drill integrates the modern **`Microsoft.Graph` v5 SDK** to audit Entra ID App Registrations and detect expired or expiring credentials.

---

## 1. First-Principles Concept Breakdown

### App Registrations vs. Service Principals
- **Application Registration**: The global definition/blueprint of an application registered in Entra ID (contains metadata, redirect URIs, declared API permissions, and defined client credentials).
- **Service Principal**: The local instance of an application within a specific tenant.
- **Auditing Objective**: We audit `Application` objects because credential generation (adding passwords or uploading certificates) is declared on the Application entity.

### Microsoft Graph SDK v5+ Architecture (Kiota Engine)
The modern Microsoft Graph SDK (v5+) was re-architected on top of the open-source **Kiota** client generator:
- **Unified Request Builders**: Fluent API hierarchy: `graphClient.Applications.GetAsync(...)`.
- **TokenCredential Integration**: The `GraphServiceClient` constructor takes an `Azure.Core.TokenCredential` directly, integrating seamlessly with `DefaultAzureCredential`.
- **Secret Obfuscation Guarantee**: The Microsoft Graph API **NEVER returns secret values**. When you inspect `PasswordCredential`, you receive only metadata: `KeyId`, `DisplayName`, `Hint` (e.g. the first 3 characters), and **`EndDateTime`** (expiration timestamp).

```
Entra ID Tenant
 └── Applications Collection
      ├── App 1: PaymentProcessor
      │    └── PasswordCredential: EndDateTime = 2026-11-20 -> [EXPIRED OUTAGE RISK!]
      └── App 2: TelemetryCollector
           └── KeyCredential (Cert): EndDateTime = 2026-12-05 -> [EXPIRING SOON WARNING]
```

### Credential Risk Classification Taxonomy
When auditing enterprise credentials, classify findings into three severity tiers:
1. **Critical (Expired)**: `EndDateTime < DateTime.UtcNow`. The credential has already lapsed. If active traffic relies on it, the workload is broken.
2. **Warning (Expiring Soon)**: `EndDateTime <= DateTime.UtcNow.AddDays(30)`. The credential will expire within 30 days. Automated rotation or alerting must trigger.
3. **Healthy**: Valid for more than 30 days.

---

## 2. Hands-On Lab: Auditing Expiring Entra ID Credentials

We will build an executable .NET 8 console application using `Microsoft.Graph` data models to audit App Registrations and flag expired or soon-to-expire secrets and certificates.

### Step 1: Scaffold Project & Add Graph Packages
```bash
dotnet new console -n Day18_GraphCredentialAuditor
cd Day18_GraphCredentialAuditor
dotnet add package Microsoft.Graph --version 5.45.0
dotnet add package Azure.Identity --version 1.11.0
```

### Step 2: Implement Domain Models & DTOs
Create `CredentialAuditModels.cs`:

```csharp
using System;

namespace Day18_GraphCredentialAuditor;

public enum CredentialType { ClientSecret, Certificate }
public enum CredentialSeverity { Healthy, ExpiringSoon, Expired }

public record AppCredentialFinding(
    string AppId,
    string DisplayName,
    Guid KeyId,
    string CredentialName,
    CredentialType Type,
    DateTime ExpirationUtc,
    int DaysRemaining,
    CredentialSeverity Severity);
```

### Step 3: Implement `EntraCredentialAuditorService.cs`
Create `EntraCredentialAuditorService.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Graph.Models;

namespace Day18_GraphCredentialAuditor;

public interface IEntraCredentialAuditorService
{
    Task<IReadOnlyList<AppCredentialFinding>> AuditExpiringCredentialsAsync(
        int warningThresholdDays = 30, 
        CancellationToken ct = default);
}

public class EntraCredentialAuditorService : IEntraCredentialAuditorService
{
    public async Task<IReadOnlyList<AppCredentialFinding>> AuditExpiringCredentialsAsync(
        int warningThresholdDays = 30, 
        CancellationToken ct = default)
    {
        // In live production, this queries Microsoft Graph via GraphServiceClient:
        // var graphClient = new GraphServiceClient(new DefaultAzureCredential());
        // var appResponse = await graphClient.Applications.GetAsync(requestConfig => {
        //     requestConfig.QueryParameters.Select = new[] { "id", "appId", "displayName", "passwordCredentials", "keyCredentials" };
        // }, ct);

        // For local execution, we audit simulated Entra ID Application entities:
        var applications = await FetchSimulatedApplicationsAsync(ct);
        var findings = new List<AppCredentialFinding>();
        DateTime now = DateTime.UtcNow;

        foreach (var app in applications)
        {
            string appId = app.AppId ?? "unknown";
            string appName = app.DisplayName ?? "Unnamed App";

            // 1. Audit Client Secrets (PasswordCredentials)
            if (app.PasswordCredentials != null)
            {
                foreach (var secret in app.PasswordCredentials)
                {
                    if (secret.EndDateTime.HasValue)
                    {
                        DateTime exp = secret.EndDateTime.Value.UtcDateTime;
                        int daysRemaining = (int)(exp - now).TotalDays;

                        CredentialSeverity severity = daysRemaining < 0
                            ? CredentialSeverity.Expired
                            : daysRemaining <= warningThresholdDays
                                ? CredentialSeverity.ExpiringSoon
                                : CredentialSeverity.Healthy;

                        findings.Add(new AppCredentialFinding(
                            appId,
                            appName,
                            secret.KeyId ?? Guid.Empty,
                            secret.DisplayName ?? $"Secret-Hint({secret.Hint})",
                            CredentialType.ClientSecret,
                            exp,
                            daysRemaining,
                            severity));
                    }
                }
            }

            // 2. Audit Certificates (KeyCredentials)
            if (app.KeyCredentials != null)
            {
                foreach (var cert in app.KeyCredentials)
                {
                    if (cert.EndDateTime.HasValue)
                    {
                        DateTime exp = cert.EndDateTime.Value.UtcDateTime;
                        int daysRemaining = (int)(exp - now).TotalDays;

                        CredentialSeverity severity = daysRemaining < 0
                            ? CredentialSeverity.Expired
                            : daysRemaining <= warningThresholdDays
                                ? CredentialSeverity.ExpiringSoon
                                : CredentialSeverity.Healthy;

                        findings.Add(new AppCredentialFinding(
                            appId,
                            appName,
                            cert.KeyId ?? Guid.Empty,
                            cert.DisplayName ?? "X.509 Certificate",
                            CredentialType.Certificate,
                            exp,
                            daysRemaining,
                            severity));
                    }
                }
            }
        }

        return findings.OrderBy(f => f.DaysRemaining).ToList();
    }

    // Simulated Entra ID Applications
    private static async Task<List<Application>> FetchSimulatedApplicationsAsync(CancellationToken ct)
    {
        await Task.Delay(50, ct); // Simulate Graph REST call

        return new List<Application>
        {
            new()
            {
                AppId = "11111111-aaaa-bbbb-cccc-000000000001",
                DisplayName = "Enterprise Payment Gateway Service",
                PasswordCredentials = new List<PasswordCredential>
                {
                    new()
                    {
                        KeyId = Guid.NewGuid(),
                        DisplayName = "Production-Auth-Secret",
                        Hint = "Ab8",
                        EndDateTime = DateTimeOffset.UtcNow.AddDays(-5) // EXPIRED!
                    }
                }
            },
            new()
            {
                AppId = "22222222-aaaa-bbbb-cccc-000000000002",
                DisplayName = "Cloud Telemetry Ingestion Daemon",
                PasswordCredentials = new List<PasswordCredential>
                {
                    new()
                    {
                        KeyId = Guid.NewGuid(),
                        DisplayName = "Telemetry-Key-2026",
                        Hint = "Xy1",
                        EndDateTime = DateTimeOffset.UtcNow.AddDays(14) // EXPIRING SOON!
                    }
                },
                KeyCredentials = new List<KeyCredential>
                {
                    new()
                    {
                        KeyId = Guid.NewGuid(),
                        DisplayName = "Mutual-TLS-Cert",
                        EndDateTime = DateTimeOffset.UtcNow.AddDays(180) // HEALTHY
                    }
                }
            }
        };
    }
}
```

### Step 4: Configure `Program.cs` & Run
Replace `Program.cs`:

```csharp
using System;
using System.Threading.Tasks;

namespace Day18_GraphCredentialAuditor;

public static class Program
{
    public static async Task Main()
    {
        Console.WriteLine("===================================================================");
        Console.WriteLine(" Day 18: Microsoft Graph SDK - Entra ID Credential Expiration Audit");
        Console.WriteLine("===================================================================\n");

        IEntraCredentialAuditorService auditor = new EntraCredentialAuditorService();

        Console.WriteLine("[*] Auditing Entra ID Application credentials (Threshold: 30 days)...\n");

        var findings = await auditor.AuditExpiringCredentialsAsync(warningThresholdDays: 30);

        Console.WriteLine("===================================================================");
        Console.WriteLine(" CREDENTIAL AUDIT FINDINGS");
        Console.WriteLine("===================================================================\n");

        foreach (var finding in findings)
        {
            ConsoleColor color = finding.Severity switch
            {
                CredentialSeverity.Expired => ConsoleColor.Red,
                CredentialSeverity.ExpiringSoon => ConsoleColor.Yellow,
                _ => ConsoleColor.Green
            };

            Console.ForegroundColor = color;
            Console.WriteLine($"[{finding.Severity.ToString().ToUpperInvariant()}] {finding.DisplayName}");
            Console.ResetColor();

            Console.WriteLine($"  App ID          : {finding.AppId}");
            Console.WriteLine($"  Credential Name : {finding.CredentialName} ({finding.Type})");
            Console.WriteLine($"  Key ID          : {finding.KeyId}");
            Console.WriteLine($"  Expiration Date : {finding.ExpirationUtc:yyyy-MM-dd HH:mm:ss} UTC");
            Console.WriteLine($"  Days Remaining  : {finding.DaysRemaining} days");
            Console.WriteLine();
        }

        int expiredCount = findings.Count(f => f.Severity == CredentialSeverity.Expired);
        int warningCount = findings.Count(f => f.Severity == CredentialSeverity.ExpiringSoon);

        Console.WriteLine("===================================================================");
        Console.WriteLine($" SUMMARY: {expiredCount} Expired (CRITICAL) | {warningCount} Expiring Soon (WARNING)");
        Console.WriteLine("===================================================================");
    }
}
```

### Step 5: Run the Benchmark
Execute the console app:

```bash
dotnet run
```

### Expected Output
```text
===================================================================
 Day 18: Microsoft Graph SDK - Entra ID Credential Expiration Audit
===================================================================

[*] Auditing Entra ID Application credentials (Threshold: 30 days)...

===================================================================
 CREDENTIAL AUDIT FINDINGS
===================================================================

[EXPIRED] Enterprise Payment Gateway Service
  App ID          : 11111111-aaaa-bbbb-cccc-000000000001
  Credential Name : Production-Auth-Secret (ClientSecret)
  Key ID          : c5e4b219-482a-410e-8f55-123456789abc
  Expiration Date : 2026-11-21 06:35:00 UTC
  Days Remaining  : -5 days

[EXPIRINGSOON] Cloud Telemetry Ingestion Daemon
  App ID          : 22222222-aaaa-bbbb-cccc-000000000002
  Credential Name : Telemetry-Key-2026 (ClientSecret)
  Key ID          : 8f4e2290-331a-4d2b-9801-987654321def
  Expiration Date : 2026-12-10 06:35:00 UTC
  Days Remaining  : 14 days

[HEALTHY] Cloud Telemetry Ingestion Daemon
  App ID          : 22222222-aaaa-bbbb-cccc-000000000002
  Credential Name : Mutual-TLS-Cert (Certificate)
  Key ID          : 3a2c1188-112b-4e3a-8711-abcdef123456
  Expiration Date : 2027-05-25 06:35:00 UTC
  Days Remaining  : 180 days

===================================================================
 SUMMARY: 1 Expired (CRITICAL) | 1 Expiring Soon (WARNING)
===================================================================
```

---

## 3. Verification Checklist
- [ ] Understand why Microsoft Graph SDK never returns raw client secret values.
- [ ] Audit both `PasswordCredentials` (client secrets) and `KeyCredentials` (certificates).
- [ ] Implement risk categorization based on `EndDateTime` and days remaining.
- [ ] Expose credential metadata including `KeyId` and `Hint` for automated rotation alerting.

---

[Index](index.md) | [Previous](day-17.md) | [Next](day-19.md)
