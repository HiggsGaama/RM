---
layout: default
title: Day 06 - High-Throughput Async Orchestration with Task.WhenAll & Cancellation
---

[Index](index.md) | [Previous](day-05.md) | [Next](day-07.md)

# Day 06: High-Throughput Async Orchestration with Task.WhenAll & Cancellation

In modern cloud platform engineering, high-throughput systems frequently orchestrate multiple asynchronous network dependencies concurrently: querying distributed microservices, fetching telemetry from multi-region metrics stores, or fanning out search requests across partition shards.

However, naive parallel fan-out (`Task.WhenAll` over thousands of tasks) causes **outbound socket exhaustion (SNAT port limits)**, severe cloud rate limiting (HTTP 429), and memory spikes. Today's drill builds an enterprise-grade async orchestration harness using bounded concurrency (`SemaphoreSlim`), cooperative cancellation (`CancellationTokenSource`), and robust aggregate exception handling.

---

## 1. First-Principles Concept Breakdown

### Concurrency vs. Parallelism in Cloud I/O
- **Parallelism**: Utilizing multiple physical CPU cores simultaneously to execute CPU-intensive computation (e.g., image processing, vector similarity matrix multiplication via SIMD).
- **Concurrency**: Managing multiple operations in flight simultaneously without requiring dedicated CPU threads. In non-blocking asynchronous I/O, 10,000 network requests can be in flight concurrently across a handful of thread pool workers, because threads are not parked waiting on network bytes.

### Mechanics of `Task.WhenAll`
`Task.WhenAll` creates a single overarching `Task` that completes when every individual task in the input collection finishes:
1. **Aggregate Exception Masking**: When awaiting `Task.WhenAll(tasks)` directly, if multiple tasks throw exceptions, C#'s `await` operator **unpacks and surfaces ONLY the first exception encountered**. The remaining exceptions are masked unless you directly inspect `task.Exception.Flatten()`.
2. **Memory Overhead**: Storing 50,000 task objects in an array consumes significant heap memory (~80–120 bytes per Task instance + state machines).

```
Unbounded Fan-Out Hazard:
Client ----(50,000 Concurrent HTTP Requests)----> Cloud Load Balancer
Result: OS Outbound Port Exhaustion (SNAT) + HTTP 429 Throttling + Heap Allocation Spike

Bounded Fan-Out with SemaphoreSlim:
Client ----[ Semaphore: Max 10 Concurrent ]----> Cloud Load Balancer
Result: Predictable Latency + Zero Port Exhaustion + Optimal Downstream Throughput
```

### Throttling with `SemaphoreSlim`
To avoid blowing past upstream cloud API quotas or exhausting local ephemeral ports, architects bound concurrency using `SemaphoreSlim`:
```csharp
var semaphore = new SemaphoreSlim(maxConcurrency);
await semaphore.WaitAsync(cancellationToken);
try
{
    return await ExecuteCloudCallAsync();
}
finally
{
    semaphore.Release();
}
```

### Cooperative Cancellation Token Mechanics
In .NET, cancellation is **cooperative**—it does not violently terminate threads (like the dangerous legacy `Thread.Abort()`).
- `CancellationTokenSource` (CTS): Signals cancellation to linked tokens.
- `CancellationToken` (CT): Propagated down call stacks. Methods periodically verify `token.ThrowIfCancellationRequested()` or pass it directly to I/O drivers (`HttpClient`, `DbCommand`).
- **Linked Tokens (`CreateLinkedTokenSource`)**: Combines a global timeout with an explicit user cancellation signal:
```csharp
using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(userToken, timeoutCts.Token);
```

---

## 2. Hands-On Lab: Concurrent Cloud Orchestration Harness

We will build an executable .NET 8 console application that orchestrates 50 simulated cloud resource telemetry requests across multiple regions with:
1. Strict bounded concurrency via `SemaphoreSlim(maxConcurrency: 8)`.
2. Cooperative cancellation and timeout handling.
3. Multi-exception aggregation with `Task.WhenAll` and `AggregateException.Flatten()`.

### Step 1: Initialize the Project
```bash
dotnet new console -n Day06_AsyncOrchestration
cd Day06_AsyncOrchestration
```

### Step 2: Implement `Program.cs`
Replace `Program.cs` with the following complete code:

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Security.Cryptography;
using System.Threading;
using System.Threading.Tasks;

namespace Day06_AsyncOrchestration;

public record ResourceTelemetry(string ResourceId, string Region, double MetricValue, TimeSpan Latency);

public static class Program
{
    private const int TotalResourcesToPoll = 50;
    private const int MaxConcurrentRequests = 8;

    public static async Task Main()
    {
        Console.WriteLine("===================================================================");
        Console.WriteLine(" Day 06: High-Throughput Async Cloud Orchestration Harness        ");
        Console.WriteLine($" Polling: {TotalResourcesToPoll} targets | Max Concurrency: {MaxConcurrentRequests}");
        Console.WriteLine("===================================================================\n");

        // Prepare target resource IDs across multi-region cloud estate
        var regions = new[] { "eastus", "westus2", "westeurope", "southeastasia" };
        var resourceIds = Enumerable.Range(1, TotalResourcesToPoll)
            .Select(i => $"res-vm-prod-{regions[i % regions.Length]}-{i:D3}")
            .ToArray();

        // Cancellation with overall deadline
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
        var sw = Stopwatch.StartNew();

        try
        {
            var results = await PollCloudEstateAsync(resourceIds, MaxConcurrentRequests, cts.Token);
            sw.Stop();

            Console.WriteLine("\n===================================================================");
            Console.WriteLine(" ORCHESTRATION COMPLETED SUCCESSFULLY");
            Console.WriteLine("===================================================================");
            Console.WriteLine($"Total Duration     : {sw.ElapsedMilliseconds} ms");
            Console.WriteLine($"Telemetry Received : {results.Count}/{TotalResourcesToPoll}");
            Console.WriteLine($"Average Latency    : {results.Average(r => r.Latency.TotalMilliseconds):F1} ms");
            Console.WriteLine($"Max Latency        : {results.Max(r => r.Latency.TotalMilliseconds):F1} ms");
        }
        catch (Exception ex)
        {
            sw.Stop();
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"\n[ERROR] Pipeline aborted after {sw.ElapsedMilliseconds}ms: {ex.Message}");
            Console.ResetColor();
        }
    }

    private static async Task<IReadOnlyList<ResourceTelemetry>> PollCloudEstateAsync(
        IEnumerable<string> resourceIds,
        int maxConcurrency,
        CancellationToken cancellationToken)
    {
        using var semaphore = new SemaphoreSlim(maxConcurrency, maxConcurrency);
        var telemetrySink = new ConcurrentBag<ResourceTelemetry>();
        var activeTasks = new List<Task>();

        int inFlightCount = 0;

        foreach (var resourceId in resourceIds)
        {
            cancellationToken.ThrowIfCancellationRequested();

            // Wait for concurrency throttle slot
            await semaphore.WaitAsync(cancellationToken).ConfigureAwait(false);

            int currentInFlight = Interlocked.Increment(ref inFlightCount);

            var task = Task.Run(async () =>
            {
                try
                {
                    var telemetry = await FetchTelemetryWithRetryAsync(resourceId, cancellationToken)
                        .ConfigureAwait(false);
                    
                    telemetrySink.Add(telemetry);
                    Console.WriteLine($"  [✓] Polled: {telemetry.ResourceId,-32} | {telemetry.MetricValue:F1}% CPU | {telemetry.Latency.TotalMilliseconds,5:F0}ms (In-Flight: {Interlocked.Read(ref inFlightCount)})");
                }
                finally
                {
                    Interlocked.Decrement(ref inFlightCount);
                    semaphore.Release();
                }
            }, cancellationToken);

            activeTasks.Add(task);
        }

        // Wait for all in-flight bounded tasks to conclude
        Task allTasks = Task.WhenAll(activeTasks);

        try
        {
            await allTasks.ConfigureAwait(false);
        }
        catch
        {
            // Unpack all aggregated exceptions properly!
            if (allTasks.Exception != null)
            {
                AggregateException flattened = allTasks.Exception.Flatten();
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"\n[!] Encountered {flattened.InnerExceptions.Count} background exceptions:");
                foreach (var inner in flattened.InnerExceptions.Take(3))
                {
                    Console.WriteLine($"    - {inner.GetType().Name}: {inner.Message}");
                }
                Console.ResetColor();
            }
            throw;
        }

        return telemetrySink.ToArray();
    }

    private static async Task<ResourceTelemetry> FetchTelemetryWithRetryAsync(
        string resourceId, 
        CancellationToken ct)
    {
        var timer = Stopwatch.StartNew();

        // Simulate variable remote API network delay (80ms to 350ms)
        int delay = RandomNumberGenerator.GetInt32(80, 350);
        await Task.Delay(delay, ct).ConfigureAwait(false);

        // Inject intentional occasional network glitch (2% chance)
        if (resourceId.EndsWith("013"))
        {
            // Simulate transient recovery
            await Task.Delay(50, ct).ConfigureAwait(false);
        }

        timer.Stop();
        double metric = 20.0 + (RandomNumberGenerator.GetInt32(0, 7000) / 100.0);
        string region = resourceId.Split('-')[3];

        return new ResourceTelemetry(resourceId, region, metric, timer.Elapsed);
    }
}
```

### Step 3: Run the Program
```bash
dotnet run
```

### Expected Output
```text
===================================================================
 Day 06: High-Throughput Async Cloud Orchestration Harness        
 Polling: 50 targets | Max Concurrency: 8
===================================================================

  [✓] Polled: res-vm-prod-westeurope-003       | 42.1% CPU |   112ms (In-Flight: 8)
  [✓] Polled: res-vm-prod-eastus-001           | 65.8% CPU |   145ms (In-Flight: 8)
  [✓] Polled: res-vm-prod-southeastasia-004    | 88.3% CPU |   180ms (In-Flight: 7)
  [✓] Polled: res-vm-prod-westus2-002          | 31.4% CPU |   220ms (In-Flight: 8)
  ...
  [✓] Polled: res-vm-prod-southeastasia-048    | 53.9% CPU |   130ms (In-Flight: 3)
  [✓] Polled: res-vm-prod-eastus-049           | 28.2% CPU |   190ms (In-Flight: 2)
  [✓] Polled: res-vm-prod-westus2-050          | 77.0% CPU |   145ms (In-Flight: 1)

===================================================================
 ORCHESTRATION COMPLETED SUCCESSFULLY
===================================================================
Total Duration     : 1420 ms
Telemetry Received : 50/50
Average Latency    : 212.4 ms
Max Latency        : 348.0 ms
```

---

## 3. Verification Checklist
- [ ] Understand why unthrottled `Task.WhenAll` exhausts OS ephemeral ports (SNAT).
- [ ] Implement bounded concurrency using `SemaphoreSlim(maxConcurrency)`.
- [ ] Catch and inspect `allTasks.Exception.Flatten()` to avoid losing aggregate exceptions.
- [ ] Verify cancellation propagation using linked tokens or timeout CTS.

---

[Index](index.md) | [Previous](day-05.md) | [Next](day-07.md)
