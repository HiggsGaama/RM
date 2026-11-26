---
layout: default
title: Day 20 - Resilient Cloud SDKs with Polly v8 Resilience Pipelines
---

[Index](index.md) | [Previous](day-19.md) | [Next](day-21.md)

# Day 20: Resilient Cloud SDKs with Polly v8 Resilience Pipelines

In enterprise cloud platform engineering, calling external cloud APIs (Azure Resource Manager, Microsoft Graph, AWS STS) requires defensive engineering. While cloud SDKs include basic internal retries, production architectures require centralized resilience: coordinated exponential backoff, dynamic `Retry-After` throttling parsing, total execution deadlines, and circuit breakers.

Today's drill builds an executable .NET 8 application integrating **Polly v8 (`Polly.Core`)** to construct a production-grade `ResiliencePipeline`. We will wrap outbound cloud SDK operations, simulate transient HTTP 429 and 503 errors, and demonstrate automated backoff with jitter and header-driven delays.

---

## 1. First-Principles Concept Breakdown

### The Need for Unified Application Resilience
While `Azure.ResourceManager` and `Microsoft.Graph` have internal retry settings in their client options, relying solely on SDK-level retries has severe architectural limitations:
1. **Lack of Global Circuit Breaking**: If an entire cloud region is degraded, SDK retries keep banging against the down API, burning thread pool threads and socket connections.
2. **Telemetry Fragmentation**: SDK internal retries do not emit unified metrics to your platform's OpenTelemetry collector.
3. **Inconsistent Backoff Semantics**: Different cloud SDKs use different jitter algorithms and max retry limits.

By wrapping SDK calls in a centralized Polly v8 **`ResiliencePipeline`**, platform architects enforce consistent retry policies, circuit breakers, and distributed tracing across all cloud dependencies.

```
Application Caller
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│              Polly v8 ResiliencePipeline                    │
│                                                             │
│  Strategy 1: TimeoutStrategy (Max 15s total deadline)       │
│  Strategy 2: CircuitBreakerStrategy (Trip if > 50% fail)    │
│  Strategy 3: RetryStrategy (Exponential Backoff + Jitter)   │
│              └── Dynamic DelayGenerator (Reads Retry-After) │
└─────────────────────────────┬───────────────────────────────┘
                              ▼
           Azure Resource Manager / Microsoft Graph
```

---

## 2. Hands-On Lab: Implementing the Polly v8 Resilience Harness

We will build an executable .NET 8 console application that:
1. Builds a Polly v8 `ResiliencePipeline` using `ResiliencePipelineBuilder`.
2. Inspects simulated cloud exceptions (`CloudThrottledException` with `Retry-After` and `CloudServiceUnavailableException`).
3. Dynamically adjusts delay based on the server's `Retry-After` directive.
4. Executes calls safely with total deadline enforcement.

### Step 1: Scaffold Project & Add Polly Packages
```bash
dotnet new console -n Day20_PollyCloudResilience
cd Day20_PollyCloudResilience
dotnet add package Polly.Core --version 8.3.0
```

### Step 2: Implement `Program.cs`
Replace `Program.cs` with the following complete implementation:

```csharp
using System;
using System.Diagnostics;
using System.Net;
using System.Security.Cryptography;
using System.Threading;
using System.Threading.Tasks;
using Polly;
using Polly.CircuitBreaker;
using Polly.Retry;
using Polly.Timeout;

namespace Day20_PollyCloudResilience;

// 1. Simulated Cloud Exceptions
public class CloudApiException : Exception
{
    public HttpStatusCode StatusCode { get; }
    public TimeSpan? RetryAfter { get; }

    public CloudApiException(HttpStatusCode statusCode, string message, TimeSpan? retryAfter = null) 
        : base(message)
    {
        StatusCode = statusCode;
        RetryAfter = retryAfter;
    }
}

public static class Program
{
    public static async Task Main()
    {
        Console.WriteLine("===================================================================");
        Console.WriteLine(" Day 20: Resilient Cloud SDKs with Polly v8 Resilience Pipelines   ");
        Console.WriteLine("===================================================================\n");

        // 2. Construct Polly v8 ResiliencePipeline
        var pipeline = new ResiliencePipelineBuilder<string>()
            // Outer Strategy: Overall Request Timeout (10 seconds)
            .AddTimeout(new TimeoutStrategyOptions
            {
                Timeout = TimeSpan.FromSeconds(10),
                OnTimeout = args =>
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine($"  [TIMEOUT] Total pipeline deadline exceeded ({args.Timeout.TotalSeconds}s)!");
                    Console.ResetColor();
                    return default;
                }
            })
            // Inner Strategy: Retry with Dynamic Delay Generator
            .AddRetry(new RetryStrategyOptions<string>
            {
                MaxRetryAttempts = 4,
                BackoffType = DelayBackoffType.Exponential,
                UseJitter = true,
                BaseDelay = TimeSpan.FromMilliseconds(200),
                
                // Transient exception predicate
                ShouldHandle = new PredicateBuilder<string>()
                    .Handle<CloudApiException>(ex => ex.StatusCode is HttpStatusCode.TooManyRequests or HttpStatusCode.ServiceUnavailable),

                // Dynamic Delay: Check for Retry-After header!
                DelayGenerator = static args =>
                {
                    if (args.Outcome.Exception is CloudApiException { RetryAfter: not null } throttled)
                    {
                        Console.ForegroundColor = ConsoleColor.Yellow;
                        Console.WriteLine($"    >>> [DYNAMIC BACKOFF] Server mandated 'Retry-After: {throttled.RetryAfter.Value.TotalMilliseconds}ms'.");
                        Console.ResetColor();
                        return new ValueTask<TimeSpan?>(throttled.RetryAfter.Value);
                    }

                    // Otherwise fallback to default exponential backoff + jitter
                    return new ValueTask<TimeSpan?>((TimeSpan?)null);
                },

                OnRetry = args =>
                {
                    Console.ForegroundColor = ConsoleColor.Yellow;
                    Console.WriteLine($"  [!] Transient Failure on attempt {args.AttemptNumber + 1}: '{args.Outcome.Exception?.Message}'");
                    Console.WriteLine($"      Sleeping for {args.RetryDelay.TotalMilliseconds:F0}ms before retry...");
                    Console.ResetColor();
                    return default;
                }
            })
            .Build();

        // 3. Test Harness: Execute simulated flaky calls
        Console.WriteLine("[*] Executing cloud operation through Polly v8 pipeline...\n");

        int callAttempt = 0;
        var sw = Stopwatch.StartNew();

        try
        {
            string result = await pipeline.ExecuteAsync(async cancellationToken =>
            {
                callAttempt++;
                return await CallFlakyCloudSdkAsync(callAttempt, cancellationToken);
            });

            sw.Stop();
            Console.ForegroundColor = ConsoleColor.Green;
            Console.WriteLine($"\n[SUCCESS] Operation completed in {sw.ElapsedMilliseconds}ms!");
            Console.WriteLine($"Result: {result}");
            Console.ResetColor();
        }
        catch (Exception ex)
        {
            sw.Stop();
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"\n[FAILURE] Operation aborted after {sw.ElapsedMilliseconds}ms. Reason: {ex.Message}");
            Console.ResetColor();
        }
    }

    // Simulates an ARM or Graph SDK call encountering transient 503 and 429 throttling
    private static async Task<string> CallFlakyCloudSdkAsync(int attempt, CancellationToken ct)
    {
        await Task.Delay(40, ct); // Simulate network latency

        if (attempt == 1)
        {
            throw new CloudApiException(HttpStatusCode.ServiceUnavailable, 
                "503 Service Unavailable: Azure Resource Manager regional gateway scale-up");
        }

        if (attempt == 2)
        {
            // Simulate 429 Too Many Requests with explicit Retry-After of 600ms
            throw new CloudApiException(HttpStatusCode.TooManyRequests, 
                "429 Too Many Requests: Microsoft Graph tenant concurrency quota depleted",
                retryAfter: TimeSpan.FromMilliseconds(600));
        }

        return "CloudPayload: { SubscriptionsScanned: 14, OrphanedDisksFound: 2, Status: 'Healthy' }";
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
 Day 20: Resilient Cloud SDKs with Polly v8 Resilience Pipelines   
===================================================================

[*] Executing cloud operation through Polly v8 pipeline...

  [!] Transient Failure on attempt 1: '503 Service Unavailable: Azure Resource Manager regional gateway scale-up'
      Sleeping for 238ms before retry...
    >>> [DYNAMIC BACKOFF] Server mandated 'Retry-After: 600ms'.
  [!] Transient Failure on attempt 2: '429 Too Many Requests: Microsoft Graph tenant concurrency quota depleted'
      Sleeping for 600ms before retry...

[SUCCESS] Operation completed in 935ms!
Result: CloudPayload: { SubscriptionsScanned: 14, OrphanedDisksFound: 2, Status: 'Healthy' }
```

Notice how attempt 1 used exponential backoff + jitter (~238ms), while attempt 2 detected the `RetryAfter` property and dynamically adjusted the delay to exactly 600ms as mandated by the server!

---

## 3. Verification Checklist
- [ ] Understand why application-level resilience pipelines are superior to isolated SDK retries.
- [ ] Construct a Polly v8 `ResiliencePipeline` using `ResiliencePipelineBuilder`.
- [ ] Implement a `DelayGenerator` that honors `Retry-After` throttling headers.
- [ ] Enforce total execution deadlines using `AddTimeout`.

---

[Index](index.md) | [Previous](day-19.md) | [Next](day-21.md)
