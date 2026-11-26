---
layout: default
title: Day 65 - AI-102 Exam Sandbox Checklist, Time Management & Final Flashcards (Light Day)
---

[Index](index.md) | [Previous](day-64.md) | [Next](day-66.md)

# Day 65: AI-102 Exam Sandbox Checklist, Time Management & Final Flashcards (Light Day)

Today is a **Light Architecture Day**. Tuesdays and Fridays are dedicated to exam sandbox navigation, time-management protocols, tactical pacing, and active-recall preparation.

The AI-102 exam is an **open-book exam**, providing direct split-screen access to **Microsoft Learn** during the test. However, candidates who rely on Microsoft Learn to look up every question fail due to severe time exhaustion. Today we analyze the **Official Exam Sandbox Interface**, master **Time-Management Checkpoints**, and review **Final Pre-Exam Flashcards**.

---

## 1. First-Principles Concept Breakdown

### The Microsoft Learn Open-Book Sandbox Rules

During the live exam, a split-screen browser button opens Microsoft Learn (`learn.microsoft.com`):

```
┌──────────────────────────────────────┬──────────────────────────────────────┐
│ Exam Question Panel (Left)           │ Microsoft Learn Split Screen (Right) │
│ - Question text & radio buttons      │ - Search bar with auto-suggestions   │
│ - Time remaining counter             │ - Restricted: No Q&A, no GitHub, no  │
│ - "Review Later" checkbox            │   external links, no copy/paste      │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

#### Best Practices for Microsoft Learn In-Exam Lookup
1. **The 30-Second Rule**: Only use Microsoft Learn to verify exact parameter names, SDK method signatures (e.g. `ChatTool.CreateFunctionTool`), or REST endpoints. Never use it to "learn" concepts.
2. **Exact URL Search**: Search using precise queries (e.g., `azure ai search hnsw parameters` or `document intelligence prebuilt layout schema`) rather than broad terms.
3. **No Copy-Paste**: Text cannot be copied from Microsoft Learn into the exam answer box; code drag-and-drop questions require mental recall.

---

## 2. Time-Management & Pacing Strategy

The AI-102 exam typically consists of **40 to 55 questions** with a **100-to-120 minute** time limit:

```
[ Minutes 0 - 15 ]    Case Study 1 (3-5 scenario questions)
                      * CRITICAL: Once you exit the Case Study, you CANNOT go back!
[ Minutes 15 - 75 ]   Standard Multiple Choice & Drag-and-Drop (35 questions)
                      * Pacing: Exactly 1.5 minutes per question.
[ Minutes 75 - 90 ]   Repeated Answer Block (3-5 questions)
                      * CRITICAL: Cannot navigate backwards between these questions!
[ Minutes 90 - 105 ]  Review Marked Questions (Verify marked items using Microsoft Learn)
[ Minutes 105 - 110 ] Final Review & Survey Submission
```

### Section Lock-In Rules
- **Case Studies**: Case studies reside in distinct exam sections. Once you submit a Case Study section, the exam permanently locks those answers. Verify all Case Study questions before clicking "Next Section".
- **Repeated Scenario Questions**: A block of questions presenting identical business scenarios with different proposed solutions. Once you answer and click "Next", **you cannot return to previous questions in that block**.

---

## 3. High-Impact Final Pre-Exam Flashcards

### Card 1: What is the maximum number of documents required to train a Custom Template model vs. Custom Neural model in Document Intelligence?
**Answer**: Both require a minimum of **5 documents** to initiate training. However, Custom Template requires as few as 5 identical forms, whereas Custom Neural models recommend 50+ diverse documents to effectively generalize cross-layout entity extraction.

### Card 2: Which parameter controls the number of bidirectional links created per vector node in Azure AI Search HNSW graphs?
**Answer**: The **`m`** parameter (default: `4`, range: `2` to `100`). Higher values increase recall for high-dimensional vectors at the expense of index size and construction time.

### Card 3: When configuring an Azure AI Search Skillset, what is the purpose of the `ShaperSkill`?
**Answer**: The `ShaperSkill` consolidates multiple extracted metadata fields (such as text chunks, document title, and entity tags) into a single unified JSON complex object, preparing it for downstream ingestion into a search index or Knowledge Store projection.

### Card 4: How does Azure AI Vision Image Analysis 4.0 differentiate between `caption` and `denseCaptions`?
**Answer**: `caption` outputs a single high-level sentence summarizing the primary focus of the entire image. `denseCaptions` generates detailed descriptions and bounding box coordinates for up to 10 specific localized regions within the image.

### Card 5: In Azure AI Content Safety, what is the difference between a Blocklist and a Prompt Shield?
**Answer**: A **Blocklist** performs exact or regex matching against specific prohibited terms or offensive words. A **Prompt Shield** uses deep learning to detect adversarial intent, specifically identifying direct user jailbreaks and indirect prompt injection attempts embedded within external data.

---

## 4. Verification Checklist

- [ ] Familiarize yourself with the Microsoft Learn split-screen open-book interface rules.
- [ ] Memorize the time-management pacing checkpoints (1.5 min per standard question; 15 min for Case Studies).
- [ ] Understand section lock-in rules (Case Studies and Repeated Scenario blocks cannot be reviewed after submission).
- [ ] Master all 5 final pre-exam flashcards for AI-102 certification readiness.

---

[Index](index.md) | [Previous](day-64.md) | [Next](day-66.md)
