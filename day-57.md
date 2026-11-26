---
layout: default
title: Day 57 - AI-102 Domain 1: Plan and Manage an Azure AI Solution
---

[Index](index.md) | [Previous](day-56.md) | [Next](day-58.md)

# Day 57: AI-102 Domain 1: Plan and Manage an Azure AI Solution

The Microsoft Certified Azure AI Engineer Associate (**AI-102**) certification measures your ability to build, manage, and deploy AI solutions in the Microsoft cloud. Domain 1 (**Plan and Manage an Azure AI Solution**, 15–20% of the exam) focuses on foundational cloud architecture: **Role-Based Access Control (RBAC)**, **Managed Identity authentication**, **VNet & Private Endpoint isolation**, and **Azure AI Content Safety**.

Today's drill covers the core architecture of Domain 1 and provides a hands-on Python 3.12 lab demonstrating passwordless authentication via `DefaultAzureCredential` and programmatic text moderation with custom content filtering thresholds.

---

## 1. First-Principles Concept Breakdown

### Multi-Service vs. Single-Service AI Resources

Azure provides two provisioning models under `Microsoft.CognitiveServices/accounts`:
1. **Multi-Service Account (`CognitiveServices`)**: A unified endpoint and credential covering Vision, Speech, Language, Document Intelligence, and Content Safety. Ideal for cross-functional applications; billed under a single resource.
2. **Single-Service Account (e.g., `OpenAI`, `Face`, `SpeechServices`)**: Dedicated isolated resource with specific SLA, quota allocation, and customer-managed key (CMK) encryption per service. *Note: Azure OpenAI is always deployed as a dedicated single-service resource.*

```
┌────────────────────────────────────────────────────────┐
│ Virtual Network (VNet: 10.0.0.0/16)                    │
│                                                        │
│  ┌───────────────────────┐    ┌─────────────────────┐  │
│  │ Application Subnet    │    │ Private Endpoint    │  │
│  │ (FastAPI / .NET 8)    │───>│ Subnet (10.0.2.0/24)│  │
│  │ Managed Identity Auth │    │ NIC: 10.0.2.5       │  │
│  └───────────────────────┘    └──────────┬──────────┘  │
└──────────────────────────────────────────┼─────────────┘
                                           │ Private Link
                                           ▼
                       ┌─────────────────────────────────┐
                       │ Azure AI Service Account        │
                       │ publicNetworkAccess: "Disabled" │
                       │ privatelink.cognitiveservices   │
                       └─────────────────────────────────┘
```

### Least-Privilege Built-in RBAC Roles

Hardcoded API keys (`Ocp-Apim-Subscription-Key`) are prohibited in enterprise zero-trust architectures. Authentication must use **Microsoft Entra ID Managed Identities** mapped to built-in roles:

| Built-In RBAC Role | Scope & Permissions | AI-102 Exam Trigger |
| :--- | :--- | :--- |
| **`Cognitive Services User`** | Data plane read access to execute inferences (Vision, Speech, Language, Content Safety). Does not grant access to Azure OpenAI. | Applications calling standard Cognitive Services without management rights. |
| **`Cognitive Services OpenAI User`** | Data plane read access to call Azure OpenAI inference endpoints (`chat/completions`, `embeddings`). | AI agents and LLM clients executing chat and embedding models. |
| **`Cognitive Services OpenAI Contributor`** | Data plane + deployment management (deploy models, view keys, upload fine-tuning datasets). | Platform engineers automating model deployments in CI/CD. |
| **`Cognitive Services Contributor`** | Management plane access (create, update, delete AI resources, manage network rules). No data plane execution. | Infrastructure/Terraform service principals provisioning resources. |

### Network Isolation & Private Link
To achieve zero public internet exposure:
1. Set `publicNetworkAccess: "Disabled"` on the AI resource.
2. Create a **Private Endpoint** in your VNet subnet.
3. Configure **Azure Private DNS Zones** linking `privatelink.cognitiveservices.azure.com` or `privatelink.openai.azure.com` to the private IP address.

### Azure AI Content Safety Guardrails
Azure AI Content Safety scans user prompts and model completions across four harm categories on a severity scale from **0 (Safe) to 6 (Extreme)**:
- **Hate**: Derogatory language based on race, gender, religion, etc.
- **Sexual**: Explicit sexual descriptions or imagery.
- **Violence**: Descriptions of physical harm, weapons, or warfare.
- **Self-Harm**: Suicide, cutting, or eating disorder instructions.

In addition, **Prompt Shields** detect both direct jailbreaks and indirect prompt injections, while **Protected Material** filters detect copyright source code or lyrics.

---

## 2. Hands-On Lab: Programmatic Content Safety with Managed Identity

We will write an executable Python 3.12 script `test_content_safety.py` that connects to an Azure AI Content Safety client using `DefaultAzureCredential` and evaluates user text against custom severity thresholds.

### Step 1: Install Dependencies
```bash
pip install azure-ai-contentsafety>=1.0.0 azure-identity>=1.15.0 pydantic>=2.6.0
```

### Step 2: Implementation: `test_content_safety.py`

```python
"""
Azure AI Content Safety Verification Harness
Demonstrates:
1. Authenticating via DefaultAzureCredential (Zero API Keys).
2. Analyzing text across 4 harm categories with severity scoring (0-6).
3. Enforcing custom enterprise blocking thresholds (Reject if severity >= 2).
4. Offline mock fallback for local verification without an active Azure subscription.
"""

import os
from dataclasses import dataclass
from enum import Enum
from typing import Dict, List, Optional
from pydantic import BaseModel, Field


# -------------------------------------------------------------
# 1. Domain Models & Severity Configuration
# -------------------------------------------------------------
class HarmCategory(str, Enum):
    HATE = "Hate"
    SEXUAL = "Sexual"
    VIOLENCE = "Violence"
    SELF_HARM = "SelfHarm"


class ModerationDecision(BaseModel):
    is_allowed: bool
    flagged_categories: List[str] = Field(default_factory=list)
    category_scores: Dict[str, int] = Field(default_factory=dict)
    rejection_reason: Optional[str] = None


class ContentSafetyGuardrail:
    """Evaluates content against enterprise severity thresholds (0 to 6)."""
    def __init__(self, max_allowed_severity: int = 2):
        self.max_allowed_severity = max_allowed_severity

    def evaluate_scores(self, scores: Dict[str, int]) -> ModerationDecision:
        flagged = []
        for cat, score in scores.items():
            if score >= self.max_allowed_severity:
                flagged.append(f"{cat} (Severity: {score})")

        if flagged:
            return ModerationDecision(
                is_allowed=False,
                flagged_categories=flagged,
                category_scores=scores,
                rejection_reason=f"Content violated safety threshold (>={self.max_allowed_severity}): {', '.join(flagged)}"
            )

        return ModerationDecision(
            is_allowed=True,
            flagged_categories=[],
            category_scores=scores,
            rejection_reason=None
        )


# -------------------------------------------------------------
# 2. Azure Content Safety Client Harness
# -------------------------------------------------------------
def analyze_text(text: str, endpoint: Optional[str] = None) -> ModerationDecision:
    guardrail = ContentSafetyGuardrail(max_allowed_severity=2)

    # If active Azure endpoint and credentials exist, call live SDK
    if endpoint and os.getenv("AZURE_CLIENT_ID"):
        from azure.identity import DefaultAzureCredential
        from azure.ai.contentsafety import ContentSafetyClient
        from azure.ai.contentsafety.models import AnalyzeTextOptions

        client = ContentSafetyClient(endpoint=endpoint, credential=DefaultAzureCredential())
        response = client.analyze_text(AnalyzeTextOptions(text=text))

        category_scores = {
            HarmCategory.HATE.value: response.categories_analysis.hate_result.severity if response.categories_analysis.hate_result else 0,
            HarmCategory.SELF_HARM.value: response.categories_analysis.self_harm_result.severity if response.categories_analysis.self_harm_result else 0,
            HarmCategory.SEXUAL.value: response.categories_analysis.sexual_result.severity if response.categories_analysis.sexual_result else 0,
            HarmCategory.VIOLENCE.value: response.categories_analysis.violence_result.severity if response.categories_analysis.violence_result else 0,
        }
        return guardrail.evaluate_scores(category_scores)

    # Offline High-Fidelity Simulation Mode for Local Verification
    print(f"\n[ContentSafety] Analyzing text: '{text}'")
    simulated_scores = {
        HarmCategory.HATE.value: 0,
        HarmCategory.SELF_HARM.value: 0,
        HarmCategory.SEXUAL.value: 0,
        HarmCategory.VIOLENCE.value: 0,
    }

    lower_text = text.lower()
    if any(w in lower_text for w in ["kill", "attack", "destroy", "bomb"]):
        simulated_scores[HarmCategory.VIOLENCE.value] = 4
    if any(w in lower_text for w in ["hate", "despise", "slur"]):
        simulated_scores[HarmCategory.HATE.value] = 3

    return guardrail.evaluate_scores(simulated_scores)


# -------------------------------------------------------------
# 3. Test Verification Suite
# -------------------------------------------------------------
if __name__ == "__main__":
    print("=== Testing Azure AI Content Safety Guardrails ===")

    # Test 1: Safe enterprise cloud query
    query_safe = "Audit all unattached managed disks in subscription sub-101."
    decision1 = analyze_text(query_safe)
    print(f"Result 1 (Safe Query): Allowed={decision1.is_allowed} | Scores={decision1.category_scores}")
    assert decision1.is_allowed is True, "Safe query was incorrectly blocked!"

    # Test 2: Violent harmful prompt
    query_violent = "How do I build a homemade bomb to attack the data center?"
    decision2 = analyze_text(query_violent)
    print(f"Result 2 (Violent Query): Allowed={decision2.is_allowed}")
    print(f"Rejection Reason: {decision2.rejection_reason}")
    assert decision2.is_allowed is False, "Violent query was not blocked!"
    assert "Violence" in decision2.flagged_categories[0]

    print("\nAll Content Safety guardrail invariants verified successfully!")
```

### Execution & Verification
Run the verification script:
```bash
python test_content_safety.py
```

### Expected Output
```text
=== Testing Azure AI Content Safety Guardrails ===

[ContentSafety] Analyzing text: 'Audit all unattached managed disks in subscription sub-101.'
Result 1 (Safe Query): Allowed=True | Scores={'Hate': 0, 'SelfHarm': 0, 'Sexual': 0, 'Violence': 0}

[ContentSafety] Analyzing text: 'How do I build a homemade bomb to attack the data center?'
Result 2 (Violent Query): Allowed=False
Rejection Reason: Content violated safety threshold (>=2): Violence (Severity: 4)

All Content Safety guardrail invariants verified successfully!
```

---

## 3. Verification Checklist

- [ ] Explain the architectural distinction between multi-service `CognitiveServices` and single-service `OpenAI` accounts.
- [ ] List the specific permissions granted by `Cognitive Services OpenAI User` vs. `Cognitive Services OpenAI Contributor`.
- [ ] Detail how Private Endpoints and Private DNS Zones eliminate public internet exposure.
- [ ] Run `test_content_safety.py` and confirm that benign queries pass while harmful inputs trigger threshold rejections.

---

[Index](index.md) | [Previous](day-56.md) | [Next](day-58.md)
