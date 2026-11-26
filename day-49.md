---
layout: default
title: Day 49 - Enterprise Triage API: Executive Summaries & MCP Audit Trails
---

[Index](index.md) | [Previous](day-48.md) | [Next](day-50.md)

# Day 49: Enterprise Triage API: Executive Summaries & MCP Audit Trails

In enterprise cloud operations, leadership and security engineers require transparency into AI decision-making. When an autonomous agent provides an executive briefing, stakeholders must be able to inspect the underlying **Audit Trail**: which MCP tools were invoked, what parameters were supplied, the execution latency, and the raw responses returned by the cloud provider.

Today's capstone drill synthesizes all concepts mastered throughout Month 2: **LangGraph Stateful Orchestration**, **FastMCP Tool Execution**, **Token Trimming**, and **FastAPI Production Architecture**. We will expose `POST /api/v1/triage/ask`, delivering both an executive summary and a tamper-evident audit trail of every MCP tool invocation.

---

## 1. First-Principles Concept Breakdown

### The Enterprise Triage Architecture

```
Client / Dashboard
        │
        ├── POST /api/v1/triage/ask {"query": "Audit orphaned assets in sub-prod-001"}
        ▼
┌────────────────────────────────────────────────────────┐
│ FastAPI Triage Controller                              │
│  └── Dispatches to Compiled LangGraph Workflow         │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ LangGraph State Machine Execution                      │
│  ├── 1. Message History Trimmer Node                   │
│  ├── 2. Intent Classification Node                     │
│  ├── 3. MCP Tool Dispatcher Node                       │
│  │    ├── Dispatches to FastMCP Tool                   │
│  │    └── Records Tool Name, Duration, Args, Status    │
│  └── 4. Executive Synthesis Node                       │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ HTTP 200 OK Response Envelope                          │
│ {                                                      │
│   "executive_summary": "...",                          │
│   "financial_impact_usd": 142.50,                      │
│   "risk_tier": "HIGH",                                 │
│   "mcp_audit_trail": [                                 │
│     {                                                  │
│       "tool_name": "audit_azure_orphans",              │
│       "duration_ms": 124,                              │
│       "status": "SUCCESS",                             │
│       "parameters": { "subscription_id": "..." }       │
│     }                                                  │
│   ]                                                    │
│ }                                                      │
└────────────────────────────────────────────────────────┘
```

### Immutable MCP Audit Trail Logging

Every tool execution in the LangGraph state machine appends an immutable record to the `audit_trail` channel using the `operator.add` reducer:
```python
@dataclass(frozen=True)
class ToolAuditEntry:
    tool_name: str
    execution_timestamp: str
    duration_ms: int
    arguments: Dict[str, Any]
    status: str
```
This guarantees that compliance, security, and FinOps teams can trace every dollar saved or risk identified directly back to concrete cloud API telemetry.

---

## 2. Hands-On Lab: Building the Production Triage API in Python 3.12

We will implement the complete enterprise triage microservice in `enterprise_triage_api.py`.

### Prerequisites
```bash
pip install fastapi>=0.110.0 uvicorn>=0.28.0 langgraph>=0.0.30 pydantic>=2.6.0 httpx>=0.27.0
```

### Implementation: `enterprise_triage_api.py`

```python
"""
Enterprise Triage API: Executive Summaries & MCP Audit Trails
Synthesizes:
1. LangGraph StateGraph orchestration.
2. FastMCP tool invocation with granular timing & telemetry.
3. Production FastAPI endpoint POST /api/v1/triage/ask.
"""

import operator
import time
from datetime import datetime, timezone
from enum import Enum
from typing import Annotated, Any, Dict, List, Optional, TypedDict
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, ConfigDict, Field
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. API Request & Response Contracts
# -------------------------------------------------------------
class TriageRequest(BaseModel):
    query: str = Field(description="User diagnostic question or command.")
    target_environment: str = Field(description="Target Azure Subscription ID or Tenant.")


class RiskTier(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"


class ToolAuditRecord(BaseModel):
    model_config = ConfigDict(extra="forbid")
    tool_name: str
    executed_at: str
    duration_ms: int
    arguments: Dict[str, Any]
    status: str
    records_retrieved: int


class TriageResponseEnvelope(BaseModel):
    model_config = ConfigDict(extra="forbid")
    query: str
    target_environment: str
    overall_risk: RiskTier
    monthly_waste_usd: float
    executive_summary: str
    recommendations: List[str]
    mcp_audit_trail: List[ToolAuditRecord]
    total_pipeline_latency_ms: int


# -------------------------------------------------------------
# 2. LangGraph State Machine
# -------------------------------------------------------------
class TriageGraphState(TypedDict):
    query: str
    target_environment: str
    intent: Optional[str]
    tool_findings: Dict[str, Any]
    # Append-only audit channel
    audit_trail: Annotated[List[ToolAuditRecord], operator.add]
    overall_risk: RiskTier
    monthly_waste_usd: float
    executive_summary: Optional[str]
    recommendations: List[str]


def classify_triage_intent(state: TriageGraphState) -> Dict[str, Any]:
    q = state["query"].lower()
    intent = "AUDIT_ORPHANS" if any(w in q for w in ["disk", "nic", "orphan", "spend"]) else "AUDIT_SECRETS"
    return {"intent": intent}


def execute_mcp_tool_node(state: TriageGraphState) -> Dict[str, Any]:
    intent = state.get("intent", "AUDIT_ORPHANS")
    target = state["target_environment"]

    start_time = time.perf_counter()
    tool_name = "audit_azure_orphans" if intent == "AUDIT_ORPHANS" else "check_expiring_secrets"
    tool_args = {"subscription_id" if intent == "AUDIT_ORPHANS" else "tenant_id": target}

    # Simulate external FastMCP tool call execution
    time.sleep(0.08)  # 80ms latency simulation

    if intent == "AUDIT_ORPHANS":
        findings = {
            "disks": [{"name": "disk-db-old", "cost": 96.00}, {"name": "disk-temp", "cost": 46.50}],
            "total_waste": 142.50,
            "risk": RiskTier.HIGH
        }
        retrieved_count = 2
    else:
        findings = {
            "credentials": [{"app": "PaymentWorker", "expires_in_days": 6}],
            "total_waste": 0.0,
            "risk": RiskTier.CRITICAL
        }
        retrieved_count = 1

    duration_ms = int((time.perf_counter() - start_time) * 1000)

    audit_entry = ToolAuditRecord(
        tool_name=tool_name,
        executed_at=datetime.now(timezone.utc).isoformat(),
        duration_ms=duration_ms,
        arguments=tool_args,
        status="SUCCESS",
        records_retrieved=retrieved_count
    )

    return {
        "tool_findings": findings,
        "audit_trail": [audit_entry],
        "monthly_waste_usd": findings["total_waste"],
        "overall_risk": findings["risk"]
    }


def synthesize_triage_report_node(state: TriageGraphState) -> Dict[str, Any]:
    findings = state["tool_findings"]
    waste = state["monthly_waste_usd"]
    risk = state["overall_risk"]

    if state["intent"] == "AUDIT_ORPHANS":
        summary = (
            f"Autonomous FinOps audit completed for subscription '{state['target_environment']}'. "
            f"Identified {len(findings.get('disks', []))} unattached managed disks contributing to "
            f"${waste:.2f}/month in unutilized cloud spend."
        )
        recs = [
            "Deprovision unattached managed disk 'disk-db-old' to recover $96.00/mo.",
            "Enforce Azure Policy tagging rules to alert on disks unattached for > 14 days."
        ]
    else:
        summary = (
            f"Security compliance audit completed for tenant '{state['target_environment']}'. "
            f"Critical service principal credentials will expire in less than 7 days."
        )
        recs = [
            "Immediately rotate client secret for App 'PaymentWorker'.",
            "Migrate from client secrets to Azure Managed Identities or Workload Identity Federation."
        ]

    return {
        "executive_summary": summary,
        "recommendations": recs
    }


# Build and compile graph
builder = StateGraph(TriageGraphState)
builder.add_node("classify", classify_triage_intent)
builder.add_node("execute_mcp", execute_mcp_tool_node)
builder.add_node("synthesize", synthesize_triage_report_node)

builder.add_edge(START, "classify")
builder.add_edge("classify", "execute_mcp")
builder.add_edge("execute_mcp", "synthesize")
builder.add_edge("synthesize", END)

triage_graph = builder.compile()


# -------------------------------------------------------------
# 3. FastAPI Service
# -------------------------------------------------------------
app = FastAPI(
    title="Cloud Architecture AI Triage API",
    version="1.0.0",
    description="Stateful LangGraph & FastMCP triage engine with transparent audit logging."
)


@app.post("/api/v1/triage/ask", response_model=TriageResponseEnvelope)
async def ask_triage_question(req: TriageRequest):
    """Executes stateful agent triage pipeline and returns executive report with MCP audit trail."""
    start_total = time.perf_counter()

    initial_state: TriageGraphState = {
        "query": req.query,
        "target_environment": req.target_environment,
        "intent": None,
        "tool_findings": {},
        "audit_trail": [],
        "overall_risk": RiskTier.LOW,
        "monthly_waste_usd": 0.0,
        "executive_summary": None,
        "recommendations": []
    }

    try:
        final_state = triage_graph.invoke(initial_state)
    except Exception as ex:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f"Triage pipeline execution failed: {ex}"
        )

    total_latency_ms = int((time.perf_counter() - start_total) * 1000)

    return TriageResponseEnvelope(
        query=req.query,
        target_environment=req.target_environment,
        overall_risk=final_state["overall_risk"],
        monthly_waste_usd=final_state["monthly_waste_usd"],
        executive_summary=final_state["executive_summary"],
        recommendations=final_state["recommendations"],
        mcp_audit_trail=final_state["audit_trail"],
        total_pipeline_latency_ms=total_latency_ms
    )


# -------------------------------------------------------------
# 4. Standalone Test Verification Harness
# -------------------------------------------------------------
if __name__ == "__main__":
    import asyncio
    from httpx import AsyncClient, ASGITransport

    async def verify_endpoint():
        print("=== Testing POST /api/v1/triage/ask In-Process ===")
        transport = ASGITransport(app=app)
        async with AsyncClient(transport=transport, base_url="http://test") as client:
            payload = {
                "query": "Audit orphaned disks and estimate cloud waste",
                "target_environment": "sub-production-finops-101"
            }
            res = await client.post("/api/v1/triage/ask", json=payload)
            print(f"Status Code: {res.status_code}")
            data = res.json()
            print("\nResponse Body:")
            import json
            print(json.dumps(data, indent=2))

            assert res.status_code == 200
            assert data["overall_risk"] == "HIGH"
            assert data["monthly_waste_usd"] == 142.50
            assert len(data["mcp_audit_trail"]) == 1
            assert data["mcp_audit_trail"][0]["tool_name"] == "audit_azure_orphans"
            print("\nEndpoint verification successful: Complete audit trail delivered!")

    asyncio.run(verify_endpoint())
```

### Execution & Verification
Run the triage API test harness:
```bash
python enterprise_triage_api.py
```

### Expected Output
```text
=== Testing POST /api/v1/triage/ask In-Process ===
Status Code: 200

Response Body:
{
  "query": "Audit orphaned disks and estimate cloud waste",
  "target_environment": "sub-production-finops-101",
  "overall_risk": "HIGH",
  "monthly_waste_usd": 142.5,
  "executive_summary": "Autonomous FinOps audit completed for subscription 'sub-production-finops-101'. Identified 2 unattached managed disks contributing to $142.50/month in unutilized cloud spend.",
  "recommendations": [
    "Deprovision unattached managed disk 'disk-db-old' to recover $96.00/mo.",
    "Enforce Azure Policy tagging rules to alert on disks unattached for > 14 days."
  ],
  "mcp_audit_trail": [
    {
      "tool_name": "audit_azure_orphans",
      "executed_at": "2026-11-26T06:35:00.000000+00:00",
      "duration_ms": 82,
      "arguments": {
        "subscription_id": "sub-production-finops-101"
      },
      "status": "SUCCESS",
      "records_retrieved": 2
    }
  ],
  "total_pipeline_latency_ms": 86
}

Endpoint verification successful: Complete audit trail delivered!
```

---

## 3. Verification Checklist

- [ ] Explain how LangGraph state reducers (`operator.add`) maintain tamper-evident audit logs across multi-node graphs.
- [ ] Diagram the complete request/response lifecycle of `POST /api/v1/triage/ask`.
- [ ] Understand how strict Pydantic models guarantee consistent schema contracts for upstream consumer apps.
- [ ] Run `enterprise_triage_api.py` and verify that both the executive summary and the MCP tool audit trail are properly returned.

---

[Index](index.md) | [Previous](day-48.md) | [Next](day-50.md)
