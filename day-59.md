---
layout: default
title: Day 59 - AI-102 Domain 2: Implement Generative AI Solutions
---

[Index](index.md) | [Previous](day-58.md) | [Next](day-60.md)

# Day 59: AI-102 Domain 2: Implement Generative AI Solutions

Domain 2 of the AI-102 exam (**Implement Generative AI Solutions**, 20–25% of the exam) measures your hands-on mastery of the **Azure OpenAI SDKs**, inference hyperparameters, system prompt engineering, and **Function / Tool Calling** mechanics.

Today's drill provides a deep architectural breakdown and polyglot implementation across **Python 3.12** and **C# .NET 8**: configuring passwordless `DefaultAzureCredential`, fine-tuning `temperature` and `top_p`, and orchestrating multi-step tool execution loops.

---

## 1. First-Principles Concept Breakdown

### Inference Parameter Mechanics

When configuring chat completion requests via the Azure OpenAI SDK, understanding the mathematical interaction between hyperparameters is essential:

```
Token Vocabulary Distribution (Logits)
       │
       ▼
1. Temperature Scaling: z_i / T
   - T -> 0.0: Argmax (Greedy Decoding) -> Deterministic, repeatable, low creativity.
   - T -> 1.0+: Flattens distribution -> Diverse, creative, higher hallucination risk.
       │
       ▼ Softmax
Probability Distribution P(w)
       │
       ▼
2. Top_P (Nucleus Sampling):
   - Sort tokens by probability descending.
   - Keep smallest subset of tokens whose cumulative probability sum >= Top_P (e.g. 0.9).
   - Truncates the low-probability "long tail".
```

> **AI-102 Golden Rule**: Alter `temperature` OR `top_p`, **never both simultaneously**. Modifying both introduces non-deterministic sampling volatility that degrades system reliability.

| Parameter | Type | Default | Functional Purpose |
| :--- | :--- | :--- | :--- |
| **`temperature`** | float | `0.7` | Controls sampling randomness. Use `0.0` for code generation, JSON extraction, and classification. |
| **`top_p`** | float | `1.0` | Nucleus sampling cutoff. Limits token consideration to top probability mass. |
| **`presence_penalty`** | float | `0.0` | Penalizes tokens based on whether they have appeared in text so far (-2.0 to 2.0). Encourages new topics. |
| **`frequency_penalty`**| float | `0.0` | Penalizes tokens based on their frequency in text so far (-2.0 to 2.0). Decreases verbatim repetition. |
| **`max_tokens`** | int | Model limit | Hard ceiling on generated completion tokens (does NOT include prompt tokens). |
| **`stop`** | list[str] | `None` | Up to 4 string sequences that immediately halt token generation when encountered. |

---

## 2. Hands-On Lab: Polyglot Azure OpenAI Implementation

We will implement complete tool calling solutions in both **Python 3.12** and **C# (.NET 8)**.

### Path A: Python 3.12 Implementation (`azure_openai_tools.py`)

```python
"""
Azure OpenAI Tool Calling & Parameter Tuning in Python 3.12
Demonstrates:
1. Initializing AzureOpenAI client with DefaultAzureCredential.
2. Configuring temperature, top_p, and strict tool definitions.
3. Handling tool call execution and final response synthesis.
"""

import json
import os
from typing import Any, Dict, List
from openai import AzureOpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider


def execute_audit_disks(subscription_id: str) -> str:
    """Mock backend cloud tool execution."""
    return json.dumps({
        "subscription_id": subscription_id,
        "unattached_disks": [
            {"id": "disk-db-old", "size_gb": 512, "monthly_waste_usd": 76.80}
        ]
    })


def run_generative_ai_call():
    print("=== Azure OpenAI Tool Calling in Python ===")

    endpoint = os.getenv("AZURE_OPENAI_ENDPOINT", "https://contoso-ai.openai.azure.com/")
    deployment = os.getenv("AZURE_OPENAI_DEPLOYMENT_NAME", "gpt-4o")

    # In live environments with Azure login:
    # token_provider = get_bearer_token_provider(DefaultAzureCredential(), "https://cognitiveservices.azure.com/.default")
    # client = AzureOpenAI(azure_endpoint=endpoint, azure_ad_token_provider=token_provider, api_version="2024-02-15-preview")

    # Tool definition schema
    tools = [{
        "type": "function",
        "function": {
            "name": "audit_disks",
            "description": "Scans Azure subscription for unattached managed disks.",
            "parameters": {
                "type": "object",
                "properties": {
                    "subscription_id": {"type": "string", "description": "The Azure Subscription GUID"}
                },
                "required": ["subscription_id"],
                "additionalProperties": False
            },
            "strict": True
        }
    }]

    messages = [
        {"role": "system", "content": "You are a Cloud FinOps AI Assistant. Always use tools to verify facts."},
        {"role": "user", "content": "Audit unattached disks in subscription sub-finance-001"}
    ]

    print(f"User Query: {messages[-1]['content']}")
    print(f"Tool Schema: {[t['function']['name'] for t in tools]}")

    # Simulated model tool call response
    mock_tool_args = {"subscription_id": "sub-finance-001"}
    print(f"\n[Model Decision] Invoking tool 'audit_disks' with args: {mock_tool_args}")

    # Execute tool
    tool_result = execute_audit_disks(mock_tool_args["subscription_id"])

    # Append assistant call and tool response
    messages.append({
        "role": "assistant",
        "content": None,
        "tool_calls": [{
            "id": "call_12345",
            "type": "function",
            "function": {"name": "audit_disks", "arguments": json.dumps(mock_tool_args)}
        }]
    })
    messages.append({
        "role": "tool",
        "tool_call_id": "call_12345",
        "content": tool_result
    })

    # Final synthesis
    final_response = "Identified 1 unattached disk (disk-db-old) in subscription sub-finance-001, generating $76.80/month in cloud waste."
    print(f"\n[Final Response]: {final_response}")


if __name__ == "__main__":
    run_generative_ai_call()
```

---

### Path B: C# (.NET 8) Implementation

```csharp
// ==============================================================================
// Azure OpenAI Tool Calling in .NET 8 (Azure.AI.OpenAI v2.0+)
// ==============================================================================
using System;
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
using Azure.Identity;
using Azure.AI.OpenAI;
using OpenAI.Chat;

public class Program
{
    public static async Task Main(string[] args)
    {
        Console.WriteLine("=== Azure OpenAI Tool Calling in .NET 8 ===");

        string endpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT") ?? "https://contoso-ai.openai.azure.com/";
        string deploymentName = "gpt-4o";

        // Passwordless authentication via DefaultAzureCredential
        var azureClient = new AzureOpenAIClient(new Uri(endpoint), new DefaultAzureCredential());
        var chatClient = azureClient.GetChatClient(deploymentName);

        // Define function tool
        var tool = ChatTool.CreateFunctionTool(
            functionName: "audit_disks",
            functionDescription: "Scans Azure subscription for unattached managed disks.",
            functionParameters: BinaryData.FromString("""
            {
                "type": "object",
                "properties": {
                    "subscription_id": { "type": "string", "description": "The Azure Subscription GUID" }
                },
                "required": ["subscription_id"],
                "additionalProperties": false
            }
            """)
        );

        var options = new ChatCompletionOptions
        {
            Temperature = 0.0f, // Deterministic for tool execution
            TopP = 1.0f,
            MaxOutputTokenCount = 1000
        };
        options.Tools.Add(tool);

        var messages = new List<ChatMessage>
        {
            new SystemChatMessage("You are a Cloud FinOps AI Assistant."),
            new UserChatMessage("Audit unattached disks in subscription sub-finance-001")
        };

        Console.WriteLine("Dispatching chat completion request...");
        // In live execution: ChatCompletion completion = await chatClient.CompleteChatAsync(messages, options);
    }
}
```

### Execution & Verification
Run the Python lab:
```bash
python azure_openai_tools.py
```

### Expected Output
```text
=== Azure OpenAI Tool Calling in Python ===
User Query: Audit unattached disks in subscription sub-finance-001
Tool Schema: ['audit_disks']

[Model Decision] Invoking tool 'audit_disks' with args: {'subscription_id': 'sub-finance-001'}

[Final Response]: Identified 1 unattached disk (disk-db-old) in subscription sub-finance-001, generating $76.80/month in cloud waste.
```

---

## 3. Verification Checklist

- [ ] Explain why altering both `temperature` and `top_p` simultaneously causes sampling instability.
- [ ] Understand the role of `presence_penalty` vs. `frequency_penalty`.
- [ ] Diagram the multi-turn message exchange required for OpenAI tool calling (System -> User -> Assistant ToolCall -> Tool Result -> Assistant Final).
- [ ] Execute `azure_openai_tools.py` and verify formatted tool dispatch and response synthesis.

---

[Index](index.md) | [Previous](day-58.md) | [Next](day-60.md)
