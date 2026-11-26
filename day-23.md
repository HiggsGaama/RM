---
layout: default
title: Day 23 - Test Matrices for Cloud Gateways & Edge Cases (Light Day)
---

[Index](index.md) | [Previous](day-22.md) | [Next](day-24.md)

# Day 23: Test Matrices for Cloud Gateways & Edge Cases (Light Day)

Today is a **Light Architecture Day**. Tuesdays are reserved for mental modeling, edge-case analysis, test matrix architecture, and active-recall interview preparation.

When writing unit and integration tests for cloud governance services, junior developers test only the "Happy Path" (valid subscriptions, populated resources, fast 200 OK responses). In production, cloud platforms run in hostile environments: subscriptions return empty collections, ARM gateways return **HTTP 429 Too Many Requests**, and Azure RBAC returns **HTTP 403 Forbidden**. Today we design a production-grade **Test Matrix** covering every failure mode.

---

## 1. First-Principles Concept Breakdown

### The Anatomy of an Enterprise Test Matrix
A **Test Matrix** is a systematic architectural specification mapping every permutation of service inputs, downstream cloud responses, expected exceptions, and verification assertions.
Without a test matrix, developers write redundant happy-path tests while leaving edge cases unverified.

### The Five Critical Dimensions of Cloud Testing
1. **Happy Path (Nominal)**: Normal subscription with multiple unattached disks and orphaned NICs. Asserts correct financial totals and complete collection enumeration.
2. **Degenerate / Boundary (Zero State)**: Empty subscription with zero resources. Must return empty lists with `$0.00` totals without throwing `NullReferenceException` or allocating excessive memory.
3. **Transient Network Faults (Throttling / Gateway Brownout)**:
   - `HTTP 429 Too Many Requests` (with `Retry-After: 5` header).
   - `HTTP 503 Service Unavailable`.
   - Pipeline must verify that resilience retry policies engage, wait the mandated time, and recover.
4. **Security & Permission Boundaries**:
   - `HTTP 401 Unauthorized`: Token expired or invalid client credentials.
   - `HTTP 403 Forbidden`: Service Principal lacks `Microsoft.Compute/disks/read` RBAC role. Must fail fast with clear, non-retryable domain exceptions.
5. **Partial Failure / Multi-Subscription Scenarios**:
   - In a batch scan of 10 subscriptions, Subscription 3 throws 403 Forbidden. The scanner must isolate the failure, record an audit warning, and continue scanning Subscriptions 4 through 10 without aborting the entire run.

---

## 2. Comprehensive Cloud Governance Test Matrix

Below is the architectural test matrix specifying the test cases to implement for the Cloud Governance and Credential Auditor services:

| Test ID | Category | Downstream Cloud Scenario | Input Parameters | Expected Outcome / Status | Mock Verification Assertion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TM-01** | Happy Path | Subscription has 2 unattached disks & 1 orphaned NIC | `subId: "sub-prod-01"` | Returns `CloudWasteReport` with total `$158.72` | Verify ARM SDK called once per resource collection |
| **TM-02** | Boundary | Subscription has zero resources | `subId: "sub-empty-02"` | Returns `CloudWasteReport` with 0 items and `$0.00` | Verify empty collections handled without null refs |
| **TM-03** | Boundary | All disks are attached to active VMs | `subId: "sub-clean-03"` | Returns `CloudWasteReport` with 0 unattached items | Verify `DiskState.Attached` filter logic |
| **TM-04** | Transient | ARM returns `HTTP 429` on 1st call, `200 OK` on 2nd | `subId: "sub-prod-01"` | Operation succeeds after 1 retry | Verify ARM client invoked exactly `Times.Exactly(2)` |
| **TM-05** | Security | ARM returns `HTTP 403 Forbidden` | `subId: "sub-locked-05"` | Throws `UnauthorizedAccessException` immediately | Verify zero retries attempted on permanent 403 |
| **TM-06** | Graph-Happy | Tenant has expired secret & expiring certificate | `tenantId: "tenant-01"` | Returns findings with `Expired` and `ExpiringSoon` | Verify days remaining and severity enum mapping |
| **TM-07** | Graph-Zero | Tenant has zero registered applications | `tenantId: "tenant-empty"` | Returns empty findings list | Verify zero warnings or errors generated |
| **TM-08** | Timeout | Graph API hangs indefinitely (> 15s) | `tenantId: "tenant-slow"` | Throws `TimeoutRejectedException` | Verify cancellation token triggered |

---

## 3. Official Documentation Targets
1. [Unit Testing Best Practices in .NET (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
2. [Testing Azure SDK Clients & Mocking Guidance](https://learn.microsoft.com/en-us/dotnet/azure/sdk/testing-mocking)
3. [xUnit Documentation: Theory and Data-Driven Testing](https://xunit.net/docs/getting-started/netcore/cmdline)

---

## 4. Active-Recall Interview Flashcards

### Card 1: Why is testing empty collections (Zero State) critical in cloud governance microservices?
> **Answer**: Cloud environments are dynamic. Newly provisioned subscriptions or staging tenants often have zero resources. If auditing code assumes collections always contain at least one element (e.g. calling `disks.First()` or calculating averages without length checks), the service crashes with `InvalidOperationException: Sequence contains no elements`. Empty collections must return clean zero totals with zero allocations.

### Card 2: How should a unit test verify that a resilience retry policy actually retried a transient error?
> **Answer**: By setting up the mock using sequential setups or call counters (e.g., `mock.SetupSequence()`). The first invocation throws a transient exception (such as `RequestFailedException` with status 429), and the second invocation returns a successful response. The test asserts that the result is successful and calls `mock.Verify(x => x.CallAsync(), Times.Exactly(2))` to prove the retry took place.

### Card 3: Why must HTTP 403 Forbidden responses NEVER trigger automated retries?
> **Answer**: HTTP 403 Forbidden indicates an authorization failure (e.g. missing RBAC role assignment `Microsoft.Compute/disks/read`). Unlike network glitches or rate limits, permissions do not resolve themselves in milliseconds. Retrying a 403 wastes CPU, saturates network sockets, and spams cloud audit logs with repeated access denials.

### Card 4: What is the architectural difference between a Mock, a Stub, and a Fake in .NET testing?
> **Answer**:
> - **Stub**: A simple test double that returns pre-determined canned data with no invocation verification.
> - **Mock**: A pre-programmed test double that registers expected calls and verifies whether specific methods were invoked with exact parameters and frequencies (`mock.Verify`).
> - **Fake**: A working in-memory implementation of an interface (e.g., an in-memory repository using `ConcurrentDictionary`) that simulates real behavior without network dependencies.

### Card 5: How does the Adapter/Wrapper pattern simplify unit testing when interacting with sealed or complex cloud SDKs?
> **Answer**: Third-party cloud SDKs (like `ArmClient` or `GraphServiceClient`) often feature deeply nested, non-virtual, or sealed classes that cannot be cleanly mocked by Moq. By wrapping SDK calls inside a thin domain interface (e.g. `IAzureWasteAuditor`), the application code depends on a clean, 100% mockable interface, isolating third-party SDK complexities from core business logic.

---

## 5. Verification Checklist
- [ ] Understand the 5 testing dimensions: Happy Path, Boundary, Transient, Security, and Partial Failure.
- [ ] Construct a formal Test Matrix covering all permutation paths before writing tests.
- [ ] Ensure non-transient errors (HTTP 401, 403, 404) are verified to never trigger retries.
- [ ] Answer all 5 active-recall flashcards from memory.

---

[Index](index.md) | [Previous](day-22.md) | [Next](day-24.md)
