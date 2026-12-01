---
title: "How to Use File Slicing in the Gemini API"
description: "Step-by-step guide to Gemini API file slicing controls. Process only needed pages, cells, or video segments to cut token costs on large files."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "developer"]
noindex: false
---

Large PDFs, multi-tab spreadsheets, and long videos quickly inflate Gemini API bills when the model must read every page or frame. Google’s new file slicing controls, launched 23 November 2026, let you upload a file once and tell the API exactly which pages, cells, or time segments to inspect. Tokens are billed only for the slices the model actually sees.

This guide shows how to use the controls with the official Python SDK, based on the [Google announcement](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) and current document processing docs.

## What file slicing does

File slicing works across all Gemini 4 models (Hydrogen, Neon, Carbon, and others). You still upload the full file via the Files API, subject to the usual limits (50 MB / 1,000 pages for PDFs, up to 2 GB and 2,000 pages for Office/OpenDocument files). The API then slices, renders, and tokenizes only the parts you specify, server-side.

Key benefits from the official post:

- Upload once, reuse the same URI across turns and function responses.
- Skim cheaply with text or low-resolution layers, then zoom into high-resolution images only where needed.
- No local PDF renderers or ffmpeg required in your agent harness.

Early partner reports cited by Google include Vercel seeing roughly 14	imes fewer tokens when skimming text instead of rendering full pages, and LiteLLM reporting 67 % fewer prompt tokens on a PDF and 33 % on a workbook. These are vendor-reported figures, not independent benchmarks.

![Laptop showing code and documents on a wooden desk](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Supported controls by media type

From the launch post and linked documentation:

- **Documents and slides** (PDF, Word, PowerPoint, OpenDocument): `start_page` / `end_page` (1-indexed, inclusive), resolution (`low`, `medium`, `high`), and content layers (`page_text` or `page_image`).
- **Spreadsheets** (.xlsx, .xls, .ods): `sheet_index` (1-indexed tab) and `visible_cells` (A1-style range), plus resolution and layers for data, formulas, or visuals.
- **Video**: `start_offset` / `end_offset`, fps, resolution (`low` or `high`), and layers (transcript, frames, or audio).
- **Audio**: time-interval clipping with `start_offset` and `end_offset`.

If you omit processing options, documents and slides default to layout-preserving page images, and spreadsheets include evaluated values, formulas, and sheet names across all tabs.

## Step-by-step: skim then zoom

Install or update the Google GenAI Python SDK so it supports the new processing parameters:

```bash
pip install -U google-genai
```

Set your API key as the `GEMINI_API_KEY` environment variable (or pass it explicitly to the client).

The following pattern is taken directly from Google’s example. It uploads a Word document once, skims every page as cheap extracted text to locate a chart, then reuses the same URI to inspect only that page at high resolution.

```python
from google import genai

client = genai.Client()
doc = client.files.upload(file="quarterly_report.docx")

# 1. Skim the whole document cheaply as extracted text.
skim = client.interactions.create(
    model="gemini-4-hydrogen",
    input=[
        {
            "type": "document",
            "uri": doc.uri,
            "mime_type": doc.mime_type,
            "processing": {
                "type": "static",
                "page_options": {"content_layers": ["page_text"]},
            },
        },
        {
            "type": "text",
            "text": "Which page has the revenue bridge chart?",
        },
    ],
)
print(skim.output_text)

# 2. Zoom into the target page at high resolution (reusing the same URI).
detail = client.interactions.create(
    model="gemini-4-neon",
    input=[
        {
            "type": "document",
            "uri": doc.uri,
            "mime_type": doc.mime_type,
            "resolution": "high",
            "processing": {
                "type": "static",
                "page_options": {
                    "start_page": 3,
                    "end_page": 3,
                    "content_layers": ["page_image"],
                },
            },
        },
        {
            "type": "text",
            "text": "Read the revenue bridge chart and footnotes on page 3.",
        },
    ],
)
print(detail.output_text)
```

Replace the page number with the value returned by the skim step. The same URI pattern works for PDFs, spreadsheets (swap in `sheet_options` with `sheet_index` and `visible_cells`), and media files.

## Using slices inside agent tool calls

You can pass a Files API URI directly inside a `function_result` so an agent decides what to inspect next without round-tripping the full file. This keeps multi-turn workflows efficient. See the [function calling docs](https://ai.google.dev/gemini-api/docs/function-calling#file-inspection-options) for the exact schema.

For related on-device Gemini features, check our guide on [using Pixel Solver in the Calculator app](/blog/how-to-use-pixel-solver-ask-math-calculator/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/r4uLxPZSYg0"
    title="Gemini API Can Read One Page Instead of Your Whole Report"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips

- Start with a text-layer skim to locate the section, then request a narrow high-resolution image slice. This matches the “skim cheap, then zoom in” pattern Google recommends.
- Respect existing file-size and page limits; slicing does not raise them.
- When a footnote or chart references another page, include that page in the same or a follow-up slice so the model has full context.
- Monitor token usage in AI Studio or your billing dashboard. Savings depend on how aggressively you slice.
- Files remain available for 48 hours after upload, the same as regular Files API objects.

![Close-up of a laptop keyboard and screen with code](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Conclusion

File slicing controls give developers precise control over what Gemini inspects, cutting unnecessary tokens on large documents, spreadsheets, and media. Upload once via the Files API, specify the exact range and layer you need, and let the server handle rendering. The feature is available today in Google AI Studio and on the Gemini platform for all Gemini 4 models.

Start with a small test file in AI Studio, then move the same URI pattern into your production agent code.

## Sources

- [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) — Google Blog, 23 November 2026
- [Document understanding / customize processing](https://ai.google.dev/gemini-api/docs/document-processing) — Google AI for Developers
- [Files API](https://ai.google.dev/gemini-api/docs/files) — Google AI for Developers
