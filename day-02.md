---
layout: default
title: Day 02 - Record Types, Immutability & Pattern Matching (Light Day)
---

[Index](index.md) | [Previous](day-01.md) | [Next](day-03.md)

# Day 02: Record Types, Immutability & Pattern Matching (Light Day)

Today is a **Light Architecture Day**. Tuesdays are reserved for foundational mental modeling, deep documentation review, architectural domain modeling, and active-recall interview preparation.

In distributed cloud architectures, state mutation is the primary vector for subtle concurrency bugs, race conditions, and non-deterministic event handling. Today we examine how modern C# `record` types and pattern matching enable thread-safe, immutable Data Transfer Objects (DTOs) and policy-evaluation engines for enterprise cloud governance.

---

## 1. First-Principles Concept Breakdown

### The Case for Immutability in Distributed Cloud Systems
In microservices handling asynchronous pipelines, multiple threads often read shared messages or domain entities simultaneously.
- **Mutable State Hazards**: When a service modifies an object reference in place, thread synchronization primitives (`lock`, `Monitor`, `ReaderWriterLockSlim`) become mandatory. These primitives induce thread contention, context switching overhead (~1–3 µs per switch), and potential deadlocks.
- **Immutable State Guarantee**: An immutable object's state is guaranteed constant throughout its lifecycle. It can be safely broadcast across multiple threads, caches, and background tasks without synchronization overhead.

### What the C# Compiler Generates for `record class`
A `record class` is syntactic sugar for a specialized class that implements value-based semantics. When you declare:
```csharp
public record AzureResourceDto(string ResourceId, string Region, string Sku);
```
The C# Roslyn compiler synthesizes the following members under the hood:
1. **Init-Only Properties**: Backing fields marked `readonly` with `init` accessors.
2. **Value-Based Equality**: Implements `IEquatable<AzureResourceDto>` overriding `Equals(object)`, `Equals(AzureResourceDto)`, and `GetHashCode()`. Two distinct heap instances with identical field values evaluate as `a == b -> true`.
3. **Copy Constructor**: A hidden constructor `protected AzureResourceDto(AzureResourceDto original)` that duplicates state for non-destructive mutation.
4. **Clone Method (`<Clone>$`)**: Facilitates the `with` expression.
5. **Deconstruct Method**: Enables positional pattern matching and tuple-like deconstruction.
6. **PrintMembers & ToString()**: Generates structured, human-readable string representations for logging.

### `record class` vs. `record struct`
| Metric | `record class` | `record struct` |
| :--- | :--- | :--- |
| **Storage Allocation** | Managed Heap (Gen 0) | Stack (or boxed in heap) |
| **Default Mutability** | Immutable (`init` properties) | Mutable (unless declared `readonly record struct`) |
| **Equality Implementation** | Synthesized `IEquatable<T>` | Synthesized `IEquatable<T>` avoiding reflection |
| **Ideal Architectural Role** | DTOs, API payloads, Event contracts | High-frequency telemetry packets, coordinate vectors |

### Advanced Pattern Matching in Policy Engines
C# pattern matching provides declarative, compile-time exhaustive branching over object state without brittle nested `if-else` trees or reflection:
- **Type Pattern**: `obj is AzureResourceDto res`
- **Property Pattern**: `res is { Region: "eastus" or "westus2", Sku: "P1v3" }`
- **Relational Pattern**: `metric is { CpuUtilization: >= 85.0 }`
- **Positional Pattern**: `record.Deconstruct(...)` matched via `case (var id, "eastus", _):`

---

## 2. Architecture Sketch: Azure Cloud Governance DTOs

Below is an enterprise architectural domain model sketching Azure Governance resources, policy evaluation rules, and non-destructive state transitions using C# records and pattern matching:

```csharp
namespace Enterprise.CloudPlatform.Governance;

// 1. Immutable Cloud Resource DTOs
public record TagCollection(IReadOnlyDictionary<string, string> Items)
{
    public static TagCollection Empty => new(new Dictionary<string, string>());
}

public abstract record CloudResource(
    string ResourceId,
    string SubscriptionId,
    string ResourceGroup,
    string Location,
    TagCollection Tags);

public record VirtualMachineResource(
    string ResourceId,
    string SubscriptionId,
    string ResourceGroup,
    string Location,
    TagCollection Tags,
    string VmSize,
    int OsDiskSizeGb,
    bool PublicIpEnabled) 
    : CloudResource(ResourceId, SubscriptionId, ResourceGroup, Location, Tags);

public record StorageAccountResource(
    string ResourceId,
    string SubscriptionId,
    string ResourceGroup,
    string Location,
    TagCollection Tags,
    string SkuName,
    bool AllowBlobPublicAccess,
    bool MinimumTls12Enforced) 
    : CloudResource(ResourceId, SubscriptionId, ResourceGroup, Location, Tags);

// 2. Policy Enforcement Verdicts
public enum PolicyVerdict { Compliant, AuditWarning, DeniedNonCompliant }

public record PolicyResult(string RuleName, PolicyVerdict Verdict, string Explanation);

// 3. Declarative Governance Engine using Pattern Matching
public static class AzurePolicyEvaluator
{
    public static PolicyResult Evaluate(CloudResource resource) => resource switch
    {
        // Enforce TLS 1.2 and Block Public Access on Storage Accounts
        StorageAccountResource { AllowBlobPublicAccess: true } =>
            new PolicyResult("SEC-01-STORAGE-PUB", PolicyVerdict.DeniedNonCompliant, "Public blob access is strictly prohibited."),

        StorageAccountResource { MinimumTls12Enforced: false } =>
            new PolicyResult("SEC-02-STORAGE-TLS", PolicyVerdict.DeniedNonCompliant, "Storage must enforce TLS 1.2 minimum."),

        // Enforce VM constraints: No Public IPs on VMs in production subscriptions
        VirtualMachineResource { PublicIpEnabled: true, SubscriptionId: var sub } when sub.StartsWith("prod-") =>
            new PolicyResult("NET-01-VM-NO-PUB-IP", PolicyVerdict.DeniedNonCompliant, "Production VMs cannot expose direct Public IPs."),

        // Tag Governance: Check mandatory CostCenter tag
        { Tags.Items: var tags } when !tags.ContainsKey("CostCenter") =>
            new PolicyResult("GOV-01-TAGGING", PolicyVerdict.AuditWarning, "Missing mandatory 'CostCenter' tag."),

        // Default Compliant State
        _ => new PolicyResult("GLOBAL-ALLOW", PolicyVerdict.Compliant, "Resource complies with cloud governance baseline.")
    };
}
```

### Non-Destructive Mutation with the `with` Expression
In event-driven cloud systems, when a resource state updates (e.g., automated tag remediation), you do not mutate the incoming entity. You produce a new immutable entity:

```csharp
var originalVm = new VirtualMachineResource(
    "/subscriptions/prod-01/.../vm01", "prod-01", "rg-core", "eastus",
    TagCollection.Empty, "Standard_D4s_v5", 128, true);

// Remediate: Disable public IP in a new instance with zero mutation
var remediatedVm = originalVm with { PublicIpEnabled = false };

// originalVm.PublicIpEnabled remains true (Thread-safe!)
// remediatedVm.PublicIpEnabled is false
```

---

## 3. Official Documentation Targets
Review these Microsoft Learn and Architecture Center reference documents:
1. [C# Record Types Reference (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records)
2. [Pattern Matching Overview (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching)
3. [Azure Cloud Adoption Framework: Governance Guide](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/)

---

## 4. Active-Recall Interview Flashcards

### Card 1: What is the underlying difference between `record class` equality and `class` equality?
> **Answer**: By default, standard classes inherit reference equality from `System.Object`, returning `true` only if both references point to the exact same heap address (`ReferenceEquals`). A `record class` overrides `Equals` and `GetHashCode` to execute compiler-synthesized, value-based comparison across all declared properties and fields.

### Card 2: How does the `with` expression execute under the hood, and what are its memory implications?
> **Answer**: The `with` expression invokes a compiler-generated clone method (`<Clone>$`), which calls the protected copy constructor (`protected MyRecord(MyRecord original)`). It allocates a new instance on the Gen 0 managed heap, performs a shallow copy of all fields, and applies specified property mutations via `init` setters. It is non-destructive to the original instance.

### Card 3: When should a Cloud Architect mandate `readonly record struct` over `record class`?
> **Answer**: When modeling high-frequency, short-lived domain data (e.g., telemetry metrics, vector coordinates, GPS timestamps, financial ticks) that are processed in millions of iterations. `readonly record struct` allocates on the stack or inline within parent arrays, generating **zero GC heap allocation** while guaranteeing immutability and value equality.

### Card 4: How does pattern matching prevent runtime `NullReferenceException` in cloud DTO transformations?
> **Answer**: Pattern matching checks both type and nullability implicitly. Evaluating `resource is VirtualMachineResource vm` evaluates to `false` if `resource` is `null`. Property patterns like `{ Region: "eastus" }` will never throw if the parent object is null; the branch simply does not match.

### Card 5: Why are immutable records critical when publishing integration events to message brokers like Azure Service Bus or Kafka?
> **Answer**: Message publishing pipelines often perform validation, logging, and asynchronous retry fan-out concurrently. If an event payload object is mutable, downstream middleware or concurrent threads could alter its properties (e.g., timestamp, correlation ID, tenant headers) midway through transmission, corrupting telemetry or causing data discrepancies across consumers.

---

## 5. Verification Checklist
- [ ] Articulate the exact compiler artifacts synthesized for a `record class` (`<Clone>$`, `IEquatable<T>`, copy constructor, `PrintMembers`).
- [ ] Understand why `with` expressions execute shallow copies, and ensure child collections (e.g., lists/dictionaries) are immutable (`ImmutableList<T>` or `IReadOnlyDictionary`).
- [ ] Draft a pattern-matching switch expression verifying cloud resource security compliance.
- [ ] Answer all 5 active-recall flashcards from memory without consulting the notes.

---

[Index](index.md) | [Previous](day-01.md) | [Next](day-03.md)
