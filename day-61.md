---
layout: default
title: Day 61 - AI-102 Domains 4–6: Document Intelligence, Vision & Speech Services (Light Day)
---

[Index](index.md) | [Previous](day-60.md) | [Next](day-62.md)

# Day 61: AI-102 Domains 4–6: Document Intelligence, Vision & Speech Services (Light Day)

Today is a **Light Architecture Day**. Tuesdays and Fridays are dedicated to domain mastery, architectural trade-offs, service selection matrices, and active-recall exam preparation.

While generative AI and vector search dominate modern conversations, the AI-102 exam heavily tests **Azure AI Document Intelligence (Domain 4)**, **Azure AI Vision (Domain 5)**, and **Azure AI Speech (Domain 6)**. Today we deconstruct their models, capabilities, and service selection decision trees.

---

## 1. First-Principles Concept Breakdown

### Service Selection Decision Matrix

```
Input Data Type
      │
      ├── Structured PDFs / Scanned Invoices / Forms ──> Azure AI Document Intelligence
      │
      ├── Images / Video Frames / OCR Text Scans ─────> Azure AI Vision
      │
      └── Audio Recordings / Microphone Streams ───────> Azure AI Speech
```

---

## 2. Deep Dive: Azure AI Document Intelligence (Domain 4)

Document Intelligence (formerly Form Recognizer) uses machine learning to extract text, key-value pairs, tables, and document structures:

### Model Hierarchy
1. **Document Analysis Models**:
   - **`prebuilt-read`**: High-performance OCR. Extracts text lines, words, and detected languages.
   - **`prebuilt-layout`**: Extracts text, selection marks (checkboxes), and **tabular structures**. Crucial for RAG: emits clean **Markdown tables** that preserve relationship semantics for LLMs.
2. **Prebuilt Pre-Trained Models**:
   - `prebuilt-invoice`, `prebuilt-receipt`, `prebuilt-idDocument` (Passports, Driver's licenses), `prebuilt-tax.us.w2`.
3. **Custom Models**:
   - **Custom Template Model**: Requires identical visual layout across all documents (e.g. static forms). Requires minimum **5 sample documents**. Fast training, high precision for rigid layouts.
   - **Custom Neural Model**: Handles variable visual layouts (e.g., contracts, diverse agreements). Requires minimum **5 documents** (50+ recommended). Extracts cross-document semantic entities.

---

## 3. Deep Dive: Azure AI Vision (Domain 5)

Azure AI Vision provides multi-modal image analysis and facial detection:

### Core Capabilities
- **Image Analysis 4.0**:
  - `caption`: Single sentence summarizing the entire image.
  - `denseCaptions`: Detailed descriptions of up to 10 specific sub-regions.
  - `tags`: Granular keywords for searching and indexing.
  - `objects`: Bounding boxes identifying physical entities (e.g., cars, laptops).
  - `read`: Advanced OCR extracting printed and handwritten text.
  - `smartCrops`: Generates aspect-ratio thumbnails focused on the visual center of interest.
- **Face API**:
  - Face detection (age, head pose, glasses).
  - Face verification (1:1 matching: "Are these two images the same person?").
  - Face identification (1:N search within a `LargePersonGroup`).
  - Liveness detection to prevent spoofing with printed photographs.

---

## 4. Deep Dive: Azure AI Speech (Domain 6)

Azure AI Speech processes conversational audio for transcription, synthesis, and translation:

### Core Capabilities
- **Speech-to-Text (STT)**:
  - **Real-Time Transcription**: Streaming audio over WebSockets with intermediate token hypotheses.
  - **Batch Transcription**: Asynchronous REST API processing large audio archives stored in Azure Blob Storage.
  - **Speaker Diarization**: Identifies "Who spoke when" (`Speaker 1: ...`, `Speaker 2: ...`).
- **Text-to-Speech (TTS)**:
  - **Neural Voices**: Human-like synthesized speech using deep neural networks (e.g., `en-US-JennyNeural`).
  - **Speech Synthesis Markup Language (SSML)**: XML-based markup controlling pitch, speaking rate, pronunciation, pauses, and emotional style (`style="cheerful"`).
- **Speech Translation**: Real-time multi-lingual translation across languages directly from spoken audio.

---

## 5. Active-Recall Flashcards

### Card 1: When preparing complex PDF reports containing multi-row tables for a RAG ingestion pipeline, which Document Intelligence model is optimal?
**Answer**: The **`prebuilt-layout`** model. Unlike simple OCR (`prebuilt-read`), `prebuilt-layout` extracts table cell boundaries, spans, and headers, outputting structured Markdown representation that LLMs can accurately parse without losing column-row relationships.

### Card 2: What is the architectural difference between Custom Template and Custom Neural models in Document Intelligence?
**Answer**: Custom Template models rely on rigid, fixed geometric visual structures (e.g., identical pre-printed forms) and train rapidly on as few as 5 samples. Custom Neural models use deep learning to understand semantic text context across variable layouts (e.g., diverse legal contracts or varied invoice formats).

### Card 3: Which Azure AI Vision feature should be used to display an auto-cropped avatar photo focused on the user's face without distortion?
**Answer**: **Smart Cropping (`smartCrops`)**. It evaluates visual saliency and human face bounding boxes to calculate optimal aspect ratio crop coordinates focused on the primary subject.

### Card 4: How does Speech-to-Text differentiate between multiple speakers in a recorded meeting?
**Answer**: Through **Speaker Diarization**. The audio stream is partitioned into distinct vocal acoustic profiles, tagging each transcribed phrase with an enumerated speaker identifier (`Speaker 1`, `Speaker 2`).

### Card 5: How do you adjust the speaking rate, add deliberate pauses, and change the emotional tone of a Text-to-Speech neural voice?
**Answer**: By wrapping the text in **Speech Synthesis Markup Language (SSML)** using tags such as `<prosody rate="1.2">`, `<break time="500ms"/>`, and `<mstts:express-as style="empathetic">`.

---

## 6. Verification Checklist

- [ ] Explain the difference between `prebuilt-read` and `prebuilt-layout` for RAG chunking.
- [ ] Determine when to choose Custom Template vs. Custom Neural Document Intelligence models.
- [ ] Understand Speaker Diarization and SSML markup in Azure AI Speech.
- [ ] Master the 5 active-recall flashcards for AI-102 exam preparation.

---

[Index](index.md) | [Previous](day-60.md) | [Next](day-62.md)
