---
layout: default
title: Day 28 - Month 1 Capstone: Repo 1 Architecture & Launch
---

[Index](index.md) | [Previous](day-27.md) | [Next](day-29.md)

# Day 28 - Month 1 Capstone: Repo 1 Architecture & Launch

Congratulations on reaching **Day 28**—the final day of **Month 1**. Over the past four weeks, you journeyed from C# memory allocation mechanics and high-throughput async orchestration, to ASP.NET Core Web API architecture, programmatic Azure & Graph SDK governance, resilient Polly v8 pipelines, xUnit testing, and non-root Docker containerization.

Today marks the formal capstone release of **Repo 1: Azure Identity & Resource Governance Web API**. This document serves as the master Architectural Decision Record (ADR), technical specification, Mermaid system architecture topology, and operational runbook.

---

## 1. System Architecture Topology (Mermaid)

Below is the complete architectural topology of the Governance Platform, illustrating client ingress, security boundaries, middleware pipelines, domain orchestrators, Polly v8 resilience wrappers, and downstream cloud identity integrations:

```mermaid
flowchart TD
    subgraph ClientLayer["Client & Ingress Layer"]
        Portal["FinOps & SecOps Portal"]
        CLI["Automation CLI / CI/CD"]
        Ingress["API Gateway / Reverse Proxy"]
    end

    subgraph SecurityBoundary["Container Security Boundary (Port 8080 / Non-Root UID 1654)"]
        subgraph MiddlewarePipeline["ASP.NET Core Middleware Pipeline"]
            CorrId["CorrelationIdMiddleware (X-Correlation-ID)"]
            Serilog["Serilog Compact JSON Logging (LogContext)"]
            AuthFilter["ApiKeyAuthFilter (Constant-Time Verification)"]
            ExceptionHndlr["GlobalExceptionHandler (RFC 7807 ProblemDetails)"]
        end

        subgraph Controllers["API Controllers Layer"]
            GovCtrl["GovernanceController (/api/v1/governance)"]
            AuditCtrl["AuditReportsController (/api/v1/auditreports)"]
        end

        subgraph DomainServices["Domain & Application Services"]
            GovService["GovernanceService"]
            WasteAuditor["CloudWasteAuditorService"]
            CredAuditor["EntraCredentialAuditorService"]
        end

        subgraph ResilienceLayer["Polly v8 Resilience Pipelines"]
            RetryPolicy["Exponential Backoff + Jitter"]
            ThrottlingHandler["Dynamic DelayGenerator (Retry-After)"]
            TimeoutPolicy["Total Request Timeout (15s)"]
        end

        subgraph IdentityLayer["Azure Identity Framework"]
            DAC["DefaultAzureCredential (Azure.Identity)"]
            TokenCache["In-Memory Token Cache"]
        end
    end

    subgraph ExternalCloud["External Cloud Providers"]
        ARM["Azure Resource Manager (Disks, NICs)"]
        Graph["Microsoft Graph API (Entra ID Apps, Secrets)"]
        EntraSTS["Microsoft Entra ID STS (OAuth 2.0 Tokens)"]
    end

    Portal --> Ingress
    CLI --> Ingress
    Ingress --> CorrId
    CorrId --> Serilog
    Serilog --> AuthFilter
    AuthFilter --> ExceptionHndlr
    ExceptionHndlr --> GovCtrl
    ExceptionHndlr --> AuditCtrl

    GovCtrl --> GovService
    GovService --> WasteAuditor
    GovService --> CredAuditor

    WasteAuditor --> ResilienceLayer
    CredAuditor --> ResilienceLayer

    ResilienceLayer --> DAC
    DAC --> EntraSTS
    EntraSTS -.-> TokenCache
    TokenCache -.-> ResilienceLayer

    ResilienceLayer --> ARM
    ResilienceLayer --> Graph

    classDef client fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef middleware fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    classDef domain fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef cloud fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    class Portal,CLI,Ingress client;
    class CorrId,Serilog,AuthFilter,ExceptionHndlr,GovCtrl,AuditCtrl middleware;
    class GovService,WasteAuditor,CredAuditor,RetryPolicy,ThrottlingHandler,TimeoutPolicy,DAC,TokenCache domain;
    class ARM,Graph,EntraSTS cloud;
```

---

## 2. Repo 1 Feature Matrix & Architectural Patterns

| Component | Architecture Pattern | Implementation Details |
| :--- | :--- | :--- |
| **API Endpoints** | RESTful Controller Hierarchy | Namespaced under `api/v1/governance/`, returning immutable `record` DTOs. |
| **Authentication** | Constant-Time API Key Filter | `ApiKeyAuthFilter` inspecting `X-API-KEY` via `CryptographicOperations.FixedTimeEquals`. |
| **Error Handling** | RFC 7807 Problem Details | Global `IExceptionHandler` mapping domain exceptions (`ResourceNotFound`, `InsufficientQuota`) to JSON. |
| **Observability** | Semantic Structured Logging | `Serilog` emitting single-line compact JSON enriched with `CorrelationId` from `LogContext`. |
| **Cloud Identity** | Zero-Trust Token Auth | `DefaultAzureCredential` tuned via `DefaultAzureCredentialOptions` targeting `management.azure.com`. |
| **Resource Waste** | Cloud FinOps Auditor | `CloudWasteAuditorService` querying unattached disks (`DiskState.Unattached`) and orphaned NICs. |
| **Identity Hygiene** | Entra ID Credential Auditor | `EntraCredentialAuditorService` inspecting `PasswordCredentials` and `KeyCredentials` expiration. |
| **Resilience** | Polly v8 Pipelines | `ResiliencePipelineBuilder` combining exponential backoff, jitter, and dynamic `Retry-After` parsing. |
| **Containerization**| Hardened Multi-Stage Docker | Non-root execution (`USER app`, UID 1654), listening on unprivileged port 8080, image size ~212MB. |

---

## 3. Production Configuration Reference

The service is configured using the **12-Factor App (Factor III)** methodology via environment variables (using double underscores for nested keys):

```bash
# Security Credentials
PlatformSecurity__ApiKey="SEC-ENTERPRISE-PROD-998877665544"

# Azure & Identity Settings
Azure__TenantId="72f988bf-86f1-41af-91ab-2d7cd011db47"
Azure__SubscriptionId="sub-enterprise-prod-001"

# Governance Thresholds
Governance__WarningThresholdDays="30"
Governance__MaxConcurrency="10"

# Kestrel Port Binding
ASPNETCORE_HTTP_PORTS="8080"
```

---

## 4. API Endpoint Catalog & Sample Responses

### 1. `GET /api/v1/governance/orphaned-resources`
Returns all unattached managed disks and orphaned network interface cards within a target subscription, including estimated monthly financial waste.

```json
{
  "subscriptionId": "sub-enterprise-prod-001",
  "generatedAtUtc": "2026-11-26T07:15:00Z",
  "totalOrphanedDisks": 2,
  "totalOrphanedNics": 1,
  "totalMonthlyWasteUsd": 158.72,
  "items": [
    {
      "resourceId": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-data/providers/Microsoft.Compute/disks/datadisk-orphaned-analytics",
      "name": "datadisk-orphaned-analytics",
      "resourceType": "ManagedDisk",
      "resourceGroup": "rg-data",
      "estimatedMonthlyWasteUsd": 138.24
    },
    {
      "resourceId": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/temp-test-disk-01",
      "name": "temp-test-disk-01",
      "resourceType": "ManagedDisk",
      "resourceGroup": "rg-dev",
      "estimatedMonthlyWasteUsd": 20.48
    },
    {
      "resourceId": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-dev/providers/Microsoft.Network/networkInterfaces/nic-dangling-legacy",
      "name": "nic-dangling-legacy",
      "resourceType": "NetworkInterface",
      "resourceGroup": "rg-dev",
      "estimatedMonthlyWasteUsd": 0.00
    }
  ]
}
```

### 2. `GET /api/v1/governance/stale-credentials`
Audits Entra ID application registrations, identifying expired passwords/certificates (critical operational risk) and credentials expiring within 30 days.

```json
{
  "generatedAtUtc": "2026-11-26T07:15:05Z",
  "totalExpired": 1,
  "totalExpiringSoon": 1,
  "credentials": [
    {
      "appId": "11111111-aaaa-bbbb-cccc-000000000001",
      "appDisplayName": "Enterprise Payment Gateway Service",
      "credentialType": "ClientSecret",
      "expirationUtc": "2026-11-21T06:35:00Z",
      "daysRemaining": -5,
      "status": "EXPIRED"
    },
    {
      "appId": "22222222-aaaa-bbbb-cccc-000000000002",
      "appDisplayName": "Cloud Telemetry Ingestion Daemon",
      "credentialType": "ClientSecret",
      "expirationUtc": "2026-12-10T06:35:00Z",
      "daysRemaining": 14,
      "status": "EXPIRING_SOON"
    }
  ]
}
```

---

## 5. Month 1 Architectural Wrap-Up & Transition to Month 2

With **Month 1 (Days 01–28)** successfully completed, you have built and deployed a production-grade, containerized cloud platform service adhering to modern distributed systems standards.

### Month 2 Preview: Distributed Cloud Architecture & Event Streaming
Starting on **Day 29**, Month 2 expands beyond single-node microservices into large-scale distributed architectures:
- **Week 5 (Days 29–35)**: Cloud Virtual Networks, Subnet Topologies, Private Links, Mutual TLS (mTLS), and YARP Reverse Proxy.
- **Week 6 (Days 36–42)**: Distributed Messaging & Event Streaming (Kafka, Azure Service Bus, SQS, Idempotency).
- **Week 7 (Days 43–49)**: Cloud Storage, Distributed Caching (Redis), and Distributed Synchronization (Redlock).
- **Week 8 (Days 50–56)**: Kubernetes (K8s), StatefulSets, KEDA Event-Driven Autoscaling, and GitOps with ArgoCD.

---

## 6. Verification Checklist
- [ ] Review the complete Mermaid architecture diagram representing Repo 1.
- [ ] Confirm all Month 1 unit tests (`xUnit`) and integration tests (`WebApplicationFactory`) pass.
- [ ] Build and run the non-root Docker container on port 8080.
- [ ] Validate that all 28 days of Month 1 are checked off in `index.md`.

---

[Index](index.md) | [Previous](day-27.md) | [Next](day-29.md)
