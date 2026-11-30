---
title: "How to Use File Slicing in the Gemini API for Lower Token Costs"
description: "Step-by-step guide to Gemini API file slicing: select pages, sheets, and clips from PDFs, Office files, and media to cut token costs."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Google added native file slicing controls to the Gemini API on November 23, 2026. You can now upload a PDF, Office document, spreadsheet, audio, or video once and tell the model exactly which pages, cells, or time segments to inspect. The API handles slicing and rendering server-side. You pay tokens only for the parts Gemini actually processes.

This matters for agents that read long reports or meeting recordings. Instead of sending an entire 200-page PDF, you point the model at the five pages that contain the chart you need. Token usage drops. Latency falls. Accuracy improves because the context stays focused.

![Developer reviewing documents on multiple screens](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What file slicing supports

The feature works with Gemini 4 models (Hydrogen, Neon, Argon, and Carbon) in both the Interactions API and the generateContent endpoint. Existing file size and page limits still apply to the uploaded file.

Supported controls include:

- Documents and slides (PDF, Word, PowerPoint, OpenDocument): page ranges (start_page, end_page), resolution (low, medium, high), and content layers (page_text or page_image).
- Spreadsheets: sheet_index and visible cell ranges.
- Audio and video: start_offset and end_offset for time segments.

You upload the file once through the Files API and reuse the URI across turns or inside function results. The model never sees the unselected portions.

## Step-by-step: Slice a PDF report

1. Create an API key in Google AI Studio and set it as an environment variable.
2. Install the latest google-genai SDK.
3. Upload the file and request only the needed pages.

Here is a Python example that summarizes pages 3 through 7 of a quarterly report, requesting high-resolution page images:

```python
from google import genai

client = genai.Client()
doc = client.files.upload(file="quarterly_report.pdf")

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input=[
        {
            "type": "document",
            "uri": doc.uri,
            "mime_type": "application/pdf",
            "resolution": "high",
            "processing": {
                "type": "static",
                "page_options": {
                    "start_page": 3,
                    "end_page": 7,
                    "content_layers": ["page_image"],
                },
            },
        },
        {"type": "text", "text": "Summarize the chart on pages 3 to 7."},
    ],
)
print(interaction.output_text)
```

The same pattern works for spreadsheets. Replace page_options with spreadsheet_options that include sheet_index and a visible_cells range such as A1:H50.

## Use slicing inside agent tool calls

Agents often need to decide which section of a long file to read next. You can pass a Files API URI plus slicing options inside a function_result. The agent examines one slice, then requests the next relevant range without re-uploading the file.

This pairs well with Tool Retrieval in the Interactions API. See our earlier guide on [how to use tool retrieval in the Gemini API](/blog/gemini-api-tool-retrieval-guide/) for loading schemas on demand while you slice documents on demand.

![Code editor with Python and document previews](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Tips for lower costs and better results

Start with page_text or low resolution when you only need a quick summary. Switch to high resolution and page_image when the model must read a chart or diagram. For video, set a tight start_offset and end_offset around the relevant minute instead of sending the full recording.

Test token counts with and without slicing on a real file from your workload. Most teams see substantial savings on multi-page reports and long meetings. Combine slicing with implicit caching when you reuse the same file across multiple turns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qILbkkGhzWE"
    title="Gemini API file processing overview"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

File slicing gives precise control over what Gemini processes. Upload once, select the pages or segments you need, and pay only for those tokens. The feature is available now across Gemini 4 models.

Try it on a dense PDF or spreadsheet in Google AI Studio today. Check the official document processing documentation for the latest parameter details as the interface evolves.

## Sources

- [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) — Google blog, November 23, 2026
- Gemini API document processing documentation — Google AI for Developers
- Gemini API changelog — Google AI Studio
