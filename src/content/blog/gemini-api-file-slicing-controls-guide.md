---
title: "Gemini API File Slicing: Cut Token Costs on Large Files"
description: "Use Gemini API file slicing to process only needed pages, cells, or video segments. Save tokens on PDFs, Office files, and media."
pubDate: 2026-11-30T11:00:00
heroImage: "https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer", "google"]
noindex: false
---

Google added native file slicing controls to the Gemini API on November 23, 2026. Developers can now upload a PDF, Word document, spreadsheet, audio, or video once and tell the model exactly which pages, cells, or time segments to inspect. Tokens are billed only for the slices Gemini actually sees.

This change removes the need to run local tools like LibreOffice or ffmpeg just to cut files. Agents and apps stay lighter. Costs drop because you no longer pay for every page or minute of a long file when you only need one chart or one clip.

![Laptop showing code on a desk with a plant and coffee](https://images.unsplash.com/photo-1763568258129-3e019ef91b75?auto=format&fit=crop&w=800&q=80)

## Why file slicing matters

Real work lives in dense reports, multi-tab workbooks, and long recordings. Before this update, two bad options existed. You could send the whole file and pay for every token. Or you could pre-process the file locally and manage the extracted pieces yourself.

File slicing solves both. Upload once with the Files API. Reuse the same URI across turns. Specify the slice in the request. The server handles rendering and tokenization the way the model expects.

Partner tests reported clear savings. Vercel saw 14 times fewer tokens when skimming a document as text instead of rendering the full PDF. LiteLLM reported a 67 percent drop in prompt tokens on a PDF and 33 percent on a workbook. These numbers come from early adopters, not independent benchmarks, but the direction is clear.

The feature works across all Gemini 4 models. Existing upload limits still apply: 50 MB per file, up to 1,000 pages for PDFs, and similar caps for Office formats.

## How the controls work

Each media type has its own options.

**Documents and slides** (PDF, Word, PowerPoint, OpenDocument): Choose a page range with `start_page` and `end_page` (1-indexed, inclusive). Set resolution to low, medium, or high. Pick content layers: `page_text` for extracted text or `page_image` for the rendered page.

**Spreadsheets** (.xlsx, .xls, .ods): Select a worksheet with `sheet_index` and a cell range with `visible_cells` (A1 notation such as A1:H50). Choose layers for data, formulas, or visuals.

**Video**: Set `start_offset` and `end_offset`. Adjust fps and resolution. Choose layers for transcript, frames, or audio.

**Audio**: Clip with start and end offsets.

When you omit processing options, documents default to layout-preserving page images and spreadsheets include evaluated values, formulas, and sheet names.

You can also pass sliced files inside a `function_result`. That lets an agent decide which pages or clips to inspect on the next turn without local processing.

## Quickstart: skim then zoom

The official example uploads a Word document once, skims it cheaply as text with Gemini 4 Hydrogen, then reuses the URI to inspect one page at high resolution with Gemini 4 Neon.

```python
from google import genai

client = genai.Client()
doc = client.files.upload(file="quarterly_report.docx")

# Skim the whole document as extracted text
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
        {"type": "text", "text": "Which page has the revenue bridge chart?"},
    ],
)
print(skim.output_text)

# Zoom into page 3 at high resolution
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
        {"type": "text", "text": "Read the revenue bridge chart and footnotes on page 3."},
    ],
)
print(detail.output_text)
```

The first call is cheap because it uses only extracted text. The second call spends high-resolution tokens only on the page that matters. You can adapt the same pattern for spreadsheets or video clips.

## Practical tips for agents

Start with a low-cost pass. Use `page_text` or transcripts to locate the relevant section. Then request the exact page or time range at the resolution you need.

Watch for context that sits outside the slice. A chart on page 3 may reference a footnote on page 4. Include neighboring pages when the answer depends on them.

Pass the Files API URI inside tool results so the model can request narrower slices on later turns. The model receives page counts and sheet names, which helps it ask for the right range next.

Combine this with other Gemini features. For example, route decisions with the Decisions API before you spend tokens on a full document read. See our guide on [routing agents with the Gemini Decisions API](/blog/how-to-route-agents-gemini-decisions-api/) for more on that pattern.

![Close-up of code on a computer screen](https://images.unsplash.com/photo-1743090661056-e51700546169?auto=format&fit=crop&w=800&q=80)

## Limits and availability

File slicing is available now in Google AI Studio and the Gemini platform (Vertex AI). It works with all Gemini 4 models. Document, presentation, and spreadsheet controls also support Gemini 3 in some cases.

Existing file size and page limits still apply to the uploaded file. You pay for the tokens of the slices Gemini inspects, not the full upload. Pricing follows the model you choose. Hydrogen is the lower-cost option for the initial skim. Neon or Carbon can handle the detailed pass when accuracy matters more.

## Conclusion

File slicing gives developers precise control over what Gemini sees. Upload once, slice server-side, and bill only for the relevant parts. The pattern of skim-then-zoom works for reports, workbooks, and recordings alike.

Start with the official example above, then adapt the page or cell ranges to your own files. The savings show up quickly on any workflow that previously sent whole documents or videos.

## Sources

- [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) (Google, November 23, 2026)
- [Document understanding – Gemini API](https://ai.google.dev/gemini-api/docs/document-processing) (Google AI for Developers)
- Partner reports from Vercel and LiteLLM cited in the official announcement

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/r4uLxPZSYg0"
    title="Gemini API Can Read One Page Instead of Your Whole Report"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
