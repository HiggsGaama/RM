---
layout: default
title: Day 69 - System Design Drill 1: Rate-Limited Multi-Tenant Auditing Engine in .NET 8
---

[Index](index.md) | [Previous](day-68.md) | [Next](day-70.md)

# Day 69: System Design Drill 1: Rate-Limited Multi-Tenant Auditing Engine in .NET 8

In Principal Cloud Architect interviews, candidates are tested on their ability to design large-scale, fault-tolerant distributed engines. A classic real-world challenge is designing an **Enterprise Cloud Governance Auditing Engine**: scanning hundreds of Azure subscriptions across dozens of customer tenants without crashing downstream cloud APIs or triggering rate-limit storms.

Today's drill conducts an end-to-end System Design for a **Rate-Limited Multi-Tenant Auditing Engine in .NET 8**, complete with requirements analysis, Mermaid architecture diagrams, and a production C# implementation snippet.

---

## 1. System Design Requirements

### Functional Requirements
1. **Multi-Tenant Auditing**: Audit 50+ independent customer tenants across 500+ Azure subscriptions.
2. **Resource Scans**: Detect unattached managed disks, orphaned NICs, unassociated Public IPs, and expiring Entra ID credentials.
3. **Daily SLA**: Complete full daily audit of all 500 subscriptions within **30 minutes**.
4. **Export & Reporting**: Provide real-time progress tracking and store immutable audit records for FinOps dashboards.

### Non-Functional Requirements
1. **Rate-Limit Resilience**: Azure Resource Manager enforces a hard limit of **12,000 read requests per hour** per subscription; Microsoft Graph enforces **Tokens-Per-Minute quotas**. The engine must NEVER trigger persistent HTTP 429 throttling.
2. **Tenant Data Isolation**: Complete zero-trust isolation—tenant A must never see tenant B's cloud assets or telemetry.
3. **Throughput & Latency**: P99 query latency $< 250\text{ms}$ for cached audit reports via Redis distributed caching.

---

## 2. High-Level System Architecture

```mermaid
graph TD
    Scheduler["Hangfire / Scheduled Cron"] -->|Dispatch Daily Audit| Orch["Audit Orchestrator Service (.NET 8)"]
    
    subgraph "Ingestion & Tenant Partitioning"
        Orch -->|Enqueues Subscriptions| Chan["Bounded System.Threading.Channels.Channel"]
        Chan -->|Dispatches Work| WP["Worker Pool (SemaphoreSlim Concurrency)"]
    end

    subgraph "Rate Limiting & Resilience Layer"
        WP -->|Request Permit| RL["Token Bucket Rate Limiter (Per Tenant)"]
        RL -->|Permit Granted| Polly["Polly v8 Resilience Pipeline"]
        Polly -->|Exponential Backoff + Jitter| ARM["Azure Resource Manager API"]
        Polly -->|Retry-After Header Parsing| Graph["Microsoft Graph API"]
    end

    subgraph "Persistence & Caching"
        WP -->|Write Audit Record| Cosmos["Azure Cosmos DB (PartitionKey: /tenantId)"]
        WP -->|Cache Summary (TTL 24h)| Redis["Azure Cache for Redis"]
    end
```

### Architectural Highlights
1. **Bounded Memory Queues (`System.Threading.Channels`)**: Prevents out-of-memory crashes by backpressuring the orchestrator if downstream workers fall behind.
2. **Per-Tenant Token Bucket Rate Limiting**: Each customer tenant has an independent in-memory rate limiter ensuring compliance with tenant-specific API limits.
3. **Polly v8 Resilience Pipelines**: Automatically parses `Retry-After` HTTP headers on transient 429 responses and executes decorrelated jitter backoff.
4. **Cosmos DB Partitioning**: Partitioned by `/tenantId` to ensure hardware-level multi-tenant data isolation and linear horizontal scaling.

---

## 3. Hands-On Lab: Production C# .NET 8 Multi-Tenant Rate Limiter

We will implement the core concurrent, rate-limited processing engine in C# .NET 8.

### Implementation: `MultiTenantAuditEngine.cs`

```csharp
// ==============================================================================
// Multi-Tenant Rate-Limited Auditing Engine in .NET 8
// Demonstrates:
// 1. Thread-safe Token Bucket Rate Limiting per Tenant.
// 2. High-throughput bounded Channel consumer pool.
// 3. Graceful concurrency control using SemaphoreSlim.
// ==============================================================================
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Channels;
using System.Threading.Tasks;

public record AuditTarget(string TenantId, string SubscriptionId);
public record AuditResult(string SubscriptionId, int OrphanedDisksCount, decimal MonthlyWasteUsd);

public class TenantTokenBucket
{
    private readonly int _maxTokens;
    private readonly double _refillRatePerSecond;
    private double _currentTokens;
    private DateTime _lastRefill;
    private readonly object _lock = new();

    public TenantTokenBucket(int maxTokens, double refillRatePerSecond)
    {
        _maxTokens = maxTokens;
        _refillRatePerSecond = refillRatePerSecond;
        _currentTokens = maxTokens;
        _lastRefill = DateTime.UtcNow;
    }

    public async Task AcquireTokenAsync(CancellationToken ct = default)
    {
        while (!ct.IsCancellationRequested)
        {
            lock (_lock)
            {
                var now = DateTime.UtcNow;
                var elapsed = (now - _lastRefill).TotalSeconds;
                _currentTokens = Math.Min(_maxTokens, _currentTokens + (elapsed * _refillRatePerSecond));
                _lastRefill = now;

                if (_currentTokens >= 1.0)
                {
                    _currentTokens -= 1.0;
                    return;
                }
            }
            // Back off briefly before re-polling permit
            await Task.Delay(50, ct);
        }
    }
}

public class MultiTenantAuditEngine
{
    private readonly ConcurrentDictionary<string, TenantTokenBucket> _rateLimiters = new();
    private readonly Channel<AuditTarget> _channel = Channel.CreateBounded<AuditTarget>(new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait
    });

    public async Task EnqueueTargetAsync(AuditTarget target)
    {
        await _channel.Writer.WriteAsync(target);
    }

    public void CompleteEnqueuing()
    {
        _channel.Writer.Complete();
    }

    public async Task RunWorkerPoolAsync(int maxDegreeOfParallelism, CancellationToken ct)
    {
        using var semaphore = new SemaphoreSlim(maxDegreeOfParallelism);
        var activeTasks = new List<Task>();

        Console.WriteLine($"[AuditEngine] Worker pool started with concurrency = {maxDegreeOfParallelism}...");

        await foreach (var target in _channel.Reader.ReadAllAsync(ct))
        {
            await semaphore.WaitAsync(ct);

            activeTasks.Add(Task.Run(async () =>
            {
                try
                {
                    // 1. Acquire tenant-specific rate limit permit
                    var rateLimiter = _rateLimiters.GetOrAdd(
                        target.TenantId,
                        _ => new TenantTokenBucket(maxTokens: 5, refillRatePerSecond: 10.0)
                    );
                    await rateLimiter.AcquireTokenAsync(ct);

                    // 2. Execute simulated cloud audit
                    Console.WriteLine($"[Worker] Auditing Sub: {target.SubscriptionId} (Tenant: {target.TenantId})...");
                    await Task.Delay(100, ct); // Simulated ARM SDK latency

                    var result = new AuditResult(target.SubscriptionId, OrphanedDisksCount: 2, MonthlyWasteUsd: 142.50m);
                    Console.WriteLine($"[Worker] COMPLETED Sub: {result.SubscriptionId} -> Waste: ${result.MonthlyWasteUsd}");
                }
                finally
                {
                    semaphore.Release();
                }
            }, ct));
        }

        await Task.WhenAll(activeTasks);
        Console.WriteLine("[AuditEngine] All subscription audits completed successfully.");
    }
}

public class Program
{
    public static async Task Main()
    {
        Console.WriteLine("=== Testing Multi-Tenant Audit Engine in .NET 8 ===");
        var engine = new MultiTenantAuditEngine();
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

        // Start worker pool in background
        var workerTask = engine.RunWorkerPoolAsync(maxDegreeOfParallelism: 3, cts.Token);

        // Enqueue 6 subscriptions across 2 customer tenants
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-alpha", "sub-alpha-01"));
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-alpha", "sub-alpha-02"));
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-beta", "sub-beta-01"));
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-beta", "sub-beta-02"));
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-alpha", "sub-alpha-03"));
        await engine.EnqueueTargetAsync(new AuditTarget("tenant-beta", "sub-beta-03"));

        engine.CompleteEnqueuing();
        await workerTask;
    }
}
```

---

## 4. Verification Checklist

- [ ] Explain how Bounded Channels prevent memory exhaustion when enqueuing thousands of subscriptions.
- [ ] Diagram the Token Bucket Rate Limiter algorithm isolating individual tenant quotas.
- [ ] Detail how Polly v8 integrates dynamic `Retry-After` header parsing during transient 429 errors.
- [ ] Review the Cosmos DB partitioning strategy (`/tenantId`) ensuring multi-tenant security isolation.

---

[Index](index.md) | [Previous](day-68.md) | [Next](day-70.md)
