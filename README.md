# Docupipe + Google Vision - Combined OCR Error Detection

## Overview

This automation **combines DocuPipe and Google Cloud Vision OCR engines in parallel to maximize text extraction accuracy from packaging images**. Both engines process the same image simultaneously, each result is analyzed by Google Gemini for errors, and then the errors from both pipelines are merged and deduplicated. This gives you the most comprehensive error detection by leveraging the strengths of two different OCR technologies.

## How It Works

```
Form Upload -> Convert to Base64 -> Run DocuPipe + Google Vision in Parallel -> Gemini Analysis (x2) -> Merge Results -> Deduplicate Errors
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Upload\nImage file"] --> B["Convert to Base64"]
    B --> C["DocuPipe\nOCR extraction"]
    B --> D["Google Vision\nOCR extraction"]
    C --> E["Combine DocuPipe Text"]
    D --> F["Combine Vision Text"]
    E --> G["Gemini\nError Analysis"]
    F --> H["Gemini\nError Analysis"]
    G --> I["Merge All Errors"]
    H --> I
    I --> J["Remove Duplicate Errors"]

    style A fill:#1B3A4B,color:#fff
    style C fill:#2C5F7C,color:#fff
    style D fill:#3D5A80,color:#fff
    style G fill:#4A6D7C,color:#fff
    style H fill:#4A6D7C,color:#fff
    style J fill:#274C36,color:#fff
```

### Workflow Steps

1. **Form Trigger** - User uploads an image file.
2. **Convert to Base64** - Prepares the image for both OCR APIs.
3. **DocuPipe Pipeline** - Sends to DocuPipe, waits for processing, fetches detailed results with word-level data.
4. **Google Vision Pipeline** - Splits image into 3 sections, sends each to Google Vision's DOCUMENT_TEXT_DETECTION.
5. **Combine Text** - Each pipeline combines its extracted text and word blocks.
6. **Gemini Analysis (x2)** - Both text outputs are independently analyzed by Gemini 2.5 Flash for errors.
7. **Merge** - Combines error results from both pipelines.
8. **Remove Duplicates** - Deduplicates errors based on original_text to produce a clean, comprehensive error list.

## Integrations

- **DocuPipe** - OCR engine (pipeline 1)
- **Google Cloud Vision** - OCR engine (pipeline 2)
- **Google Gemini (2.5 Flash)** - AI error detection for both pipelines

## Setup

1. Import `Docupipe_Google_Vision.json` into your n8n instance.
2. Update credentials for DocuPipe, Google Cloud Vision, and Google Gemini.
3. Activate the workflow and upload an image through the form.
