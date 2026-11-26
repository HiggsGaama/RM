---
layout: default
title: Day 78 - Live Coding Drill: High-Frequency Data Structures in C# & Python
---

[Index](index.md) | [Previous](day-77.md) | [Next](day-79.md)

# Day 78: Live Coding Drill: High-Frequency Data Structures in C# & Python

Even for Principal and Lead Cloud Architect roles, top-tier Hyderabad GCCs (Wells Fargo, JPMorgan, State Street) and technology consultancies (Deloitte USI) conduct a mandatory **Live Coding / Data Structures Round**. Unlike academic competitive programming, enterprise interviewers test your ability to write clean, idiomatic, and bug-free code under time pressure, articulate time/space complexity, and handle boundary conditions gracefully.

Today's drill implements three classic patterns frequently asked in senior cloud engineering screens: **Hash-Map State Caching (LRU)**, **Sliding-Window Subarrays**, and **Graph Topological Sort (Dependency Resolution)**, implemented in both **C# (.NET 8)** and **Python 3.12**.

---

## 1. Problem 1: LRU Cache Implementation (Hash-Map + Doubly Linked List)

### Problem Statement
Design a data structure that follows the constraints of a **Least Recently Used (LRU) Cache**.
- `get(key)`: Return value of key if exists, otherwise `-1`.
- `put(key, value)`: Update or insert key. When capacity is exceeded, evict the least recently used key.
- Time Complexity Requirement: $\mathcal{O}(1)$ for both operations.

### Python 3.12 Implementation
```python
class Node:
    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}
        # Sentinel dummy head and tail
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_front(self, node: Node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self._add_to_front(node)
        self.cache[key] = node

        if len(self.cache) > self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```

### C# (.NET 8) Implementation
```csharp
public class LRUCache
{
    private readonly int _capacity;
    private readonly Dictionary<int, LinkedListNode<(int Key, int Value)>> _map = new();
    private readonly LinkedList<(int Key, int Value)> _list = new();

    public LRUCache(int capacity) => _capacity = capacity;

    public int Get(int key)
    {
        if (!_map.TryGetValue(key, out var node)) return -1;
        _list.Remove(node);
        _list.AddFirst(node);
        return node.Value.Value;
    }

    public void Put(int key, int value)
    {
        if (_map.TryGetValue(key, out var existing))
        {
            _list.Remove(existing);
            _map.Remove(key);
        }
        else if (_map.Count >= _capacity)
        {
            var lru = _list.Last!;
            _map.Remove(lru.Value.Key);
            _list.RemoveLast();
        }

        var newNode = _list.AddFirst((key, value));
        _map[key] = newNode;
    }
}
```

---

## 2. Problem 2: Sliding-Window: Longest Substring Without Repeating Characters

### Problem Statement
Given a string `s`, find the length of the longest substring without repeating characters.
- Time Complexity: $\mathcal{O}(N)$
- Space Complexity: $\mathcal{O}(\min(N, M))$ where $M$ is alphabet size.

### Python 3.12 Implementation
```python
def length_of_longest_substring(s: str) -> int:
    char_index_map = {}
    max_len = 0
    left = 0

    for right, char in enumerate(s):
        if char in char_index_map and char_index_map[char] >= left:
            left = char_index_map[char] + 1
        char_index_map[char] = right
        max_len = max(max_len, right - left + 1)

    return max_len
```

### C# (.NET 8) Implementation
```csharp
public int LengthOfLongestSubstring(string s)
{
    var map = new Dictionary<char, int>();
    int maxLen = 0, left = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        if (map.TryGetValue(c, out int lastIndex) && lastIndex >= left)
        {
            left = lastIndex + 1;
        }
        map[c] = right;
        maxLen = Math.Max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

---

## 3. Problem 3: Graph Topological Sort (Task Dependency Resolution)

### Problem Statement
In microservices architecture, tasks have execution dependencies (e.g., Task $B$ depends on Task $A$). Given $N$ tasks and dependency pairs `[u, v]` (meaning task $u$ must be executed before $v$), determine a valid linear execution order or detect cyclic deadlocks (Kahn's Algorithm via BFS).
- Time Complexity: $\mathcal{O}(V + E)$
- Space Complexity: $\mathcal{O}(V + E)$

### Python 3.12 Implementation
```python
from collections import deque, defaultdict
from typing import List

def find_task_order(num_tasks: int, prerequisites: List[List[int]]) -> List[int]:
    adj = defaultdict(list)
    in_degree = [0] * num_tasks

    for u, v in prerequisites:
        adj[u].append(v)
        in_degree[v] += 1

    queue = deque([i for i in range(num_tasks) if in_degree[i] == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in adj[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == num_tasks else []  # Empty if cyclic deadlock
```

---

## 4. Verification Checklist

- [ ] Write and dry-run LRU Cache in both Python and C# in under 15 minutes.
- [ ] Explain sliding-window left-pointer jump logic when duplicate characters occur.
- [ ] Diagram Kahn's algorithm in-degree calculation for microservice dependency resolution.
- [ ] Understand edge cases: empty strings, capacity of 1, and cyclic graph deadlocks.

---

[Index](index.md) | [Previous](day-77.md) | [Next](day-79.md)
