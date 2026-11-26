---
layout: default
title: Day 50 - Pytest & AsyncIO Unit Testing for AsyncAzureOpenAI & HTTP
---

[Index](index.md) | [Previous](day-49.md) | [Next](day-51.md)

# Day 50: Pytest & AsyncIO Unit Testing for AsyncAzureOpenAI & HTTP

Testing AI-native applications in CI/CD pipelines presents unique challenges: live calls to Large Language Models (LLMs) are **non-deterministic**, introduce **significant network latency**, consume **costly API tokens**, and trigger **HTTP 429 throttling**. Production enterprise systems cannot rely on live LLMs during continuous integration; they require deterministic, isolated unit tests using **`pytest`**, **`pytest-asyncio`**, and robust **mocking harnesses**.

Today's drill builds an enterprise test suite in Python 3.12: mocking `AsyncAzureOpenAI.chat.completions.create` tool-calling responses and intercepting downstream HTTP calls to our Month 1 .NET 8 Governance API.

---

## 1. First-Principles Concept Breakdown

### The Testing Pyramid for Agentic Systems

```
         ▲
        / \     E2E Smoke Tests (1-2 tests against staging Azure sandbox)
       /   \
      /─────\   Integration Tests (FastAPI + LangGraph + Mock Checkpointer)
     /       \
    /─────────\ Unit Tests with Mocks (90% of suite: < 2 seconds, 0 tokens)
```

1. **Deterministic Mocking**: By mocking the LLM client, we simulate both valid tool calls and edge-case failure modes (e.g., malformed arguments or downstream timeouts) instantaneously without incurring OpenAI charges.
2. **`AsyncMock` Mechanics**: Modern SDK clients (`AsyncAzureOpenAI`, `httpx.AsyncClient`) are asynchronous. `unittest.mock.AsyncMock` ensures that `await` expressions resolve mock return values seamlessly.
3. **Mocking Chat Completion Objects**: OpenAI SDK v1 returns structured `ChatCompletion` objects. We construct high-fidelity mock dataclasses that accurately replicate `choice.message.tool_calls` and `choice.finish_reason`.

---

## 2. Hands-On Lab: Building the Async Unit Test Suite

We will write a comprehensive test file `test_ai_agent_unit.py` testing an agent client service.

### Step 1: Install Test Dependencies
```bash
pip install pytest>=8.0.0 pytest-asyncio>=0.23.0 pydantic>=2.6.0 httpx>=0.27.0
```

### Step 2: Implementation: `test_ai_agent_unit.py`

```python
"""
Pytest Unit Testing Harness for Async Azure OpenAI & Downstream HTTP
Demonstrates:
1. Mocking AsyncAzureOpenAI tool calling completions using AsyncMock.
2. Mocking downstream HTTP calls to .NET 8 Web API via httpx.
3. Testing tool call extraction, parameter validation, and timeout resilience.
"""

import json
from dataclasses import dataclass
from typing import Any, Dict, List, Optional
from unittest.mock import AsyncMock, MagicMock, patch
import httpx
import pytest
from pydantic import BaseModel, Field


# -------------------------------------------------------------
# 1. System Under Test: CloudAgentClient
# -------------------------------------------------------------
class AgentToolCall(BaseModel):
    tool_name: str
    arguments: Dict[str, Any]


class CloudAgentService:
    def __init__(self, openai_client: Any, dotnet_api_url: str):
        self.openai_client = openai_client
        self.dotnet_api_url = dotnet_api_url

    async def decide_action(self, user_prompt: str) -> AgentToolCall:
        """Invokes LLM with tools and extracts the chosen tool call."""
        response = await self.openai_client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": user_prompt}],
            tools=[{"type": "function", "function": {"name": "audit_azure_orphans"}}]
        )

        choice = response.choices[0]
        if not choice.message.tool_calls:
            raise ValueError("Model did not generate any tool calls!")

        raw_call = choice.message.tool_calls[0]
        return AgentToolCall(
            tool_name=raw_call.function.name,
            arguments=json.loads(raw_call.function.arguments)
        )

    async def fetch_dotnet_governance_data(self, endpoint: str) -> Dict[str, Any]:
        """Consumes Month 1 .NET 8 Governance Web API."""
        url = f"{self.dotnet_api_url}{endpoint}"
        async with httpx.AsyncClient(timeout=2.0) as client:
            try:
                res = await client.get(url, headers={"X-API-KEY": "secret-test-key"})
                res.raise_for_status()
                return res.json()
            except httpx.TimeoutException:
                raise TimeoutError(f"Downstream .NET API timed out at {url}")
            except httpx.HTTPStatusError as ex:
                raise RuntimeError(f"Downstream API returned HTTP error: {ex.response.status_code}")


# -------------------------------------------------------------
# 2. Mock Helper Factories
# -------------------------------------------------------------
def create_mock_completion_with_tool_call(tool_name: str, args_dict: Dict[str, Any]) -> MagicMock:
    """Creates a mock ChatCompletion response containing a tool call."""
    mock_tool_call = MagicMock()
    mock_tool_call.id = "call_mock_12345"
    mock_tool_call.type = "function"
    mock_tool_call.function.name = tool_name
    mock_tool_call.function.arguments = json.dumps(args_dict)

    mock_message = MagicMock()
    mock_message.tool_calls = [mock_tool_call]
    mock_message.content = None

    mock_choice = MagicMock()
    mock_choice.message = mock_message
    mock_choice.finish_reason = "tool_calls"

    mock_completion = MagicMock()
    mock_completion.choices = [mock_choice]
    return mock_completion


def create_mock_text_completion(text: str) -> MagicMock:
    """Creates a mock ChatCompletion response containing text only."""
    mock_message = MagicMock()
    mock_message.tool_calls = None
    mock_message.content = text

    mock_choice = MagicMock()
    mock_choice.message = mock_message
    mock_choice.finish_reason = "stop"

    mock_completion = MagicMock()
    mock_completion.choices = [mock_choice]
    return mock_completion


# -------------------------------------------------------------
# 3. Pytest Test Cases
# -------------------------------------------------------------
@pytest.mark.asyncio
async def test_decide_action_extracts_tool_call_successfully():
    """Test 1: Verify model tool call is parsed and arguments deserialized cleanly."""
    mock_openai = MagicMock()
    mock_openai.chat.completions.create = AsyncMock(
        return_value=create_mock_completion_with_tool_call(
            "audit_azure_orphans",
            {"subscription_id": "sub-test-999", "min_days": 14}
        )
    )

    service = CloudAgentService(mock_openai, dotnet_api_url="http://dotnet-api:5000")
    tool_action = await service.decide_action("Audit unattached disks in sub-test-999")

    assert tool_action.tool_name == "audit_azure_orphans"
    assert tool_action.arguments["subscription_id"] == "sub-test-999"
    assert tool_action.arguments["min_days"] == 14
    mock_openai.chat.completions.create.assert_awaited_once()


@pytest.mark.asyncio
async def test_decide_action_raises_when_no_tool_called():
    """Test 2: Verify error handling when model emits plain text instead of tool call."""
    mock_openai = MagicMock()
    mock_openai.chat.completions.create = AsyncMock(
        return_value=create_mock_text_completion("I don't know how to help with that.")
    )

    service = CloudAgentService(mock_openai, dotnet_api_url="http://dotnet-api:5000")

    with pytest.raises(ValueError, match="Model did not generate any tool calls!"):
        await service.decide_action("Hello there")


@pytest.mark.asyncio
async def test_fetch_dotnet_governance_data_success(monkeypatch):
    """Test 3: Mock downstream .NET 8 API returning HTTP 200 with orphaned disks."""
    mock_response = httpx.Response(
        status_code=200,
        json={"total_count": 2, "monthly_waste_usd": 128.50, "disks": ["disk-01", "disk-02"]},
        request=httpx.Request("GET", "http://dotnet-api:5000/api/v1/governance/orphaned-resources")
    )

    # Mock httpx.AsyncClient.get
    monkeypatch.setattr(httpx.AsyncClient, "get", AsyncMock(return_value=mock_response))

    service = CloudAgentService(openai_client=MagicMock(), dotnet_api_url="http://dotnet-api:5000")
    data = await service.fetch_dotnet_governance_data("/api/v1/governance/orphaned-resources")

    assert data["total_count"] == 2
    assert data["monthly_waste_usd"] == 128.50


@pytest.mark.asyncio
async def test_fetch_dotnet_governance_data_timeout_handling(monkeypatch):
    """Test 4: Verify timeout exceptions from downstream .NET API are trapped cleanly."""
    async def mock_timeout(*args, **kwargs):
        raise httpx.TimeoutException("Connection timed out after 2.0s")

    monkeypatch.setattr(httpx.AsyncClient, "get", mock_timeout)

    service = CloudAgentService(openai_client=MagicMock(), dotnet_api_url="http://dotnet-api:5000")

    with pytest.raises(TimeoutError, match="Downstream .NET API timed out"):
        await service.fetch_dotnet_governance_data("/api/v1/governance/orphaned-resources")


# -------------------------------------------------------------
# 4. Standalone Runner for Verification
# -------------------------------------------------------------
if __name__ == "__main__":
    import sys
    print("=== Running Pytest Unit Test Suite ===")
    sys.exit(pytest.main(["-v", "test_ai_agent_unit.py"]))
```

### Execution & Verification
Run the test suite via `pytest`:
```bash
pytest -v test_ai_agent_unit.py
```

### Expected Output
```text
=== test session starts ===
platform win32 -- Python 3.12.x, pytest-8.x.x, pluggy-1.x.x
rootdir: c:\Users\racer\Downloads\getAJobBro
plugins: asyncio-0.23.x
collected 4 items

test_ai_agent_unit.py::test_decide_action_extracts_tool_call_successfully PASSED [ 25%]
test_ai_agent_unit.py::test_decide_action_raises_when_no_tool_called PASSED      [ 50%]
test_ai_agent_unit.py::test_fetch_dotnet_governance_data_success PASSED          [ 75%]
test_ai_agent_unit.py::test_fetch_dotnet_governance_data_timeout_handling PASSED [100%]

============================== 4 passed in 0.18s ==============================
```

---

## 3. Verification Checklist

- [ ] Explain why live LLM calls must be eliminated from continuous integration unit test suites.
- [ ] Understand how `AsyncMock` accurately simulates asynchronous methods on `AsyncAzureOpenAI` and `httpx.AsyncClient`.
- [ ] Diagram the structure of OpenAI `ChatCompletion` mock objects with choices and tool calls.
- [ ] Execute `pytest -v test_ai_agent_unit.py` and confirm all 4 unit tests pass in under 0.5 seconds.

---

[Index](index.md) | [Previous](day-49.md) | [Next](day-51.md)
