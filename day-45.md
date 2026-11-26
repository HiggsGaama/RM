---
layout: default
title: Day 45 - Conditional Routing & Human-in-the-Loop Interrupt Nodes
---

[Index](index.md) | [Previous](day-44.md) | [Next](day-46.md)

# Day 45: Conditional Routing & Human-in-the-Loop Interrupt Nodes

In autonomous cloud engineering, granting AI models unchecked write access to production infrastructure is an unacceptable operational risk. While read-only diagnostic tasks (such as auditing unattached disks or scanning expiring certificates) should execute autonomously with zero friction, **mutating or destructive actions** (such as deleting disks or revoking credentials) must enforce **Human-in-the-Loop (HITL)** safeguards.

Today's drill builds a LangGraph workflow that combines **Conditional Routing** with **Interrupt Nodes**: read-only requests execute automatically to completion, while destructive remediations pause execution at a state breakpoint awaiting human administrative review.

---

## 1. First-Principles Concept Breakdown

### The Dual-Path Execution Model

```
User Query: "Audit orphaned disks in sub-prod-001"
      │
      ▼
┌───────────────────────────┐
│ Intent Classification     │ ──> Categorized as "READ_AUDIT"
└─────────────┬─────────────┘
              │ [Conditional Edge]
              ▼
┌───────────────────────────┐
│ ExecuteAuditNode          │ ──> Read-only operation: executes autonomously!
└─────────────┬─────────────┘
              │
              ▼
           [ END ] (Autonomous completion in 200ms)


User Query: "Delete orphaned disk disk-db-old in sub-prod-001"
      │
      ▼
┌───────────────────────────┐
│ Intent Classification     │ ──> Categorized as "DESTRUCTIVE_MUTATION"
└─────────────┬─────────────┘
              │ [Conditional Edge]
              ▼
┌───────────────────────────┐
│ FormulateProposalNode     │ ──> Prepares deletion manifest & cost impact
└─────────────┬─────────────┘
              │
              ▼
      ╔═══════════════════════════════════════════════╗
      ║ INTERRUPT BREAKPOINT: "awaiting_approval"     ║
      ║ - Workflow halts                              ║
      ║ - State snapshot saved to Checkpointer        ║
      ║ - Emits alert to DevOps Admin via Webhook/API ║
      ╚═══════════════════════════════════════════════╝
              │ (Admin reviews manifest & grants approval)
              ▼
┌───────────────────────────┐
│ ExecuteRemediationNode    │ ──> Destructive deletion executed safely!
└─────────────┬─────────────┘
              │
              ▼
           [ END ]
```

### LangGraph Breakpoints (`interrupt_before`)

LangGraph provides native breakpoint mechanics via the `interrupt_before` argument during compilation:
```python
app = builder.compile(
    checkpointer=memory_saver,
    interrupt_before=["execute_remediation"]
)
```
1. When execution reaches the `execute_remediation` node, the runtime **halts immediately** *before* running the node function.
2. The complete state graph (including parameters, user identity, and proposed actions) is persisted to the Checkpointer under a `thread_id`.
3. The host application inspects `app.get_state(config)` to display the pending action to an administrator.
4. When the admin approves, the application resumes execution by calling `app.invoke(None, config)`.

---

## 2. Hands-On Lab: Implementing HITL Breakpoints in Python 3.12

We will build an executable state machine in `hitl_routing_graph.py` that demonstrates automated read-only execution vs. breakpoint-halted destructive remediation.

### Prerequisites
```bash
pip install langgraph>=0.0.30 langchain-core>=0.1.30 pydantic>=2.6.0
```

### Implementation: `hitl_routing_graph.py`

```python
"""
LangGraph Conditional Routing with Human-in-the-Loop Interrupt Nodes
Demonstrates:
1. Dynamic routing based on Read vs. Write operational risk.
2. Halting execution before destructive nodes using interrupt_before.
3. State persistence and verification of pending approval states.
"""

from enum import Enum
from typing import Any, Dict, Optional, TypedDict
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. State Definition
# -------------------------------------------------------------
class ActionType(str, Enum):
    READ_AUDIT = "READ_AUDIT"
    DESTRUCTIVE_DELETE = "DESTRUCTIVE_DELETE"


class HITLState(TypedDict):
    query: str
    target_resource: str
    action_type: ActionType
    audit_findings: Optional[str]
    remediation_proposal: Optional[str]
    approval_status: str  # "PENDING", "APPROVED", "REJECTED"
    execution_result: Optional[str]


# -------------------------------------------------------------
# 2. Graph Nodes
# -------------------------------------------------------------
def classify_action_node(state: HITLState) -> Dict[str, Any]:
    """Node 1: Evaluates whether requested action is read-only or destructive."""
    q = state["query"].lower()
    print(f"\n[Node: ClassifyAction] Evaluating risk for query: '{state['query']}'")

    if any(k in q for k in ["delete", "destroy", "purge", "revoke", "remove"]):
        action = ActionType.DESTRUCTIVE_DELETE
    else:
        action = ActionType.READ_AUDIT

    print(f"[Node: ClassifyAction] Operational Risk: {action.value}")
    return {"action_type": action}


def execute_read_audit_node(state: HITLState) -> Dict[str, Any]:
    """Node 2A: Safe read-only audit. Runs autonomously without human gates."""
    print(f"[Node: ExecuteReadAudit] Autonomously scanning '{state['target_resource']}'...")
    return {
        "audit_findings": f"Resource '{state['target_resource']}' is unattached (Cost waste: $54.00/mo).",
        "execution_result": "Autonomous Audit Complete: 1 orphaned disk identified."
    }


def prepare_remediation_proposal_node(state: HITLState) -> Dict[str, Any]:
    """Node 2B: Destructive action requested. Prepares proposal manifest before breakpoint."""
    print(f"[Node: PrepareProposal] Drafting deletion manifest for '{state['target_resource']}'...")
    return {
        "remediation_proposal": f"PERMANENT DELETION MANIFEST: Target ARM ID `{state['target_resource']}`.",
        "approval_status": "PENDING_APPROVAL"
    }


def execute_remediation_node(state: HITLState) -> Dict[str, Any]:
    """Node 3: The destructive execution node (Guarded by Interrupt)."""
    print(f"[Node: ExecuteRemediation] *** CRITICAL *** Executing permanent deletion of '{state['target_resource']}'!")
    return {
        "approval_status": "APPROVED_AND_EXECUTED",
        "execution_result": f"Resource '{state['target_resource']}' has been permanently deleted from subscription."
    }


# -------------------------------------------------------------
# 3. Routing Functions
# -------------------------------------------------------------
def route_by_risk(state: HITLState) -> str:
    """Conditional Edge: Routes read-only actions to audit and writes to proposal."""
    if state["action_type"] == ActionType.DESTRUCTIVE_DELETE:
        return "prepare_remediation_proposal"
    return "execute_read_audit"


# -------------------------------------------------------------
# 4. Construct Graph with Interrupt Breakpoint
# -------------------------------------------------------------
def build_hitl_workflow():
    checkpointer = MemorySaver()
    builder = StateGraph(HITLState)

    # Register Nodes
    builder.add_node("classify_action", classify_action_node)
    builder.add_node("execute_read_audit", execute_read_audit_node)
    builder.add_node("prepare_remediation_proposal", prepare_remediation_proposal_node)
    builder.add_node("execute_remediation", execute_remediation_node)

    # Wire Edges
    builder.add_edge(START, "classify_action")

    # Conditional branching based on operational risk
    builder.add_conditional_edges(
        "classify_action",
        route_by_risk,
        {
            "execute_read_audit": "execute_read_audit",
            "prepare_remediation_proposal": "prepare_remediation_proposal"
        }
    )

    builder.add_edge("execute_read_audit", END)
    builder.add_edge("prepare_remediation_proposal", "execute_remediation")
    builder.add_edge("execute_remediation", END)

    # Compile with breakpoint: Pause execution BEFORE running execute_remediation
    return builder.compile(
        checkpointer=checkpointer,
        interrupt_before=["execute_remediation"]
    )


# -------------------------------------------------------------
# 5. Execution Test Suite
# -------------------------------------------------------------
def run_tests():
    app = build_hitl_workflow()

    print("=== SCENARIO 1: Autonomous Read-Only Path ===")
    config_read = {"configurable": {"thread_id": "thread-audit-001"}}
    read_input: HITLState = {
        "query": "Audit orphaned disks in resource group rg-dev",
        "target_resource": "rg-dev/disks",
        "action_type": ActionType.READ_AUDIT,
        "audit_findings": None,
        "remediation_proposal": None,
        "approval_status": "NONE",
        "execution_result": None
    }

    state_read = app.invoke(read_input, config=config_read)
    print(f"Read Path Status: {state_read['execution_result']}")
    snapshot_read = app.get_state(config_read)
    print(f"Next Node to run (should be empty, workflow finished): {snapshot_read.next}\n")
    assert len(snapshot_read.next) == 0, "Read workflow did not finish autonomously!"

    print("=== SCENARIO 2: Destructive Action Hitting Interrupt Breakpoint ===")
    config_write = {"configurable": {"thread_id": "thread-remediate-002"}}
    write_input: HITLState = {
        "query": "Permanently delete unattached disk disk-db-backup-old",
        "target_resource": "subscriptions/sub-123/disks/disk-db-backup-old",
        "action_type": ActionType.DESTRUCTIVE_DELETE,
        "audit_findings": None,
        "remediation_proposal": None,
        "approval_status": "NONE",
        "execution_result": None
    }

    # First invocation: runs until the breakpoint
    print("Initiating destructive workflow invocation...")
    app.invoke(write_input, config=config_write)

    # Inspect the paused state
    snapshot_write = app.get_state(config_write)
    print(f"\n[Security Alert] Workflow HALTED at breakpoint!")
    print(f"  Next pending node: {snapshot_write.next}")
    print(f"  Proposal details: {snapshot_write.values.get('remediation_proposal')}")
    print(f"  Approval status: {snapshot_write.values.get('approval_status')}")
    assert snapshot_write.next == ("execute_remediation",), "Workflow failed to pause at breakpoint!"

    print("\n=== Simulating Administrator Approval & Resumption ===")
    print("Admin clicks [APPROVE] in security console...")
    # Resuming execution: passing None as input continues from the current checkpoint
    resumed_state = app.invoke(None, config=config_write)

    print(f"\nResumption Result: {resumed_state['execution_result']}")
    print(f"Final Approval Status: {resumed_state['approval_status']}")
    assert resumed_state["approval_status"] == "APPROVED_AND_EXECUTED"
    print("\nAll HITL security invariants verified successfully!")


if __name__ == "__main__":
    run_tests()
```

### Execution & Verification
Run the human-in-the-loop drill:
```bash
python hitl_routing_graph.py
```

### Expected Output
```text
=== SCENARIO 1: Autonomous Read-Only Path ===

[Node: ClassifyAction] Evaluating risk for query: 'Audit orphaned disks in resource group rg-dev'
[Node: ClassifyAction] Operational Risk: READ_AUDIT
[Node: ExecuteReadAudit] Autonomously scanning 'rg-dev/disks'...
Read Path Status: Autonomous Audit Complete: 1 orphaned disk identified.
Next Node to run (should be empty, workflow finished): ()

=== SCENARIO 2: Destructive Action Hitting Interrupt Breakpoint ===

[Node: ClassifyAction] Evaluating risk for query: 'Permanently delete unattached disk disk-db-backup-old'
[Node: ClassifyAction] Operational Risk: DESTRUCTIVE_DELETE
[Node: PrepareProposal] Drafting deletion manifest for 'subscriptions/sub-123/disks/disk-db-backup-old'...
Initiating destructive workflow invocation...

[Security Alert] Workflow HALTED at breakpoint!
  Next pending node: ('execute_remediation',)
  Proposal details: PERMANENT DELETION MANIFEST: Target ARM ID `subscriptions/sub-123/disks/disk-db-backup-old`.
  Approval status: PENDING_APPROVAL

=== Simulating Administrator Approval & Resumption ===
Admin clicks [APPROVE] in security console...
[Node: ExecuteRemediation] *** CRITICAL *** Executing permanent deletion of 'subscriptions/sub-123/disks/disk-db-backup-old'!

Resumption Result: Resource 'subscriptions/sub-123/disks/disk-db-backup-old' has been permanently deleted from subscription.
Final Approval Status: APPROVED_AND_EXECUTED

All HITL security invariants verified successfully!
```

---

## 3. Verification Checklist

- [ ] Explain how conditional edges isolate safe read-only queries from hazardous write mutations.
- [ ] Diagram how `interrupt_before=["execute_remediation"]` persists execution state and halts the state machine.
- [ ] Understand how passing `app.invoke(None, config)` resumes a paused graph from its persistent checkpoint.
- [ ] Execute `hitl_routing_graph.py` and verify that Scenario 1 completes autonomously while Scenario 2 halts at the breakpoint and resumes cleanly upon approval.

---

[Index](index.md) | [Previous](day-44.md) | [Next](day-46.md)
