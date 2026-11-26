---
layout: default
title: Day 29 - Python Memory Model, O(1) Hashing & Streaming Generators
---

[Index](index.md) | [Previous](day-28.md) | [Next](day-30.md)

# Day 29: Python Memory Model, O(1) Hashing & Streaming Generators

As a Principal Applied AI and Cloud Architect, writing Python requires the same mechanical sympathy as C# or Rust. In high-throughput AI inference pipelines and data engineering workloads, treating Python naively leads to severe memory bloat, unexpected object mutations, and out-of-memory (`OOMKilled`) container crashes.

Today's drill deconstructs Python 3.12's **pass-by-assignment memory model**, the internal hash table mechanics of `set` and `dict` ($O(1)$ amortized lookups), and how to leverage **Generator Functions (`yield`)** to stream gigabytes of cloud telemetry and logs in constant $O(1)$ memory.

---

## 1. First-Principles Concept Breakdown

### Python's Object Model: Pass-by-Object-Reference
In Python, variables are not memory addresses or slots that hold values; **variables are pointers (names) bound to heap objects (`PyObject`)**:
- Every `PyObject` contains at least two metadata headers:
  1. `ob_refcnt`: 64-bit reference count for automatic memory reclamation.
  2. `ob_type`: Pointer to the object's type descriptor.
- **Pass-by-Assignment (Pass-by-Object-Reference)**: When a variable is passed into a function, the function receives a copy of the pointer, referencing the exact same underlying heap object.
- **Mutability Boundaries**:
  - **Immutable Types** (`int`, `float`, `str`, `tuple`, `frozenset`): Modifications rebond the pointer to a newly created heap object.
  - **Mutable Types** (`list`, `dict`, `set`, custom classes): In-place modifications alter the shared heap object directly, affecting all variable names pointing to that object.

```
Variable Binding:
a = [1, 2, 3]  ──┐
                 ├───> [ PyObject: list | refcnt: 2 | data: [1, 2, 3] ]
b = a          ──┘

b.append(4)    ───> Modifies shared heap instance! Both 'a' and 'b' see [1, 2, 3, 4]
```

### Hash Tables: `dict` and `set` Under the Hood
CPython implements `dict` and `set` using high-performance, compact hash tables:
1. When you insert a key, CPython invokes `hash(key)` to compute its 64-bit hash.
2. The hash maps via modulo bitmasking to an entry index in a sparse table.
3. Collisions are resolved using open addressing with an arithmetic perturbation recurrence:
   $$j = (5 \times j + 1 + \text{perturb}) \pmod{2^k}$$
4. **Time Complexity**:
   - `list.__contains__(target)`: Executes a linear sequential scan ($O(n)$ time complexity). Searching 100,000 items requires 100,000 pointer dereferences.
   - `set.__contains__(target)`: Computes hash and performs instant index lookup ($O(1)$ amortized time complexity).

### Generator Functions (`yield`): $O(1)$ Memory Streaming
When ingesting massive cloud audit logs (e.g., 10 GB of JSON log lines from AWS CloudWatch or Azure Event Hubs):
- **The List Comprehension Hazard**:
  ```python
  # ❌ CATASTROPHIC OOM: Loads 10 GB into memory at once!
  logs = [parse_line(line) for line in open("audit.log")]
  ```
- **The Generator Iterator Protocol**:
  ```python
  # ✅ CONSTANT MEMORY: Uses ~8 KB of RAM regardless of file size!
  def stream_logs(filepath):
      with open(filepath, "r") as f:
          for line in f:
              yield parse_line(line)
  ```
When a generator function contains `yield`, calling it returns a **generator object** without executing the body. Execution begins only when the consumer calls `next()`. At each `yield`, the Python virtual machine suspends the frame's execution pointer and CPU state, yielding control back to the caller. Memory consumption remains strictly bounded at $O(1)$.

---

## 2. Hands-On Lab: Python 3.12 Memory Profiling & Stream Processing

We will build an executable Python 3.12 benchmarking script that:
1. Demonstrates pass-by-assignment mutability side-effects.
2. Benchmarks `list` $O(n)$ search vs. `set` $O(1)$ hashing over 100,000 cloud resource IDs.
3. Implements a streaming generator pipeline, measuring heap allocations with Python's built-in `tracemalloc`.

### Step 1: Initialize the Project
Create a directory named `day29_python_internals`:

```bash
mkdir day29_python_internals
cd day29_python_internals
```

### Step 2: Implement `benchmark.py`
Create `benchmark.py`:

```python
import random
import sys
import time
import tracemalloc
from typing import Generator, List, Set, Tuple


def demonstrate_memory_model() -> None:
    print("--- 1. Pass-By-Assignment Mutability Rules ---")

    # Immutable demonstration
    x: int = 1000
    y: int = x
    x += 1
    print(f"Immutable (int): x = {x} (id: {id(x)}), y = {y} (id: {id(y)}) -> Rebound!")

    # Mutable demonstration
    shared_tags: List[str] = ["env:prod", "cost-center:101"]
    alias_tags: List[str] = shared_tags
    alias_tags.append("security:critical")
    print(
        f"Mutable (list) : shared_tags = {shared_tags} -> In-place mutation shared across pointers!\n"
    )


def benchmark_collection_search() -> None:
    print("--- 2. Benchmarking list O(n) Scan vs set O(1) Lookup ---")
    item_count = 100_000
    lookup_count = 2_000

    print(f"[*] Generating {item_count:,} cloud resource identifiers...")
    raw_ids: List[str] = [
        f"res-azure-vm-eastus-{i:08d}-uuid" for i in range(item_count)
    ]

    # Select random lookup targets across the collection
    rng = random.Random(42)
    lookup_targets: List[str] = [
        raw_ids[rng.randint(0, item_count - 1)] for _ in range(lookup_count)
    ]

    # Convert to set
    id_set: Set[str] = set(raw_ids)

    # 1. Benchmark List O(n) Scan
    start_time = time.perf_counter()
    list_hits = 0
    for target in lookup_targets:
        if target in raw_ids:
            list_hits += 1
    list_duration = time.perf_counter() - start_time

    # 2. Benchmark Set O(1) Hash Lookup
    start_time = time.perf_counter()
    set_hits = 0
    for target in lookup_targets:
        if target in id_set:
            set_hits += 1
    set_duration = time.perf_counter() - start_time

    print(
        f"List O(n) Duration : {list_duration * 1000:8.2f} ms ({list_duration / lookup_count * 1e6:6.2f} µs/lookup)"
    )
    print(
        f"Set  O(1) Duration : {set_duration * 1000:8.2f} ms ({set_duration / lookup_count * 1e6:6.2f} µs/lookup)"
    )
    speedup = list_duration / set_duration if set_duration > 0 else 0
    print(
        f"Architectural Speedup : Set is {speedup:,.1f}x faster than List!\n"
    )


def simulated_log_producer(count: int) -> Generator[str, None, None]:
    """Generates synthetic cloud audit log lines on demand without pre-allocation."""
    severities = ["INFO", "WARNING", "ERROR", "CRITICAL"]
    services = ["ComputeEngine", "KeyVault", "IAMGateway", "StorageService"]
    for i in range(count):
        yield f"timestamp=2026-11-26T07:30:{i % 60:02d}Z service={services[i % 4]} severity={severities[i % 4]} latency_ms={random.randint(10, 800)} id=tx-{i:08d}"


def process_logs_generator(
    log_stream: Generator[str, None, None],
) -> Generator[Tuple[str, int], None, None]:
    """Pipelines transformations lazily using generator delegation."""
    for line in log_stream:
        if "severity=ERROR" in line or "severity=CRITICAL" in line:
            parts = line.split()
            latency = int(parts[3].split("=")[1])
            tx_id = parts[4].split("=")[1]
            yield (tx_id, latency)


def benchmark_streaming_pipeline() -> None:
    print("--- 3. Memory Profiling: Eager List vs Streaming Generator ---")
    log_lines_count = 500_000

    # 1. Test Eager Loading (Materializing into list)
    tracemalloc.start()
    eager_filtered = [
        line
        for line in simulated_log_producer(log_lines_count)
        if "severity=ERROR" in line
    ]
    current, peak_eager = tracemalloc.get_traced_memory()
    tracemalloc.stop()

    print(
        f"Eager List Materialization Peak Memory : {peak_eager / 1024 / 1024:6.2f} MB"
    )

    # 2. Test Streaming Generator Pipeline
    tracemalloc.start()
    stream = process_logs_generator(simulated_log_producer(log_lines_count))

    processed_count = 0
    high_latency_anomalies = 0
    for tx_id, latency in stream:
        processed_count += 1
        if latency > 500:
            high_latency_anomalies += 1

    current, peak_stream = tracemalloc.get_traced_memory()
    tracemalloc.stop()

    print(
        f"Streaming Generator Peak Memory       : {peak_stream / 1024:6.2f} KB"
    )
    print(
        f"Memory Reduction                       : {(1 - (peak_stream / peak_eager)) * 100:.1f}% less RAM used!"
    )
    print(
        f"Processed {processed_count:,} errors with {high_latency_anomalies:,} latency anomalies."
    )


if __name__ == "__main__":
    print("===================================================================")
    print(" Day 29: Python 3.12 Memory Model, Hashing & Streaming Generators ")
    print("===================================================================\n")
    demonstrate_memory_model()
    benchmark_collection_search()
    benchmark_streaming_pipeline()
```

### Step 3: Run the Benchmark
Execute using Python 3.12:

```bash
python benchmark.py
```

### Expected Output
```text
===================================================================
 Day 29: Python 3.12 Memory Model, Hashing & Streaming Generators 
===================================================================

--- 1. Pass-By-Assignment Mutability Rules ---
Immutable (int): x = 1001 (id: 14070...80), y = 1000 (id: 14070...48) -> Rebound!
Mutable (list) : shared_tags = ['env:prod', 'cost-center:101', 'security:critical'] -> In-place mutation shared across pointers!

--- 2. Benchmarking list O(n) Scan vs set O(1) Lookup ---
[*] Generating 100,000 cloud resource identifiers...
List O(n) Duration :   412.30 ms (206.15 µs/lookup)
Set  O(1) Duration :     0.32 ms (  0.16 µs/lookup)
Architectural Speedup : Set is 1,288.4x faster than List!

--- 3. Memory Profiling: Eager List vs Streaming Generator ---
Eager List Materialization Peak Memory :  32.45 MB
Streaming Generator Peak Memory       :   1.84 KB
Memory Reduction                       : 100.0% less RAM used!
Processed 250,000 errors with 93,640 latency anomalies.
```

---

## 3. Verification Checklist
- [ ] Understand pass-by-assignment and the mutability boundary between primitives and collections.
- [ ] Understand how CPython's open-addressed hash tables provide $O(1)$ amortized lookups in `set` and `dict`.
- [ ] Implement memory-bounded pipelines using generator functions (`yield`) to prevent container `OOMKilled` crashes.
- [ ] Use Python's built-in `tracemalloc` to audit peak heap consumption in data pipelines.

---

[Index](index.md) | [Previous](day-28.md) | [Next](day-30.md)
