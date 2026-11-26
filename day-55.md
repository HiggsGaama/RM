---
layout: default
title: Day 55 - Repo 2 Capstone: Architecture Documentation & Local Orchestration
---

[Index](index.md) | [Previous](day-54.md) | [Next](day-56.md)

# Day 55: Repo 2 Capstone: Architecture Documentation & Local Orchestration

In enterprise software engineering, code without rigorous architecture documentation and reproducible execution instructions is unusable. Principal Engineers and Cloud Architects are evaluated on their ability to write production-ready **System Readmes** that communicate architecture trade-offs, security perimeters, environment configurations, and local orchestration commands.

Today's drill finalizes the complete, portfolio-grade `README.md` for our second flagship repository: **Repo 2 — Agentic Cloud Triage Service**.

---

## 1. First-Principles Concept Breakdown

### The Anatomy of an Elite Open-Source Repository README

A professional microservice README must answer four critical questions within 60 seconds:
1. **What business problem does it solve?** (Autonomous cloud posture triage and FinOps waste elimination).
2. **How is it architected?** (FastAPI orchestration, LangGraph state machines, FastMCP typed tools, .NET 8 integration).
3. **What are the security guardrails?** (Zero-trust RBAC scopes, Human-in-the-Loop interrupt breakpoints, XML prompt isolation).
4. **How do I run it locally right now?** (One-command Docker Compose execution with sample cURL commands and JSON responses).

---

## 2. Hands-On Lab: Authoring the Repo 2 `README.md`

We will generate the complete, production-ready `README.md` for Repo 2.

### Implementation: `README.md`

```markdown
# Agentic Cloud Triage Service (Repo 2)

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110.0-009688.svg)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Stateful%20Agents-orange.svg)](https://langchain-ai.github.io/langgraph/)
[![FastMCP](https://img.shields.io/badge/MCP-FastMCP%20Server-purple.svg)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An enterprise-grade, stateful AI cloud governance and triage microservice built in **Python 3.12**, **FastAPI**, **LangGraph**, and **FastMCP**.

The service autonomously triages cloud infrastructure alerts, audits abandoned Azure resources and expiring Entra ID credentials, enforces strict **Human-in-the-Loop (HITL)** approval breakpoints before executing destructive remediations, and returns executive briefings accompanied by tamper-evident **MCP tool audit trails**.

---

## 1. System Architecture

The service operates as the cognitive intelligence layer in a polyglot microservices ecosystem, consuming the high-performance **.NET 8 Cloud Governance Web API** (Repo 1) over private container networks.

```
┌────────────────────────────────────────────────────────┐
│ Client / Web Console / DevOps Admin                    │
└───────────────────────────┬────────────────────────────┘
                            │ HTTPS: POST /api/v1/triage/ask
                            ▼
┌────────────────────────────────────────────────────────┐
│ FastAPI Orchestration Layer (Port 8000)                │
│  ├── Correlation ID & Structured JSON Logging          │
│  └── Dispatches to Compiled LangGraph State Machine    │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ LangGraph Stateful Agent Workflow                      │
│  ├── 1. Message History Trimmer (Pins SystemMessage)   │
│  ├── 2. Intent Classifier Node                         │
│  ├── 3. Dynamic Tool Dispatcher (FastMCP Client)       │
│  │    ├── Enforces @require_scope RBAC Decorators      │
│  │    └── Records Timed Audit Trail (operator.add)     │
│  ├── 4. Breakpoint Guard (interrupt_before=["delete"]) │
│  └── 5. Executive Synthesis Node (Pydantic Schema)     │
└───────────────────────────┬────────────────────────────┘
                            │ JSON-RPC over SSE / HTTP
                            ▼
┌────────────────────────────────────────────────────────┐
│ FastMCP Governance Server (Port 8001)                  │
│  ├── audit_azure_orphans                               │
│  ├── check_expiring_secrets                            │
│  └── delete_orphaned_disk (HITL Gated)                 │
└───────────────────────────┬────────────────────────────┘
                            │ Internal HTTP (Port 5000)
                            ▼
┌────────────────────────────────────────────────────────┐
│ .NET 8 Cloud Governance Web API (Repo 1)               │
│  ├── Polly v8 Resilience Pipelines                     │
│  └── Azure Resource Manager & Microsoft Graph SDK v5   │
└────────────────────────────────────────────────────────┘
```

---

## 2. Key Features & Architectural Patterns

- **Stateful Cyclic Agent Workflows**: Built on `langgraph.graph.StateGraph` with strongly typed `TypedDict` schemas and immutable append-only channels (`Annotated[list, operator.add]`).
- **Human-in-the-Loop (HITL) Interrupts**: Read-only audits execute autonomously in $< 200\text{ms}$; destructive mutations halt at `interrupt_before` breakpoints, return `HTTP 202 Accepted` with a `thread_id`, and resume only upon authorized administrative approval.
- **FastMCP Typed Tool Integration**: Tools expose strictly typed Pydantic v2 schemas and comprehensive LLM docstrings, enabling zero-shot model tool calling without hallucinated arguments.
- **Zero-Trust RBAC Guards**: Declarative `@require_scope("governance:read" / "governance:write")` decorators intercept and reject unauthorized tool calls *before* reaching cloud SDKs.
- **Indirect Prompt-Injection Defenses**: External tool outputs are wrapped in XML isolation tags (`<tool_output>`) and ChatML delimiters are escaped, preventing untrusted cloud resource tags from hijacking model execution.
- **Token-Budget History Trimming**: Dynamically trims conversation turns to fit bounded context budgets while strictly pinning the root `SystemMessage`.
- **Tamper-Evident Audit Trails**: Every tool invocation records tool name, parameters, execution latency, and return status for enterprise audit compliance.

---

## 3. Technology Stack

- **Runtime**: Python 3.12 (Debian Bookworm slim runtime)
- **Web Framework**: FastAPI 0.110+, Uvicorn 0.28+
- **Agent Orchestration**: LangGraph 0.0.30+, LangChain Core
- **Tool Protocol**: Model Context Protocol (FastMCP Python SDK)
- **Validation**: Pydantic v2.6+
- **Testing**: Pytest 8.0+, Pytest-AsyncIO, AsyncMock
- **Containerization**: Docker multi-stage build, Non-root user (`appuser` UID 10001), Docker Compose

---

## 4. Quickstart: Local Docker Compose Orchestration

### Prerequisites
- Docker Engine 24.0+
- Docker Compose v2+

### 1. Clone & Launch Polyglot Stack
```bash
# Clone the repository
git clone https://github.com/contoso-cloud/agentic-cloud-triage-service.git
cd agentic-cloud-triage-service

# Build and launch all services in background
docker compose up --build -d

# Verify container health status
docker compose ps
```

### 2. Execute Autonomous Read-Only Audit
```bash
curl -X POST http://localhost:8000/api/v1/triage/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Audit orphaned managed disks and estimate cloud waste",
    "target_environment": "sub-production-finops-101"
  }'
```

#### Sample Response:
```json
{
  "query": "Audit orphaned managed disks and estimate cloud waste",
  "target_environment": "sub-production-finops-101",
  "overall_risk": "HIGH",
  "monthly_waste_usd": 142.50,
  "executive_summary": "Autonomous FinOps audit completed for subscription 'sub-production-finops-101'. Identified 2 unattached managed disks contributing to $142.50/month in unutilized cloud spend.",
  "recommendations": [
    "Deprovision unattached managed disk 'disk-db-old' to recover $96.00/mo.",
    "Enforce Azure Policy tagging rules to alert on disks unattached for > 14 days."
  ],
  "mcp_audit_trail": [
    {
      "tool_name": "audit_azure_orphans",
      "executed_at": "2026-11-26T06:40:00Z",
      "duration_ms": 84,
      "arguments": {
        "subscription_id": "sub-production-finops-101"
      },
      "status": "SUCCESS",
      "records_retrieved": 2
    }
  ],
  "total_pipeline_latency_ms": 92
}
```

### 3. Execute Destructive Remediation with HITL Approval
```bash
# Step A: Request deletion -> Returns HTTP 202 Accepted with thread_id
curl -i -X POST http://localhost:8000/api/v1/agent/run \
  -H "Content-Type: application/json" \
  -d '{
    "thread_id": "req-session-991",
    "query": "Permanently delete unattached disk disk-db-old",
    "target_resource": "subscriptions/sub-101/disks/disk-db-old"
  }'

# Step B: Administrator reviews proposal and resumes execution
curl -X POST http://localhost:8000/api/v1/approvals/req-session-991/resume \
  -H "Content-Type: application/json" \
  -d '{
    "decision": "APPROVED",
    "approver_id": "lead.architect@contoso.com"
  }'
```

---

## 5. Running Unit & Integration Tests

All unit tests use deterministic mocks (`AsyncMock`) and require **zero live API keys**:
```bash
# Install test dependencies
pip install -r requirements-dev.txt

# Run full test suite with coverage
pytest -v --cov=. --cov-report=term-missing
```

---

## 6. Security & Threat Model

| Threat | Mitigation Mechanism | Verification Test |
| :--- | :--- | :--- |
| **Confused Deputy Attack** | `@require_scope` decorator validates caller JWT tokens before tool dispatch. | `test_rbac_unauthorized_scope_rejected` |
| **Indirect Prompt Injection** | Tool outputs isolated in strict XML envelopes; ChatML tokens escaped. | `test_indirect_prompt_injection_isolation` |
| **Runaway LLM Token Loops** | LangGraph `recursion_limit=25` and loop iteration circuit breakers. | `test_recursion_limit_halts_infinite_loop` |
| **Container Breakout** | Non-root `appuser` (UID 10001), read-only rootfs, zero build tools in runtime image. | Docker Bench for Security |
```

---

## 3. Verification Checklist

- [ ] Verify that the `README.md` documents architecture, security boundaries, and quickstart commands without placeholders.
- [ ] Ensure all curl commands and sample JSON payloads match the FastAPI response models.
- [ ] Confirm the security threat matrix clearly explains RBAC, prompt isolation, and HITL safeguards.
- [ ] Save and validate the complete `README.md` file for Repo 2.

---

[Index](index.md) | [Previous](day-54.md) | [Next](day-56.md)
