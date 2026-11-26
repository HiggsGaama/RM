---
layout: default
title: Day 34 - Enterprise FastAPI Service Architecture & Security
---

[Index](index.md) | [Previous](day-33.md) | [Next](day-35.md)

# Day 34: Enterprise FastAPI Service Architecture & Security

Building production-grade Python microservices requires structuring applications beyond quick script prototypes. In enterprise cloud platforms, a FastAPI service must enforce **strict API key security**, emit **single-line structured JSON logs**, correlate transactions with `X-Correlation-ID`, and standardize error responses via **RFC 7807 Problem Details**.

Today's drill builds an enterprise-ready async FastAPI application in Python 3.12, incorporating lifespan resource pooling, constant-time authentication via `secrets.compare_digest`, custom middleware, and global exception handlers.

---

## 1. First-Principles Concept Breakdown

### Enterprise Architecture in FastAPI
A production FastAPI service organizes cross-cutting concerns systematically:
1. **Application Lifespan**: Manages the lifecycle of global resources (e.g. `httpx.AsyncClient` for downstream microservice communication) attached to `app.state`.
2. **Constant-Time Authentication Dependency**: Uses `secrets.compare_digest` to verify pre-shared API keys (`X-API-KEY`), completely eliminating timing side-channel vulnerabilities.
3. **Correlation ID & Structured Logging Middleware**: Extracts or mints `X-Correlation-ID`, injects it into response headers, and emits structured single-line JSON log entries.
4. **RFC 7807 Problem Details Exception Handlers**: Overrides default validation errors and unhandled exceptions to return standard `application/problem+json` schemas.

```
Incoming Client Request
       │
       ▼
┌────────────────────────────────────────────────────────┐
│ CorrelationIdMiddleware                                │
│  ├── Reads or mints X-Correlation-ID                  │
│  └── Attaches to response headers                      │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Security Dependency: Depends(verify_api_key)           │
│  └── Constant-Time check: secrets.compare_digest       │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Controller Route / Endpoint Action                     │
│  └── Validates Pydantic v2 Models                      │
└──────────────────────────┬─────────────────────────────┘
                           ▼
    RFC 7807 Exception Handlers (If errors thrown)
```

---

## 2. Hands-On Lab: Scaffolding the Production FastAPI Service

We will build an executable Python 3.12 FastAPI microservice in `main.py`.

### Step 1: Install Dependencies
```bash
mkdir day34_fastapi_core
cd day34_fastapi_core
pip install fastapi==0.110.0 uvicorn==0.28.0 pydantic==2.6.4 httpx==0.27.0
```

### Step 2: Implement `main.py`
Create `main.py`:

```python
from contextlib import asynccontextmanager
import json
import logging
import secrets
import time
from typing import Any, AsyncGenerator, Dict, List, Optional
import uuid
from fastapi import Depends, FastAPI, Header, HTTPException, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, ConfigDict, Field
import uvicorn

# ===================================================================
# 1. Structured JSON Logging Configuration
# ===================================================================
logger = logging.getLogger("enterprise_api")
logger.setLevel(logging.INFO)
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("%(message)s"))
logger.handlers = [handler]


def log_structured(level: str, message: str, **kwargs: Any) -> None:
    event = {
        "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        "level": level,
        "message": message,
        **kwargs,
    }
    logger.info(json.dumps(event))


# ===================================================================
# 2. Pydantic Domain Models
# ===================================================================
class CloudEvaluationRequest(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    subscription_id: str = Field(
        pattern=r"^sub-[a-z0-9\-]{8,32}$",
        description="Azure subscription identifier",
    )
    max_threshold_usd: float = Field(
        default=100.0,
        ge=0.0,
        description="Maximum tolerated monthly waste budget",
    )


class CloudEvaluationResponse(BaseModel):
    subscription_id: str
    status: str
    evaluated_at_utc: str
    total_anomalies_flagged: int


# ===================================================================
# 3. Application Lifespan (Resource Management)
# ===================================================================
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    log_structured(
        "INFO",
        "FastAPI Service starting up. Initializing connection-pooled HTTP client...",
    )
    # Store shared client on app.state
    import httpx

    app.state.http_client = httpx.AsyncClient(timeout=10.0)

    yield

    log_structured(
        "INFO", "FastAPI Service shutting down. Draining connection pool..."
    )
    await app.state.http_client.aclose()


app = FastAPI(
    title="Cloud Governance AI Assistant API",
    version="1.0.0",
    lifespan=lifespan,
    default_response_class=JSONResponse,
)

EXPECTED_API_KEY = "SEC-FASTAPI-ENTERPRISE-TOKEN-8899"


# ===================================================================
# 4. Security Dependencies (Constant-Time Verification)
# ===================================================================
async def verify_api_key(
    x_api_key: Optional[str] = Header(default=None),
) -> str:
    if not x_api_key:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Mandatory authentication header 'X-API-KEY' is missing.",
        )

    # CONSTANT-TIME VERIFICATION: Prevent Timing Side-Channel Attacks!
    is_valid = secrets.compare_digest(x_api_key, EXPECTED_API_KEY)
    if not is_valid:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="The provided API Key is invalid or deactivated.",
        )

    return x_api_key


# ===================================================================
# 5. Middleware: Correlation ID & Latency Logging
# ===================================================================
@app.middleware("http")
async def correlation_and_logging_middleware(request: Request, call_next):
    # Extract or mint correlation ID
    correlation_id = request.headers.get("X-Correlation-ID") or uuid.uuid4().hex
    request.state.correlation_id = correlation_id

    start_time = time.perf_counter()
    response = await call_next(request)
    duration_ms = (time.perf_counter() - start_time) * 1000

    # Attach correlation header to response
    response.headers["X-Correlation-ID"] = correlation_id

    log_structured(
        "INFO",
        "HTTP Request Handled",
        http_method=request.method,
        path=request.url.path,
        status_code=response.status_code,
        duration_ms=round(duration_ms, 2),
        correlation_id=correlation_id,
        client_ip=request.client.host if request.client else "unknown",
    )
    return response


# ===================================================================
# 6. Global RFC 7807 Problem Details Handlers
# ===================================================================
@app.exception_handler(HTTPException)
async def custom_http_exception_handler(
    request: Request, exc: HTTPException
) -> JSONResponse:
    correlation_id = getattr(request.state, "correlation_id", "unknown")
    problem = {
        "type": f"https://cloudplatform.enterprise/errors/{exc.status_code}",
        "title": "HTTP Error",
        "status": exc.status_code,
        "detail": exc.detail,
        "instance": request.url.path,
        "correlationId": correlation_id,
    }
    return JSONResponse(
        status_code=exc.status_code,
        content=problem,
        media_type="application/problem+json",
    )


@app.exception_handler(RequestValidationError)
async def validation_exception_handler(
    request: Request, exc: RequestValidationError
) -> JSONResponse:
    correlation_id = getattr(request.state, "correlation_id", "unknown")
    problem = {
        "type": "https://cloudplatform.enterprise/errors/validation-error",
        "title": "Validation Error",
        "status": status.HTTP_422_UNPROCESSABLE_ENTITY,
        "detail": "The request body failed strict Pydantic v2 schema constraints.",
        "instance": request.url.path,
        "correlationId": correlation_id,
        "errors": exc.errors(),
    }
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content=problem,
        media_type="application/problem+json",
    )


# ===================================================================
# 7. Protected Business Endpoints
# ===================================================================
@app.get("/api/v1/health")
async def health_check() -> Dict[str, str]:
    return {"status": "Healthy", "service": "FastAPI Governance Core"}


@app.post(
    "/api/v1/governance/evaluate",
    response_model=CloudEvaluationResponse,
    dependencies=[Depends(verify_api_key)],
)
async def evaluate_subscription(
    payload: CloudEvaluationRequest,
) -> CloudEvaluationResponse:
    log_structured(
        "INFO",
        "Evaluating subscription compliance",
        subscription_id=payload.subscription_id,
        threshold_usd=payload.max_threshold_usd,
    )

    return CloudEvaluationResponse(
        subscription_id=payload.subscription_id,
        status="Compliant",
        evaluated_at_utc=time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        total_anomalies_flagged=0,
    )


if __name__ == "__main__":
    uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=False)
```

### Step 3: Run the Service
```bash
python main.py
```

### Step 4: Test with `curl`
In a separate terminal, test the endpoints:

#### Test 1: Call without API Key (Expect HTTP 401 Problem Details)
```bash
curl -i -X POST "http://127.0.0.1:8000/api/v1/governance/evaluate" \
  -H "Content-Type: application/json" \
  -d '{"subscription_id":"sub-prod-eastus-01"}'
```

**Expected Response**:
```text
HTTP/1.1 401 Unauthorized
content-type: application/problem+json
x-correlation-id: c94b7e882f124c6084a862d9620cb22f

{"type":"https://cloudplatform.enterprise/errors/401","title":"HTTP Error","status":401,"detail":"Mandatory authentication header 'X-API-KEY' is missing.","instance":"/api/v1/governance/evaluate","correlationId":"c94b7e882f124c6084a862d9620cb22f"}
```

#### Test 2: Call with VALID API Key (Expect HTTP 200)
```bash
curl -i -X POST "http://127.0.0.1:8000/api/v1/governance/evaluate" \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: SEC-FASTAPI-ENTERPRISE-TOKEN-8899" \
  -H "X-Correlation-ID: custom-client-trace-1234" \
  -d '{"subscription_id":"sub-prod-eastus-01","max_threshold_usd":150.0}'
```

**Expected Response**:
```text
HTTP/1.1 200 OK
content-type: application/json
x-correlation-id: custom-client-trace-1234

{"subscription_id":"sub-prod-eastus-01","status":"Compliant","evaluated_at_utc":"2026-11-26T07:50:00Z","total_anomalies_flagged":0}
```

**Server stdout Log Line**:
```json
{"timestamp": "2026-11-26T07:50:00Z", "level": "INFO", "message": "HTTP Request Handled", "http_method": "POST", "path": "/api/v1/governance/evaluate", "status_code": 200, "duration_ms": 1.25, "correlation_id": "custom-client-trace-1234", "client_ip": "127.0.0.1"}
```

---

## 3. Verification Checklist
- [ ] Implement constant-time authentication using `secrets.compare_digest`.
- [ ] Configure Starlette Lifespan to initialize and drain connection-pooled resources on `app.state`.
- [ ] Format error responses into RFC 7807 `application/problem+json` specifications.
- [ ] Emit single-line structured JSON logs enriched with correlation IDs.

---

[Index](index.md) | [Previous](day-33.md) | [Next](day-35.md)
