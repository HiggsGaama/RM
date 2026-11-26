---
layout: default
title: Day 42 - Resilient LLM Tool Execution Loops & Malformed Argument Recovery
---

[Index](index.md) | [Previous](day-41.md) | [Next](day-43.md)

# Day 42: Resilient LLM Tool Execution Loops & Malformed Argument Recovery

Even the most capable frontier models occasionally generate malformed JSON, hallucinate parameter names not present in the tool's schema, or fail to handle downstream network exceptions. In brittle architectures, an unhandled tool exception crashes the entire conversation thread.

In enterprise cloud systems, agents must implement a **Self-Correcting Tool Execution Loop**: when argument validation fails or downstream APIs return errors, the orchestrator captures the error and feeds it back to the model as a `tool` message. The LLM reads the error feedback, corrects its arguments, and successfully recovers.

Today's capstone drill builds an enterprise **ReAct Tool Execution Loop** in Python 3.12 with Pydantic validation guards, automatic error-recovery feedback, and infinite-loop circuit breakers.

---

## 1. First-Principles Concept Breakdown

### The Self-Correction Feedback Loop

```
User: "Audit orphaned disks in sub-12345"
  │
  ▼
┌────────────────────────────────────────────────────────┐
│ Turn 1: Model generates tool call with hallucinated arg│
│ {                                                      │
│   "name": "audit_azure_orphans",                       │
│   "arguments": "{\"subscription_id\": \"sub-12345\",  │
│                 \"target_datacenter\": \"us-east\"}"   │ <── Hallucinated field!
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ Pydantic Validation Guard                              │
│ - Detects unexpected field 'target_datacenter'         │
│ - Traps ValidationError                                │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼ Emits Error Feedback into Conversation
┌────────────────────────────────────────────────────────┐
│ Role: "tool", Content:                                 │
│ "ValidationError: 'target_datacenter' is invalid.      │
│  Allowed parameters: ['subscription_id', 'min_days']"  │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│ Turn 2: Model Self-Corrects Arguments                  │
│ {                                                      │
│   "name": "audit_azure_orphans",                       │
│   "arguments": "{\"subscription_id\": \"sub-12345\"}"  │ <── Validated!
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
                  Successful Execution!
```

### Circuit Breakers: Preventing Infinite ReAct Loops
Without bounds, a confused model can loop infinitely, consuming thousands of tokens. A production loop enforces two mandatory guards:
1. **`max_iterations` Limit**: Caps total tool execution turns (typically 3 to 5).
2. **Duplicate Argument Hash Check**: If the model emits the exact same failing arguments twice in succession, abort immediately.

---

## 2. Hands-On Lab: Resilient Tool Execution Loop in Python 3.12

We will implement a self-correcting agent loop in `resilient_tool_loop.py` with mock LLM responses demonstrating error recovery.

### Implementation: `resilient_tool_loop.py`

```python
"""
Resilient LLM Tool Execution Loop with Self-Correction
Demonstrates:
1. Pydantic v2 validation guard on tool arguments.
2. Error feedback injection into conversation history.
3. Model self-correction on subsequent turns.
4. Circuit breaker protection against infinite loops.
"""

import asyncio
import json
from typing import Any, Dict, List, Optional
from pydantic import BaseModel, ConfigDict, Field, ValidationError


# -------------------------------------------------------------
# 1. Strict Pydantic Tool Input Model
# -------------------------------------------------------------
class AuditOrphansInput(BaseModel):
    model_config = ConfigDict(extra="forbid")  # Strictly forbid hallucinated parameters!

    subscription_id: str = Field(description="Target Azure Subscription GUID.")
    min_days_unattached: int = Field(default=7, description="Minimum days unattached (default 7).")


def execute_audit_orphans(args: AuditOrphansInput) -> str:
    """The underlying backend execution function."""
    return json.dumps({
        "status": "success",
        "subscription_id": args.subscription_id,
        "orphans_found": [
            {"id": "disk-legacy-01", "waste_usd": 48.00}
        ]
    })


# -------------------------------------------------------------
# 2. Resilient Tool Dispatcher
# -------------------------------------------------------------
class ToolDispatcher:
    @staticmethod
    def dispatch(tool_name: str, raw_arguments_json: str) -> str:
        """Validates JSON and Pydantic schema; returns formatted error on failure."""
        if tool_name != "audit_azure_orphans":
            return json.dumps({"error": f"Unknown tool '{tool_name}'"})

        # Step A: Validate JSON syntax
        try:
            parsed_args = json.loads(raw_arguments_json)
        except json.JSONDecodeError as ex:
            return json.dumps({
                "error": "MalformedJSON",
                "message": f"Arguments could not be parsed as JSON: {ex}. Please provide valid JSON."
            })

        # Step B: Validate Pydantic Schema (Catches hallucinated keys & type errors)
        try:
            validated_model = AuditOrphansInput.model_validate(parsed_args)
            return execute_audit_orphans(validated_model)
        except ValidationError as ex:
            error_details = []
            for err in ex.errors():
                loc = ".".join(str(p) for p in err["loc"])
                error_details.append(f"Field '{loc}': {err['msg']}")

            return json.dumps({
                "error": "SchemaValidationError",
                "message": f"Invalid arguments provided: {'; '.join(error_details)}",
                "schema_hint": "Allowed fields: ['subscription_id', 'min_days_unattached']"
            })


# -------------------------------------------------------------
# 3. Simulated Model with Self-Correction Logic
# -------------------------------------------------------------
class SimulatedLLM:
    def __init__(self):
        self.turn = 0

    def generate_turn(self, messages: List[Dict[str, Any]]) -> Dict[str, Any]:
        """Simulates an LLM that makes an initial mistake and then self-corrects."""
        self.turn += 1

        if self.turn == 1:
            # Turn 1: Model makes a mistake: hallucinates 'datacenter_region'
            return {
                "role": "assistant",
                "content": None,
                "tool_calls": [{
                    "id": "call_turn_1",
                    "type": "function",
                    "function": {
                        "name": "audit_azure_orphans",
                        "arguments": '{"subscription_id": "sub-prod-999", "datacenter_region": "eastus"}'
                    }
                }]
            }

        # Check if previous message contains error feedback
        last_msg = messages[-1]
        if last_msg["role"] == "tool" and "SchemaValidationError" in last_msg["content"]:
            print("\n[Simulated LLM] Reading error feedback from tool response. Self-correcting arguments...")
            # Turn 2: Self-corrected arguments without hallucinated field
            return {
                "role": "assistant",
                "content": None,
                "tool_calls": [{
                    "id": "call_turn_2",
                    "type": "function",
                    "function": {
                        "name": "audit_azure_orphans",
                        "arguments": '{"subscription_id": "sub-prod-999", "min_days_unattached": 14}'
                    }
                }]
            }

        # Turn 3: Final Answer
        return {
            "role": "assistant",
            "content": "Audit complete! Identified orphaned disk 'disk-legacy-01' generating $48.00/mo waste in subscription 'sub-prod-999'."
        }


# -------------------------------------------------------------
# 4. Agent Execution Loop with Circuit Breakers
# -------------------------------------------------------------
async def run_resilient_loop(user_query: str, max_iterations: int = 4):
    print("=== Starting Resilient Agent Execution Loop ===")
    print(f"User Query: '{user_query}'\n")

    model = SimulatedLLM()
    messages: List[Dict[str, Any]] = [
        {"role": "system", "content": "You are a cloud governance agent."},
        {"role": "user", "content": user_query}
    ]

    iteration = 0
    while iteration < max_iterations:
        iteration += 1
        print(f"--- Iteration {iteration} ---")

        # Step 1: Model Turn
        response = model.generate_turn(messages)
        messages.append(response)

        # Step 2: Check for Tool Calls
        tool_calls = response.get("tool_calls")
        if not tool_calls:
            # Model emitted final response
            print(f"\n[Final Response Generated]:\n{response['content']}")
            return True

        # Step 3: Execute Tool Calls
        for tc in tool_calls:
            call_id = tc["id"]
            fn_name = tc["function"]["name"]
            raw_args = tc["function"]["arguments"]

            print(f"[Model Call] Tool: '{fn_name}' | Arguments: {raw_args}")
            output = ToolDispatcher.dispatch(fn_name, raw_args)
            print(f"[Tool Output]: {output}")

            # Step 4: Append Result to History
            messages.append({
                "role": "tool",
                "tool_call_id": call_id,
                "content": output
            })

    print("\n[Circuit Breaker] Maximum iterations reached! Halting execution.")
    return False


if __name__ == "__main__":
    asyncio.run(run_resilient_loop("Please scan subscription sub-prod-999 for orphaned disks."))
```

### Execution & Verification
Run the self-correction test harness:
```bash
python resilient_tool_loop.py
```

### Expected Output
```text
=== Starting Resilient Agent Execution Loop ===
User Query: 'Please scan subscription sub-prod-999 for orphaned disks.'

--- Iteration 1 ---
[Model Call] Tool: 'audit_azure_orphans' | Arguments: {"subscription_id": "sub-prod-999", "datacenter_region": "eastus"}
[Tool Output]: {"error": "SchemaValidationError", "message": "Invalid arguments provided: Field 'datacenter_region': Extra inputs are not permitted", "schema_hint": "Allowed fields: ['subscription_id', 'min_days_unattached']"}

--- Iteration 2 ---

[Simulated LLM] Reading error feedback from tool response. Self-correcting arguments...
[Model Call] Tool: 'audit_azure_orphans' | Arguments: {"subscription_id": "sub-prod-999", "min_days_unattached": 14}
[Tool Output]: {"status": "success", "subscription_id": "sub-prod-999", "orphans_found": [{"id": "disk-legacy-01", "waste_usd": 48.0}]}

--- Iteration 3 ---

[Final Response Generated]:
Audit complete! Identified orphaned disk 'disk-legacy-01' generating $48.00/mo waste in subscription 'sub-prod-999'.
```

---

## 3. Verification Checklist

- [ ] Explain why `extra="forbid"` in Pydantic v2 prevents silent ingestion of hallucinated arguments.
- [ ] Understand how returning detailed schema error messages in the `tool` role triggers autonomous model self-correction.
- [ ] Diagram the multi-turn execution flow across a failure-and-recovery sequence.
- [ ] Execute `resilient_tool_loop.py` and confirm that Turn 1 catches the validation error and Turn 2 self-corrects successfully.

---

[Index](index.md) | [Previous](day-41.md) | [Next](day-43.md)
