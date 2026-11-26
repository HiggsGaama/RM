---
layout: default
title: Day 09 - DI Lifetimes & Captive Dependencies (Light Day)
---

[Index](index.md) | [Previous](day-08.md) | [Next](day-10.md)

# Day 09: DI Lifetimes & Captive Dependencies (Light Day)

Today is a **Light Architecture Day**. Tuesdays are reserved for mental modeling, architectural design reviews, anti-pattern analysis, and active-recall interview preparation.

In enterprise ASP.NET Core applications, Dependency Injection (DI) is the central circulatory system. Yet, misconfiguring service lifetimes—specifically triggering **Captive Dependencies**—is one of the leading causes of memory leaks, multi-tenant data leaks, and catastrophic runtime concurrency exceptions under cloud load.

---

## 1. First-Principles Concept Breakdown

### The Inversion of Control (IoC) Container Engine
In .NET 8, the default container (`Microsoft.Extensions.DependencyInjection`) structures dependencies around an **`IServiceProvider` tree**:
1. **Root ServiceProvider**: Instantiated once when the application host boots. Owns singletons and application-level root services.
2. **Scoped ServiceProviders**: Forked from the root container for each incoming HTTP request context (`HttpContext.RequestServices`). All scoped instances created within a request are tracked and disposed when the HTTP request ends.

```
Root Container (App Lifetime)
 ├── Singleton: IConfiguration
 ├── Singleton: IMemoryCache
 └── Scope 1 (HTTP Req 1) ──> Scoped: DbContext_A ──> Transient: QueryService_A
 └── Scope 2 (HTTP Req 2) ──> Scoped: DbContext_B ──> Transient: QueryService_B
```

### The Three Service Lifetimes
| Lifetime | Resolution Behavior | Disposal Timing | Ideal Architectural Role |
| :--- | :--- | :--- | :--- |
| **`Transient`** | A new instance is constructed *every single time* it is requested. | Disposed when the parent scope closes (or GC if root). | Lightweight, stateless algorithmic utilities, validators. |
| **`Scoped`** | Constructed *once per scope* (HTTP request). Shared across all consumers in that request. | Disposed immediately when the HTTP request pipeline concludes. | EF Core `DbContext`, Unit of Work, Tenant Context, Current User state. |
| **`Singleton`** | Constructed *once* on initial request (or at bootstrap) and retained permanently. | Disposed only when the application process terminates. | In-memory caches, background queue coordinators, HTTP connection factories. |

### The Captive Dependency Trap
A **Captive Dependency** occurs when a service with a longer lifetime captures a service with a shorter lifetime as a constructor dependency.
Most critically: **A `Singleton` taking a `Scoped` dependency**.

```csharp
// ❌ THE ARCHITECTURAL TIME BOMB
public class CloudMetricsBroadcaster // Registered as SINGLETON
{
    private readonly TenantDbContext _dbContext; // Registered as SCOPED!

    public CloudMetricsBroadcaster(TenantDbContext dbContext)
    {
        _dbContext = dbContext; // _dbContext is now CAPTIVE forever!
    }
}
```

#### Why Captive Dependencies Collapse Production Systems:
1. **Concurrency Violations**: `DbContext` is not thread-safe. When 500 concurrent HTTP requests invoke methods on the `Singleton`, multiple worker threads access the captive `DbContext` simultaneously, resulting in:
   ```text
   System.InvalidOperationException: A second operation was started on this context instance 
   before a previous operation completed. Concurrent operations are not supported.
   ```
2. **Silent Memory Leaks**: An EF Core `DbContext` tracks entity states in its internal change tracker. Because the captive context is never disposed, the change tracker grows unbounded, eventually triggering an `OutOfMemoryException` (OOM).
3. **Multi-Tenant Security Breaches**: If the scoped dependency resolved tenant headers or user identity, the singleton holds the tenant ID of the *first* request that booted the service. Subsequent requests from other corporate tenants will execute against the first tenant's database partition!

### Detecting and Preventing Captive Dependencies
- **`ValidateScopes` in Development**: By default, `Host.CreateDefaultBuilder()` sets `ValidateScopes = true` in the `Development` environment. It throws an `InvalidOperationException` at startup if a singleton references a scoped dependency.
- **Production Vulnerability**: In `Production`, `ValidateScopes` defaults to `false` to optimize microsecond startup times. If architectural discipline is lax, captive dependencies escape into production undetected.
- **Remediation Pattern (`IServiceScopeFactory`)**: If a singleton genuinely needs to perform work using a scoped service (e.g. in a background `IHostedService`), it must inject `IServiceScopeFactory` and create explicit, bounded scopes:

```csharp
// ✅ CORRECT: Explicit Scope Creation in a Singleton
public class CloudQueueProcessor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public CloudQueueProcessor(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using (var scope = _scopeFactory.CreateScope())
            {
                var dbContext = scope.ServiceProvider.GetRequiredService<TenantDbContext>();
                await dbContext.ProcessPendingQueueAsync(stoppingToken);
            } // dbContext is properly disposed here!

            await Task.Delay(5000, stoppingToken);
        }
    }
}
```

---

## 2. Official Documentation Targets
1. [Dependency Injection in ASP.NET Core (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
2. [Dependency Injection Guidelines & Anti-Patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)
3. [Service Provider Scope Validation](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.serviceproviderspecification)

---

## 3. Active-Recall Interview Flashcards

### Card 1: What exactly is a "Captive Dependency" and why does it cause runtime errors?
> **Answer**: A captive dependency occurs when a service with a longer lifetime (typically `Singleton`) captures a service with a shorter lifetime (typically `Scoped`) via constructor injection. This forces the scoped service to live for the entire process lifetime. It causes `InvalidOperationException` due to concurrent thread access on non-thread-safe resources (like EF Core `DbContext`), memory leaks from undisposed instances, and cross-tenant data corruption.

### Card 2: Why are `IDisposable` Transient services dangerous when resolved directly from the Root ServiceProvider?
> **Answer**: The Root ServiceProvider maintains a tracking reference to every `IDisposable` object it instantiates so it can dispose them when the container shuts down. If transient `IDisposable` objects are resolved repeatedly from the root provider (rather than an HTTP request scope), they are never garbage collected until the application terminates, creating a severe memory leak.

### Card 3: Why is `ValidateScopes = true` disabled in Production by default, and how should architects enforce it?
> **Answer**: It is disabled in production to eliminate the small CPU overhead of walking dependency trees during container resolution at startup. Architects should either explicitly enable `ValidateScopes` and `ValidateOnBuild` during CI/CD test passes, or configure unit tests that instantiate the DI container in WebApplicationFactory to fail the deployment pipeline if invalid lifetimes exist.

### Card 4: How should a Singleton BackgroundService consume a Scoped DbContext safely?
> **Answer**: The singleton should inject `IServiceScopeFactory`. Inside its execution loop, it calls `using var scope = _scopeFactory.CreateScope();`, resolves the `DbContext` from `scope.ServiceProvider.GetRequiredService<T>()`, executes the query, and exits the using block, ensuring the context and its tracked entities are cleanly disposed immediately.

### Card 5: What is the architectural difference between `IServiceCollection` and `IServiceProvider`?
> **Answer**: `IServiceCollection` is a mutable list of service descriptors (`ServiceDescriptor`) used during application composition to register types, lifetimes, and factories. `IServiceProvider` is the immutable, compiled runtime container created by calling `BuildServiceProvider()`, responsible for resolving instances, managing object graphs, and orchestrating disposal scopes.

---

## 4. Verification Checklist
- [ ] Understand the mechanics of Root vs. Scoped `IServiceProvider` trees.
- [ ] Memorize the failure modes of captive dependencies: concurrency exceptions, memory leaks, tenant bleeding.
- [ ] Implement the `IServiceScopeFactory` pattern inside background services.
- [ ] Answer all 5 active-recall flashcards from memory without checking the answers.

---

[Index](index.md) | [Previous](day-08.md) | [Next](day-10.md)
