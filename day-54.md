---
layout: default
title: Day 54 - Cross-Service Cloud Architecture Diagram: FastAPI, LangGraph & .NET 8 (Light Day)
---

[Index](index.md) | [Previous](day-53.md) | [Next](day-55.md)

# Day 54: Cross-Service Cloud Architecture Diagram: FastAPI, LangGraph & .NET 8 (Light Day)

Today is a **Light Architecture Day**. Fridays are dedicated to cross-service system topology design, polyglot architectural trade-offs, security perimeter visualization, and active-recall interview preparation.

Throughout Months 1 and 2, we architected two complementary enterprise systems:
1. **Month 1 (.NET 8 Web API)**: High-throughput, resilient cloud governance gateway interfacing with Azure Resource Manager and Microsoft Graph SDKs.
2. **Month 2 (Python 3.12 / FastAPI / LangGraph / FastMCP)**: Stateful, autonomous AI reasoning engine with Human-in-the-Loop approval workflows.

Today we synthesize both stacks into an executive **Mermaid System Architecture Diagram** and evaluate the polyglot architectural trade-offs.

---

## 1. First-Principles Concept Breakdown

### The Polyglot Enterprise Philosophy

Why combine .NET 8 with Python 3.12 rather than building in a single language?

| Architectural Dimension | .NET 8 Web API Gateway | Python 3.12 AI Orchestrator |
| :--- | :--- | :--- |
| **Primary Responsibility** | Infrastructure governance, ARM/Graph SDK integration, high-concurrency cloud audits. | Cognitive reasoning, LangGraph state machines, FastMCP tool calling, AI triage. |
| **Runtime Strengths** | Native JIT compilation, high-throughput memory pooling (`SocketsHttpHandler`), compiled type safety. | Rich AI ecosystem, native LangGraph/Pydantic support, dynamic JSON schema manipulation. |
| **Resilience Model** | Polly v8 resilience pipelines, exponential backoff, rate limit token bucket. | LangGraph interrupt breakpoints, ReAct cyclic error recovery, token history trimming. |
| **Security Layer** | RFC 7807 problem details, constant-time API key validation, Azure Managed Identity. | RBAC tool scope decorators, Human-in-the-Loop approval resumption, XML prompt isolation. |

---

## 2. Cross-Service Architecture Diagrams

### 1. Component Topology Diagram

```mermaid
graph TD
    Client["Client / FinOps Dashboard"] -->|HTTPS REST: POST /api/v1/triage/ask| API["FastAPI Triage Gateway (Port 8000)"]

    subgraph "Python 3.12 AI Microservice"
        API -->|Invoke State Machine| LG["LangGraph Engine"]
        LG -->|State Reducers & Breakpoints| CP["Checkpointer (Memory / SQLite)"]
        LG -->|Dynamic Tool Discovery| MCP_C["FastMCP Client"]
        MCP_C -->|JSON-RPC over SSE / HTTP| MCP_S["FastMCP Server (Port 8001)"]
    end

    subgraph ".NET 8 Enterprise Gateway"
        MCP_S -->|HTTP /api/v1/governance/orphaned-resources| DOTNET["ASP.NET Core Web API (Port 5000)"]
        DOTNET -->|Enrich & Log| SERILOG["Serilog (JSON Formatter)"]
        DOTNET -->|ResiliencePipeline| POLLY["Polly v8 Resilience Engine"]
    end

    subgraph "Microsoft Cloud Ecosystem"
        POLLY -->|DefaultAzureCredential| ARM["Azure Resource Manager (ARM)"]
        POLLY -->|Microsoft.Graph SDK v5| ENTRA["Microsoft Entra ID"]
    end
```

### 2. End-to-End Sequence Flow: Autonomous Audit vs. HITL Deletion

```mermaid
sequenceDiagram
    autonumber
    actor User as DevOps Engineer
    participant API as FastAPI Orchestrator
    participant LG as LangGraph StateGraph
    participant MCP as FastMCP Server
    participant NET as .NET 8 Web API
    participant Azure as Azure ARM / Entra ID

    Note over User, Azure: Flow 1: Autonomous Read-Only Audit
    User->>API: POST /api/v1/triage/ask ("Audit unattached disks")
    API->>LG: invoke(state)
    LG->>LG: ClassifyIntent -> SAFE_READ
    LG->>MCP: call_tool("audit_azure_orphans")
    MCP->>NET: GET /api/v1/governance/orphaned-resources
    NET->>Azure: ArmClient.GetDisksAsync()
    Azure-->>NET: 2 unattached managed disks
    NET-->>MCP: HTTP 200 JSON
    MCP-->>LG: Tool Result
    LG->>LG: Synthesize Executive Summary
    LG-->>API: Final State Envelope
    API-->>User: HTTP 200 OK (Executive Briefing + MCP Audit Trail)

    Note over User, Azure: Flow 2: Destructive Remediation with HITL Interrupt
    User->>API: POST /api/v1/agent/run ("Delete disk-old-backup")
    API->>LG: invoke(state)
    LG->>LG: ClassifyIntent -> DESTRUCTIVE_WRITE
    LG->>LG: PrepareProposalManifest
    Note over LG: BREAKPOINT: interrupt_before=["execute_remediation"]
    LG-->>API: Paused State Snapshot (thread_id: "req-99")
    API-->>User: HTTP 202 Accepted (AWAITING_APPROVAL)

    User->>API: POST /api/v1/approvals/req-99/resume {"decision": "APPROVED"}
    API->>LG: update_state() & invoke(None, config)
    LG->>MCP: call_tool("delete_orphaned_disk")
    MCP->>NET: DELETE /api/v1/governance/disks/disk-old-backup
    NET->>Azure: DiskResource.DeleteAsync()
    Azure-->>NET: HTTP 200 OK
    NET-->>MCP: Deleted
    MCP-->>LG: Remediation Succeeded
    LG-->>API: Final Execution Result
    API-->>User: HTTP 200 OK (Resource Permanently Deleted)
```

---

## 3. Official Documentation Targets

Review the official architectural reference guides:
- [Azure Cloud Architecture Center: Microservices Architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/microservices): Polyglot service integration.
- [LangGraph Multi-Agent Architecture Guide](https://langchain-ai.github.io/langgraph/concepts/multi_agent/): Orchestrating specialized worker agents.
- [Enterprise Integration Patterns: Message Translator](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageTranslator.html): Schema translation across language boundaries.

---

## 4. Active-Recall Flashcards

### Card 1: What is the primary architectural justification for a polyglot .NET 8 and Python 3.12 platform?
**Answer**: Leveraging the optimal runtime for each domain: .NET 8 excels at high-throughput, low-latency cloud infrastructure connectivity, strong type safety, and resilient I/O with Azure/Graph SDKs; Python 3.12 provides the undisputed ecosystem standard for AI orchestration, LangGraph state machines, FastMCP tool calling, and dynamic JSON schema manipulation.

### Card 2: In the sequence diagram, why does the destructive action return HTTP 202 Accepted rather than HTTP 200 OK?
**Answer**: HTTP 202 Accepted indicates that the request has been accepted for processing, but execution is incomplete. In a Human-in-the-Loop workflow, the state machine hits an interrupt breakpoint and suspends; returning HTTP 202 with `thread_id` informs the client that human administrative approval is required before execution can finish.

### Card 3: How does the FastMCP layer protect the .NET 8 API from LLM hallucinations?
**Answer**: FastMCP acts as an API gateway firewall: it strictly validates model arguments against Pydantic schemas and enforces `@require_scope` RBAC permissions *before* dispatching HTTP calls to the .NET 8 API, ensuring downstream services never receive malformed or unauthorized requests.

### Card 4: How is state preserved when LangGraph execution halts at an interrupt node?
**Answer**: The LangGraph engine captures the entire state dictionary (including variables, user intent, and proposed manifests) and serializes it to an external checkpointer (such as PostgreSQL or SQLite) indexed by `thread_id` and `checkpoint_id`, freeing memory resources while awaiting human approval.

### Card 5: How does the tamper-evident MCP Audit Trail support enterprise compliance?
**Answer**: By capturing an append-only log of every tool execution—including tool name, execution timestamp, arguments, latency, and status—security and FinOps auditors can verify the exact chain of evidence and API calls that justified automated recommendations or infrastructure deletions.

---

## 5. Verification Checklist

- [ ] Explain the architectural trade-offs of combining .NET 8 and Python 3.12.
- [ ] Trace the complete sequence flow for an autonomous read-only audit.
- [ ] Trace the complete sequence flow for a destructive remediation with human-in-the-loop approval.
- [ ] Master the 5 active-recall flashcards for cloud architecture interviews.

---

[Index](index.md) | [Previous](day-53.md) | [Next](day-55.md)
