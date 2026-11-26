---
layout: default
title: Day 33 - ASP.NET Core DI vs. FastAPI Depends & Lifespans (Light Day)
---

[Index](index.md) | [Previous](day-32.md) | [Next](day-34.md)

# Day 33: ASP.NET Core DI vs. FastAPI Depends & Lifespans (Light Day)

Today is a **Light Architecture Day**. Fridays are dedicated to system design trade-offs, polyglot architectural comparisons, dependency injection philosophy, and active-recall interview preparation.

As a Principal Cloud & Applied AI Architect, you must seamlessly navigate both the C#/.NET enterprise ecosystem and the modern Python/FastAPI AI stack. While both frameworks provide powerful Inversion of Control (IoC), their underlying mechanics, lifecycle management, and ergonomics reflect fundamentally different architectural philosophies. Today we contrast **ASP.NET Core DI** with **FastAPI `Depends()`** and modern **Lifespan Context Managers**.

---

## 1. First-Principles Concept Breakdown

### The Philosophical Divergence
- **ASP.NET Core (`Microsoft.Extensions.DependencyInjection`)**:
  - **Philosophy**: Compile-time type safety, centralized container composition, explicit interface contracts.
  - **Injection Style**: Class-based constructor injection. Classes declare their dependencies in their constructors, and the compiled `IServiceProvider` resolves the entire object graph recursively.
- **FastAPI (`Depends()`)**:
  - **Philosophy**: Pythonic functional composition, decentralized route-level declaration, dynamic runtime inspection (`inspect.signature`).
  - **Injection Style**: Parameter-level injection on route functions. Dependencies are standard Python callables (functions or classes) composed into a Directed Acyclic Graph (DAG) per request.

```
ASP.NET Core (Constructor Injection):
Controller Constructor ──> Injects IService ──> Injects IRepository ──> Injects DbContext
[Container builds compiled graph at startup]

FastAPI (Hierarchical Route Dependencies):
@app.get("/items")
def get_items(db = Depends(get_db), user = Depends(get_current_user))
                  │                                │
                  └──> get_db                      └──> get_current_user
                           │                                   │
                           └──> Depends(get_settings)          └──> Depends(get_db)
[FastAPI builds and resolves DAG per request, deduplicating shared nodes]
```

---

## 2. Service Lifetime Mapping: .NET vs. FastAPI

Understanding how service lifetimes translate between the two ecosystems is critical for preventing resource leaks and concurrency bugs:

| Concept / Lifetime | ASP.NET Core (.NET 8) | FastAPI (Python 3.12) |
| :--- | :--- | :--- |
| **Registration Mechanism** | Centralized in `Program.cs` (`services.Add...`) | Inline via `Depends(callable)` on endpoints |
| **Transient Lifetime** | `services.AddTransient<TInterface, TImpl>()` | `Depends(callable, use_cache=False)` (re-evaluated on every occurrence in DAG) |
| **Scoped Lifetime (Per-Request)** | `services.AddScoped<TInterface, TImpl>()` | `Depends(callable)` (default `use_cache=True` evaluates once per request) |
| **Per-Request Teardown** | Automatic `Dispose()` / `DisposeAsync()` when HTTP scope closes | Generator dependency with `yield`: code after `yield` executes on request completion |
| **Singleton Lifetime (App)** | `services.AddSingleton<TInterface, TImpl>()` | Managed via `@asynccontextmanager` **Lifespan** handler on `FastAPI(lifespan=...)` |
| **Overriding for Tests** | `builder.ConfigureTestServices(services => ...)` | `app.dependency_overrides[original_callable] = test_stub` |

---

## 3. Lifespan Context Managers in Modern FastAPI

In legacy FastAPI, startup and shutdown logic used `@app.on_event("startup")` and `@app.on_event("shutdown")`.
In modern FastAPI, this pattern is deprecated in favor of **Starlette Lifespan Context Managers** using `@asynccontextmanager`:

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
import httpx


@asynccontextmanager
async def lifespan(app: FastAPI):
    # STARTUP: Executed before the server starts receiving requests
    print("[*] Starting up: Initializing connection-pooled HTTP client...")
    app.state.http_client = httpx.AsyncClient(timeout=10.0)

    yield  # Application runs and handles traffic here!

    # SHUTDOWN: Executed when the server shuts down (SIGTERM / SIGINT)
    print("[*] Shutting down: Draining and closing HTTP client connections...")
    await app.state.http_client.aclose()


app = FastAPI(lifespan=lifespan)
```

#### Why Lifespans are Superior:
1. **Single Enclosure**: Setup and teardown code live in the exact same scope, allowing clean `try...finally` resource management.
2. **State Sharing**: Resources attached to `app.state` (like ML models loaded into GPU memory, Redis connection pools, or `httpx.AsyncClient`) are guaranteed initialized before the first request hits and properly drained during graceful Kubernetes pod termination.

---

## 4. Official Documentation Targets
1. [FastAPI Dependency Injection Guide](https://fastapi.tiangolo.com/tutorial/dependencies/)
2. [FastAPI Lifespan Events Documentation](https://fastapi.tiangolo.com/advanced/events/)
3. [PEP 343: The 'with' Statement & Context Managers](https://peps.python.org/pep-0343/)

---

## 5. Active-Recall Interview Flashcards

### Card 1: How does FastAPI's `Depends()` manage per-request resource cleanup (analogous to .NET's `IDisposable` in Scoped services)?
> **Answer**: FastAPI uses Python generator functions containing `yield`. Code executed before the `yield` statement performs acquisition (e.g. opening a database connection), the `yield` statement provides the resource to the route, and code after the `yield` executes automatically when the HTTP response completes, ensuring guaranteed teardown (e.g. closing the connection).

### Card 2: What is the purpose of `use_cache=True` (default) in FastAPI's `Depends()`?
> **Answer**: It ensures that if multiple sub-dependencies in a single request depend on the exact same callable (e.g. `get_db`), FastAPI executes the callable only once, caches the result, and shares the same instance across all consumers within that request's dependency graph. Setting `use_cache=False` forces re-execution every time.

### Card 3: Why were `@app.on_event('startup')` and `@app.on_event('shutdown')` deprecated in favor of Lifespans?
> **Answer**: `on_event` handlers were separated into distinct functions, making it impossible to share local variables, context managers, or clean `try...finally` blocks between initialization and cleanup. The modern `@asynccontextmanager` Lifespan pattern encapsulates startup and shutdown in a single unified generator scope, guaranteeing deterministic teardown during graceful termination.

### Card 4: How does dependency overriding in FastAPI compare to `WebApplicationFactory` in ASP.NET Core?
> **Answer**: In ASP.NET Core, tests override DI registrations using `builder.ConfigureTestServices(services => services.AddScoped<IService, MockService>())`. In FastAPI, tests mutate the `app.dependency_overrides` dictionary: `app.dependency_overrides[get_db] = get_test_db`. Resetting the dictionary clears the overrides after test execution.

### Card 5: Where should shared singleton resources (like an `httpx.AsyncClient` or a loaded PyTorch model) be stored in a FastAPI application?
> **Answer**: Inside the Lifespan context manager, attached directly to `app.state` (e.g. `app.state.http_client = httpx.AsyncClient()`). This guarantees the resource is instantiated once during application startup, shared across all async requests without re-allocation, and cleanly closed during container shutdown.

---

## 6. Verification Checklist
- [ ] Understand the architectural mapping between .NET IoC lifetimes and FastAPI `Depends()` / Lifespans.
- [ ] Implement per-request resource teardown using generator functions with `yield`.
- [ ] Manage application-level singleton lifecycles using `@asynccontextmanager` Lifespan handlers.
- [ ] Answer all 5 active-recall flashcards from memory.

---

[Index](index.md) | [Previous](day-32.md) | [Next](day-34.md)
