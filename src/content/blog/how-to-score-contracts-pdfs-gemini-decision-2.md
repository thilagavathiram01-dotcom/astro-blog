---
title: "How to Score Contracts and PDFs with Gemini Decision 2"
description: "Step-by-step guide to using Gemini Decision 2 API for fast compliance scoring of contracts and PDFs with yes/no, choice, and rubric questions."
pubDate: 2026-12-16T16:00:00
heroImage: "https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. The model scores closed-set questions over long documents in one pass. It handles up to 256K tokens of text, PDFs, and other media. End-to-end latency drops to 120-170 ms. Pricing stays at $0.10 per million input tokens with zero cost for output tokens.<grok type="render_inline_citation" citation_id="36" />

Legal and operations teams can run dozens of compliance checks on a contract without generating text. The shared input is billed once, no matter how many questions you ask. This guide shows the setup, a working Python example for PDF scoring, and practical tips.

For general multimodal use, see our post on [using Gemini Decision 2 for fast multimodal scoring](/blog/how-to-use-gemini-decision-2-fast-multimodal-scoring/).

## Set up the Gemini Decisions API

Create a free API key in Google AI Studio. Install the latest google-genai SDK (version 3.2 or later).

```bash
pip install -U google-genai
```

Set your key as an environment variable:

```bash
export GEMINI_API_KEY="your-key-here"
```

The client must use the v1beta API version for the Decisions endpoint.

![Laptop showing code editor with Python script](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Score a contract PDF for compliance

Gemini Decision 2 accepts PDF input natively via URL or the Files API for larger files. Define questions as noul (yes/no), choice (multiple options), or score (rubric levels). The model returns calibrated probabilities and confidence scores.<grok type="render_inline_citation" citation_id="36" />

Here is a complete example that checks three common contract items against one PDF:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {
            "type": "pdf",
            "uri": "https://example.com/vendor-agreement.pdf",
            "mime_type": "application/pdf",
        }
    ],
    questions={
        "has_signature": {
            "type": "noul",
            "instructions": "Does the document contain a completed signature from both parties?",
        },
        "governing_law": {
            "type": "choice",
            "instructions": "What is the primary governing law jurisdiction?",
            "criteria": {
                "california": "California law applies.",
                "new_york": "New York law applies.",
                "delaware": "Delaware law applies.",
                "other": "A different jurisdiction is named.",
            },
        },
        "liability_cap": {
            "type": "score",
            "instructions": "Rate the clarity of the liability limitation clause.",
            "criteria": [
                "No clear liability limit stated.",
                "Limit exists but is vague or incomplete.",
                "Clear, enforceable liability cap with specific amounts or formulas.",
            ],
        },
    },
)

print("Has signature probability:", round(result.answers["has_signature"].noul, 2))
print("Governing law choice:", result.answers["governing_law"].choice)
print("Liability score:", result.answers["liability_cap"].score)
print("Confidence:", result.answers["liability_cap"].confidence)
```

Replace the URI with a public PDF URL or upload via the Files API. The same pattern works for batches of questions. One request can evaluate up to 1,000 independent checks.<grok type="render_inline_citation" citation_id="36" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Batch multiple contracts efficiently

Because the input is shared, you pay once for the PDF content. Add more questions without extra token cost for the document itself. Google teams already use this pattern for YouTube quality signals and Shopping offer ranking.<grok type="render_inline_citation" citation_id="36" />

For production, set confidence thresholds. Route low-confidence results to a human reviewer. The model supports up to 256K tokens, so multi-page contracts and attached exhibits fit in a single call.

![Person reviewing documents on a desk](https://images.unsplash.com/photo-1554224155-6726b3ff858f?auto=format&fit=crop&w=800&q=80)

## Tips for reliable results

Write clear, specific instructions. Ambiguous criteria lower confidence scores. Test on known documents first and compare the returned probabilities against human labels.

Use the free tier in Google AI Studio for prototyping. For enterprise workloads, the model is available in public preview through Gemini for business on Google Cloud.<grok type="render_inline_citation" citation_id="36" />

Monitor token usage. PDFs convert to tokens based on content length. Large files with many images may approach the 256K limit faster than plain text.

## Conclusion

Gemini Decision 2 turns long-document review into a fast, low-cost scoring step. Teams can check signatures, jurisdictions, liability clauses, and custom policies in one API call. Start with the example above, adjust the questions for your contracts, and measure confidence on real files. The same approach scales to emails, chat histories, and other mixed documents.

## Sources

- Google Blog: Gemini Decision 2: A frontier decision model (December 15, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Gemini Decisions API documentation — https://aistudio.google.com/docs/decisions-api
- Google AI Studio model page — https://aistudio.google.com/docs/models/gemini-decision-2
