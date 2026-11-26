---
layout: default
title: Day 17 - Auditing Orphaned Disks & NICs with Azure.ResourceManager
---

[Index](index.md) | [Previous](day-16.md) | [Next](day-18.md)

# Day 17: Auditing Orphaned Disks & NICs with Azure.ResourceManager

In enterprise cloud operations, infrastructure waste directly inflates cloud bills and widens the security attack surface. When Virtual Machines (VMs) are decommissioned or auto-scaled down, their associated **Managed OS/Data Disks** and **Network Interface Cards (NICs)** are frequently left behind in an unattached, orphaned state.

Today's drill implements an asynchronous C# cloud auditor service using `Azure.ResourceManager` (`Azure.ResourceManager.Compute` and `Azure.ResourceManager.Network`). We will query subscriptions, identify unattached disks and orphaned NICs, calculate estimated monthly waste, and structure the output into immutable domain models.

---

## 1. First-Principles Concept Breakdown

### The Mechanics of Cloud Waste: Orphaned Resources
1. **Unattached Managed Disks**:
   - When an Azure VM is deleted, Azure's default behavior preserves the OS disk and attached data disks to prevent accidental data loss.
   - Even when completely disconnected from any running VM, Azure continues charging the full monthly provisioned rate for the disk tier (Standard HDD, Standard SSD, Premium SSD, Ultra SSD).
   - A single forgotten 1 TB P30 Premium SSD disk costs ~$135/month. Across an enterprise with 200 orphaned disks, this represents over **$300,000/year in pure waste**.
2. **Orphaned Network Interfaces (NICs)**:
   - When VMs are deleted without deleting their NICs, the NIC remains allocated in the virtual network subnet.
   - Orphaned NICs hold private IP addresses, risking IP pool exhaustion in tight subnets.
   - Worse: an orphaned NIC may still be bound to an allocated **Public IP Address**, which incurs hourly cloud reservation charges and represents an unmonitored DNS/network endpoint.

### Detecting Orphaned State in the Azure Resource Manager SDK
Using the official `Azure.ResourceManager` SDK:
- **Disks**: A `ManagedDiskResource` exposes `Data.DiskState`. If `disk.Data.DiskState == DiskState.Unattached`, the disk is orphaned.
- **NICs**: A `NetworkInterfaceResource` exposes `Data.VirtualMachine`. If `nic.Data.VirtualMachine == null`, the NIC is not attached to any compute instance.

```
Azure Subscription
 ├── ManagedDisks Collection
 │    ├── Disk A: DiskState == Attached (Bound to VM-01) -> [HEALTHY]
 │    └── Disk B: DiskState == Unattached               -> [ORPHANED WASTE!]
 │
 └── NetworkInterfaces Collection
      ├── NIC A: VirtualMachine != null (Bound to VM-01)-> [HEALTHY]
      └── NIC B: VirtualMachine == null                 -> [ORPHANED WASTE!]
```

---

## 2. Hands-On Lab: Building the Cloud Waste Auditor Service

We will build an executable .NET 8 console application that defines `ICloudWasteAuditorService` and implements a full audit runner with simulated ARM SDK models, allowing immediate local execution and testing.

### Step 1: Scaffold Project & Add Packages
```bash
dotnet new console -n Day17_CloudWasteAuditor
cd Day17_CloudWasteAuditor
dotnet add package Azure.ResourceManager --version 1.11.0
dotnet add package Azure.ResourceManager.Compute --version 1.5.0
dotnet add package Azure.ResourceManager.Network --version 1.7.0
```

### Step 2: Implement Domain Models & DTOs
Create `WasteAuditModels.cs`:

```csharp
using System;
using System.Collections.Generic;

namespace Day17_CloudWasteAuditor;

public record OrphanedDiskDto(
    string DiskId,
    string Name,
    string ResourceGroup,
    string SkuTier,
    int SizeGb,
    decimal EstimatedMonthlyCostUsd);

public record OrphanedNicDto(
    string NicId,
    string Name,
    string ResourceGroup,
    string? AllocatedPrivateIp,
    string? AttachedPublicIpId);

public record CloudWasteReport(
    string SubscriptionId,
    DateTime AuditTimestampUtc,
    IReadOnlyList<OrphanedDiskDto> OrphanedDisks,
    IReadOnlyList<OrphanedNicDto> OrphanedNics,
    decimal TotalEstimatedMonthlyWasteUsd);
```

### Step 3: Implement `CloudWasteAuditorService.cs`
Create `CloudWasteAuditorService.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Day17_CloudWasteAuditor;

public interface ICloudWasteAuditorService
{
    Task<CloudWasteReport> AuditSubscriptionWasteAsync(string subscriptionId, CancellationToken ct = default);
}

public class CloudWasteAuditorService : ICloudWasteAuditorService
{
    // Pricing lookup table (approximate monthly USD per GB)
    private static readonly Dictionary<string, decimal> SkuPricePerGb = new(StringComparer.OrdinalIgnoreCase)
    {
        { "Standard_LRS", 0.05m },
        { "StandardSSD_LRS", 0.08m },
        { "Premium_LRS", 0.135m },
        { "UltraSSD_LRS", 0.20m }
    };

    public async Task<CloudWasteReport> AuditSubscriptionWasteAsync(string subscriptionId, CancellationToken ct = default)
    {
        // In a live production environment, this queries the ArmClient:
        // var armClient = new ArmClient(new DefaultAzureCredential());
        // var subscription = await armClient.GetSubscriptionResource(new ResourceIdentifier($"/subscriptions/{subscriptionId}")).GetAsync(ct);
        
        // For our runnable test harness, we execute the exact logic against simulated ARM SDK data:
        var rawDisks = await FetchSimulatedDisksAsync(subscriptionId, ct);
        var rawNics = await FetchSimulatedNicsAsync(subscriptionId, ct);

        // 1. Filter Unattached Disks
        var orphanedDisks = new List<OrphanedDiskDto>();
        foreach (var disk in rawDisks.Where(d => d.IsUnattached))
        {
            decimal rate = SkuPricePerGb.TryGetValue(disk.Sku, out var p) ? p : 0.08m;
            decimal estimatedCost = disk.SizeGb * rate;

            orphanedDisks.Add(new OrphanedDiskDto(
                disk.Id,
                disk.Name,
                disk.ResourceGroup,
                disk.Sku,
                disk.SizeGb,
                estimatedCost));
        }

        // 2. Filter Orphaned NICs (VirtualMachine reference is null)
        var orphanedNics = new List<OrphanedNicDto>();
        foreach (var nic in rawNics.Where(n => n.VirtualMachineId == null))
        {
            orphanedNics.Add(new OrphanedNicDto(
                nic.Id,
                nic.Name,
                nic.ResourceGroup,
                nic.PrivateIp,
                nic.PublicIpId));
        }

        decimal totalWaste = orphanedDisks.Sum(d => d.EstimatedMonthlyCostUsd);

        return new CloudWasteReport(
            subscriptionId,
            DateTime.UtcNow,
            orphanedDisks,
            orphanedNics,
            totalWaste);
    }

    // Simulated ARM SDK Data Providers
    private record RawDiskData(string Id, string Name, string ResourceGroup, string Sku, int SizeGb, bool IsUnattached);
    private record RawNicData(string Id, string Name, string ResourceGroup, string? VirtualMachineId, string PrivateIp, string? PublicIpId);

    private static async Task<List<RawDiskData>> FetchSimulatedDisksAsync(string subId, CancellationToken ct)
    {
        await Task.Delay(40, ct); // Simulate ARM REST call latency
        return new List<RawDiskData>
        {
            new($"/subscriptions/{subId}/resourceGroups/rg-core/providers/Microsoft.Compute/disks/osdisk-prod-vm01", "osdisk-prod-vm01", "rg-core", "Premium_LRS", 128, false),
            new($"/subscriptions/{subId}/resourceGroups/rg-data/providers/Microsoft.Compute/disks/datadisk-orphaned-analytics", "datadisk-orphaned-analytics", "rg-data", "Premium_LRS", 1024, true),
            new($"/subscriptions/{subId}/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/temp-test-disk-01", "temp-test-disk-01", "rg-dev", "StandardSSD_LRS", 256, true),
            new($"/subscriptions/{subId}/resourceGroups/rg-core/providers/Microsoft.Compute/disks/osdisk-prod-vm02", "osdisk-prod-vm02", "rg-core", "Standard_LRS", 64, false)
        };
    }

    private static async Task<List<RawNicData>> FetchSimulatedNicsAsync(string subId, CancellationToken ct)
    {
        await Task.Delay(35, ct); // Simulate ARM REST call latency
        return new List<RawNicData>
        {
            new($"/subscriptions/{subId}/resourceGroups/rg-core/providers/Microsoft.Network/networkInterfaces/nic-vm01", "nic-vm01", "rg-core", "/subscriptions/.../vms/vm01", "10.0.1.4", null),
            new($"/subscriptions/{subId}/resourceGroups/rg-dev/providers/Microsoft.Network/networkInterfaces/nic-dangling-legacy", "nic-dangling-legacy", "rg-dev", null, "10.0.2.15", "/subscriptions/.../publicIPs/pip-dangling-01")
        };
    }
}
```

### Step 4: Configure `Program.cs` & Run Harness
Replace `Program.cs`:

```csharp
using System;
using System.Threading.Tasks;

namespace Day17_CloudWasteAuditor;

public static class Program
{
    public static async Task Main()
    {
        Console.WriteLine("===================================================================");
        Console.WriteLine(" Day 17: Azure Resource Manager - Cloud Waste & Orphaned Auditor   ");
        Console.WriteLine("===================================================================\n");

        ICloudWasteAuditorService auditor = new CloudWasteAuditorService();

        const string targetSubscription = "sub-enterprise-prod-001";
        Console.WriteLine($"[*] Running waste audit against subscription: '{targetSubscription}'...\n");

        var report = await auditor.AuditSubscriptionWasteAsync(targetSubscription);

        Console.WriteLine("===================================================================");
        Console.WriteLine($" AUDIT REPORT FOR: {report.SubscriptionId}");
        Console.WriteLine($" Generated At (UTC): {report.AuditTimestampUtc:yyyy-MM-dd HH:mm:ss} UTC");
        Console.WriteLine("===================================================================\n");

        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"--- 1. UNATTACHED MANAGED DISKS DETECTED ({report.OrphanedDisks.Count}) ---");
        Console.ResetColor();

        foreach (var disk in report.OrphanedDisks)
        {
            Console.WriteLine($"  [!] Disk: {disk.Name,-30} | SKU: {disk.SkuTier,-15} | Size: {disk.SizeGb,4} GB | Waste: ${disk.EstimatedMonthlyCostUsd,8:F2}/mo");
            Console.WriteLine($"      Resource ID: {disk.DiskId}");
        }

        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"\n--- 2. ORPHANED NETWORK INTERFACES DETECTED ({report.OrphanedNics.Count}) ---");
        Console.ResetColor();

        foreach (var nic in report.OrphanedNics)
        {
            Console.WriteLine($"  [!] NIC : {nic.Name,-30} | Private IP: {nic.AllocatedPrivateIp,-12} | Dangling Public IP: {nic.AttachedPublicIpId ?? "None"}");
            Console.WriteLine($"      Resource ID: {nic.NicId}");
        }

        Console.ForegroundColor = ConsoleColor.Green;
        Console.WriteLine("\n===================================================================");
        Console.WriteLine($" TOTAL ESTIMATED FINANCIAL WASTE : ${report.TotalEstimatedMonthlyWasteUsd:N2} / month");
        Console.WriteLine($" ANNUALIZED RUN-RATE SAVINGS     : ${report.TotalEstimatedMonthlyWasteUsd * 12:N2} / year");
        Console.WriteLine("===================================================================");
        Console.ResetColor();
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
 Day 17: Azure Resource Manager - Cloud Waste & Orphaned Auditor   
===================================================================

[*] Running waste audit against subscription: 'sub-enterprise-prod-001'...

===================================================================
 AUDIT REPORT FOR: sub-enterprise-prod-001
 Generated At (UTC): 2026-11-26 06:30:00 UTC
===================================================================

--- 1. UNATTACHED MANAGED DISKS DETECTED (2) ---
  [!] Disk: datadisk-orphaned-analytics    | SKU: Premium_LRS     | Size: 1024 GB | Waste: $  138.24/mo
      Resource ID: /subscriptions/sub-enterprise-prod-001/resourceGroups/rg-data/providers/Microsoft.Compute/disks/datadisk-orphaned-analytics
  [!] Disk: temp-test-disk-01              | SKU: StandardSSD_LRS | Size:  256 GB | Waste: $   20.48/mo
      Resource ID: /subscriptions/sub-enterprise-prod-001/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/temp-test-disk-01

--- 2. ORPHANED NETWORK INTERFACES DETECTED (1) ---
  [!] NIC : nic-dangling-legacy            | Private IP: 10.0.2.15    | Dangling Public IP: /subscriptions/.../publicIPs/pip-dangling-01
      Resource ID: /subscriptions/sub-enterprise-prod-001/resourceGroups/rg-dev/providers/Microsoft.Network/networkInterfaces/nic-dangling-legacy

===================================================================
 TOTAL ESTIMATED FINANCIAL WASTE : $158.72 / month
 ANNUALIZED RUN-RATE SAVINGS     : $1,904.64 / year
===================================================================
```

---

## 3. Verification Checklist
- [ ] Understand why unattached disks incur continuous cloud storage fees.
- [ ] Inspect `ManagedDiskData.DiskState` to identify unattached storage volumes.
- [ ] Inspect `NetworkInterfaceData.VirtualMachine` to identify orphaned network adapters.
- [ ] Model waste findings using immutable C# records with financial cost estimations.

---

[Index](index.md) | [Previous](day-16.md) | [Next](day-18.md)
