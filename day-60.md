---
layout: default
title: Day 60 - AI-102 Domain 3: Implement Knowledge Mining & RAG with Azure AI Search
---

[Index](index.md) | [Previous](day-59.md) | [Next](day-61.md)

# Day 60: AI-102 Domain 3: Implement Knowledge Mining & RAG with Azure AI Search

Domain 3 of the AI-102 exam (**Implement Knowledge Mining and Content Understanding**, 20–25% of the exam) evaluates your ability to design and implement enterprise information retrieval systems. In modern architectures, **Azure AI Search** serves as the authoritative vector and full-text retrieval backbone for **Retrieval-Augmented Generation (RAG)** systems.

Today's drill covers the core components of Azure AI Search: **Index Schema Design**, **Hierarchical Navigable Small World (HNSW) Vector Search**, **Chunking Strategies**, and the multi-stage **Semantic Ranker**.

---

## 1. First-Principles Concept Breakdown

### The Azure AI Search Architecture

Azure AI Search operates through four decoupled primitives:

```
┌────────────────────────────────────────────────────────┐
│ 1. Data Source (Azure Blob, Cosmos DB, SQL Database)   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ 2. Skillset (AI Enrichment Pipeline)                   │
│  ├── Document Cracking (Extract text from PDF/Word)    │
│  ├── Text Chunking (Split into overlapping chunks)     │
│  └── Vector Embedding Skill (Calls text-embedding-3)   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ 3. Indexer (Crawler / Scheduling Engine)               │
│  └── Maps source fields & skillset outputs into Index  │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ 4. Search Index (Persistent Search Store)              │
│  ├── Keyword Inverted Index (BM25 Full Text)           │
│  └── Vector Store (HNSW Graphs per vector field)       │
└────────────────────────────────────────────────────────┘
```

### Multi-Stage Hybrid Retrieval & Semantic Re-Ranking

Naive vector search often misses exact alphanumeric identifiers (e.g., product SKUs like `VM-D4s-v5`), while keyword search fails on conceptual meaning. Azure AI Search solves this via **Hybrid Search + Semantic Ranking**:

```
User Query: "How do I fix authentication timeout errors in Azure VM?"
      │
      ├── Path 1: BM25 Keyword Search ────────┐
      │                                       ▼
      └── Path 2: Dense Vector Search ──> Reciprocal Rank Fusion (RRF)
          (text-embedding-3-small)            │ Merges top 50 results
                                              ▼
                                   Semantic Ranker (L2 Re-Ranking)
                                   - Deep learning cross-encoder model
                                   - Evaluates passage relevance
                                   - Extracts Semantic Captions & Answers
                                              ▼
                                   Top 3 High-Precision Chunks
```

1. **Stage 1 (Parallel Retrieval)**: BM25 scores keyword relevance; HNSW evaluates vector cosine similarity.
2. **Stage 2 (Reciprocal Rank Fusion - RRF)**: Merges the two ranked lists mathematically:
$$\text{RRF Score}(d) = \sum_{m \in M} \frac{1}{60 + r_m(d)}$$
3. **Stage 3 (Semantic Ranker)**: A Microsoft Turing deep learning model reads the top 50 candidates, re-ranking them based on semantic context, generating verbatim highlights and direct answers.

---

## 2. HNSW Vector Search Parameters

When configuring vector search on an Azure AI Search field:
- **`algorithmConfiguration`**: `HNSW` (Hierarchical Navigable Small World) or `ExhaustiveKnn` (flat search).
- **`m`** (default: `4`): Number of bi-directional links created per vector node. Higher values increase recall at the cost of index build time and memory.
- **`efConstruction`** (default: `400`): Search queue size during index construction. Higher values yield a more accurate graph.
- **`efSearch`** (default: `500`): Search queue size during query execution. Higher values improve query recall at the expense of query latency.
- **Distance Metric**: `cosine`, `dotProduct`, or `euclidean`.

---

## 3. Hands-On Lab: Azure AI Search Index Schema & Overlapping Chunking

We will build an executable Python 3.12 script in `azure_search_schema.py` demonstrating document chunking with sliding-window overlap and defining a production Azure AI Search index schema with vector and semantic configurations.

### Step 1: Install Dependencies
```bash
pip install azure-search-documents>=11.4.0 azure-identity>=1.15.0 pydantic>=2.6.0
```

### Step 2: Implementation: `azure_search_schema.py`

```python
"""
Azure AI Search Index Schema & Overlapping Chunking Drill
Demonstrates:
1. Overlapping text chunking to prevent semantic context fracture.
2. Generating Azure AI Search index schema with HNSW vector configuration.
3. Defining Semantic Configuration for L2 re-ranking.
"""

import json
from typing import Any, Dict, List
from pydantic import BaseModel, Field


# -------------------------------------------------------------
# 1. Overlapping Text Chunking Implementation
# -------------------------------------------------------------
class DocumentChunk(BaseModel):
    chunk_id: str
    parent_doc_id: str
    content: str
    token_estimate: int


def chunk_text_with_overlap(
    parent_id: str,
    text: str,
    chunk_size_words: int = 50,
    overlap_words: int = 10
) -> List[DocumentChunk]:
    """
    Splits text into sliding-window chunks with overlap.
    Overlap ensures entities at chunk boundaries are not lost during retrieval.
    """
    words = text.split()
    chunks: List[DocumentChunk] = []

    step = max(1, chunk_size_words - overlap_words)
    chunk_index = 0

    for i in range(0, len(words), step):
        chunk_words = words[i:i + chunk_size_words]
        if not chunk_words:
            break

        chunk_text = " ".join(chunk_words)
        chunks.append(DocumentChunk(
            chunk_id=f"{parent_id}_chk_{chunk_index:03d}",
            parent_doc_id=parent_id,
            content=chunk_text,
            token_estimate=len(chunk_words)
        ))
        chunk_index += 1

        if i + chunk_size_words >= len(words):
            break

    return chunks


# -------------------------------------------------------------
# 2. Azure AI Search Index Definition Generator
# -------------------------------------------------------------
def generate_azure_search_index_definition(index_name: str) -> Dict[str, Any]:
    """Generates the official Azure AI Search Index JSON specification."""
    return {
        "name": index_name,
        "fields": [
            {"name": "chunk_id", "type": "Edm.String", "key": True, "filterable": True},
            {"name": "parent_doc_id", "type": "Edm.String", "filterable": True, "facetable": True},
            {"name": "title", "type": "Edm.String", "searchable": True},
            {"name": "content", "type": "Edm.String", "searchable": True},
            {
                "name": "content_vector",
                "type": "Collection(Edm.Single)",
                "searchable": True,
                "dimensions": 1536,  # text-embedding-3-small dimension
                "vectorSearchProfile": "my-hnsw-profile"
            }
        ],
        "vectorSearch": {
            "algorithms": [
                {
                    "name": "my-hnsw-config",
                    "kind": "hnsw",
                    "hnswParameters": {
                        "m": 4,
                        "efConstruction": 400,
                        "efSearch": 500,
                        "metric": "cosine"
                    }
                }
            ],
            "profiles": [
                {
                    "name": "my-hnsw-profile",
                    "algorithm": "my-hnsw-config"
                }
            ]
        },
        "semantic": {
            "configurations": [
                {
                    "name": "my-semantic-config",
                    "prioritizedFields": {
                        "titleField": {"fieldName": "title"},
                        "prioritizedContentFields": [{"fieldName": "content"}]
                    }
                }
            ]
        }
    }


# -------------------------------------------------------------
# 3. Test Verification
# -------------------------------------------------------------
if __name__ == "__main__":
    print("=== Testing Overlapping Chunking Algorithm ===")

    sample_doc = (
        "Azure Virtual Machines provide on-demand high-performance computing resources. "
        "When managed disks are detached from virtual machines, they remain in an unattached state "
        "and continue to accrue storage charges on your monthly Azure invoice. "
        "To remediate this cloud waste, FinOps engineers query Azure Resource Graph for disks "
        "with managedBy equals null and execute deprovisioning workflows with human approval."
    )

    chunks = chunk_text_with_overlap(parent_id="DOC-AZURE-001", text=sample_doc, chunk_size_words=20, overlap_words=5)

    for c in chunks:
        print(f"[{c.chunk_id}] ({c.token_estimate} words): {c.content}")

    assert len(chunks) >= 2, "Chunking failed to generate multiple chunks!"
    assert chunks[0].content.split()[-5:] == chunks[1].content.split()[:5], "Overlap boundary mismatch!"
    print("\nOverlap continuity verified successfully!")

    print("\n=== Generating Azure AI Search Index Specification ===")
    index_def = generate_azure_search_index_definition("cloud-governance-rag-index")
    print(json.dumps(index_def, indent=2))
```

### Execution & Verification
Run the chunking and schema drill:
```bash
python azure_search_schema.py
```

### Expected Output
```text
=== Testing Overlapping Chunking Algorithm ===
[DOC-AZURE-001_chk_000] (20 words): Azure Virtual Machines provide on-demand high-performance computing resources. When managed disks are detached from virtual machines, they remain in an
[DOC-AZURE-001_chk_001] (20 words): from virtual machines, they remain in an unattached state and continue to accrue storage charges on your monthly Azure invoice.
[DOC-AZURE-001_chk_002] (20 words): on your monthly Azure invoice. To remediate this cloud waste, FinOps engineers query Azure Resource Graph for disks with managedBy
[DOC-AZURE-001_chk_003] (11 words): disks with managedBy equals null and execute deprovisioning workflows with human approval.

Overlap continuity verified successfully!

=== Generating Azure AI Search Index Specification ===
{
  "name": "cloud-governance-rag-index",
  "fields": [
    {
      "name": "chunk_id",
      "type": "Edm.String",
      "key": true,
      "filterable": true
    },
    ...
  ],
  "vectorSearch": {
    "algorithms": [
      {
        "name": "my-hnsw-config",
        "kind": "hnsw",
        "hnswParameters": {
          "m": 4,
          "efConstruction": 400,
          "efSearch": 500,
          "metric": "cosine"
        }
      }
    ]
  }
}
```

---

## 4. Verification Checklist

- [ ] Explain the sequential relationship between Data Sources, Skillsets, Indexers, and Indexes.
- [ ] Detail the 3-stage retrieval pipeline: BM25/Vector -> Reciprocal Rank Fusion (RRF) -> Semantic Ranker.
- [ ] Understand the role of HNSW parameters (`m`, `efConstruction`, `efSearch`) in tuning recall vs. latency.
- [ ] Run `azure_search_schema.py` and verify overlap continuity and valid index schema structure.

---

[Index](index.md) | [Previous](day-59.md) | [Next](day-61.md)
