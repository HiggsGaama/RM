---
layout: default
title: Day 51 - Edge-Case Test Matrices for Agentic Cloud Gateways (Light Day)
---

[Index](index.md) | [Previous](day-50.md) | [Next](day-52.md)

# Day 51: Edge-Case Test Matrices for Agentic Cloud Gateways (Light Day)

Today is a **Light Architecture Day**. Tuesdays are reserved for edge-case boundary analysis, test matrix engineering, fault injection modeling, and active-recall interview preparation.

Agentic systems connecting LLMs to cloud infrastructure operate in highly non-deterministic environments: downstream services time out, users attempt privilege escalation, LLMs hallucinate parameter names, and cloud tenants return empty payloads. Today we construct an exhaustive **5-Dimensional Edge-Case Test Matrix** for production AI gateways.

---

## 1. First-Principles Concept Breakdown

### The Five Critical Edge-Case Failure Vectors

```
                      Agentic Cloud Gateway (FastAPI + LangGraph)
                                           │
         ┌───────────────────┬─────────────┴───────┬───────────────────┐
         ▼                   ▼                     ▼                   ▼
1. Security Bypass   2. Network Outage     3. Data Anomaly     4. LLM Hallucination
- Unauthorized Tool  - Downstream 504      - Empty Tenant      - Invalid JSON
  Invocation           Timeout               (Zero resources)  - Undefined Schema
- Missing RBAC Scope - HTTP 429 Throttle   - Giant Tenant        Arguments
                       (Rate limit storm)    (10,000+ items)
```

---

## 2. The Comprehensive 5-Dimensional Edge-Case Test Matrix

| # | Edge Case Category | Input Stimulus / Trigger | Injected Fault / Failure Condition | Expected System Behavior | Assertion Verification Target |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Unauthorized Invocation** | User with scope `governance:read` calls `delete_orphaned_disk`. | RBAC Guard detects missing `governance:write` permission. | Tool execution halts *before* invoking cloud SDK; returns RFC 7807 403 Forbidden. | Assert HTTP 403; assert downstream Azure ARM client was **never called** (`assert_not_called()`). |
| **2** | **Downstream Timeout** | User requests orphan audit; .NET 8 API hangs for > 3.0s. | `httpx.TimeoutException` raised by connection pool. | Circuit breaker intercepts timeout; returns graceful degradation advisory without crashing graph. | Assert response status is `DEGRADED`; assert partial findings returned with error message. |
| **3** | **Empty Tenant (Zero Data)** | User scans brand new Azure subscription with zero VMs or disks. | Azure ARM SDK returns empty list: `[]`. | System handles empty collection cleanly; does not throw `IndexError` or null pointer; reports zero waste. | Assert `total_orphaned_count == 0`; assert `monthly_waste_usd == 0.0`; assert risk is `LOW`. |
| **4** | **Rate Limiting (HTTP 429)** | Downstream Microsoft Graph SDK returns HTTP 429 with `Retry-After: 5`. | Graph API throttling threshold breached. | Orchestrator reads `Retry-After` header, executes exponential backoff with jitter, and retries. | Assert retry attempt count == 2; assert total execution wait time respects `Retry-After` budget. |
| **5** | **Hallucinated Arguments** | LLM generates tool call containing unexpected parameter `region="us-east-1"`. | Pydantic model validation throws `ValidationError` (`extra="forbid"`). | System intercepts validation error, formats schema guidance, feeds error to model to self-correct. | Assert validation error caught; assert turn 2 self-correction invoked without process crash. |

---

## 3. Official Documentation Targets

Review the official testing and fault injection guidance:
- [Testing LangChain and LangGraph Applications](https://python.langchain.com/docs/contributing/testing/): Unit testing nodes, mocking LLMs, and memory fixtures.
- [OWASP LLM Application Security Verification Standard](https://owasp.org/www-project-top-10-for-large-language-model-applications/): LLM04 Model Denial of Service and LLM06 Excessive Agency.
- [Microsoft Cloud Adoption Framework: Resilience & Fault Injection](https://learn.microsoft.com/en-us/azure/architecture/framework/resiliency/reliability-testing): Chaos testing for cloud microservices.

---

## 4. Active-Recall Flashcards

### Card 1: Why must unauthorized tool calls be asserted to never reach downstream cloud SDKs?
**Answer**: In security compliance testing, verifying that an API returns HTTP 403 is insufficient—the test must also assert `mock_cloud_client.assert_not_called()`. If an authorization check is misplaced (e.g. executed *after* data fetching), unauthorized read side effects or data leakage will occur despite an error status code.

### Card 2: How should an agentic gateway handle a downstream HTTP 504 Gateway Timeout?
**Answer**: It must implement graceful degradation. Rather than returning an unhandled 500 error that crashes the agent conversation, the orchestrator catches the timeout, records a degraded tool status in the audit trail, and instructs the LLM: "The Azure disk audit service is temporarily unreachable; would you like me to retry or proceed with credential auditing only?"

### Card 3: What is the risk of an LLM generating `{"subscription_id": null}` when a string UUID is required?
**Answer**: Without strict Pydantic input guards, a `null` argument will pass into the cloud SDK and cause an unhandled runtime exception (e.g. `ArgumentNullException` or `InvalidSubscriptionId`). Pydantic's `StrictStr` catches this at the boundary, returning a schema violation to the LLM to provide a valid string.

### Card 4: How does testing empty tenant responses (`[]`) prevent downstream arithmetic crashes?
**Answer**: If downstream FinOps logic calculates metrics like `average_waste_per_disk = total_waste / len(disks)`, an empty list causes a fatal `ZeroDivisionError`. Testing with empty tenant payloads ensures that defensive checks (`if not disks: return 0.0`) are enforced throughout the pipeline.

### Card 5: Why is non-deterministic testing (e.g., asserting fuzzy string matching on LLM outputs) an anti-pattern?
**Answer**: Because LLM temperature sampling causes phrasing, sentence structure, and vocabulary to vary across runs, resulting in brittle, flaky CI/CD test suites. Tests should assert on deterministic invariants: Pydantic schema validation, exact enum values (`RiskTier.HIGH`), tool invocation arguments, and numerical bounds ($142.50 \pm 0.01$).

---

## 5. Verification Checklist

- [ ] Explain the five critical edge-case vectors in agentic cloud architectures.
- [ ] Detail the importance of verifying `mock_client.assert_not_called()` during RBAC rejection tests.
- [ ] Design defensive assertions for empty tenant and zero-resource conditions.
- [ ] Master the 5 active-recall flashcards for cloud architecture interviews.

---

[Index](index.md) | [Previous](day-50.md) | [Next](day-52.md)
