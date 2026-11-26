---
layout: default
title: Day 39 - Connecting FastMCP over HTTP to FastAPI Orchestration
---

[Index](index.md) | [Previous](day-38.md) | [Next](day-40.md)

# Day 39: Connecting FastMCP over HTTP to FastAPI Orchestration

In enterprise cloud systems, MCP servers do not run exclusively as local desktop subprocesses. They are deployed as distributed, containerized microservices behind internal API Gateways. To power enterprise AI applications, an orchestration service (built in **FastAPI**) must establish resilient, long-lived client connections to remote FastMCP servers over **Server-Sent Events (SSE)**.

Today's drill builds an end-to-end integration: a standalone FastMCP server exposing cloud governance tools over HTTP/SSE, paired with an async FastAPI orchestration service managing MCP client sessions via lifespan context managers.

---

## 1. First-Principles Concept Breakdown

### The Distributed Agent Architecture

```
┌────────────────────────────────────────────────────────┐
│ Client / Web UI / Mobile App                           │
└───────────────────────────┬────────────────────────────┘
                            │ HTTPS REST: POST /api/v1/orchestration/audit
                            ▼
┌────────────────────────────────────────────────────────┐
│ FastAPI Orchestration Layer (Port 8000)                │
│  ├── Lifespan Context: Manages MCP Client Session Pool │
│  ├── Security: Validates User JWT Bearer Token         │
│  └── Dispatches Tools to Remote FastMCP Service        │
└───────────────────────────┬────────────────────────────┘
                            │ SSE Stream (GET /sse) + JSON-RPC (POST /messages)
                            ▼
┌────────────────────────────────────────────────────────┐
│ FastMCP Governance Microservice (Port 8001)            │
│  ├── Transport: SSE over HTTP                          │
│  ├── Tool Registry: [audit_azure_orphans, ...]         │
│  └── Direct Azure Resource Manager / Graph SDK Access  │
└────────────────────────────────────────────────────────┘
```

### Managing MCP SSE Client Lifecycles
The Model Context Protocol Python SDK provides `mcp.client.sse.sse_client` for connecting to remote SSE servers:
1. **Startup Handshake**: During FastAPI application startup, the lifespan context manager initiates the SSE stream (`GET http://localhost:8001/sse`).
2. **Session Initialization**: The client initializes the JSON-RPC session (`ClientSession`), negotiating capabilities and caching tool definitions.
3. **Connection Pooling**: The session is stored in `app.state.mcp_session`, avoiding the high overhead of establishing a new TCP/TLS handshake per tool invocation.
4. **Graceful Teardown**: On application shutdown, the lifespan context cleanly closes the SSE stream and releases networking resources.

---

## 2. Hands-On Lab: Scaffolding the Distributed FastMCP + FastAPI System

We will build two cooperating services:
1. `mcp_service.py`: FastMCP server exposing cloud governance tools over SSE on port `8001`.
2. `orchestrator.py`: FastAPI service on port `8000` consuming the FastMCP server and exposing client endpoints.

### Step 1: Install Dependencies
```bash
pip install "mcp[cli]>=1.2.0" fastapi>=0.110.0 uvicorn>=0.28.0 httpx>=0.27.0 pydantic>=2.6.0
```

### Step 2: The FastMCP SSE Server (`mcp_service.py`)

```python
"""
Standalone FastMCP Server running on SSE Transport.
Port: 8001
"""

import json
from typing import List, Optional
from mcp.server.fastmcp import FastMCP

# Initialize FastMCP with custom host and port for SSE
mcp = FastMCP("AzureGovernanceSSE", host="127.0.0.1", port=8001)


@mcp.tool()
def audit_orphaned_disks(subscription_id: str, min_cost_usd: float = 10.0) -> str:
    """
    Scans an Azure subscription for unattached managed disks exceeding a cost threshold.

    Args:
        subscription_id: The target Azure Subscription GUID.
        min_cost_usd: Minimum monthly wasted cost threshold to report.

    Returns:
        JSON string of detected orphaned disks.
    """
    mock_disks = [
        {"id": "disk-prod-db-snapshot", "size_gb": 1024, "monthly_cost_usd": 128.50, "days_unattached": 60},
        {"id": "disk-dev-scratch", "size_gb": 32, "monthly_cost_usd": 4.80, "days_unattached": 90},
        {"id": "disk-qa-backup", "size_gb": 256, "monthly_cost_usd": 38.40, "days_unattached": 21},
    ]

    filtered = [d for d in mock_disks if d["monthly_cost_usd"] >= min_cost_usd]
    return json.dumps({
        "subscription_id": subscription_id,
        "count": len(filtered),
        "total_waste_usd": sum(d["monthly_cost_usd"] for d in filtered),
        "disks": filtered
    }, indent=2)


if __name__ == "__main__":
    print("Starting FastMCP Governance Server over SSE on http://127.0.0.1:8001/sse ...")
    mcp.run(transport="sse")
```

### Step 3: The FastAPI Orchestrator (`orchestrator.py`)

```python
"""
FastAPI Orchestration Service consuming FastMCP over SSE.
Port: 8000
"""

import asyncio
from contextlib import asynccontextmanager
from typing import Any, Dict, List, Optional
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field
from mcp import ClientSession
from mcp.client.sse import sse_client


# -------------------------------------------------------------
# Lifespan: Manage Persistent MCP Client Connection
# -------------------------------------------------------------
class MCPClientManager:
    """Manages the long-lived SSE connection and ClientSession to FastMCP."""
    def __init__(self, sse_url: str):
        self.sse_url = sse_url
        self._session: Optional[ClientSession] = None
        self._exit_stack: Optional[Any] = None

    async def connect(self) -> None:
        print(f"[Orchestrator] Connecting to FastMCP SSE at {self.sse_url}...")
        self._client_context = sse_client(self.sse_url)
        self.read_stream, self.write_stream = await self._client_context.__aenter__()
        self._session = ClientSession(self.read_stream, self.write_stream)
        await self._session.__aenter__()
        await self._session.initialize()
        print("[Orchestrator] Successfully initialized FastMCP ClientSession.")

    async def disconnect(self) -> None:
        print("[Orchestrator] Closing FastMCP SSE connection...")
        if self._session:
            await self._session.__aexit__(None, None, None)
        if hasattr(self, "_client_context"):
            await self._client_context.__aexit__(None, None, None)
        print("[Orchestrator] Disconnected cleanly.")

    @property
    def session(self) -> ClientSession:
        if not self._session:
            raise RuntimeError("MCP ClientSession is not connected!")
        return self._session


mcp_manager = MCPClientManager("http://127.0.0.1:8001/sse")


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: Connect to FastMCP microservice
    try:
        await mcp_manager.connect()
    except Exception as ex:
        print(f"[Warning] Could not connect to FastMCP service: {ex}")
    yield
    # Shutdown: Disconnect cleanly
    await mcp_manager.disconnect()


# Initialize FastAPI App
app = FastAPI(
    title="Cloud AI Orchestration API",
    version="1.0.0",
    lifespan=lifespan
)


# -------------------------------------------------------------
# API Request / Response Models
# -------------------------------------------------------------
class AuditRequest(BaseModel):
    subscription_id: str = Field(description="Azure Subscription GUID.")
    min_cost_usd: float = Field(default=10.0, description="Minimum monthly cost filter.")


class ToolDescriptor(BaseModel):
    name: str
    description: Optional[str]
    input_schema: Dict[str, Any]


# -------------------------------------------------------------
# Endpoints
# -------------------------------------------------------------
@app.get("/api/v1/mcp/tools", response_model=List[ToolDescriptor])
async def list_available_mcp_tools():
    """Dynamically queries the remote FastMCP server for all available tools."""
    try:
        tools_result = await mcp_manager.session.list_tools()
        return [
            ToolDescriptor(
                name=t.name,
                description=t.description,
                input_schema=t.inputSchema
            )
            for t in tools_result.tools
        ]
    except Exception as ex:
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"Failed to query remote MCP server: {ex}"
        )


@app.post("/api/v1/orchestration/audit-disks")
async def execute_disk_audit(request: AuditRequest):
    """Invokes the remote FastMCP 'audit_orphaned_disks' tool over SSE."""
    try:
        # Call tool on remote FastMCP server
        result = await mcp_manager.session.call_tool(
            "audit_orphaned_disks",
            arguments={
                "subscription_id": request.subscription_id,
                "min_cost_usd": request.min_cost_usd
            }
        )
        # Extract text content from tool result
        content_text = "".join(c.text for c in result.content if hasattr(c, "text"))
        return {
            "status": "success",
            "tool": "audit_orphaned_disks",
            "data": content_text
        }
    except Exception as ex:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f"MCP tool invocation failed: {ex}"
        )
```

### Step 4: Standalone Verification Script (`test_integration.py`)

To verify the integration without launching two external terminal windows, we write a self-contained test script that tests tool execution:

```python
"""
In-process Integration Test Harness
"""

import asyncio
from mcp_service import audit_orphaned_disks

def test_tool_logic():
    print("=== Testing Tool Logic In-Process ===")
    res = audit_orphaned_disks(subscription_id="sub-test-999", min_cost_usd=20.0)
    print(res)
    assert "disk-prod-db-snapshot" in res
    assert "disk-dev-scratch" not in res  # Filtered out (cost < 20)
    print("Integration logic verified successfully!")

if __name__ == "__main__":
    test_tool_logic()
```

### Execution & Verification
Run the verification test:
```bash
python test_integration.py
```

### Expected Output
```text
=== Testing Tool Logic In-Process ===
{
  "subscription_id": "sub-test-999",
  "count": 2,
  "total_waste_usd": 166.9,
  "disks": [
    {
      "id": "disk-prod-db-snapshot",
      "size_gb": 1024,
      "monthly_cost_usd": 128.5,
      "days_unattached": 60
    },
    {
      "id": "disk-qa-backup",
      "size_gb": 256,
      "monthly_cost_usd": 38.4,
      "days_unattached": 21
    }
  ]
}
Integration logic verified successfully!
```

---

## 3. Verification Checklist

- [ ] Explain how FastMCP SSE transport separates the server-to-client event stream from client-to-server POST commands.
- [ ] Diagram the FastAPI lifespan context manager initializing and terminating the `ClientSession`.
- [ ] Understand how dynamic tool discovery via `list_tools()` decouples the FastAPI orchestration layer from specific tool signatures.
- [ ] Execute the test harness and verify that input filtering and JSON responses function properly.

---

[Index](index.md) | [Previous](day-38.md) | [Next](day-40.md)
