---
layout: default
title: Day 52 - Testing LangGraph State Transitions & HITL Interrupts
---

[Index](index.md) | [Previous](day-51.md) | [Next](day-53.md)

# Day 52: Testing LangGraph State Transitions & HITL Interrupts

Stateful agent workflows cannot be tested solely by asserting on the final response string. When using **LangGraph**, the orchestrator's state transitions, conditional edges, checkpoint snapshots, and **Human-in-the-Loop (HITL) breakpoints** represent the core business logic of the system.

Today's drill builds an integration test suite in Python 3.12 using **`pytest`** to test a stateful LangGraph workflow: verifying autonomous execution on read-only queries, validating that destructive queries pause at interrupt breakpoints, and verifying clean state resumption upon administrative approval.

---

## 1. First-Principles Concept Breakdown

### Testing Stateful Graph Machines

```
Test Case 1: Autonomous Read Path
Input State ──> [ ClassifyAction ] ──(read)──> [ ExecuteAudit ] ──> [ END ]
Assertion: snapshot.next == ()  <-- Workflow completed autonomously!

Test Case 2: Destructive Remediation Breakpoint
Input State ──> [ ClassifyAction ] ──(write)──> [ PrepareProposal ] ──[ BREAKPOINT ]
Assertion: snapshot.next == ('execute_remediation',)  <-- Workflow paused!
Assertion: snapshot.values['approval_status'] == 'PENDING'

Test Case 3: Approval Resumption
app.update_state(config, {'approval_status': 'APPROVED'})
app.invoke(None, config) ──> [ ExecuteRemediation ] ──> [ END ]
Assertion: final_state['approval_status'] == 'APPROVED_AND_EXECUTED'
```

Key testing strategies:
1. **Isolated In-Memory Checkpointing**: Use `MemorySaver()` fixtures per test to isolate state graphs and prevent thread collision between test cases.
2. **State Snapshot Introspection**: Assert on `app.get_state(config).next` to verify which node is scheduled to execute next.
3. **State Mutation Testing**: Use `app.update_state()` to simulate an external administrator modifying state fields (e.g. injecting an approval token) prior to resumption.

---

## 2. Hands-On Lab: Writing the LangGraph Pytest Suite

We will create an executable test file `test_langgraph_workflow.py`.

### Prerequisites
```bash
pip install pytest>=8.0.0 pytest-asyncio>=0.23.0 langgraph>=0.0.30 pydantic>=2.6.0
```

### Implementation: `test_langgraph_workflow.py`

```python
"""
Pytest Test Suite for LangGraph State Transitions & HITL Interrupts
Demonstrates:
1. Testing conditional edge branching based on risk.
2. Asserting on paused execution breakpoints (interrupt_before).
3. Testing state resumption with approved and rejected outcomes.
"""

from enum import Enum
from typing import Any, Dict, Optional, TypedDict
import pytest
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. Workflow Definition Under Test
# -------------------------------------------------------------
class ActionRisk(str, Enum):
    SAFE_READ = "SAFE_READ"
    DESTRUCTIVE_WRITE = "DESTRUCTIVE_WRITE"


class WorkflowState(TypedDict):
    query: str
    target: str
    risk: ActionRisk
    proposal: Optional[str]
    approval_decision: Optional[str]  # "APPROVED" or "REJECTED"
    execution_result: Optional[str]


def classify_risk_node(state: WorkflowState) -> Dict[str, Any]:
    q = state["query"].lower()
    risk = ActionRisk.DESTRUCTIVE_WRITE if any(w in q for w in ["delete", "purge", "revoke"]) else ActionRisk.SAFE_READ
    return {"risk": risk}


def execute_audit_node(state: WorkflowState) -> Dict[str, Any]:
    return {"execution_result": f"Audit complete: '{state['target']}' has 2 unattached disks."}


def prepare_proposal_node(state: WorkflowState) -> Dict[str, Any]:
    return {"proposal": f"Manifest: Permanent deletion of '{state['target']}'."}


def execute_remediation_node(state: WorkflowState) -> Dict[str, Any]:
    decision = state.get("approval_decision")
    if decision == "REJECTED":
        return {"execution_result": "Remediation ABORTED by security administrator."}
    return {"execution_result": f"SUCCESS: '{state['target']}' was permanently deleted."}


def route_by_risk(state: WorkflowState) -> str:
    if state["risk"] == ActionRisk.DESTRUCTIVE_WRITE:
        return "prepare_proposal"
    return "execute_audit"


@pytest.fixture
def compiled_graph():
    """Pytest fixture providing a freshly compiled LangGraph workflow with MemorySaver."""
    checkpointer = MemorySaver()
    builder = StateGraph(WorkflowState)

    builder.add_node("classify_risk", classify_risk_node)
    builder.add_node("execute_audit", execute_audit_node)
    builder.add_node("prepare_proposal", prepare_proposal_node)
    builder.add_node("execute_remediation", execute_remediation_node)

    builder.add_edge(START, "classify_risk")
    builder.add_conditional_edges(
        "classify_risk",
        route_by_risk,
        {
            "execute_audit": "execute_audit",
            "prepare_proposal": "prepare_proposal"
        }
    )

    builder.add_edge("execute_audit", END)
    builder.add_edge("prepare_proposal", "execute_remediation")
    builder.add_edge("execute_remediation", END)

    return builder.compile(
        checkpointer=checkpointer,
        interrupt_before=["execute_remediation"]
    )


# -------------------------------------------------------------
# 2. Test Cases
# -------------------------------------------------------------
def test_read_only_workflow_completes_autonomously(compiled_graph):
    """Test 1: Read queries must route to audit and finish without pausing."""
    config = {"configurable": {"thread_id": "test-thread-read-01"}}
    initial_state: WorkflowState = {
        "query": "Audit unattached disks in resource group rg-qa",
        "target": "rg-qa/disks",
        "risk": ActionRisk.SAFE_READ,
        "proposal": None,
        "approval_decision": None,
        "execution_result": None
    }

    final_state = compiled_graph.invoke(initial_state, config=config)

    # Assertions
    assert "Audit complete" in final_state["execution_result"]
    assert final_state["risk"] == ActionRisk.SAFE_READ

    # Verify checkpointer shows workflow terminated at END
    snapshot = compiled_graph.get_state(config)
    assert snapshot.next == (), "Workflow should have terminated at END without pending nodes!"


def test_destructive_workflow_pauses_at_interrupt_breakpoint(compiled_graph):
    """Test 2: Destructive queries must pause before execute_remediation."""
    config = {"configurable": {"thread_id": "test-thread-write-02"}}
    initial_state: WorkflowState = {
        "query": "Permanently delete unattached disk disk-old-backup",
        "target": "disk-old-backup",
        "risk": ActionRisk.SAFE_READ,
        "proposal": None,
        "approval_decision": None,
        "execution_result": None
    }

    # Invoke initial phase
    compiled_graph.invoke(initial_state, config=config)

    # Inspect state snapshot at breakpoint
    snapshot = compiled_graph.get_state(config)

    # Verify execution paused BEFORE running execute_remediation
    assert snapshot.next == ("execute_remediation",)
    assert "Permanent deletion" in snapshot.values["proposal"]
    assert snapshot.values["execution_result"] is None, "Destructive action executed prematurely!"


def test_destructive_workflow_resumes_upon_approval(compiled_graph):
    """Test 3: Resuming paused workflow with 'APPROVED' decision executes remediation."""
    config = {"configurable": {"thread_id": "test-thread-resume-03"}}
    initial_state: WorkflowState = {
        "query": "Delete disk-temp-01",
        "target": "disk-temp-01",
        "risk": ActionRisk.SAFE_READ,
        "proposal": None,
        "approval_decision": None,
        "execution_result": None
    }

    # Step 1: Run to breakpoint
    compiled_graph.invoke(initial_state, config=config)
    assert compiled_graph.get_state(config).next == ("execute_remediation",)

    # Step 2: Inject administrator approval
    compiled_graph.update_state(config, {"approval_decision": "APPROVED"})

    # Step 3: Resume execution
    final_state = compiled_graph.invoke(None, config=config)

    # Assertions
    assert "SUCCESS: 'disk-temp-01' was permanently deleted." in final_state["execution_result"]
    assert compiled_graph.get_state(config).next == ()


def test_destructive_workflow_aborts_upon_rejection(compiled_graph):
    """Test 4: Resuming paused workflow with 'REJECTED' decision cleanly aborts action."""
    config = {"configurable": {"thread_id": "test-thread-reject-04"}}
    initial_state: WorkflowState = {
        "query": "Delete disk-prod-database-primary",
        "target": "disk-prod-database-primary",
        "risk": ActionRisk.SAFE_READ,
        "proposal": None,
        "approval_decision": None,
        "execution_result": None
    }

    # Step 1: Run to breakpoint
    compiled_graph.invoke(initial_state, config=config)

    # Step 2: Inject administrator rejection
    compiled_graph.update_state(config, {"approval_decision": "REJECTED"})

    # Step 3: Resume execution
    final_state = compiled_graph.invoke(None, config=config)

    # Assertions
    assert "Remediation ABORTED by security administrator" in final_state["execution_result"]
    assert "SUCCESS" not in final_state["execution_result"]


# -------------------------------------------------------------
# 3. Standalone Verification Runner
# -------------------------------------------------------------
if __name__ == "__main__":
    import sys
    print("=== Running LangGraph Pytest Test Suite ===")
    sys.exit(pytest.main(["-v", "test_langgraph_workflow.py"]))
```

### Execution & Verification
Run the LangGraph test suite via `pytest`:
```bash
pytest -v test_langgraph_workflow.py
```

### Expected Output
```text
=== test session starts ===
platform win32 -- Python 3.12.x, pytest-8.x.x, pluggy-1.x.x
rootdir: c:\Users\racer\Downloads\getAJobBro
collected 4 items

test_langgraph_workflow.py::test_read_only_workflow_completes_autonomously PASSED       [ 25%]
test_langgraph_workflow.py::test_destructive_workflow_pauses_at_interrupt_breakpoint PASSED [ 50%]
test_langgraph_workflow.py::test_destructive_workflow_resumes_upon_approval PASSED    [ 75%]
test_langgraph_workflow.py::test_destructive_workflow_aborts_upon_rejection PASSED    [100%]

============================== 4 passed in 0.24s ==============================
```

---

## 3. Verification Checklist

- [ ] Explain how to verify that a read-only graph executes autonomously to `END` (`snapshot.next == ()`).
- [ ] Understand how to assert that a destructive graph paused at `interrupt_before=["execute_remediation"]`.
- [ ] Diagram how `compiled_graph.update_state()` and `compiled_graph.invoke(None, config)` simulate human approvals.
- [ ] Execute `pytest -v test_langgraph_workflow.py` and verify all 4 state machine tests pass.

---

[Index](index.md) | [Previous](day-51.md) | [Next](day-53.md)
