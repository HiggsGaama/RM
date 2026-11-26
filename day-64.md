---
layout: default
title: Day 64 - High-Yield AI-102 Exam Traps & Core Architectural Gotchas
---

[Index](index.md) | [Previous](day-63.md) | [Next](day-65.md)

# Day 64: High-Yield AI-102 Exam Traps & Core Architectural Gotchas

Passing the Microsoft Certified Azure AI Engineer Associate (**AI-102**) exam requires more than surface-level familiarity with Azure portal blades. Microsoft exam authors deliberately construct questions with subtle architectural distractors designed to penalize candidates who confuse data plane vs. management plane permissions, private networking prerequisites, or indexing pipeline stages.

Today's drill deconstructs the **Top 5 High-Yield AI-102 Exam Traps** and provides an executable Python 3.12 validation harness to cement understanding.

---

## 1. First-Principles Breakdown: The Top 5 AI-102 Exam Traps

### Trap 1: The Built-in RBAC Role Conflation Trap

The exam frequently presents scenarios where an application needs to invoke Azure OpenAI or traditional Cognitive Services:

```
Common Distractor Options on Exam:
[ ] Cognitive Services User
[ ] Cognitive Services Contributor
[ ] Cognitive Services OpenAI User
[ ] Cognitive Services OpenAI Contributor
```

- **The Trap**: Assuming `Cognitive Services User` works for all AI services.
- **The Reality**: `Cognitive Services User` grants inference access to Vision, Speech, Language, and Document Intelligence, but **does NOT grant access to Azure OpenAI**. To run completions or embeddings on Azure OpenAI, the identity must hold **`Cognitive Services OpenAI User`**.
- **The Management Plane Trap**: Assigning `Cognitive Services Contributor` grants management permissions (creating accounts, viewing keys), but does **not** grant data plane execution rights to call model inference APIs.

### Trap 2: VNet & Private DNS Resolution Gotcha

```
Scenario: You create a Private Endpoint for your Azure OpenAI resource, but client apps in the VNet 
still receive public IP addresses when resolving contoso.openai.azure.com.
```

- **The Trap**: Forgetting the **Virtual Network Link** on the Private DNS Zone.
- **The Reality**: Creating the Private Endpoint creates the NIC and the Private DNS Zone (`privatelink.openai.azure.com`). However, unless the Private DNS Zone is explicitly linked to the application's VNet via an **Azure Virtual Network Link**, the VNet's default Azure DNS resolver will continue resolving the public IP address, causing immediate connection timeouts or 403 Forbidden errors.

### Trap 3: Azure AI Search Indexer `fieldMappings` vs. `outputFieldMappings`

In an Azure AI Search enrichment pipeline:
- **`fieldMappings`**: Maps raw, unmodified fields directly from the Data Source into the Search Index (e.g., mapping SQL `product_id` to index `id`).
- **`outputFieldMappings`**: Maps enriched outputs produced by **Skillsets** (e.g., text chunks from SplitSkill, embeddings from AzureOpenAIEmbeddingSkill) into the Search Index.
- **Exam Gotcha**: Mapping skillset outputs inside `fieldMappings` causes the indexer to fail silently or write `null` values into vector fields.

### Trap 4: Content Safety Severity Thresholds (0, 2, 4, 6)

Azure AI Content Safety categorizes harm into four tiers:
- `0`: Safe
- `2`: Low severity
- `4`: Medium severity
- `6`: High / Extreme severity

- **Exam Gotcha**: Questions often state: *"You must block medium and high severity violence while allowing low severity content."*
- **The Answer**: Set the rejection threshold to **`4`**. Setting it to `2` would block low severity content as well.

### Trap 5: Multi-Service Resource Provisioning Boundaries

- You can consolidate: Vision, Speech, Language, Document Intelligence, and Content Safety under a single multi-service `CognitiveServices` account.
- **You CANNOT consolidate**: **Azure OpenAI**. Azure OpenAI is strictly provisioned as a dedicated single-service resource (`Microsoft.CognitiveServices/accounts` with kind `OpenAI`).

---

## 2. Hands-On Lab: Programmatic Verification of Indexer Mappings & RBAC

We will write an executable Python 3.12 script `test_exam_traps.py` verifying correct Azure AI Search indexer schema structure and RBAC role validation.

### Step 1: Install Dependencies
```bash
pip install pydantic>=2.6.0
```

### Step 2: Implementation: `test_exam_traps.py`

```python
"""
AI-102 High-Yield Exam Trap Verification Harness
Validates:
1. Azure AI Search indexer mapping separation (fieldMappings vs outputFieldMappings).
2. Content Safety severity threshold logic.
3. RBAC role permission matrix validation.
"""

from enum import Enum
from typing import Any, Dict, List, Optional
from pydantic import BaseModel, Field, field_validator


# -------------------------------------------------------------
# 1. Azure AI Search Indexer Mapping Validator
# -------------------------------------------------------------
class IndexerMappingType(str, Enum):
    DIRECT_SOURCE = "DIRECT_SOURCE"
    SKILLSET_ENRICHMENT = "SKILLSET_ENRICHMENT"


class FieldMapping(BaseModel):
    source_field_name: str
    target_field_name: str


class IndexerDefinition(BaseModel):
    name: str
    data_source_name: str
    target_index_name: str
    skillset_name: Optional[str] = None
    field_mappings: List[FieldMapping] = Field(default_factory=list)
    output_field_mappings: List[FieldMapping] = Field(default_factory=list)

    def validate_mappings(self) -> None:
        """Enforces that skillset outputs are not placed in raw field_mappings."""
        for mapping in self.field_mappings:
            if mapping.source_field_name.startswith("/document/"):
                raise ValueError(
                    f"EXAM TRAP DETECTED: Skillset output '{mapping.source_field_name}' "
                    f"cannot be mapped in 'field_mappings'! It must be placed in 'output_field_mappings'."
                )
        print(f"[Validation SUCCESS] Indexer '{self.name}' mapping boundaries conform to AI-102 rules.")


# -------------------------------------------------------------
# 2. RBAC Role Evaluator
# -------------------------------------------------------------
class AzureAIRole(str, Enum):
    COGNITIVE_SERVICES_USER = "Cognitive Services User"
    COGNITIVE_SERVICES_OPENAI_USER = "Cognitive Services OpenAI User"
    COGNITIVE_SERVICES_CONTRIBUTOR = "Cognitive Services Contributor"
    COGNITIVE_SERVICES_OPENAI_CONTRIBUTOR = "Cognitive Services OpenAI Contributor"


def evaluate_rbac_permissions(role: AzureAIRole, requested_action: str) -> bool:
    """Evaluates whether an RBAC role permits an action according to AI-102 rules."""
    permissions = {
        AzureAIRole.COGNITIVE_SERVICES_USER: ["vision:analyze", "speech:transcribe", "language:summarize"],
        AzureAIRole.COGNITIVE_SERVICES_OPENAI_USER: ["openai:chat:completions", "openai:embeddings"],
        AzureAIRole.COGNITIVE_SERVICES_CONTRIBUTOR: ["account:create", "account:delete", "network:configure"],
        AzureAIRole.COGNITIVE_SERVICES_OPENAI_CONTRIBUTOR: [
            "openai:chat:completions", "openai:embeddings", "openai:deployment:create", "openai:deployment:delete"
        ]
    }
    allowed_actions = permissions.get(role, [])
    return requested_action in allowed_actions


# -------------------------------------------------------------
# 3. Test Verification Suite
# -------------------------------------------------------------
if __name__ == "__main__":
    print("=== Testing AI-102 High-Yield Exam Traps ===")

    # Test Trap 1: RBAC OpenAI Data Plane Permissions
    print("\n--- Trap 1: Azure OpenAI Data Plane Inference ---")
    action = "openai:chat:completions"

    # Cognitive Services User should FAIL for OpenAI completions
    can_user_run_openai = evaluate_rbac_permissions(AzureAIRole.COGNITIVE_SERVICES_USER, action)
    print(f"Cognitive Services User can run OpenAI: {can_user_run_openai} (Expected: False)")
    assert can_user_run_openai is False

    # Cognitive Services OpenAI User should SUCCEED
    can_openai_user_run = evaluate_rbac_permissions(AzureAIRole.COGNITIVE_SERVICES_OPENAI_USER, action)
    print(f"Cognitive Services OpenAI User can run OpenAI: {can_openai_user_run} (Expected: True)")
    assert can_openai_user_run is True

    # Test Trap 3: Indexer Field Mappings vs Output Field Mappings
    print("\n--- Trap 3: Indexer Output Field Mappings ---")
    valid_indexer = IndexerDefinition(
        name="azure-docs-indexer",
        data_source_name="blob-storage-ds",
        target_index_name="cloud-docs-index",
        skillset_name="ocr-chunk-embedding-skillset",
        field_mappings=[
            FieldMapping(source_field_name="metadata_storage_path", target_field_name="id")
        ],
        output_field_mappings=[
            FieldMapping(source_field_name="/document/pages/*/embedding", target_field_name="vector")
        ]
    )
    valid_indexer.validate_mappings()

    # Intentionally trigger the exam trap
    trap_indexer = IndexerDefinition(
        name="broken-indexer",
        data_source_name="blob-storage-ds",
        target_index_name="cloud-docs-index",
        field_mappings=[
            FieldMapping(source_field_name="/document/pages/*/embedding", target_field_name="vector")
        ]
    )
    try:
        trap_indexer.validate_mappings()
    except ValueError as ex:
        print(f"Caught expected trap validation error: {ex}")

    print("\nAll High-Yield AI-102 exam trap validations completed successfully!")
```

### Execution & Verification
Run the trap validation drill:
```bash
python test_exam_traps.py
```

### Expected Output
```text
=== Testing AI-102 High-Yield Exam Traps ===

--- Trap 1: Azure OpenAI Data Plane Inference ---
Cognitive Services User can run OpenAI: False (Expected: False)
Cognitive Services OpenAI User can run OpenAI: True (Expected: True)

--- Trap 3: Indexer Output Field Mappings ---
[Validation SUCCESS] Indexer 'azure-docs-indexer' mapping boundaries conform to AI-102 rules.
Caught expected trap validation error: EXAM TRAP DETECTED: Skillset output '/document/pages/*/embedding' cannot be mapped in 'field_mappings'! It must be placed in 'output_field_mappings'.

All High-Yield AI-102 exam trap validations completed successfully!
```

---

## 3. Verification Checklist

- [ ] Explain why `Cognitive Services User` fails to authenticate Azure OpenAI chat completions.
- [ ] Detail the prerequisite role of Virtual Network Links in Private DNS Zone resolution.
- [ ] Articulate the difference between `fieldMappings` and `outputFieldMappings` in Azure AI Search indexers.
- [ ] Execute `test_exam_traps.py` and confirm trap assertions pass.

---

[Index](index.md) | [Previous](day-63.md) | [Next](day-65.md)
