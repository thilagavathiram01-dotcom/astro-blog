---
title: "How to Use File Slicing Controls in Gemini API"
description: "Cut token costs with Gemini API file slicing. Learn to process specific PDF pages, spreadsheet ranges, and video clips server-side."
pubDate: 2026-12-04T16:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google added native file slicing controls to the Gemini API on November 23, 2026. You can now upload a large PDF, Word document, spreadsheet, audio, or video once, then ask the model to inspect only the pages, cells, or time segments you need.

Tokens are billed only for the slices Gemini actually sees. This removes the need to run local PDF renderers or ffmpeg in your agent harness.

## Why file slicing matters

Knowledge work often lives in 300-page reports, multi-tab workbooks, and hour-long recordings. Sending the entire file wastes tokens and slows responses.

Previously, developers flattened files to text or pre-sliced them locally. The new controls handle slicing, rendering, and tokenization on Google's servers.

The feature works across all Gemini 4 models in Google AI Studio and the Gemini platform. Existing file size and page limits still apply to the uploaded file.

![Laptop showing code and data charts on a desk](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## Upload once, slice across turns

Use the Files API to upload the file. Reuse the returned URI in later requests or even inside function responses.

Here is the official skim-then-zoom pattern from the Google blog. It first extracts text cheaply across the whole document, then zooms into one page at high resolution:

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

Pages are one-indexed and inclusive. When you omit processing options, documents default to layout-preserving page images.

## Controls for different file types

Documents and slides (PDF, Office, OpenDocument) accept:

- `start_page` and `end_page` for the page range
- `resolution` of low, medium, or high
- `content_layers` of `page_text` or `page_image`

Spreadsheets (.xlsx, .xls, .ods) accept:

- `sheet_index` for the worksheet tab
- `visible_cells` for the cell range (for example C3:F40)
- Resolution and content layers of data, formulas, or visuals

Video supports time offsets (`start_offset`, `end_offset`), fps, resolution (low or high), and layers for transcript, frames, or audio. Audio uses the same time offsets.

You can place the same processing options inside a function response so an agent can request specific slices after its own tool calls.

![Close-up of a laptop keyboard and screen with code](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=800&q=80)

## Practical tips for lower costs

Start with `page_text` or a transcript to locate the relevant section. Switch to high-resolution images only for charts, tables, or dense layouts that need visual detail.

Reuse the same Files API URI across turns. This keeps the conversation cache intact and avoids re-uploading.

For agent workflows, return the URI plus the processing options from a tool. The model can then decide which slice to request next without local preprocessing.

File size and page limits apply to the original upload, not the slice. Plan for that when dealing with very large source files.

## Related reading

If you are building real-time voice agents, see our guide to [starting a Gemini 4 Live session in AI Studio and the API](/blog/how-to-start-gemini-4-live-session-ai-studio-api/).

File slicing pairs well with the Interactions API for multi-turn document workflows.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3C9K7B1dnGw"
    title="Gemini API File Slicing Controls: Menos tokens y más eficiencia"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) — Google Blog, November 23, 2026
- [Document understanding (Interactions API)](https://ai.google.dev/gemini-api/docs/document-processing) — Google AI for Developers
- [Gemini API Files documentation](https://ai.google.dev/gemini-api/docs) — Google AI for Developers
