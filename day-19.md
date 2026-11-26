---
layout: default
title: Day 19 - Rate Limiting, HTTP 429 & Polly Resilience Pipelines (Light Day)
---

[Index](index.md) | [Previous](day-18.md) | [Next](day-20.md)

# Day 19: Rate Limiting, HTTP 429 & Polly Resilience Pipelines (Light Day)

Today is a **Light Architecture Day**. Fridays are dedicated to distributed systems resilience, cloud rate-limiting semantics, telemetry standards, and active-recall interview preparation.

When operating governance scanners across thousands of cloud resources, calling Azure Resource Manager and Microsoft Graph API at scale will inevitably trigger **HTTP 429 Too Many Requests**. If your services do not honor cloud backoff headers, cloud gateways will escalate to hard IP bans. Today we explore cloud throttling headers and the modern **Polly v8 `ResiliencePipeline`** architecture.

---

## 1. First-Principles Concept Breakdown

### Multi-Tier Rate Limiting in Cloud Gateways
Cloud providers operate massive multi-tenant platforms. To prevent noisy-neighbor starvation and Distributed Denial of Service (DDoS) brownouts, gateways implement multi-tiered rate limiting algorithms (Token Bucket and Leaky Bucket):
1. **Azure Resource Manager (ARM)**: Limits read calls to 12,000 requests per hour per subscription, with regional and resource-provider sub-limits.
2. **Microsoft Graph**: Implements per-app, per-tenant, and per-user limits (e.g. 2,000 requests per 10-second window across directory queries).

### Anatomy of an HTTP 429 Response
When a threshold is exceeded, the server rejects the request immediately:
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 12
RateLimit-Limit: 2000
RateLimit-Remaining: 0
RateLimit-Reset: 12
x-ms-throttle-reason: TenantConcurrencyLimitExceeded

{
  "error": {
    "code": "ActivityLimitReached",
    "message": "The tenant has exceeded the active request quota. Please wait before retrying."
  }
}
```

#### The Golden Rule of `Retry-After`
- **`Retry-After`**: Contains either the number of seconds to wait (e.g. `12`) or an HTTP date (`Fri, 26 Nov 2026 06:45:00 GMT`).
- **The Fatal Anti-Pattern**: Blindly applying a static exponential backoff (e.g. retrying in 2 seconds) when the server explicitly ordered a 12-second wait! Sending traffic before the `Retry-After` window expires causes the gateway to reset the penalty timer and may escalate to an HTTP 403 Forbidden ban.

```
Client Request ───(Exceeds Quota)───> Cloud Gateway
Client <───[ HTTP 429 + Retry-After: 12s ]─── Cloud Gateway
  │
  ├── ❌ BLIND RETRY in 2s ───> Gateway Resets Penalty! (Outage prolonged)
  │
  └── ✅ RESILIENT RETRY: Sleeps 12s + Jitter ───> [HTTP 200 OK]
```

### Modern Polly v8: The `ResiliencePipeline`
Prior to .NET 8, developers used Polly v7 policies (`Policy.Handle<T>().WaitAndRetryAsync(...)`). While functional, Polly v7 suffered from high heap allocations on hot paths and clunky policy composition.

**Polly v8 (`Polly.Core`)** was rewritten from scratch for modern .NET:
1. **Zero-Allocation Execution**: Built on `ValueTask` and non-allocating structs (`ResilienceContext`).
2. **Unified Pipeline (`ResiliencePipeline`)**: All strategies (Retry, Timeout, Circuit Breaker, Rate Limiter) compose into a single, cohesive execution pipeline.
3. **Dynamic Delay Generators**: Allows inspecting response headers (such as `Retry-After`) to override the retry delay dynamically!

```csharp
var pipeline = new ResiliencePipelineBuilder()
    .AddRetry(new RetryStrategyOptions
    {
        MaxRetryAttempts = 3,
        DelayGenerator = static args =>
        {
            // If exception/response provides Retry-After header, honor it!
            if (args.Outcome.Exception is RequestFailedException ex && ex.Status == 429)
            {
                // Extract server-mandated sleep duration
                return new ValueTask<TimeSpan?>(TimeSpan.FromSeconds(12));
            }
            return new ValueTask<TimeSpan?>(TimeSpan.FromSeconds(2));
        }
    })
    .AddTimeout(TimeSpan.FromSeconds(30))
    .Build();
```

---

## 2. Official Documentation Targets
1. [Microsoft Graph Throttling Guidance](https://learn.microsoft.com/en-us/graph/throttling)
2. [Azure Resource Manager Request Limits & Throttling](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/request-limits-and-throttling)
3. [Polly v8 Documentation & Resilience Pipelines](https://www.pollydocs.org/)

---

## 3. Active-Recall Interview Flashcards

### Card 1: What is the mechanical purpose of the HTTP `Retry-After` header in cloud APIs?
> **Answer**: The `Retry-After` header communicates the server's mandatory cooling-off period to a throttled client. It informs the client exactly how many seconds (or until what wall-clock time) it must pause before retransmitting the request. Clients must honor this duration to prevent worsening gateway congestion and receiving prolonged bans.

### Card 2: How does Polly v8 (`Polly.Core`) differ architecturally from Polly v7?
> **Answer**: Polly v8 is built for zero-allocation execution using `ValueTask` and `ResilienceContext`, dramatically reducing GC pressure under heavy throughput. Instead of chaining individual `IAsyncPolicy` objects via `PolicyWrap`, Polly v8 unifies all resilience strategies (Retry, Circuit Breaker, Timeout, Rate Limiter, Hedging) into a single, cohesive `ResiliencePipeline`.

### Card 3: Why should a resilience retry strategy combine `Retry-After` headers with randomized jitter?
> **Answer**: When thousands of distributed clients hit a rate limit simultaneously, the server may send identical `Retry-After: 10` headers to all of them. If all clients sleep for exactly 10 seconds, they will all retry at the exact same millisecond, triggering a massive Thundering Herd spike. Adding random jitter (e.g. 10s + random 0–500ms) smoothly disperses the retry traffic.

### Card 4: What is the role of a Circuit Breaker strategy in cloud API communication?
> **Answer**: A Circuit Breaker monitors failure rates over a rolling time window. When a downstream cloud dependency experiences an extended outage (e.g. continuous 503s or network timeouts exceeding 50%), the breaker trips "Open." Subsequent calls fail fast immediately without making network calls, preventing client thread exhaustion and giving the downstream service time to recover.

### Card 5: Which HTTP status codes should be considered transient and eligible for automated retry?
> **Answer**: Only transient faults: `429 Too Many Requests` (respecting `Retry-After`), `503 Service Unavailable`, and `504 Gateway Timeout`. Client errors such as `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, and `404 Not Found` indicate non-transient logic or authorization errors and must **NEVER** be retried.

---

## 4. Verification Checklist
- [ ] Understand the mechanics of Token Bucket rate limiting and HTTP 429 status codes.
- [ ] Parse and enforce the `Retry-After` header in automated retry loops.
- [ ] Articulate the architectural advantages of Polly v8 `ResiliencePipeline` over legacy Polly v7.
- [ ] Answer all 5 active-recall flashcards from memory.

---

[Index](index.md) | [Previous](day-18.md) | [Next](day-20.md)
