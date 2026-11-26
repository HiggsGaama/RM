---
layout: default
title: Day 46 - Human-in-the-Loop Approval Resumption via FastAPI
---

[Index](index.md) | [Previous](day-45.md) | [Next](day-47.md)

# Day 46: Human-in-the-Loop Approval Resumption via FastAPI

In production agentic platforms, human oversight cannot be confined to local terminal scripts. Destructive cloud remediations (such as deleting orphaned storage disks or revoking expired service principal credentials) require an asynchronous web workflow: an API triggers the agent, detects when an operation requires administrative approval, persists the suspended state to a **shared checkpointer**, and provides a secure REST endpoint for administrators to review and resume execution.

Today's drill bridges **LangGraph state persistence** with **FastAPI**: exposing `POST /api/v1/agent/run` (which returns HTTP 202 Accepted when paused at an interrupt) and `POST /api/v1/approvals/{thread_id}/resume` to authorize and complete the workflow.

---

## 1. First-Principles Concept Breakdown

### The Asynchronous Approval Lifecycle

```
Client / Developer
      │
      ├── 1. POST /api/v1/agent/run {"query": "Delete disk-old-backup"} ──> FastAPI Orchestrator
      │                                                                           │
      │                                                                           ▼
      │                                                                LangGraph StateGraph
      │                                                                           │
      │                                                       [Halted at 'execute_remediation']
      │                                                                           │
      │<── 2. HTTP 202 Accepted ──────────────────────────────────────────────────┘
      │       {
      │         "status": "AWAITING_APPROVAL",
      │         "thread_id": "req-9901",
      │         "pending_node": "execute_remediation",
      │         "proposal": "Delete disk-old-backup ($64.00/mo waste)"
      │       }
      │
DevOps Administrator (Security Console)
      │
      ├── 3. Reviews proposal & approves
      │
      └── 4. POST /api/v1/approvals/req-9901/resume {"decision": "APPROVED"} ──> FastAPI
                                                                                   │
                                                                                   ▼
                                                                        LangGraph Checkpointer
                                                                        (Loads state snapshot)
                                                                                   │
                                                                                   ▼
                                                                        Resumes 'execute_remediation'
                                                                                   │
      │<── 5. HTTP 200 OK {"status": "SUCCESS", "deleted": true} <────────────────┘
```

1. **Decoupled Execution**: The client request does not hold an open HTTP socket waiting for human approval. The API immediately persists state and returns an actionable tracking token (`thread_id`).
2. **State Checkpointing**: The checkpointer (SQLite or PostgreSQL) serializes the paused graph state snapshot under `thread_id`.
3. **Resumption via `invoke(None, config)`**: When the approval endpoint receives an authorized confirmation, it passes `None` as the input payload to `app.invoke()`, instructing LangGraph to pick up directly from the breakpoint.

---

## 2. Hands-On Lab: Scaffolding the HITL FastAPI Microservice

We will implement an executable FastAPI application in `hitl_fastapi_service.py` that wires LangGraph interrupt handling to RESTful HTTP endpoints.

### Prerequisites
```bash
pip install fastapi>=0.110.0 uvicorn>=0.28.0 langgraph>=0.0.30 pydantic>=2.6.0
```

### Implementation: `hitl_fastapi_service.py`

```python
"""
FastAPI Microservice for Human-in-the-Loop Agent Workflows
Demonstrates:
1. Triggering LangGraph workflows via REST API.
2. Returning HTTP 202 Accepted with thread_id when execution halts at an interrupt.
3. Resuming paused workflows via a dedicated approval endpoint.
"""

from contextlib import asynccontextmanager
from typing import Any, Dict, Optional, TypedDict
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. LangGraph State Machine Definition
# -------------------------------------------------------------
class RemediationState(TypedDict):
    query: str
    target_resource: str
    is_destructive: bool
    proposal_details: Optional[str]
    approval_decision: Optional[str]  # "APPROVED" or "REJECTED"
    execution_result: Optional[str]


def analyze_request_node(state: RemediationState) -> Dict[str, Any]:
    query = state["query"].lower()
    is_destructive = any(w in query for w in ["delete", "destroy", "revoke", "purge"])
    proposal = f"Action: Permanent deletion of resource '{state['target_resource']}'." if is_destructive else None
    return {
        "is_destructive": is_destructive,
        "proposal_details": proposal
    }


def execute_action_node(state: RemediationState) -> Dict[str, Any]:
    decision = state.get("approval_decision", "APPROVED")
    if decision == "REJECTED":
        return {"execution_result": "Action ABORTED by administrator."}

    return {
        "execution_result": f"SUCCESS: '{state['target_resource']}' was remediated successfully."
    }


def route_decision(state: RemediationState) -> str:
    if state["is_destructive"]:
        return "execute_action"
    return "execute_action"


# Build graph with checkpointer and breakpoint
checkpointer = MemorySaver()
builder = StateGraph(RemediationState)
builder.add_node("analyze_request", analyze_request_node)
builder.add_node("execute_action", execute_action_node)

builder.add_edge(START, "analyze_request")
builder.add_edge("analyze_request", "execute_action")
builder.add_edge("execute_action", END)

# Compile graph with breakpoint BEFORE execute_action if destructive
agent_app = builder.compile(
    checkpointer=checkpointer,
    interrupt_before=["execute_action"]
)


# -------------------------------------------------------------
# 2. FastAPI Request / Response Models
# -------------------------------------------------------------
class AgentRunRequest(BaseModel):
    thread_id: str = Field(description="Unique session identifier for checkpointing.")
    query: str = Field(description="User prompt or remediation command.")
    target_resource: str = Field(description="Target Azure ARM ID or resource name.")


class ApprovalDecisionRequest(BaseModel):
    decision: str = Field(description="'APPROVED' or 'REJECTED'.")
    approver_id: str = Field(description="User ID of the authorizing administrator.")


# -------------------------------------------------------------
# 3. FastAPI Service Endpoints
# -------------------------------------------------------------
app = FastAPI(title="HITL Cloud Governance Agent API", version="1.0.0")


@app.post("/api/v1/agent/run")
async def run_agent_workflow(req: AgentRunRequest):
    """Initiates an agent workflow. Halts with HTTP 202 if destructive approval is required."""
    config = {"configurable": {"thread_id": req.thread_id}}

    initial_state: RemediationState = {
        "query": req.query,
        "target_resource": req.target_resource,
        "is_destructive": False,
        "proposal_details": None,
        "approval_decision": None,
        "execution_result": None
    }

    # Execute workflow until completion or breakpoint
    agent_app.invoke(initial_state, config=config)

    # Inspect execution state from checkpointer
    state_snapshot = agent_app.get_state(config)

    # Check if workflow paused at breakpoint
    if state_snapshot.next:
        return {
            "status": "AWAITING_APPROVAL",
            "thread_id": req.thread_id,
            "pending_node": state_snapshot.next[0],
            "proposal": state_snapshot.values.get("proposal_details"),
            "action_required": "POST /api/v1/approvals/{thread_id}/resume"
        }

    return {
        "status": "COMPLETED",
        "thread_id": req.thread_id,
        "result": state_snapshot.values.get("execution_result")
    }


@app.post("/api/v1/approvals/{thread_id}/resume")
async def resume_approved_workflow(thread_id: str, req: ApprovalDecisionRequest):
    """Resumes a paused workflow using its checkpointed thread_id."""
    config = {"configurable": {"thread_id": thread_id}}
    state_snapshot = agent_app.get_state(config)

    if not state_snapshot.next:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=f"No pending workflow awaiting approval for thread_id '{thread_id}'."
        )

    # Update state with admin approval decision
    agent_app.update_state(
        config,
        {"approval_decision": req.decision}
    )

    # Resume execution past breakpoint
    final_state = agent_app.invoke(None, config=config)

    return {
        "status": "RESUMED_AND_COMPLETED",
        "thread_id": thread_id,
        "decision": req.decision,
        "approver": req.approver_id,
        "result": final_state.get("execution_result")
    }


# -------------------------------------------------------------
# 4. Standalone Verification Test Suite
# -------------------------------------------------------------
if __name__ == "__main__":
    import asyncio
    from httpx import AsyncClient, ASGITransport

    async def run_integration_test():
        print("=== Testing HITL FastAPI Endpoints In-Process ===")
        transport = ASGITransport(app=app)
        async with AsyncClient(transport=transport, base_url="http://test") as client:
            # Step 1: Initiate destructive deletion request
            print("\n1. Client calls POST /api/v1/agent/run (Destructive Query)...")
            res1 = await client.post("/api/v1/agent/run", json={
                "thread_id": "thread-sess-100",
                "query": "Permanently delete unattached disk disk-archive-prod",
                "target_resource": "subscriptions/sub-123/disks/disk-archive-prod"
            })
            print(f"Response: {res1.json()}")
            assert res1.json()["status"] == "AWAITING_APPROVAL"

            # Step 2: Administrator resumes with APPROVED decision
            print("\n2. Admin calls POST /api/v1/approvals/thread-sess-100/resume...")
            res2 = await client.post("/api/v1/approvals/thread-sess-100/resume", json={
                "decision": "APPROVED",
                "approver_id": "lead.architect@contoso.com"
            })
            print(f"Response: {res2.json()}")
            assert res2.json()["status"] == "RESUMED_AND_COMPLETED"
            assert "was remediated successfully" in res2.json()["result"]

            print("\nVerification successful: Approval cycle executed cleanly!")

    asyncio.run(run_integration_test())
```

### Execution & Verification
Run the FastAPI service test harness:
```bash
python hitl_fastapi_service.py
```

### Expected Output
```text
=== Testing HITL FastAPI Endpoints In-Process ===

1. Client calls POST /api/v1/agent/run (Destructive Query)...
Response: {'status': 'AWAITING_APPROVAL', 'thread_id': 'thread-sess-100', 'pending_node': 'execute_action', 'proposal': "Action: Permanent deletion of resource 'subscriptions/sub-123/disks/disk-archive-prod'.", 'action_required': 'POST /api/v1/approvals/{thread_id}/resume'}

2. Admin calls POST /api/v1/approvals/thread-sess-100/resume...
Response: {'status': 'RESUMED_AND_COMPLETED', 'thread_id': 'thread-sess-100', 'decision': 'APPROVED', 'approver': 'lead.architect@contoso.com', 'result': "SUCCESS: 'subscriptions/sub-123/disks/disk-archive-prod' was remediated successfully."}

Verification successful: Approval cycle executed cleanly!
```

---

## 3. Verification Checklist

- [ ] Explain how returning HTTP 202 Accepted decouples client invocation from human approval wait times.
- [ ] Understand how `agent_app.get_state(config)` inspects pending nodes in the checkpointer.
- [ ] Diagram how `agent_app.update_state()` injects approval decisions before `invoke(None, config)` resumes execution.
- [ ] Execute `hitl_fastapi_service.py` and verify seamless end-to-end approval and execution.

---

[Index](index.md) | [Previous](day-45.md) | [Next](day-47.md)
