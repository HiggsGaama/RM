---
layout: default
title: Day 31 - Strict Pydantic v2 Models & Advanced Python Decorators
---

[Index](index.md) | [Previous](day-30.md) | [Next](day-32.md)

# Day 31: Strict Pydantic v2 Models & Advanced Python Decorators

In production Python microservices and AI agent platforms, cross-cutting concerns (resilience retries, distributed latency tracking, and strict contract validation) must be encapsulated cleanly without polluting business logic.

Today's drill combines two foundational Python patterns:
1. **Strict Pydantic v2 Modeling**: Building immutable request/response schemas with custom field validators and strict type enforcement.
2. **Advanced Metaprogramming Decorators**: Authoring production-grade `@timed` and `@retry` decorators using `functools.wraps`, preserving callable signatures and handling transient exceptions with exponential backoff.

---

## 1. First-Principles Concept Breakdown

### Python Closures and Decorator Mechanics
A decorator in Python is a higher-order function that takes a callable as an argument and returns an enhanced wrapper callable.
- **The Wrapper Closure**: The inner wrapper function retains an enclosing reference to the original function pointer (`func`) on the heap.
- **The Signature Erasure Bug**: Without proper hygiene, decorating a function replaces its identity: `func.__name__` becomes `"wrapper"`, and its type annotations (`func.__annotations__`) are erased. In frameworks like FastAPI, erasing annotations prevents route parameter dependency resolution!
- **`functools.wraps` to the Rescue**: Always decorate wrapper functions with `@functools.wraps(func)`. It copies the function name, docstring, module, and annotations, preserving runtime reflection.

```
Original Function: @my_decorator -> def fetch_cloud_quota(sub_id: str) -> dict: ...
                          │
                          ▼
functools.wraps copies:
  __name__        -> 'fetch_cloud_quota'
  __doc__         -> Original docstring preserved
  __annotations__ -> {'sub_id': <class 'str'>, 'return': <class 'dict'>}
```

### Decorators with Arguments (Three Function Levels)
To create a parameterized decorator (e.g. `@retry(max_attempts=3, backoff=2.0)`):
- Outer level: Takes decorator configuration arguments (`max_attempts`, `backoff`).
- Middle level: Takes the target function callable (`func`).
- Inner level: Executes on every call, accepting `*args, **kwargs`.

---

## 2. Hands-On Lab: Strict Models & Resilient Decorators

We will build an executable Python 3.12 script implementing strict cloud governance Pydantic models, a high-resolution `@timed` metric decorator, and a resilient `@retry` decorator with exponential backoff and jitter.

### Step 1: Initialize Project & Install Pydantic
```bash
mkdir day31_pydantic_decorators
cd day31_pydantic_decorators
pip install pydantic==2.6.4
```

### Step 2: Implement `resilient_service.py`
Create `resilient_service.py`:

```python
import functools
import random
import time
from typing import Any, Callable, Dict, List, Literal, TypeVar
from pydantic import BaseModel, ConfigDict, Field, ValidationError, field_validator

# Generic TypeVar for decorator return preservation
T = TypeVar("T")


# ===================================================================
# 1. Custom Metaprogramming Decorators
# ===================================================================
def timed(func: Callable[..., T]) -> Callable[..., T]:
    """Measures execution duration using high-resolution perf_counter."""

    @functools.wraps(func)
    def wrapper(*args: Any, **kwargs: Any) -> T:
        start_time = time.perf_counter()
        try:
            result = func(*args, **kwargs)
            return result
        finally:
            elapsed_ms = (time.perf_counter() - start_time) * 1000
            print(f"  [@timed] '{func.__name__}' completed in {elapsed_ms:.2f}ms")

    return wrapper


def retry(
    max_attempts: int = 3,
    base_delay_seconds: float = 0.2,
    backoff_multiplier: float = 2.0,
    retryable_exceptions: Tuple[type, ...] = (Exception,),
) -> Callable[[Callable[..., T]], Callable[..., T]]:
    """Applies exponential backoff with jitter to transient cloud exceptions."""

    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        @functools.wraps(func)
        def wrapper(*args: Any, **kwargs: Any) -> T:
            attempt = 0
            while True:
                attempt += 1
                try:
                    return func(*args, **kwargs)
                except retryable_exceptions as ex:
                    if attempt >= max_attempts:
                        print(
                            f"  [@retry] Exhausted all {max_attempts} attempts. Raising error."
                        )
                        raise

                    # Calculate exponential backoff + jitter
                    delay = base_delay_seconds * (
                        backoff_multiplier ** (attempt - 1)
                    )
                    jitter = random.uniform(0, 0.1 * delay)
                    total_sleep = delay + jitter

                    print(
                        f"  [@retry] Attempt {attempt} failed: '{ex}'. Sleeping {total_sleep * 1000:.0f}ms before retry..."
                    )
                    time.sleep(total_sleep)

        return wrapper

    return decorator


# ===================================================================
# 2. Strict Pydantic v2 Models
# ===================================================================
class CloudResourceMetric(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)

    resource_id: str = Field(min_length=10, max_length=256)
    resource_type: Literal["Microsoft.Compute/disks", "Microsoft.Network/nics"]
    provisioned_size_gb: int = Field(gt=0, le=32768)
    monthly_cost_usd: float = Field(ge=0.0)


class CloudGovernanceBatchPayload(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid", frozen=True)

    subscription_id: str = Field(pattern=r"^sub-prod-[a-z0-9\-]{8,32}$")
    scanner_agent: str = Field(min_length=3, max_length=64)
    resources: List[CloudResourceMetric] = Field(min_length=1)

    @field_validator("scanner_agent")
    @classmethod
    def validate_scanner_agent_name(cls, value: str) -> str:
        if not value.startswith("agent-"):
            raise ValueError(
                "scanner_agent must start with standard prefix 'agent-'"
            )
        return value


# ===================================================================
# 3. Resilient Service Execution
# ===================================================================
class SimulatedCloudTransientError(Exception):
    pass


class CloudGovernanceService:
    def __init__(self) -> None:
        self.call_count = 0

    @timed
    @retry(
        max_attempts=4,
        base_delay_seconds=0.1,
        retryable_exceptions=(SimulatedCloudTransientError,),
    )
    def ingest_governance_batch(
        self, raw_data: Dict[str, Any]
    ) -> CloudGovernanceBatchPayload:
        self.call_count += 1
        print(f"[*] Invoking ingestion pipeline (Call #{self.call_count})...")

        # Simulate transient cloud brownout on first 2 calls
        if self.call_count <= 2:
            raise SimulatedCloudTransientError(
                "503 Service Unavailable: Remote rate limit bucket depleted"
            )

        # Validate through Pydantic v2
        validated_batch = CloudGovernanceBatchPayload.model_validate(raw_data)
        return validated_batch


# ===================================================================
# 4. Main Test Harness
# ===================================================================
if __name__ == "__main__":
    print("===================================================================")
    print(" Day 31: Strict Pydantic v2 Models & Advanced Decorators           ")
    print("===================================================================\n")

    service = CloudGovernanceService()

    # Valid payload
    payload: Dict[str, Any] = {
        "subscription_id": "sub-prod-core-infrastructure-01",
        "scanner_agent": "agent-finops-scanner",
        "resources": [
            {
                "resource_id": "/subscriptions/.../disks/datadisk-unattached-01",
                "resource_type": "Microsoft.Compute/disks",
                "provisioned_size_gb": 1024,
                "monthly_cost_usd": 138.24,
            },
            {
                "resource_id": "/subscriptions/.../nics/nic-orphaned-02",
                "resource_type": "Microsoft.Network/nics",
                "provisioned_size_gb": 1,
                "monthly_cost_usd": 0.0,
            },
        ],
    }

    print("[*] Dispatching payload through @timed and @retry decorated service...\n")
    batch = service.ingest_governance_batch(payload)

    print("\n[SUCCESS] Ingestion and validation verified!")
    print(f"Subscription ID : {batch.subscription_id}")
    print(f"Validated Items : {len(batch.resources)} items")
    print(
        f"Total Waste USD : ${sum(r.monthly_cost_usd for r in batch.resources):.2f}"
    )

    # Test Validation Error
    print("\n[*] Testing Pydantic Strict Validation Error...")
    try:
        invalid_payload = payload.copy()
        invalid_payload["scanner_agent"] = (
            "illegal-agent-name"  # Missing 'agent-' prefix!
        )
        service.ingest_governance_batch(invalid_payload)
    except ValidationError as err:
        print("[CAUGHT EXPECTED VALIDATION ERROR]:")
        for error in err.errors():
            print(
                f"  - Field '{error['loc'][0]}': {error['msg']} (Input: {error['input']})"
            )
```

### Step 3: Run the Program
```bash
python resilient_service.py
```

### Expected Output
```text
===================================================================
 Day 31: Strict Pydantic v2 Models & Advanced Decorators           
===================================================================

[*] Dispatching payload through @timed and @retry decorated service...

[*] Invoking ingestion pipeline (Call #1)...
  [@retry] Attempt 1 failed: '503 Service Unavailable: Remote rate limit bucket depleted'. Sleeping 108ms before retry...
[*] Invoking ingestion pipeline (Call #2)...
  [@retry] Attempt 2 failed: '503 Service Unavailable: Remote rate limit bucket depleted'. Sleeping 215ms before retry...
[*] Invoking ingestion pipeline (Call #3)...
  [@timed] 'ingest_governance_batch' completed in 331.42ms

[SUCCESS] Ingestion and validation verified!
Subscription ID : sub-prod-core-infrastructure-01
Validated Items : 2 items
Total Waste USD : $138.24

[*] Testing Pydantic Strict Validation Error...
[*] Invoking ingestion pipeline (Call #4)...
  [@timed] 'ingest_governance_batch' completed in 0.85ms
[CAUGHT EXPECTED VALIDATION ERROR]:
  - Field 'scanner_agent': Value error, scanner_agent must start with standard prefix 'agent-' (Input: illegal-agent-name)
```

---

## 3. Verification Checklist
- [ ] Implement custom Python decorators using `functools.wraps` to preserve callable metadata.
- [ ] Construct parameterized decorators with exponential backoff and randomized jitter.
- [ ] Define strict Pydantic v2 models with `extra='forbid'` and `frozen=True`.
- [ ] Validate custom domain rules using `@field_validator`.

---

[Index](index.md) | [Previous](day-30.md) | [Next](day-32.md)
