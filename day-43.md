---
layout: default
title: Day 43 - Typed StateGraph Architecture with Intent Classification & Synthesis
---

[Index](index.md) | [Previous](day-42.md) | [Next](day-44.md)

# Day 43: Typed StateGraph Architecture with Intent Classification & Synthesis

As agentic AI applications grow in complexity, linear prompt chains and rigid DAGs (Directed Acyclic Graphs) fail to capture the dynamic, cyclical nature of multi-step problem solving. **LangGraph** (developed by LangChain) provides a stateful, cyclical orchestration engine where agents are modeled as state machines with **Nodes** (computational steps) and **Edges** (transitions and conditional branches) operating over a shared, **Typed State**.

Today's drill introduces LangGraph fundamentals in Python 3.12: defining a strictly typed `StateGraph`, building an **Intent Classification Node**, executing external cloud tools, and synthesizing findings into an executive briefing.

---

## 1. First-Principles Concept Breakdown

### The Anatomy of a LangGraph `StateGraph`

In LangGraph, every workflow is anchored by an immutable state schema (defined via `TypedDict` or Pydantic):

```
┌────────────────────────────────────────────────────────┐
│ StateGraph Shared State (TypedDict)                    │
│  ├── user_query: str                                   │
│  ├── intent: str (e.g., "AUDIT_ORPHANS", "CHECK_SECRETS")│
│  ├── tool_calls: List[Dict[str, Any]]                  │
│  ├── tool_results: List[Dict[str, Any]]                │
│  └── executive_summary: Optional[str]                  │
└────────────────────────────────────────────────────────┘
```

The execution flow traverses three primary nodes:

```
[ START ]
    │
    ▼
┌───────────────────────────┐
│ IntentClassificationNode  │ ──> Analyzes user query, classifies intent
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ ToolExecutionNode         │ ──> Executes targeted cloud audit logic
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ ExecutiveSynthesisNode    │ ──> Formulates concise executive report
└─────────────┬─────────────┘
              │
              ▼
          [ END ]
```

1. **State Reducers (`Annotated[list, operator.add]`)**: Dictate how updates from individual nodes merge into the global state. Standard fields overwrite values, while list channels decorated with `operator.add` append new items immutably.
2. **Node Purity**: Each node is a pure or async function: `node(state: AgentState) -> dict`. It receives the current state snapshot and returns a partial state dictionary representing delta updates.
3. **Graph Compilation**: `graph.compile()` validates graph connectivity, verifies that all transitions have valid destination nodes, and returns an executable runnable.

---

## 2. Hands-On Lab: Scaffolding a Typed StateGraph in Python 3.12

We will build an executable LangGraph agent in `governance_state_graph.py`. The script models our Cloud Governance pipeline: classifying user intent, executing mock Azure/Graph audits, and synthesizing executive summaries.

### Prerequisites
```bash
pip install langgraph>=0.0.30 langchain-core>=0.1.30 pydantic>=2.6.0
```

### Implementation: `governance_state_graph.py`

```python
"""
Stateful Agent Workflow with LangGraph
Demonstrates:
1. Strongly typed AgentState schema using TypedDict and Annotated.
2. Distinct nodes for Intent Classification, Tool Execution, and Executive Synthesis.
3. Compiling and running an end-to-end StateGraph.
"""

import operator
from enum import Enum
from typing import Annotated, Any, Dict, List, Optional, TypedDict
from pydantic import BaseModel, Field
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. State Definition
# -------------------------------------------------------------
class IntentType(str, Enum):
    AUDIT_ORPHANS = "AUDIT_ORPHANS"
    CHECK_SECRETS = "CHECK_SECRETS"
    GENERAL_QUERY = "GENERAL_QUERY"


class AgentState(TypedDict):
    user_query: str
    target_tenant_or_sub: str
    intent: Optional[IntentType]
    # Append-only list channel using operator.add reducer
    audit_logs: Annotated[List[Dict[str, Any]], operator.add]
    raw_findings: Dict[str, Any]
    executive_summary: Optional[str]


# -------------------------------------------------------------
# 2. Graph Nodes
# -------------------------------------------------------------
def classify_intent_node(state: AgentState) -> Dict[str, Any]:
    """Node 1: Inspects the query and determines the target cloud governance intent."""
    query = state["user_query"].lower()
    print(f"\n[Node: ClassifyIntent] Analyzing query: '{state['user_query']}'")

    if any(k in query for k in ["disk", "nic", "orphan", "unattached", "waste"]):
        classified = IntentType.AUDIT_ORPHANS
    elif any(k in query for k in ["secret", "cert", "credential", "expire", "app"]):
        classified = IntentType.CHECK_SECRETS
    else:
        classified = IntentType.GENERAL_QUERY

    print(f"[Node: ClassifyIntent] Identified Intent: {classified.value}")
    return {
        "intent": classified,
        "audit_logs": [{"step": "classify_intent", "decision": classified.value}]
    }


def execute_tool_node(state: AgentState) -> Dict[str, Any]:
    """Node 2: Executes cloud audit tool according to classified intent."""
    intent = state.get("intent")
    target = state.get("target_tenant_or_sub", "sub-prod-001")
    print(f"[Node: ExecuteTool] Executing governance tool for intent '{intent}' on target '{target}'...")

    findings: Dict[str, Any] = {}

    if intent == IntentType.AUDIT_ORPHANS:
        findings = {
            "resource_type": "disks",
            "orphaned_count": 3,
            "monthly_waste_usd": 142.50,
            "critical_resources": ["disk-db-backup-old", "disk-temp-worker"]
        }
    elif intent == IntentType.CHECK_SECRETS:
        findings = {
            "resource_type": "app_credentials",
            "expiring_soon_count": 2,
            "expired_count": 1,
            "flagged_apps": ["CI-CD-Deployer-Prod", "PaymentGatewaySync"]
        }
    else:
        findings = {"info": "No specialized tool execution required for general query."}

    return {
        "raw_findings": findings,
        "audit_logs": [{"step": "execute_tool", "findings_summary": f"Identified {len(findings)} metrics"}]
    }


def executive_synthesis_node(state: AgentState) -> Dict[str, Any]:
    """Node 3: Synthesizes raw tool findings into an actionable executive report."""
    print("[Node: ExecutiveSynthesis] Formulating executive report...")
    intent = state.get("intent")
    findings = state.get("raw_findings", {})
    target = state.get("target_tenant_or_sub", "target")

    if intent == IntentType.AUDIT_ORPHANS:
        waste = findings.get("monthly_waste_usd", 0.0)
        count = findings.get("orphaned_count", 0)
        summary = (
            f"### Executive FinOps Advisory: Orphaned Cloud Assets\n"
            f"- **Target Subscription**: `{target}`\n"
            f"- **Findings**: `{count}` unattached managed disks identified.\n"
            f"- **Projected Financial Impact**: **${waste:.2f}/month** (${waste * 12:.2f}/year) in unutilized storage.\n"
            f"- **Recommended Action**: Authorize immediate deprovisioning to recover cloud budget."
        )
    elif intent == IntentType.CHECK_SECRETS:
        expiring = findings.get("expiring_soon_count", 0)
        apps = ", ".join(findings.get("flagged_apps", []))
        summary = (
            f"### Executive Security Advisory: Entra ID Credentials\n"
            f"- **Target Tenant**: `{target}`\n"
            f"- **Findings**: `{expiring}` critical service principal credentials expiring within warning threshold.\n"
            f"- **Affected Workloads**: {apps}\n"
            f"- **Recommended Action**: Rotate secrets immediately to prevent pipeline authentication failure."
        )
    else:
        summary = "General advisory: No anomalous cloud posture indicators detected."

    return {
        "executive_summary": summary,
        "audit_logs": [{"step": "executive_synthesis", "status": "completed"}]
    }


# -------------------------------------------------------------
# 3. Construct and Compile StateGraph
# -------------------------------------------------------------
def build_governance_graph() -> Any:
    # Initialize builder with typed state schema
    builder = StateGraph(AgentState)

    # Register nodes
    builder.add_node("classify_intent", classify_intent_node)
    builder.add_node("execute_tool", execute_tool_node)
    builder.add_node("executive_synthesis", executive_synthesis_node)

    # Wire linear edges
    builder.add_edge(START, "classify_intent")
    builder.add_edge("classify_intent", "execute_tool")
    builder.add_edge("execute_tool", "executive_synthesis")
    builder.add_edge("executive_synthesis", END)

    # Compile runnable state machine
    return builder.compile()


# -------------------------------------------------------------
# 4. Test Execution Harness
# -------------------------------------------------------------
if __name__ == "__main__":
    print("=== Compiling LangGraph State Machine ===")
    graph = build_governance_graph()

    test_input: AgentState = {
        "user_query": "Audit our Azure subscription for unattached disks and wasted cloud spend",
        "target_tenant_or_sub": "sub-finance-prod-8821",
        "intent": None,
        "audit_logs": [],
        "raw_findings": {},
        "executive_summary": None
    }

    print("\n=== Invoking Graph Execution ===")
    final_state = graph.invoke(test_input)

    print("\n=== Final Executive Summary Generated ===")
    print(final_state["executive_summary"])

    print("\n=== Audit Log Trail (Immutable Reducer Channel) ===")
    for entry in final_state["audit_logs"]:
        print(f"  -> {entry}")
```

### Execution & Verification
Run the LangGraph workflow:
```bash
python governance_state_graph.py
```

### Expected Output
```text
=== Compiling LangGraph State Machine ===

=== Invoking Graph Execution ===

[Node: ClassifyIntent] Analyzing query: 'Audit our Azure subscription for unattached disks and wasted cloud spend'
[Node: ClassifyIntent] Identified Intent: AUDIT_ORPHANS
[Node: ExecuteTool] Executing governance tool for intent 'AUDIT_ORPHANS' on target 'sub-finance-prod-8821'...
[Node: ExecutiveSynthesis] Formulating executive report...

=== Final Executive Summary Generated ===
### Executive FinOps Advisory: Orphaned Cloud Assets
- **Target Subscription**: `sub-finance-prod-8821`
- **Findings**: `3` unattached managed disks identified.
- **Projected Financial Impact**: **$142.50/month** ($1710.00/year) in unutilized storage.
- **Recommended Action**: Authorize immediate deprovisioning to recover cloud budget.

=== Audit Log Trail (Immutable Reducer Channel) ===
  -> {'step': 'classify_intent', 'decision': 'AUDIT_ORPHANS'}
  -> {'step': 'execute_tool', 'findings_summary': 'Identified 4 metrics'}
  -> {'step': 'executive_synthesis', 'status': 'completed'}
```

---

## 3. Verification Checklist

- [ ] Explain the role of `TypedDict` and state reducers (`Annotated[list, operator.add]`) in LangGraph state machines.
- [ ] Understand why graph-based state machines are more modular and inspectable than monolithic agent prompts.
- [ ] Diagram the flow of state transitions from `START` through `ClassifyIntent`, `ExecuteTool`, and `ExecutiveSynthesis`.
- [ ] Execute `governance_state_graph.py` and verify formatted markdown output and complete audit trails.

---

[Index](index.md) | [Previous](day-42.md) | [Next](day-44.md)
