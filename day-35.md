---
layout: default
title: Day 35 - Polyglot Cloud Integration: FastAPI Consuming .NET 8 Web API
---

[Index](index.md) | [Previous](day-34.md) | [Next](day-36.md)

# Day 35: Polyglot Cloud Integration: FastAPI Consuming .NET 8 Web API

In real-world enterprise architectures, platforms are rarely monolithic single-language codebases. A common, highly effective pattern pairs **.NET 8** for core high-throughput systems, cloud infrastructure governance, and transactional processing with **Python 3.12 / FastAPI** for applied AI workflows, LLM RAG pipelines, and automated reasoning.

Today's drill bridges the two halves of our curriculum: we build an async FastAPI service that consumes Month 1's .NET 8 Governance API (`GET /api/v1/governance/orphaned-resources`) via connection-pooled `httpx.AsyncClient`, validates the response using strict Pydantic v2 models, and exposes an **AI FinOps Analytics** endpoint with automated remediation recommendations.

---

## 1. First-Principles Concept Breakdown

### Cross-Language Microservice Contract Hygiene
When integrating a Python microservice with a .NET 8 Web API:
1. **JSON Serialization Alignment**:
   - .NET 8 `System.Text.Json` defaults to camelCase (`subscriptionId`, `totalMonthlyWasteUsd`).
   - Python idiomatic style uses snake_case (`subscription_id`, `total_monthly_waste_usd`).
   - Pydantic v2 bridges this effortlessly using `alias_generator` or explicit `Field(alias="camelCaseName")`.
2. **Distributed Tracing Header Propagation**:
   - The Python service must forward the incoming `X-Correlation-ID` header downstream to the .NET 8 API.
   - If a failure occurs in the C# service, the shared correlation ID appears in both services' logs, enabling immediate root-cause analysis.
3. **Connection Reuse**:
   - Outbound HTTP calls from FastAPI must utilize the shared `httpx.AsyncClient` from `app.state` to avoid TCP socket churn.

```
Client Request ───(X-Correlation-ID: trace-01)───> FastAPI AI Service
                                                          │
                                                          ▼ (httpx.AsyncClient forwards X-Correlation-ID)
                                                   .NET 8 Governance API
                                                          │
                                                          ▼ (Returns OrphanedResourcesReportDto)
Client <───[ Returns AI Waste Analysis ]────────── FastAPI AI Service
```

---

## 2. Hands-On Lab: Building the Polyglot Integration Service

We will build an executable Python 3.12 FastAPI microservice in `polyglot_service.py` with a built-in mock transport fallback so the script can run independently or connected to a live .NET 8 container.

### Step 1: Install HTTPX & FastAPI
```bash
mkdir day35_polyglot_integration
cd day35_polyglot_integration
pip install fastapi==0.110.0 uvicorn==0.28.0 pydantic==2.6.4 httpx==0.27.0
```

### Step 2: Implement `polyglot_service.py`
Create `polyglot_service.py`:

```python
from contextlib import asynccontextmanager
import time
from typing import Any, AsyncGenerator, Dict, List, Optional
from fastapi import FastAPI, Header, HTTPException, Query, Request, status
import httpx
from pydantic import BaseModel, ConfigDict, Field
import uvicorn


# ===================================================================
# 1. Pydantic v2 Contracts Matching .NET 8 C# DTOs
# ===================================================================
class DotNetResourceItemDto(BaseModel):
    model_config = ConfigDict(strict=True, extra="ignore")

    resource_id: str = Field(alias="resourceId")
    name: str
    resource_type: str = Field(alias="resourceType")
    resource_group: str = Field(alias="resourceGroup")
    estimated_monthly_waste_usd: float = Field(alias="estimatedMonthlyWasteUsd")


class DotNetOrphanedReportDto(BaseModel):
    model_config = ConfigDict(strict=True, extra="ignore")

    subscription_id: str = Field(alias="subscriptionId")
    generated_at_utc: str = Field(alias="generatedAtUtc")
    total_orphaned_disks: int = Field(alias="totalOrphanedDisks")
    total_orphaned_nics: int = Field(alias="totalOrphanedNics")
    total_monthly_waste_usd: float = Field(alias="totalMonthlyWasteUsd")
    items: List[DotNetResourceItemDto]


# Outgoing AI FinOps Insights Contract
class RemediatedResourceInsight(BaseModel):
    resource_id: str
    name: str
    waste_tier: str  # "CRITICAL", "MODERATE", "LOW"
    actionable_recommendation: str


class FinOpsAiAnalysisReport(BaseModel):
    subscription_id: str
    analyzed_at_utc: str
    total_monthly_savings_usd: float
    annual_runrate_savings_usd: float
    high_priority_remediations: List[RemediatedResourceInsight]


# ===================================================================
# 2. Mock Transport Simulating .NET 8 API (For Local Execution)
# ===================================================================
class MockDotNetApiTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(
        self, request: httpx.Request
    ) -> httpx.Response:
        sub_id = request.url.params.get("subscriptionId", "sub-prod-eastus-01")
        sample_dotnet_json = {
            "subscriptionId": sub_id,
            "generatedAtUtc": "2026-11-26T08:00:00Z",
            "totalOrphanedDisks": 2,
            "totalOrphanedNics": 1,
            "totalMonthlyWasteUsd": 158.72,
            "items": [
                {
                    "resourceId": f"/subscriptions/{sub_id}/resourceGroups/rg-data/providers/Microsoft.Compute/disks/disk-analytics-unattached",
                    "name": "disk-analytics-unattached",
                    "resourceType": "ManagedDisk",
                    "resourceGroup": "rg-data",
                    "estimatedMonthlyWasteUsd": 138.24,
                },
                {
                    "resourceId": f"/subscriptions/{sub_id}/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/disk-temp-unattached",
                    "name": "disk-temp-unattached",
                    "resourceType": "ManagedDisk",
                    "resourceGroup": "rg-dev",
                    "estimatedMonthlyWasteUsd": 20.48,
                },
                {
                    "resourceId": f"/subscriptions/{sub_id}/resourceGroups/rg-core/providers/Microsoft.Network/networkInterfaces/nic-dangling-01",
                    "name": "nic-dangling-01",
                    "resourceType": "NetworkInterface",
                    "resourceGroup": "rg-core",
                    "estimatedMonthlyWasteUsd": 0.00,
                },
            ],
        }
        return httpx.Response(status_code=200, json=sample_dotnet_json)


# ===================================================================
# 3. Application Lifespan & Service Configuration
# ===================================================================
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    # In live production, connect to real .NET 8 container URL (e.g. http://localhost:8080)
    # Here we attach the mock transport for immediate runnable demonstration:
    app.state.http_client = httpx.AsyncClient(
        base_url="http://localhost:8080",
        transport=MockDotNetApiTransport(),
        timeout=5.0,
    )
    yield
    await app.state.http_client.aclose()


app = FastAPI(
    title="AI FinOps Governance Synthesizer",
    version="1.0.0",
    lifespan=lifespan,
)


# ===================================================================
# 4. AI FinOps Recommendation Engine Endpoint
# ===================================================================
@app.get(
    "/api/v1/finops/ai-recommendations", response_model=FinOpsAiAnalysisReport
)
async def generate_finops_recommendations(
    request: Request,
    subscription_id: str = Query(
        default="sub-prod-core-01",
        description="Target Azure subscription ID",
    ),
    x_correlation_id: Optional[str] = Header(default=None),
) -> FinOpsAiAnalysisReport:

    client: httpx.AsyncClient = request.app.state.http_client

    # Propagate Correlation ID to downstream .NET API
    headers = {"X-Correlation-ID": x_correlation_id or "fastapi-trace-default"}

    try:
        # 1. Call .NET 8 Web API endpoint
        response = await client.get(
            f"/api/v1/governance/orphaned-resources?subscriptionId={subscription_id}",
            headers=headers,
        )
        response.raise_for_status()

        # 2. Deserialize C# response into strict Pydantic v2 schema
        dotnet_data = DotNetOrphanedReportDto.model_validate(response.json())

    except httpx.HTTPError as err:
        raise HTTPException(
            status_code=status.HTTP_502_BAD_GATEWAY,
            detail=f"Downstream .NET Governance API unreachable: {str(err)}",
        )

    # 3. AI FinOps Analysis & Remediation Rules
    remediation_items: List[RemediatedResourceInsight] = []

    for item in dotnet_data.items:
        if item.estimated_monthly_waste_usd >= 100.0:
            tier = "CRITICAL"
            action = f"Immediate snapshot and delete disk '{item.name}'. Saving ${item.estimated_monthly_waste_usd:.2f}/mo."
        elif item.estimated_monthly_waste_usd > 0.0:
            tier = "MODERATE"
            action = f"Down-tier to Standard HDD or purge after 7-day grace period."
        else:
            tier = "LOW"
            action = f"Dissociate dangling network card '{item.name}' to release subnet IP."

        remediation_items.append(
            RemediatedResourceInsight(
                resource_id=item.resource_id,
                name=item.name,
                waste_tier=tier,
                actionable_recommendation=action,
            )
        )

    annualized_savings = dotnet_data.total_monthly_waste_usd * 12.0

    return FinOpsAiAnalysisReport(
        subscription_id=dotnet_data.subscription_id,
        analyzed_at_utc=time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        total_monthly_savings_usd=dotnet_data.total_monthly_waste_usd,
        annual_runrate_savings_usd=annualized_savings,
        high_priority_remediations=remediation_items,
    )


if __name__ == "__main__":
    uvicorn.run("polyglot_service:app", host="127.0.0.1", port=9000, reload=False)
```

### Step 3: Run the Service
```bash
python polyglot_service.py
```

### Step 4: Test with `curl`
Execute the query:

```bash
curl -i -X GET "http://127.0.0.1:9000/api/v1/finops/ai-recommendations?subscription_id=sub-enterprise-prod-001" \
  -H "X-Correlation-ID: polyglot-trace-uuid-7777"
```

### Expected Output (HTTP 200)
```json
{
  "subscription_id": "sub-enterprise-prod-001",
  "analyzed_at_utc": "2026-11-26T08:05:00Z",
  "total_monthly_savings_usd": 158.72,
  "annual_runrate_savings_usd": 1904.64,
  "high_priority_remediations": [
    {
      "resource_id": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-data/providers/Microsoft.Compute/disks/disk-analytics-unattached",
      "name": "disk-analytics-unattached",
      "waste_tier": "CRITICAL",
      "actionable_recommendation": "Immediate snapshot and delete disk 'disk-analytics-unattached'. Saving $138.24/mo."
    },
    {
      "resource_id": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-dev/providers/Microsoft.Compute/disks/disk-temp-unattached",
      "name": "disk-temp-unattached",
      "waste_tier": "MODERATE",
      "actionable_recommendation": "Down-tier to Standard HDD or purge after 7-day grace period."
    },
    {
      "resource_id": "/subscriptions/sub-enterprise-prod-001/resourceGroups/rg-core/providers/Microsoft.Network/networkInterfaces/nic-dangling-01",
      "name": "nic-dangling-01",
      "waste_tier": "LOW",
      "actionable_recommendation": "Dissociate dangling network card 'nic-dangling-01' to release subnet IP."
    }
  ]
}
```

---

## 3. Verification Checklist
- [ ] Align C# camelCase DTO fields with Python snake_case attributes using Pydantic aliases.
- [ ] Propagate incoming `X-Correlation-ID` headers to downstream microservices.
- [ ] Reuse connection-pooled `httpx.AsyncClient` instances attached to `app.state`.
- [ ] Synthesize raw infrastructure metrics into prioritized AI FinOps remediation recommendations.

---

[Index](index.md) | [Previous](day-34.md) | [Next](day-36.md)
