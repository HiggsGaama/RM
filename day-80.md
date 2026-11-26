---
layout: default
title: Day 80 - Mock Technical Round 1: .NET 8 & Azure SDK Architecture Defense
---

[Index](index.md) | [Previous](day-79.md) | [Next](day-81.md)

# Day 80: Mock Technical Round 1: .NET 8 & Azure SDK Architecture Defense

In technical screening rounds for Lead and Principal Cloud Engineer roles, interviewers expect you to defend your code and architecture under pressure. They will scrutinize **Repo 1: Azure Identity & Resource Governance Web API**, probing your decisions on memory allocation, dependency injection, resilience pipelines, and Azure SDK mechanics.

Today's drill simulates **Mock Technical Round 1**: a full-scale architectural walkthrough, code review defense, and deep-dive technical grilling by a Principal Cloud Architect.

---

## 1. Whiteboard Architecture Walkthrough

```
┌────────────────────────────────────────────────────────┐
│ Candidate Whiteboard Walkthrough: Repo 1 Architecture   │
└────────────────────────────────────────────────────────┘

Client Request (GET /api/v1/governance/orphaned-resources)
      │
      ▼
┌────────────────────────────────────────────────────────┐
│ CorrelationIdMiddleware                                │
│  ├── Extracts/mints 'X-Correlation-ID'                 │
│  └── Injects into response headers via OnStarting()    │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ ApiKeyAuthenticationFilter                             │
│  └── FixedTimeEquals() constant-time comparison        │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ GovernanceController                                   │
│  └── Injects IAzureAuditorService (Scoped)             │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ AzureAuditorService                                    │
│  ├── Uses ArmClient + DefaultAzureCredential           │
│  └── Wrapped in Polly v8 ResiliencePipeline            │
│       ├── MaxRetryAttempts: 3                          │
│       ├── Exponential Backoff with Decorrelated Jitter │
│       └── Dynamic DelayGenerator on HTTP 429           │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
              Azure Resource Manager API
```

---

## 2. The Mock Interview Transcript: Grilling & Defense

### Interrogator: "Why did you use `DefaultAzureCredential` instead of client secrets in appsettings.json?"
**Candidate**: "Hardcoding client secrets in configuration files introduces credential leakage risks and operational overhead during secret rotation. `DefaultAzureCredential` enables a zero-trust, passwordless identity chain. In local development, it resolves credentials from the developer's Azure CLI (`az login`); when deployed in Azure container environments, it transparently acquires signed JWT bearer tokens from the Instance Metadata Service (IMDS) using a Managed Identity. Zero secrets are ever stored in source control or container images."

### Interrogator: "In your middleware, why did you inject the correlation ID using `Response.OnStarting` instead of just setting the header after `await _next(context)`?"
**Candidate**: "Because in ASP.NET Core, once the downstream pipeline begins writing the response body stream to the client socket, the HTTP response headers are locked and sent. If an unhandled exception or streaming response occurs downstream, attempting to modify `context.Response.Headers` after `await _next(context)` throws an `InvalidOperationException: Headers are read-only, response has already started`. `Response.OnStarting()` registers a callback that guarantees execution immediately before the first byte is flushed to the network socket, ensuring the `X-Correlation-ID` header is always injected safely."

### Interrogator: "How does your Polly v8 pipeline prevent a 'Thundering Herd' during an Azure ARM outage?"
**Candidate**: "If dozens of concurrent requests fail simultaneously during a transient cloud blip, retrying with standard exponential backoff causes all workers to retry in synchronized waves, exacerbating the outage. I implemented Polly v8's `DelayBackoffType.DecorrelatedJitter`. This calculates sleep durations using a randomized uniform distribution between 0 and $2^{\text{attempt}} \times t_{\text{base}}$, breaking phase alignment across concurrent tasks and flattening traffic spikes into a smooth, manageable load curve."

### Interrogator: "Why did you return `record` types instead of standard classes from your governance endpoints?"
**Candidate**: "Data Transfer Objects (DTOs) returned by API endpoints represent immutable snapshots of cloud telemetry. C# `record` types provide shallow immutability by default, compiler-synthesized value equality (`Equals()` and `GetHashCode()`), and clean string formatting. Value equality is particularly critical for unit testing: assertion libraries like `FluentAssertions` compare record properties directly without requiring custom equality comparers."

### Interrogator: "What is the danger of injecting `IAzureAuditorService` (which holds an `ArmClient`) as a Transient service?"
**Candidate**: "If registered as `Transient`, a new instance of `AzureAuditorService` is created every time a controller action is invoked. Under high load, this causes massive heap allocations and forces the underlying `SocketsHttpHandler` to spin up unnecessary connection state. Registering it as `Scoped` or `Singleton` allows client pooling and socket reuse while respecting request-level context."

---

## 3. Code Review Critique & Defense

The interviewer displays a piece of junior code and asks for your review:

```csharp
// Junior Code Sample:
[HttpGet("audit")]
public ActionResult GetDisks()
{
    var client = new ArmClient(new DefaultAzureCredential());
    var disks = client.GetSubscriptionResource(new ResourceIdentifier("/subscriptions/123"))
                      .GetDisks()
                      .ToList();
    return Ok(disks);
}
```

### Your Senior Architectural Critique:
1. **Sync-over-Async Hazard**: Calling synchronous `.ToList()` on `GetDisks()` blocks the calling ThreadPool thread. `GetDisks()` returns an `AsyncPageable<T>`; it must be enumerated asynchronously using `await foreach (var disk in disks.AsPages())` to prevent thread pool starvation.
2. **Client Lifecycle Anti-Pattern**: Instantiating `new ArmClient()` inside the action method causes garbage collection churn and socket exhaustion. `ArmClient` should be injected via DI as a singleton or scoped service.
3. **Over-Fetching & Payload Bloat**: Returning raw `DiskResource` models serializes hundreds of internal ARM SDK properties. It must project onto a lean, immutable `record` DTO containing only necessary governance fields (`Name`, `SizeGB`, `CostUsd`).
4. **Hardcoded IDs**: The subscription ID is hardcoded; it should be parameterized or bound to `IOptions<AzureSettings>`.

---

## 4. Verification Checklist

- [ ] Practice the whiteboard walkthrough of Repo 1 architecture aloud in under 3 minutes.
- [ ] Defend `Response.OnStarting` vs standard middleware execution.
- [ ] Explain decorrelated jitter in Polly v8 and why it prevents retry storms.
- [ ] Deliver the senior code review critique identifying all 4 anti-patterns.

---

[Index](index.md) | [Previous](day-79.md) | [Next](day-81.md)
