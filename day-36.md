---
layout: default
title: Day 36 - Building Typed MCP Servers with FastMCP
---

[Index](index.md) | [Previous](day-35.md) | [Next](day-37.md)

# Day 36: Building Typed MCP Servers with FastMCP

As LLM-powered applications transition from isolated chatbots to autonomous enterprise agents, they require secure, standardized mechanisms to interact with external tools, APIs, and data sources. The **Model Context Protocol (MCP)**, open-sourced by Anthropic, has emerged as the open industry standard for connecting AI systems to external tools.

Today's drill introduces **FastMCP** (the modern Python SDK for MCP) to build an enterprise-grade MCP server exposing typed cloud governance tools (`audit_azure_orphans`, `check_expiring_secrets`) with strict Pydantic v2 schemas and comprehensive LLM docstrings.

---

## 1. First-Principles Concept Breakdown

### The Model Context Protocol (MCP) Architecture

Before MCP, every AI framework (LangChain, Semantic Kernel, custom LLM agents) invented proprietary tool-calling schemas. MCP decouples model hosts from tool providers using a client-server architecture:

```
┌────────────────────────────────┐
│ MCP Host (e.g., Claude, Agent) │
│   ┌──────────────────────────┐ │
│   │        MCP Client        │ │
│   └─────────────┬────────────┘ │
└─────────────────┼──────────────┘
                  │ JSON-RPC 2.0 (stdio / SSE)
                  ▼
┌────────────────────────────────┐
│           MCP Server           │
│   ├── Resources (Read data)    │
│   ├── Prompts   (Templates)    │
│   └── Tools     (Actions)      │
└─────────────────┬──────────────┘
                  │ SDK Calls
                  ▼
┌────────────────────────────────┐
│ External Cloud APIs / Services │
│ (Azure ARM, Microsoft Graph)   │
└────────────────────────────────┘
```

1. **Host**: The runtime environment (e.g. IDE, enterprise chatbot, FastAPI orchestration layer) running the LLM.
2. **Client**: Maintains a 1:1 connection with an MCP server via a protocol adapter.
3. **Server**: A lightweight program exposing three core primitives:
   - **Tools**: Model-controlled executable functions with side effects or dynamic computations.
   - **Resources**: Application-controlled read-only context (files, logs, database schemas).
   - **Prompts**: User-controlled reusable prompt templates.

### Why FastMCP?

`mcp.server.fastmcp` is a high-level Python framework inspired by FastAPI:
- **Automatic JSON Schema Generation**: Inspects Python type hints and Pydantic models to produce OpenAPI-compliant JSON schemas.
- **Docstring as Tool Description**: The LLM reads the function docstring to understand *when* and *how* to invoke the tool. Precise, unambiguous docstrings with parameter descriptions are essential to prevent tool hallucination.
- **Type Safety**: Pydantic validates inputs before the function body executes, shielding backend services from malformed arguments.

---

## 2. Hands-On Lab: Scaffolding a Cloud Governance MCP Server

We will build an executable FastMCP server in `governance_mcp_server.py`. The server exposes two typed tools that wrap our Month 1 Azure and Graph governance logic:
1. `audit_azure_orphans`: Identifies unattached disks and orphaned NICs.
2. `check_expiring_secrets`: Identifies Entra ID App Registrations with expiring secrets or certificates.

### Prerequisites & Dependencies
```bash
pip install "mcp[cli]>=1.2.0" pydantic>=2.6.0
```

### Implementation: `governance_mcp_server.py`

```python
"""
Enterprise Cloud Governance MCP Server
Exposes typed tools via FastMCP with strict Pydantic inputs and rich docstrings.
"""

import json
from datetime import datetime, timezone
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel, Field
from mcp.server.fastmcp import FastMCP

# Initialize FastMCP Server
mcp = FastMCP("AzureGovernanceServer", dependencies=["pydantic"])


# -------------------------------------------------------------
# 1. Pydantic Models for Tool Inputs & Outputs
# -------------------------------------------------------------
class ResourceType(str, Enum):
    DISKS = "disks"
    NICS = "nics"
    PUBLIC_IPS = "public_ips"


class OrphanedResource(BaseModel):
    resource_id: str = Field(description="Fully qualified Azure Resource Manager ID.")
    resource_type: ResourceType = Field(description="Type of orphaned cloud resource.")
    resource_name: str = Field(description="Display name of the resource.")
    cost_per_month_usd: float = Field(description="Estimated monthly wasted cost in USD.")
    days_unattached: int = Field(description="Number of consecutive days in unattached state.")


class ExpiringCredential(BaseModel):
    app_id: str = Field(description="Entra ID Application (Client) GUID.")
    app_display_name: str = Field(description="Human-readable App Registration name.")
    credential_type: str = Field(description="'Secret' or 'Certificate'.")
    key_id: str = Field(description="Unique credential identifier.")
    expires_in_days: int = Field(description="Days remaining before expiration.")
    is_expired: bool = Field(description="True if credential has already lapsed.")


# -------------------------------------------------------------
# 2. FastMCP Tool Definitions
# -------------------------------------------------------------
@mcp.tool()
def audit_azure_orphans(
    subscription_id: str,
    resource_types: Optional[List[ResourceType]] = None,
    min_days_unattached: int = 7,
) -> str:
    """
    Audits an Azure subscription for unattached and abandoned cloud resources.

    Searches for managed disks not attached to any virtual machine, network interface cards (NICs)
    with no private IP binding, and unassociated Public IP addresses.

    Args:
        subscription_id: The Azure Subscription UUID (e.g., '12345678-1234-1234-1234-123456789abc').
        resource_types: Optional list of resource types to filter (e.g., ['disks', 'nics']). Defaults to all.
        min_days_unattached: Minimum unattached duration in days before flagging (default: 7).

    Returns:
        A JSON string containing the list of orphaned resources and estimated monthly waste.
    """
    selected_types = resource_types or [ResourceType.DISKS, ResourceType.NICS, ResourceType.PUBLIC_IPS]

    # Simulated Azure SDK querying logic
    results: List[OrphanedResource] = []

    if ResourceType.DISKS in selected_types:
        results.append(OrphanedResource(
            resource_id=f"/subscriptions/{subscription_id}/resourceGroups/rg-prod/providers/Microsoft.Compute/disks/disk-db-old",
            resource_type=ResourceType.DISKS,
            resource_name="disk-db-old",
            cost_per_month_usd=48.50,
            days_unattached=45
        ))

    if ResourceType.NICS in selected_types:
        results.append(OrphanedResource(
            resource_id=f"/subscriptions/{subscription_id}/resourceGroups/rg-dev/providers/Microsoft.Network/networkInterfaces/nic-orphaned",
            resource_type=ResourceType.NICS,
            resource_name="nic-orphaned",
            cost_per_month_usd=4.20,
            days_unattached=14
        ))

    # Filter by minimum unattached age
    filtered = [r for r in results if r.days_unattached >= min_days_unattached]
    total_waste = sum(r.cost_per_month_usd for r in filtered)

    payload = {
        "subscription_id": subscription_id,
        "scanned_at": datetime.now(timezone.utc).isoformat(),
        "total_orphaned_count": len(filtered),
        "total_monthly_waste_usd": round(total_waste, 2),
        "orphaned_resources": [r.model_dump() for r in filtered]
    }
    return json.dumps(payload, indent=2)


@mcp.tool()
def check_expiring_secrets(
    tenant_id: str,
    warning_threshold_days: int = 30,
    app_id_filter: Optional[str] = None
) -> str:
    """
    Audits Microsoft Entra ID App Registrations for expiring client secrets and certificates.

    Identifies Service Principals and Applications with credentials that will expire within the
    specified warning threshold, or credentials that have already expired.

    Args:
        tenant_id: The Microsoft Entra ID Tenant GUID or verified domain.
        warning_threshold_days: Number of days threshold to warn before expiration (default: 30).
        app_id_filter: Optional specific Application (Client) ID to audit.

    Returns:
        A JSON string containing the list of flagged applications and expiring credentials.
    """
    # Simulated Graph SDK querying logic
    creds = [
        ExpiringCredential(
            app_id="a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
            app_display_name="Enterprise-Billing-Sync",
            credential_type="Secret",
            key_id="sec-key-8891",
            expires_in_days=12,
            is_expired=False
        ),
        ExpiringCredential(
            app_id="f9e8d7c6-b5a4-3210-fedc-ba9876543210",
            app_display_name="CI-CD-Deployer",
            credential_type="Certificate",
            key_id="cert-thumb-9902",
            expires_in_days=0,
            is_expired=True
        )
    ]

    if app_id_filter:
        creds = [c for c in creds if c.app_id == app_id_filter]

    flagged = [c for c in creds if c.expires_in_days <= warning_threshold_days or c.is_expired]

    payload = {
        "tenant_id": tenant_id,
        "warning_threshold_days": warning_threshold_days,
        "total_flagged": len(flagged),
        "credentials": [c.model_dump() for c in flagged]
    }
    return json.dumps(payload, indent=2)


# -------------------------------------------------------------
# 3. Direct Programmatic Test Harness
# -------------------------------------------------------------
if __name__ == "__main__":
    print("=== Testing FastMCP Tools Programmatically ===\n")

    # Test 1: Audit Azure Orphans
    print("--- Tool: audit_azure_orphans ---")
    orphan_output = audit_azure_orphans(
        subscription_id="00000000-1111-2222-3333-444455556666",
        resource_types=[ResourceType.DISKS, ResourceType.NICS],
        min_days_unattached=10
    )
    print(orphan_output)

    # Test 2: Check Expiring Secrets
    print("\n--- Tool: check_expiring_secrets ---")
    secrets_output = check_expiring_secrets(
        tenant_id="contoso.onmicrosoft.com",
        warning_threshold_days=30
    )
    print(secrets_output)

    print("\nStarting FastMCP stdio server (Press Ctrl+C to terminate)...")
    # Uncomment to run as live stdio MCP server for Claude Desktop / Agent:
    # mcp.run(transport="stdio")
```

### Execution & Verification
Run the tool test harness:
```bash
python governance_mcp_server.py
```

### Expected Output
```text
=== Testing FastMCP Tools Programmatically ===

--- Tool: audit_azure_orphans ---
{
  "subscription_id": "00000000-1111-2222-3333-444455556666",
  "scanned_at": "2026-11-26T06:30:00.000000+00:00",
  "total_orphaned_count": 2,
  "total_monthly_waste_usd": 52.7,
  "orphaned_resources": [
    {
      "resource_id": "/subscriptions/00000000-1111-2222-3333-444455556666/resourceGroups/rg-prod/providers/Microsoft.Compute/disks/disk-db-old",
      "resource_type": "disks",
      "resource_name": "disk-db-old",
      "cost_per_month_usd": 48.5,
      "days_unattached": 45
    },
    {
      "resource_id": "/subscriptions/00000000-1111-2222-3333-444455556666/resourceGroups/rg-dev/providers/Microsoft.Network/networkInterfaces/nic-orphaned",
      "resource_type": "nics",
      "resource_name": "nic-orphaned",
      "cost_per_month_usd": 4.2,
      "days_unattached": 14
    }
  ]
}

--- Tool: check_expiring_secrets ---
{
  "tenant_id": "contoso.onmicrosoft.com",
  "warning_threshold_days": 30,
  "total_flagged": 2,
  "credentials": [
    {
      "app_id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "app_display_name": "Enterprise-Billing-Sync",
      "credential_type": "Secret",
      "key_id": "sec-key-8891",
      "expires_in_days": 12,
      "is_expired": false
    },
    {
      "app_id": "f9e8d7c6-b5a4-3210-fedc-ba9876543210",
      "app_display_name": "CI-CD-Deployer",
      "credential_type": "Certificate",
      "key_id": "cert-thumb-9902",
      "expires_in_days": 0,
      "is_expired": true
    }
  ]
}
```

---

## 3. Verification Checklist

- [ ] Articulate the architectural role of MCP Hosts, Clients, and Servers.
- [ ] Explain why detailed docstrings and explicit parameter types in FastMCP directly impact LLM tool-calling accuracy.
- [ ] Understand how Pydantic v2 automatically provides JSON Schema generation and input validation for FastMCP tools.
- [ ] Execute `governance_mcp_server.py` and verify formatted JSON output for both tools.

---

[Index](index.md) | [Previous](day-35.md) | [Next](day-37.md)
