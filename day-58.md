---
layout: default
title: Day 58 - Azure AI Foundry, Quota/TPM Management & Responsible AI (Light Day)
---

[Index](index.md) | [Previous](day-57.md) | [Next](day-59.md)

# Day 58: Azure AI Foundry, Quota/TPM Management & Responsible AI (Light Day)

Today is a **Light Architecture Day**. Tuesdays are reserved for cloud governance frameworks, capacity provisioning models, ethical AI standards, and active-recall exam preparation.

On the AI-102 exam and in enterprise cloud architecture, managing Azure OpenAI requires balancing compute capacity, cost predictability, and ethical safety. Today we analyze **Azure AI Foundry Hubs & Projects**, the trade-offs between **Standard (Pay-As-You-Go)** vs. **Provisioned Throughput Units (PTU)**, rate-limiting dynamics (**TPM / RPM**), and Microsoft's **6 Responsible AI Principles**.

---

## 1. First-Principles Concept Breakdown

### Azure AI Foundry (Hub & Project Architecture)

Azure AI Foundry (formerly Azure AI Studio) organizes enterprise generative AI deployments using a hierarchical governance model:

```
┌────────────────────────────────────────────────────────┐
│ Azure AI Foundry Hub (Enterprise Security Boundary)    │
│  ├── Virtual Network & Private Endpoints               │
│  ├── Encryption (Customer-Managed Keys - CMK)          │
│  ├── Shared Connections (Azure OpenAI, AI Search, Blob)│
│  └── Azure Policy & RBAC Governance                    │
└──────────────────────────┬─────────────────────────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
┌───────────────────────────┐ ┌───────────────────────────┐
│ Project A: FinOps Triage  │ │ Project B: HR Copilot     │
│ - Dedicated deployments   │ │ - Dedicated deployments   │
│ - Experiment tracking     │ │ - Independent logs        │
│ - Custom vector indexes   │ │ - Team-level RBAC         │
└───────────────────────────┘ └───────────────────────────┘
```

1. **Hub**: The top-level administrative boundary managed by cloud platform architects. Configures compliance, VNet peering, and billing connections.
2. **Projects**: Lightweight workspaces for development teams that inherit security policies from the parent Hub while maintaining isolated assets and evaluations.

---

## 2. Deployment Models: Standard vs. Provisioned (PTU)

Choosing the correct deployment model directly determines latency SLAs, throughput limits, and cloud budgets:

| Dimension | Standard (Pay-As-You-Go) | Provisioned Throughput (PTU) | Global Standard |
| :--- | :--- | :--- | :--- |
| **Billing Model** | Per 1,000 input/output tokens. | Hourly reservation per PTU (e.g. 100 PTUs commit). | Per 1,000 tokens (routed across global Azure fleet). |
| **Latency SLA** | Variable; subject to noisy neighbors during peak hours. | **Guaranteed p95/p99 latency** with dedicated compute capacity. | Low latency with global load balancing; non-deterministic region. |
| **Throughput Quota** | Bounded by subscription Tokens-Per-Minute (TPM). | Dedicated throughput assigned to your reservation. | Highest burst capacity; ideal for dev/test and spiky traffic. |
| **Data Residency** | Data processed within selected Azure region. | Data processed within selected Azure region. | Data processed globally across Microsoft datacenter fleet. |
| **Ideal Use Case** | Low-to-medium volume, batch jobs, development. | Mission-critical production copilots, enterprise SLAs. | High-volume non-regulated workloads, global applications. |

---

## 3. Quota Management & Throttling Dynamics (TPM & RPM)

Azure OpenAI throttles requests based on two simultaneous metrics:
1. **Tokens-Per-Minute (TPM)**: Total tokens (prompt + max completion tokens) submitted in a rolling 60-second window.
2. **Requests-Per-Minute (RPM)**: Total HTTP requests submitted in a 60-second window.

### Mathematical Throttling Behavior
If $\text{Current TPM} > \text{Allocated TPM}$, Azure OpenAI returns **HTTP 429 Too Many Requests** with the `Retry-After: <seconds>` header. 
- Client applications must implement **exponential backoff with full jitter** (via Polly v8 or Python retry loops).
- Unutilized capacity cannot be stored; quotas reset dynamically on rolling 60-second sliding windows.

---

## 4. Microsoft's Six Responsible AI Principles

The AI-102 exam rigorously tests scenario-based application of Microsoft's Responsible AI governance framework:

```
┌────────────────────────────────────────────────────────┐
│            Microsoft 6 Responsible AI Principles       │
├──────────────────────────┬─────────────────────────────┤
│ 1. Fairness              │ Models must not bias by age,│
│                          │ gender, race, or ethnicity. │
├──────────────────────────┼─────────────────────────────┤
│ 2. Reliability & Safety  │ Systems must operate safely │
│                          │ under stress & edge cases.  │
├──────────────────────────┼─────────────────────────────┤
│ 3. Privacy & Security    │ Protect customer data; compliance│
│                          │ with HIPAA, GDPR, SOC 2.    │
├──────────────────────────┼─────────────────────────────┤
│ 4. Inclusiveness         │ Accessible to individuals of│
│                          │ all abilities & backgrounds.│
├──────────────────────────┼─────────────────────────────┤
│ 5. Transparency          │ Explain model behavior, limits,│
│                          │ and system design cards.    │
├──────────────────────────┼─────────────────────────────┤
│ 6. Accountability        │ Human designers remain strictly│
│                          │ accountable for AI actions. │
└──────────────────────────┴─────────────────────────────┘
```

---

## 5. Active-Recall Flashcards

### Card 1: What is the primary operational advantage of Provisioned Throughput Units (PTU) over Standard deployments?
**Answer**: PTU provides dedicated, reserved compute capacity with predictable, guaranteed p95/p99 response latency and zero noisy-neighbor interference, making it ideal for enterprise mission-critical workloads requiring strict SLA compliance.

### Card 2: In Azure AI Foundry, what is the architectural difference between a Hub and a Project?
**Answer**: A Hub is an enterprise administrative and security boundary that defines network isolation (VNets, Private Endpoints), encryption keys, and cloud connections. A Project is a team workspace that inherits security from the Hub while isolating model deployments, custom indexes, and evaluations.

### Card 3: When an Azure OpenAI client receives an HTTP 429 response, how should it determine its retry delay?
**Answer**: It must read the `Retry-After` HTTP response header, which specifies the exact number of seconds to wait before the rolling 60-second TPM window has cleared enough capacity to accept new tokens.

### Card 4: How does a Global Standard deployment differ from a Regional Standard deployment regarding data residency?
**Answer**: A Regional Standard deployment guarantees that all inference compute and data processing occur strictly within the designated Azure region. A Global Standard deployment dynamically routes traffic across Microsoft's global datacenter infrastructure to maximize availability and throughput, which may process tokens outside the home region.

### Card 5: Which Responsible AI principle is violated if an automated credit scoring model rejects loan applications based on gender or ethnicity?
**Answer**: The **Fairness** principle. Systems must be evaluated against demographic parity metrics and tested with diverse datasets to prevent systemic bias across protected identity categories.

---

## 6. Verification Checklist

- [ ] Explain the structural relationship between Azure AI Foundry Hubs and Projects.
- [ ] Compare Standard, Global Standard, and Provisioned Throughput (PTU) deployment models.
- [ ] Understand rolling 60-second TPM/RPM throttling dynamics and `Retry-After` headers.
- [ ] Master the 5 active-recall flashcards for AI-102 exam preparation.

---

[Index](index.md) | [Previous](day-57.md) | [Next](day-59.md)
