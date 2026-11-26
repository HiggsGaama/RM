---
layout: default
title: Day 41 - Dynamic MCP Tool Discovery & AsyncAzureOpenAI Invocations
---

[Index](index.md) | [Previous](day-40.md) | [Next](day-42.md)

# Day 41: Dynamic MCP Tool Discovery & AsyncAzureOpenAI Invocations

In rigid, hardcoded AI applications, developers manually map Python functions to OpenAI tool schemas. If a tool signature changes or a new tool is deployed to the MCP server, the orchestrator codebase must be refactored and redeployed.

In enterprise architectures, the LLM client must perform **Dynamic Tool Discovery**: at runtime, it queries the FastMCP server's tool registry, translates the MCP tool specifications into OpenAI-compatible function schemas on the fly, and dynamically routes model tool calls back to the MCP server.

Today's drill builds an asynchronous agentic loop using **Python 3.12** and **`AsyncAzureOpenAI`** that discovers and executes MCP tools dynamically.

---

## 1. First-Principles Concept Breakdown

### The Dynamic Discovery Workflow

```
1. Discovery Phase:
FastMCP Server ──(list_tools())──> FastMCP Client ──(Transform Schema)──> OpenAI Tools Payload

2. Invocation Phase:
User Prompt + Tools Payload ──> AsyncAzureOpenAI.chat.completions.create()
                                                  │
                                                  ▼
                               Model returns tool_call:
                               {
                                 "name": "check_expiring_secrets",
                                 "arguments": "{\"tenant_id\": \"contoso.com\"}"
                               }
                                                  │
                                                  ▼
FastMCP Server <──(call_tool("check_expiring_secrets", ...))── Agent Dispatches
       │
       ▼ Returns JSON Tool Result
Agent appends Tool Message to conversation history
       │
       ▼
Model generates final natural language summary!
```

### Schema Translation Adapter

FastMCP exposes tools with standard JSON Schema parameters:
```python
MCPTool(name="foo", description="...", inputSchema={...})
```
OpenAI expects:
```python
{
    "type": "function",
    "function": {
        "name": tool.name,
        "description": tool.description,
        "parameters": tool.inputSchema
    }
}
```
Our adapter dynamically maps the MCP tool registry without manual code alterations.

---

## 2. Hands-On Lab: Dynamic MCP Tool Discovery with AsyncAzureOpenAI

We will build an asynchronous agent script in `dynamic_tool_agent.py`. The script includes an offline simulation mode so you can execute and test the entire workflow locally without requiring a live Azure OpenAI subscription key.

### Prerequisites
```bash
pip install openai>=1.14.0 pydantic>=2.6.0
```

### Implementation: `dynamic_tool_agent.py`

```python
"""
Dynamic MCP Tool Discovery & Async Azure OpenAI Invocation Harness
Demonstrates:
1. Dynamic translation of FastMCP tool schemas to OpenAI format.
2. Async tool calling loop with AsyncAzureOpenAI.
3. Offline fallback simulation for local verification without API keys.
"""

import asyncio
import json
import os
from typing import Any, Dict, List, Optional
from pydantic import BaseModel


# -------------------------------------------------------------
# 1. Mock FastMCP Tool Registry
# -------------------------------------------------------------
class MockMCPTool(BaseModel):
    name: str
    description: str
    input_schema: Dict[str, Any]


class MockMCPSession:
    """Simulates an active FastMCP ClientSession."""
    async def list_tools(self) -> List[MockMCPTool]:
        return [
            MockMCPTool(
                name="audit_azure_orphans",
                description="Audits an Azure subscription for unattached disks and orphaned NICs.",
                input_schema={
                    "type": "object",
                    "properties": {
                        "subscription_id": {"type": "string", "description": "The Azure Subscription GUID."},
                        "min_days_unattached": {"type": "integer", "description": "Minimum days unattached (default 7)."}
                    },
                    "required": ["subscription_id"]
                }
            ),
            MockMCPTool(
                name="check_expiring_secrets",
                description="Audits Microsoft Entra ID App Registrations for expiring client secrets or certificates.",
                input_schema={
                    "type": "object",
                    "properties": {
                        "tenant_id": {"type": "string", "description": "Entra ID tenant domain or GUID."},
                        "warning_threshold_days": {"type": "integer", "description": "Days remaining threshold (default 30)."}
                    },
                    "required": ["tenant_id"]
                }
            )
        ]

    async def call_tool(self, name: str, arguments: Dict[str, Any]) -> str:
        """Executes the tool on the MCP server."""
        print(f"\n[MCP Server] Executing tool '{name}' with arguments: {arguments}")
        if name == "audit_azure_orphans":
            return json.dumps({
                "subscription_id": arguments.get("subscription_id"),
                "orphaned_disks": [
                    {"name": "disk-old-db", "cost_usd": 64.00, "days": 42}
                ],
                "total_waste_usd": 64.00
            })
        elif name == "check_expiring_secrets":
            return json.dumps({
                "tenant_id": arguments.get("tenant_id"),
                "flagged_apps": [
                    {"app_name": "Billing-Sync-Job", "key_id": "sec-991", "expires_in_days": 8}
                ]
            })
        raise ValueError(f"Unknown tool: {name}")


# -------------------------------------------------------------
# 2. Dynamic Schema Adapter
# -------------------------------------------------------------
def convert_mcp_to_openai_tools(mcp_tools: List[MockMCPTool]) -> List[Dict[str, Any]]:
    """Converts native MCP tool representations into OpenAI function calling format."""
    return [
        {
            "type": "function",
            "function": {
                "name": t.name,
                "description": t.description,
                "parameters": t.input_schema
            }
        }
        for t in mcp_tools
    ]


# -------------------------------------------------------------
# 3. Agent Execution Loop
# -------------------------------------------------------------
async def run_agent_loop(user_prompt: str, use_live_api: bool = False):
    mcp_session = MockMCPSession()

    # Step 1: Dynamic Discovery
    print("=== Step 1: Discovering Tools from MCP Registry ===")
    mcp_tools = await mcp_session.list_tools()
    openai_tools = convert_mcp_to_openai_tools(mcp_tools)
    print(f"Discovered {len(openai_tools)} tools: {[t['function']['name'] for t in openai_tools]}")

    messages = [
        {"role": "system", "content": "You are a Cloud Platform Governance AI Assistant with access to diagnostic MCP tools."},
        {"role": "user", "content": user_prompt}
    ]

    print(f"\n=== Step 2: User Prompt ===")
    print(f"User: '{user_prompt}'")

    if not use_live_api or not os.getenv("AZURE_OPENAI_API_KEY"):
        print("\n[Simulation Mode] Simulating model tool-call generation...")
        # Simulated LLM decision: model decides to call check_expiring_secrets
        tool_call_id = "call_sim_9981"
        tool_name = "check_expiring_secrets"
        tool_args = {"tenant_id": "contoso.onmicrosoft.com", "warning_threshold_days": 15}

        print(f"Model decided to invoke tool: '{tool_name}' with args: {tool_args}")

        # Step 3: Dispatch to MCP Server
        tool_result = await mcp_session.call_tool(tool_name, tool_args)

        # Step 4: Feed tool result back to conversation
        messages.append({
            "role": "assistant",
            "content": None,
            "tool_calls": [{
                "id": tool_call_id,
                "type": "function",
                "function": {"name": tool_name, "arguments": json.dumps(tool_args)}
            }]
        })
        messages.append({
            "role": "tool",
            "tool_call_id": tool_call_id,
            "content": tool_result
        })

        # Step 5: Final Response Synthesis
        print("\n=== Step 3: Synthesizing Final Model Response ===")
        final_summary = (
            f"Audit Complete for tenant 'contoso.onmicrosoft.com'.\n"
            f"WARNING: The application 'Billing-Sync-Job' has a client secret (ID: sec-991) "
            f"expiring in 8 days. Immediate rotation is recommended to avoid pipeline outages."
        )
        print(f"Assistant: {final_summary}")
        return

    # Optional Live Execution Path if API Key is configured
    from openai import AsyncAzureOpenAI
    client = AsyncAzureOpenAI(
        azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
        api_key=os.environ["AZURE_OPENAI_API_KEY"],
        api_version="2024-02-15-preview"
    )

    response = await client.chat.completions.create(
        model=os.environ.get("AZURE_OPENAI_DEPLOYMENT_NAME", "gpt-4o"),
        messages=messages,
        tools=openai_tools,
        tool_choice="auto"
    )

    choice = response.choices[0]
    if choice.message.tool_calls:
        for tool_call in choice.message.tool_calls:
            fn_name = tool_call.function.name
            fn_args = json.loads(tool_call.function.arguments)
            tool_output = await mcp_session.call_tool(fn_name, fn_args)
            print(f"Tool Output: {tool_output}")


if __name__ == "__main__":
    asyncio.run(run_agent_loop(
        user_prompt="Check if any Entra ID app secrets are expiring soon in tenant contoso.onmicrosoft.com"
    ))
```

### Execution & Verification
Run the dynamic agent harness:
```bash
python dynamic_tool_agent.py
```

### Expected Output
```text
=== Step 1: Discovering Tools from MCP Registry ===
Discovered 2 tools: ['audit_azure_orphans', 'check_expiring_secrets']

=== Step 2: User Prompt ===
User: 'Check if any Entra ID app secrets are expiring soon in tenant contoso.onmicrosoft.com'

[Simulation Mode] Simulating model tool-call generation...
Model decided to invoke tool: 'check_expiring_secrets' with args: {'tenant_id': 'contoso.onmicrosoft.com', 'warning_threshold_days': 15}

[MCP Server] Executing tool 'check_expiring_secrets' with arguments: {'tenant_id': 'contoso.onmicrosoft.com', 'warning_threshold_days': 15}

=== Step 3: Synthesizing Final Model Response ===
Assistant: Audit Complete for tenant 'contoso.onmicrosoft.com'.
WARNING: The application 'Billing-Sync-Job' has a client secret (ID: sec-991) expiring in 8 days. Immediate rotation is recommended to avoid pipeline outages.
```

---

## 3. Verification Checklist

- [ ] Explain how querying `list_tools()` decouples the orchestrator from static tool definitions.
- [ ] Understand the schema translation from FastMCP `inputSchema` to OpenAI `parameters`.
- [ ] Diagram the multi-turn message sequence: User -> Assistant (with tool_calls) -> Tool -> Assistant (final answer).
- [ ] Run `dynamic_tool_agent.py` and verify dynamic tool conversion and simulated execution.

---

[Index](index.md) | [Previous](day-40.md) | [Next](day-42.md)
