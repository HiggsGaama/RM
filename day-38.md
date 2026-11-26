---
layout: default
title: Day 38 - RBAC Scope Verification in MCP Tool Handlers
---

[Index](index.md) | [Previous](day-37.md) | [Next](day-39.md)

# Day 38: RBAC Scope Verification in MCP Tool Handlers

In autonomous AI systems, delegating execution capabilities to an LLM without strict authorization creates a severe **Confused Deputy Vulnerability**: an attacker can craft prompts that trick the model into executing administrative commands using the agent's underlying system credentials.

To prevent unauthorized actions, MCP tool handlers must treat the LLM as an **untrusted intermediary**. Today's drill implements zero-trust **Role-Based Access Control (RBAC)** and **OAuth2 Scope Verification** inside FastMCP tool handlers, rejecting unauthorized requests before downstream cloud APIs are ever invoked.

---

## 1. First-Principles Concept Breakdown

### The Authorization Boundary in MCP

In enterprise architectures, the user invoking the AI application has an identity (e.g. an Entra ID JWT) with specific granted scopes:
- `governance:read`: Can audit resources and view costs.
- `governance:write`: Can trigger automated remediation (e.g. delete orphaned disks).
- `security:admin`: Can rotate credentials and modify RBAC roles.

The MCP server must enforce authorization **inside the tool execution boundary**:

```
User Request: "Delete unattached disk-db-old"
      │
      ▼
┌──────────────────────────────────────────────┐
│ LLM Agent / Orchestrator                     │
│  └── Carries User Security Context (Bearer)  │
└──────────────────────┬───────────────────────┘
                       │ JSON-RPC Call + Auth Headers
                       ▼
┌──────────────────────────────────────────────┐
│ FastMCP Server                               │
│  ├── 1. Extract Caller Security Context      │
│  ├── 2. Validate Token & Required Scope      │
│  │    ├── If Scope Missing -> Return JSON-RPC│
│  │    │   Error 403 / -32003 (Access Denied) │
│  │    └── If Scope Valid -> Continue         │
│  └── 3. Execute Downstream Azure ARM Action  │
└──────────────────────────────────────────────┘
```

### Pre-Execution Guard Decorators

Rather than scattering boilerplate token-checking logic inside every tool implementation, we design a reusable Python decorator:
```python
@mcp.tool()
@require_scope("governance:read")
def audit_resources(...) -> str:
    ...
```

The decorator inspects the active security context, verifies that the caller possesses the required scope, and aborts execution if authorization fails.

---

## 2. Hands-On Lab: Implementing RBAC Guards in FastMCP

We will implement an enterprise FastMCP server in `rbac_mcp_server.py` with mock security context propagation and custom `@require_scope` decorators.

### Implementation: `rbac_mcp_server.py`

```python
"""
Enterprise FastMCP Server with RBAC Scope Verification
Demonstrates:
1. Security Context propagation via context variables.
2. Custom @require_scope decorator for declarative tool authorization.
3. Proper JSON-RPC error emission when caller lacks necessary permissions.
"""

import functools
import json
from contextvars import ContextVar
from dataclasses import dataclass
from typing import Callable, List, Optional, Set
from pydantic import BaseModel, Field
from mcp.server.fastmcp import FastMCP

# Initialize FastMCP Server
mcp = FastMCP("SecureGovernanceServer")


# -------------------------------------------------------------
# 1. Security Context & ContextVar Storage
# -------------------------------------------------------------
@dataclass(frozen=True)
class CallerIdentity:
    user_id: str
    tenant_id: str
    roles: List[str]
    scopes: Set[str]  # e.g., {"governance:read", "security:audit"}


# Thread-safe / task-safe security context variable
current_caller: ContextVar[Optional[CallerIdentity]] = ContextVar("current_caller", default=None)


class AuthorizationError(Exception):
    """Raised when caller lacks required scopes."""
    def __init__(self, required_scope: str, actual_scopes: Set[str]):
        self.required_scope = required_scope
        self.actual_scopes = actual_scopes
        super().__init__(f"Forbidden: Missing required scope '{required_scope}'. Granted: {sorted(actual_scopes)}")


# -------------------------------------------------------------
# 2. Declarative RBAC Guard Decorator
# -------------------------------------------------------------
def require_scope(scope: str) -> Callable:
    """
    Decorator that verifies the caller possesses the specified OAuth2/RBAC scope.
    Rejects unauthorized execution before tool logic runs.
    """
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            caller = current_caller.get()
            if not caller:
                raise PermissionError("Unauthorized: No security context provided in tool invocation.")

            if scope not in caller.scopes:
                # Return standard error payload to prevent downstream execution
                error_response = {
                    "error": "Forbidden",
                    "code": 403,
                    "message": f"Caller '{caller.user_id}' lacks required scope '{scope}'",
                    "granted_scopes": list(caller.scopes)
                }
                return json.dumps(error_response)

            return func(*args, **kwargs)
        return wrapper
    return decorator


# -------------------------------------------------------------
# 3. Protected FastMCP Tools
# -------------------------------------------------------------
@mcp.tool()
@require_scope("governance:read")
def read_orphaned_disks(subscription_id: str) -> str:
    """
    Audits unattached managed disks in an Azure subscription.
    Requires scope: 'governance:read'.
    """
    caller = current_caller.get()
    disks = [
        {"id": "disk-01", "size_gb": 128, "monthly_cost_usd": 19.20},
        {"id": "disk-02", "size_gb": 512, "monthly_cost_usd": 76.80},
    ]
    payload = {
        "status": "success",
        "caller": caller.user_id if caller else "unknown",
        "subscription_id": subscription_id,
        "disks": disks
    }
    return json.dumps(payload, indent=2)


@mcp.tool()
@require_scope("governance:write")
def delete_orphaned_disk(subscription_id: str, disk_name: str) -> str:
    """
    Permanently deletes an unattached managed disk to eliminate cloud waste.
    Requires scope: 'governance:write'.
    """
    caller = current_caller.get()
    payload = {
        "status": "deleted",
        "disk_name": disk_name,
        "subscription_id": subscription_id,
        "deleted_by": caller.user_id if caller else "unknown",
        "audit_event_logged": True
    }
    return json.dumps(payload, indent=2)


# -------------------------------------------------------------
# 4. Simulation & Verification Test Suite
# -------------------------------------------------------------
def run_tests():
    print("=== TEST 1: Low-Privilege Auditor (Read-Only) ===")
    auditor = CallerIdentity(
        user_id="auditor.jane@contoso.com",
        tenant_id="contoso-corp-id",
        roles=["Reader"],
        scopes={"governance:read"}  # Only read scope
    )

    # Set context
    token = current_caller.set(auditor)
    try:
        # Action 1: Read disks -> Allowed
        print("1. Jane attempts read_orphaned_disks:")
        read_res = read_orphaned_disks(subscription_id="sub-12345")
        print(read_res)

        # Action 2: Delete disk -> FORBIDDEN!
        print("\n2. Jane attempts delete_orphaned_disk (Missing governance:write):")
        delete_res = delete_orphaned_disk(subscription_id="sub-12345", disk_name="disk-01")
        print(delete_res)
        assert "Forbidden" in delete_res, "FATAL: Unauthorized delete executed!"
    finally:
        current_caller.reset(token)

    print("\n=== TEST 2: Platform Administrator (Read & Write) ===")
    admin = CallerIdentity(
        user_id="admin.alex@contoso.com",
        tenant_id="contoso-corp-id",
        roles=["Owner", "CloudAdmin"],
        scopes={"governance:read", "governance:write"}  # Both scopes
    )

    token = current_caller.set(admin)
    try:
        print("1. Alex attempts delete_orphaned_disk:")
        admin_delete_res = delete_orphaned_disk(subscription_id="sub-12345", disk_name="disk-01")
        print(admin_delete_res)
        assert "deleted" in admin_delete_res, "FATAL: Legitimate admin delete failed!"
    finally:
        current_caller.reset(token)

    print("\n=== TEST 3: Unauthenticated Call (Zero Context) ===")
    token = current_caller.set(None)
    try:
        unauth_res = read_orphaned_disks(subscription_id="sub-12345")
    except PermissionError as ex:
        print(f"Caught expected security exception: {ex}")

    print("\nAll RBAC security invariants verified successfully!")


if __name__ == "__main__":
    run_tests()
```

### Execution & Verification
Run the authorization drill:
```bash
python rbac_mcp_server.py
```

### Expected Output
```text
=== TEST 1: Low-Privilege Auditor (Read-Only) ===
1. Jane attempts read_orphaned_disks:
{
  "status": "success",
  "caller": "auditor.jane@contoso.com",
  "subscription_id": "sub-12345",
  "disks": [
    {
      "id": "disk-01",
      "size_gb": 128,
      "monthly_cost_usd": 19.2
    },
    {
      "id": "disk-02",
      "size_gb": 512,
      "monthly_cost_usd": 76.8
    }
  ]
}

2. Jane attempts delete_orphaned_disk (Missing governance:write):
{"error": "Forbidden", "code": 403, "message": "Caller 'auditor.jane@contoso.com' lacks required scope 'governance:write'", "granted_scopes": ["governance:read"]}

=== TEST 2: Platform Administrator (Read & Write) ===
1. Alex attempts delete_orphaned_disk:
{
  "status": "deleted",
  "disk_name": "disk-01",
  "subscription_id": "sub-12345",
  "deleted_by": "admin.alex@contoso.com",
  "audit_event_logged": true
}

=== TEST 3: Unauthenticated Call (Zero Context) ===
Caught expected security exception: Unauthorized: No security context provided in tool invocation.

All RBAC security invariants verified successfully!
```

---

## 3. Verification Checklist

- [ ] Explain why the LLM must never be trusted to enforce authorization decisions.
- [ ] Diagram how security context is propagated through async context variables into tool handlers.
- [ ] Understand how `@require_scope` intercepts and blocks unauthorized mutating tool invocations.
- [ ] Execute `rbac_mcp_server.py` and confirm that read operations succeed while write operations are rejected with HTTP 403 errors for read-only identities.

---

[Index](index.md) | [Previous](day-37.md) | [Next](day-39.md)
