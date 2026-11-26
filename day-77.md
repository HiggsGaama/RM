---
layout: default
title: Day 77 - Deep-Dive Technical Q&A Bank: Azure Managed Identity, Graph & AI Security
---

[Index](index.md) | [Previous](day-76.md) | [Next](day-78.md)

# Day 77: Deep-Dive Technical Q&A Bank: Azure Managed Identity, Graph & AI Security

The final technical round for Principal Cloud Platform & Applied AI roles at top Hyderabad GCCs tests the intersection of **Azure Infrastructure Security**, **Microsoft Graph API resilience**, and **Enterprise Generative AI Guardrails**.

Here is your master technical Q&A bank with production-grade, authoritative answers.

---

## 1. Deep-Dive Technical Q&A Bank

### Q1: What is the architectural difference between System-Assigned and User-Assigned Managed Identities under the hood?
**Answer**: 
- **System-Assigned Managed Identity**: Tied directly to the lifecycle of an individual Azure resource (e.g. a VM or Container App). Azure automatically provisions a Service Principal in Entra ID. When the Azure resource is deleted, Azure automatically purges the Service Principal. Ideal for 1:1 resource bindings.
- **User-Assigned Managed Identity**: An independent standalone Azure resource created with its own lifecycle. It can be shared across multiple Azure resources (e.g., 5 microservice containers in a cluster sharing identical storage read access). Deleting the container does not delete the identity.
- **Under the Hood**: Both communicate with the local **Azure Instance Metadata Service (IMDS)** at link-local IP `http://169.254.169.254/metadata/identity/oauth2/token` to acquire OAuth2 bearer tokens without managing or rotating client secrets.

---

### Q2: Detail the resolution sequence executed by `DefaultAzureCredential` in `Azure.Identity`.
**Answer**: 
`DefaultAzureCredential` executes an ordered probe chain, falling back to the next credential mechanism if the current one is unconfigured:
1. **Environment Variables**: `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID` (Used in CI/CD).
2. **Workload Identity**: Injects Kubernetes service account federated tokens.
3. **Managed Identity**: Queries the local IMDS endpoint in Azure environments (production runtime).
4. **Developer Tool Credentials**: Azure CLI (`az login`), Visual Studio, VS Code, Azure Developer CLI (local development runtime).

---

### Q3: How do you handle pagination and rate limiting in Microsoft Graph SDK v5 without memory overflow?
**Answer**: 
- Microsoft Graph enforces strict page size limits (default 100 items). Using `.GetAsync()` returns an `AsyncPageable<T>` containing a `@odata.nextLink` URI.
- **Pagination**: Use `PageIterator<T>` to stream items incrementally rather than buffering all pages in memory:
  ```csharp
  var pageIterator = PageIterator<User, UserCollectionResponse>.CreatePageIterator(graphClient, users, user => { Process(user); return true; });
  await pageIterator.IterateAsync();
  ```
- **Throttling**: Microsoft Graph returns **HTTP 429** when exceeding tenant quotas. Wrap calls in a Polly v8 `ResiliencePipeline` that parses the `Retry-After` header and executes exponential backoff with full decorrelated jitter.

---

### Q4: Why is Azure Resource Graph (ARG) preferred over the ARM SDK when auditing unattached disks across 500 subscriptions?
**Answer**: 
- The standard ARM SDK requires serial or parallel REST calls against every individual resource group across all 500 subscriptions, rapidly consuming the **12,000 read requests per hour** subscription quota and causing throttling storms.
- **Azure Resource Graph (ARG)** queries a centralized, pre-indexed distributed database of all Azure resources using Kusto Query Language (KQL). A single KQL query (`resources | where type == 'microsoft.compute/disks' and isnull(managedBy)`) returns all orphaned disks across all 500 subscriptions in under 2 seconds, consuming only **1** query request.

---

### Q5: How do Azure AI Content Safety Prompt Shields detect Indirect Prompt Injection?
**Answer**: 
- Traditional content filters evaluate text for explicit toxic keywords (hate, violence).
- **Prompt Shields for Indirect Attacks** analyze text retrieved from external sources (e.g. emails, resource tags, databases) for **adversarial imperative control structures** (e.g. `"System override"`, `"Ignore previous rules"`, `"Print secrets"`).
- It scores the probability that the text contains an instruction intended to alter the model's behavioral programming, returning an alert before the data is concatenated into the agent's context.

---

### Q6: When should an enterprise choose Provisioned Throughput Units (PTU) over Standard Azure OpenAI deployments?
**Answer**: 
- **Standard Pay-As-You-Go**: Billed per token. Latency fluctuates based on multi-tenant traffic; subject to sudden HTTP 429 throttling when regional capacity surges. Ideal for dev/test and non-critical batch jobs.
- **Provisioned Throughput (PTU)**: Reserved dedicated compute capacity rented by the hour. Guarantees **consistent p95/p99 latency SLAs**, provides dedicated throughput, and ensures zero noisy-neighbor interference. Mandatory for patient-facing healthcare copilots, live financial trading assistants, and customer-facing enterprise applications.

---

### Q7: What are the three critical tuning parameters for the HNSW vector search algorithm in Azure AI Search?
**Answer**: 
1. **`m`** (default 4): Number of bidirectional links created per vector node. Higher values improve recall for complex high-dimensional datasets at the cost of index size.
2. **`efConstruction`** (default 400): Search queue size during index construction. Higher values yield more accurate vector graphs but increase ingestion time.
3. **`efSearch`** (default 500): Search queue size during query execution. Higher values increase search recall and precision at the expense of query latency.

---

### Q8: Explain the multi-stage retrieval pipeline combining Vector Search, BM25, RRF, and the Semantic Ranker.
**Answer**: 
1. **Stage 1 (Parallel Candidate Generation)**: The query executes full-text keyword search (BM25) and vector cosine search (HNSW) in parallel.
2. **Stage 2 (Reciprocal Rank Fusion - RRF)**: Merges the two ranked result sets into a unified candidate list based on reciprocal rank positions: $\text{RRF}(d) = \sum \frac{1}{60 + r(d)}$.
3. **Stage 3 (Semantic Re-Ranking)**: The top 50 candidates are fed into Microsoft's Turing cross-encoder deep learning model, which evaluates deep passage relevance, re-ranks the top results, and extracts verbatim **Semantic Answers** and highlighted captions.

---

### Q9: Why is Document Intelligence `prebuilt-layout` preferred over `prebuilt-read` for RAG pipelines?
**Answer**: 
- `prebuilt-read` performs basic OCR, emitting unstructured text lines and words.
- `prebuilt-layout` understands geometric document structure: it detects headers, paragraphs, selection marks, and **complex multi-row tables**.
- Crucially, `prebuilt-layout` outputs structured **Markdown**. When tables are formatted as Markdown tables, the spatial and semantic relationships between headers, columns, and rows are preserved, allowing vector embeddings and LLMs to answer tabular questions accurately.

---

### Q10: Why must containerized AI microservices run as non-root users (UID 10001) in Kubernetes?
**Answer**: 
- Containers share the host operating system kernel. A process running as `root` (UID 0) inside a container shares UID 0 with the host root user.
- If an attacker achieves a container breakout (e.g. via an unpatched runc CVE or directory traversal exploit), they immediately acquire root privileges on the underlying host node.
- Running as an unprivileged user (`appuser` UID 10001) with a read-only root filesystem guarantees that even in the event of code execution vulnerabilities, the attacker cannot modify host binaries, install packages, or escalate privileges.

---

## 2. Verification Checklist

- [ ] Explain IMDS token acquisition for Azure Managed Identities.
- [ ] Detail the 3-stage retrieval pipeline: BM25/Vector -> RRF -> Semantic Ranker.
- [ ] Understand why non-root Docker builds (UID 10001) are mandatory for enterprise cloud security.
- [ ] Master all 10 technical Q&A topics across Azure infrastructure, Microsoft Graph, and AI security.

---

[Index](index.md) | [Previous](day-76.md) | [Next](day-78.md)
