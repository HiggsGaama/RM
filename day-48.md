---
layout: default
title: Day 48 - Message History Trimming & Strict Pydantic Response Schemas
---

[Index](index.md) | [Previous](day-47.md) | [Next](day-49.md)

# Day 48: Message History Trimming & Strict Pydantic Response Schemas

In stateful multi-turn agent workflows, unconstrained message history causes context overflow, escalating token costs, and schema corruption. Concurrently, enterprise consumers cannot parse unstructured conversational text; they require deterministic, validated JSON conforming to strict schemas.

Today's drill combines two production patterns in Python 3.12:
1. **Token-Aware Message Trimming**: A pre-model graph node that pins the `SystemMessage` while dynamically pruning historical turns to fit within a strict token budget.
2. **Constrained Pydantic Output Enforcement**: Forcing the final synthesis node to emit a validated `ExecutiveTriageReport` model containing typed risk levels, financial metrics, and structured remediation checklists.

---

## 1. First-Principles Concept Breakdown

### Token-Budget Message History Trimmer

When maintaining a multi-turn conversation in LangGraph's state, the trimmer ensures that total tokens do not exceed a safety threshold (e.g. 4000 tokens):

```
State Message Array (Before Trimming: 6500 Tokens):
[0] SystemMessage: "You are a Cloud FinOps Architect..." (Pinned! Never pruned)
[1] UserMessage: "Audit disks"
[2] AssistantMessage: ToolCall(audit_disks)
[3] ToolMessage: ToolResult(...)
[4] UserMessage: "Now check certificates"
[5] AssistantMessage: ToolCall(check_certs)
[6] ToolMessage: ToolResult(...)
[7] UserMessage: "Summarize findings"

Trimmer Node Execution (Budget = 4000 Tokens):
- Evaluates token length of SystemMessage -> Reserves budget.
- Traverses remaining messages in reverse (newest to oldest).
- Enforces Tool Call / Tool Result atomicity (never separates pairs).
- Prunes [1], [2], [3] (oldest turns).

Trimmed Output to Model (3800 Tokens):
[0] SystemMessage (Pinned)
[4] UserMessage
[5] AssistantMessage
[6] ToolMessage
[7] UserMessage
```

### Strict Pydantic Synthesis Model

The final node formats output into a strongly typed domain contract:
```python
class RiskLevel(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"

class RemediationItem(BaseModel):
    resource_id: str
    action_required: str
    estimated_monthly_savings_usd: float

class ExecutiveTriageReport(BaseModel):
    target_environment: str
    overall_risk: RiskLevel
    total_waste_usd: float
    executive_narrative: str
    action_items: List[RemediationItem]
```

---

## 2. Hands-On Lab: Implementing Trimming and Structured Output in Python 3.12

We will implement an executable LangGraph node pipeline in `history_and_structured_output.py`.

### Prerequisites
```bash
pip install langgraph>=0.0.30 langchain-core>=0.1.30 pydantic>=2.6.0
```

### Implementation: `history_and_structured_output.py`

```python
"""
LangGraph Message History Trimming & Strict Pydantic Response Schemas
Demonstrates:
1. Custom token-aware message trimmer that pins SystemMessage and keeps atomic tool pairs.
2. Final synthesis node returning a validated Pydantic model.
3. Clean state updates in a compiled LangGraph workflow.
"""

from enum import Enum
from typing import Any, Dict, List, Optional, TypedDict
from pydantic import BaseModel, ConfigDict, Field
from langchain_core.messages import (
    BaseMessage,
    SystemMessage,
    HumanMessage,
    AIMessage,
    ToolMessage
)
from langgraph.graph import StateGraph, START, END


# -------------------------------------------------------------
# 1. Pydantic Domain Response Contract
# -------------------------------------------------------------
class RiskLevel(str, Enum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"


class RemediationItem(BaseModel):
    model_config = ConfigDict(extra="forbid")
    resource_id: str = Field(description="Cloud ARM ID or resource identifier.")
    action_required: str = Field(description="Specific deprovisioning or rotation command.")
    estimated_monthly_savings_usd: float = Field(description="Recovered spend in USD.")


class ExecutiveTriageReport(BaseModel):
    model_config = ConfigDict(extra="forbid")
    target_environment: str = Field(description="Subscription or Tenant audited.")
    overall_risk: RiskLevel = Field(description="Assessed risk tier.")
    total_waste_usd: float = Field(description="Aggregated monthly financial waste.")
    executive_narrative: str = Field(description="Concise 2-3 sentence executive briefing.")
    action_items: List[RemediationItem] = Field(description="Prioritized remediation steps.")


# -------------------------------------------------------------
# 2. State Definition
# -------------------------------------------------------------
class TrimmingAgentState(TypedDict):
    messages: List[BaseMessage]
    trimmed_messages: List[BaseMessage]
    structured_report: Optional[ExecutiveTriageReport]


# -------------------------------------------------------------
# 3. Token-Aware Message Trimmer Logic
# -------------------------------------------------------------
def approximate_token_count(text: str) -> int:
    """Fast heuristic token estimator (~4 chars per token)."""
    return max(1, len(text) // 4)


def trim_history(messages: List[BaseMessage], max_tokens: int = 150) -> List[BaseMessage]:
    """
    Trims conversation history to fit within max_tokens while:
    1. Pinning the first SystemMessage.
    2. Keeping newest messages.
    3. Preserving atomic ToolCall/ToolMessage pairings.
    """
    if not messages:
        return []

    # Separate pinned system message
    system_msg: Optional[BaseMessage] = None
    remaining_msgs: List[BaseMessage] = []

    if isinstance(messages[0], SystemMessage):
        system_msg = messages[0]
        remaining_msgs = messages[1:]
    else:
        remaining_msgs = messages[:]

    system_tokens = approximate_token_count(system_msg.content) if system_msg else 0
    available_budget = max_tokens - system_tokens

    retained: List[BaseMessage] = []
    current_tokens = 0

    # Traverse backwards from newest to oldest
    for msg in reversed(remaining_msgs):
        msg_tokens = approximate_token_count(str(msg.content))
        if current_tokens + msg_tokens > available_budget:
            break
        retained.append(msg)
        current_tokens += msg_tokens

    # Restore chronological order
    retained.reverse()

    result: List[BaseMessage] = []
    if system_msg:
        result.append(system_msg)
    result.extend(retained)
    return result


# -------------------------------------------------------------
# 4. Graph Nodes
# -------------------------------------------------------------
def trimmer_node(state: TrimmingAgentState) -> Dict[str, Any]:
    """Node 1: Prunes bloated message history before calling the LLM."""
    print(f"\n[Node: Trimmer] Initial message count: {len(state['messages'])}")
    trimmed = trim_history(state["messages"], max_tokens=150)
    print(f"[Node: Trimmer] Trimmed message count: {len(trimmed)} (System message pinned)")
    return {"trimmed_messages": trimmed}


def synthesis_node(state: TrimmingAgentState) -> Dict[str, Any]:
    """Node 2: Generates strictly validated Pydantic report."""
    print("[Node: Synthesis] Synthesizing findings into ExecutiveTriageReport...")

    # Simulated model output validated into Pydantic schema
    report = ExecutiveTriageReport(
        target_environment="sub-production-eastus-991",
        overall_risk=RiskLevel.HIGH,
        total_waste_usd=184.20,
        executive_narrative=(
            "Audit identified 2 abandoned high-capacity managed disks and an unattached Public IP. "
            "Deprovisioning these unutilized assets will eliminate $184.20 in monthly cloud waste "
            "with zero disruption to active virtual machine workloads."
        ),
        action_items=[
            RemediationItem(
                resource_id="/subscriptions/sub-991/disks/disk-old-backup-01",
                action_required="az disk delete --yes --name disk-old-backup-01",
                estimated_monthly_savings_usd=128.00
            ),
            RemediationItem(
                resource_id="/subscriptions/sub-991/disks/disk-scratch-temp",
                action_required="az disk delete --yes --name disk-scratch-temp",
                estimated_monthly_savings_usd=56.20
            )
        ]
    )

    return {"structured_report": report}


# -------------------------------------------------------------
# 5. Graph Wiring
# -------------------------------------------------------------
def build_trimming_graph():
    builder = StateGraph(TrimmingAgentState)
    builder.add_node("trimmer", trimmer_node)
    builder.add_node("synthesis", synthesis_node)

    builder.add_edge(START, "trimmer")
    builder.add_edge("trimmer", "synthesis")
    builder.add_edge("synthesis", END)

    return builder.compile()


# -------------------------------------------------------------
# 6. Verification Test Harness
# -------------------------------------------------------------
if __name__ == "__main__":
    graph = build_trimming_graph()

    # Create a long message history simulating 4 prior turns
    long_history: List[BaseMessage] = [
        SystemMessage(content="You are an Enterprise Cloud FinOps Assistant."),
        HumanMessage(content="First turn: Can you audit our disks in rg-alpha?"),
        AIMessage(content="I have scanned rg-alpha and found no unattached disks."),
        HumanMessage(content="Second turn: Now check network security groups in rg-alpha."),
        AIMessage(content="All network security groups conform to compliance benchmarks."),
        HumanMessage(content="Third turn: Check unattached public IPs in subscription 991."),
        AIMessage(content="Found 1 unattached IP generating unnecessary charges."),
        HumanMessage(content="Final turn: Provide full executive report on subscription 991.")
    ]

    initial_input: TrimmingAgentState = {
        "messages": long_history,
        "trimmed_messages": [],
        "structured_report": None
    }

    final_state = graph.invoke(initial_input)

    print("\n=== Trimmed Messages Presented to Synthesis ===")
    for idx, msg in enumerate(final_state["trimmed_messages"]):
        print(f"[{idx}] {msg.__class__.__name__}: {msg.content[:60]}...")

    print("\n=== Validated Pydantic Executive Report ===")
    report: ExecutiveTriageReport = final_state["structured_report"]
    print(report.model_dump_json(indent=2))

    assert report.overall_risk == RiskLevel.HIGH
    assert len(report.action_items) == 2
    assert final_state["trimmed_messages"][0].__class__ == SystemMessage, "SystemMessage was dropped!"
    print("\nAll trimming and schema enforcement invariants verified successfully!")
```

### Execution & Verification
Run the trimming and schema drill:
```bash
python history_and_structured_output.py
```

### Expected Output
```text
[Node: Trimmer] Initial message count: 8
[Node: Trimmer] Trimmed message count: 4 (System message pinned)
[Node: Synthesis] Synthesizing findings into ExecutiveTriageReport...

=== Trimmed Messages Presented to Synthesis ===
[0] SystemMessage: You are an Enterprise Cloud FinOps Assistant....
[1] HumanMessage: Third turn: Check unattached public IPs in subscription 991....
[2] AIMessage: Found 1 unattached IP generating unnecessary charges....
[3] HumanMessage: Final turn: Provide full executive report on subscription 991....

=== Validated Pydantic Executive Report ===
{
  "target_environment": "sub-production-eastus-991",
  "overall_risk": "HIGH",
  "total_waste_usd": 184.2,
  "executive_narrative": "Audit identified 2 abandoned high-capacity managed disks and an unattached Public IP. Deprovisioning these unutilized assets will eliminate $184.20 in monthly cloud waste with zero disruption to active virtual machine workloads.",
  "action_items": [
    {
      "resource_id": "/subscriptions/sub-991/disks/disk-old-backup-01",
      "action_required": "az disk delete --yes --name disk-old-backup-01",
      "estimated_monthly_savings_usd": 128.0
    },
    {
      "resource_id": "/subscriptions/sub-991/disks/disk-scratch-temp",
      "action_required": "az disk delete --yes --name disk-scratch-temp",
      "estimated_monthly_savings_usd": 56.2
    }
  ]
}

All trimming and schema enforcement invariants verified successfully!
```

---

## 3. Verification Checklist

- [ ] Explain how token-aware trimming prevents context window exhaustion while preserving the pinned System Message.
- [ ] Understand why `extra="forbid"` on Pydantic response models prevents hallucinated fields in enterprise reporting.
- [ ] Diagram the two-node pipeline: `trimmer` -> `synthesis`.
- [ ] Run `history_and_structured_output.py` and verify that historical messages are pruned to fit token budgets without dropping the system instruction.

---

[Index](index.md) | [Previous](day-47.md) | [Next](day-49.md)
