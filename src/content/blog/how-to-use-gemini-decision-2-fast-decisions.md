---
title: "How to Use Gemini Decision 2 for Fast Decisions"
description: "Step-by-step tutorial on Gemini Decision 2 API for calibrated yes/no, choice, and score decisions on text, images, audio, video, and PDFs."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1674027444485-cec3da58eef4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It scores structured questions against shared inputs in one pass and returns calibrated probabilities with zero output tokens.<grok type="render_inline_citation" citation_id="10" />

Unlike generative models that write text word by word, Decision 2 evaluates yes/no, multiple-choice, and rubric questions in 120-170 ms. Pricing stays at $0.10 per 1M input tokens with $0 for outputs. A free tier exists in Google AI Studio for prototyping.<grok type="render_inline_citation" citation_id="35" />

This guide shows how to get started, run your first requests, and apply it to real tasks. See also our earlier guide on the [Gemini Decisions API](/blog/gemini-decisions-api-how-to-guide/).

## What Gemini Decision 2 Improves

Decision 2 ties for the top score of 79 on the Artificial Analysis Decision Index. It improves accuracy on multi-step reasoning, 256K long-context checks, rubric scoring, multilingual inputs, and native multimodal tasks. Latency drops compared with Decision 1.<grok type="render_inline_citation" citation_id="10" />

It supports text, images (PNG, JPEG, WebP, HEIC, HEIF), audio, video, and PDFs up to a 262,144-token context. You can ask up to 1,000 independent questions against one shared input.<grok type="render_inline_citation" citation_id="37" />

![Abstract neural network representing AI decision scoring](https://images.unsplash.com/photo-1674027444485-cec3da58eef4?auto=format&fit=crop&w=800&q=80)

## Set Up the API

Create a free API key in Google AI Studio. Install the latest google-genai SDK (version 3.2 or later).

```bash
pip install -U google-genai
```

Set your key as an environment variable:

```bash
export GEMINI_API_KEY="your-key-here"
```

The Decisions API uses the v1beta endpoint. Initialize the client like this:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
```

For enterprise use, switch to the Gemini platform on Google Cloud with project and location settings.<grok type="render_inline_citation" citation_id="40" />

## Run a Basic Yes/No and Choice Request

Send one shared input and a map of questions. The model scores every question in a single forward pass.

```python
result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
        "queue": {
            "type": "choice",
            "instructions": "Which support queue should handle this message?",
            "criteria": {
                "billing": "Payment, invoice, or refund questions.",
                "replacements": "Damaged, missing, or wrong items.",
                "general": "Product questions and account updates.",
            },
        },
    },
)

damaged = result.answers["is_damaged"]
queue = result.answers["queue"]
print(f"P(damaged)={damaged.noul:.2f} queue={queue.choice}")
```

The response includes probabilities and a confidence score. Use the confidence to route uncertain cases to a human reviewer.<grok type="render_inline_citation" citation_id="36" />

## Handle Multimodal Inputs

Pass images, audio, video, or PDFs as content blocks. Set resolution to low when fine detail is unnecessary to control token use.

```python
result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {
            "type": "video",
            "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
            "mime_type": "video/mp4",
            "resolution": "low",
        },
    ],
    questions={
        "has_fire": {
            "type": "noul",
            "instructions": "Does the video show fire or flames?",
        },
    },
)
```

Public YouTube URLs, HTTPS links, or the Files API work for larger media. Inline data is limited to 100 MB per request.<grok type="render_inline_citation" citation_id="38" />

![AI chip on a circuit board illustrating model inference](https://images.unsplash.com/photo-1744640326166-433469d102f2?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Production

Calibrate thresholds on labeled data before going live. Keep questions focused and self-contained; put full criteria in the instructions field.<grok type="render_inline_citation" citation_id="37" />

Batch related questions on the same input to save cost and latency. The shared input is billed once regardless of how many questions you attach.

For agent routing, use Decision 2 to pick tools or escalate cases in under 200 ms. YouTube already uses the Decisions API for content quality signals at scale.<grok type="render_inline_citation" citation_id="10" />

Monitor confidence scores. Low confidence often means ambiguous input rather than model failure.

## Watch the Official Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a fast, low-cost way to score structured decisions across modalities. Start in Google AI Studio, test with the free tier, then move to production with calibrated thresholds.

Check the official Decisions API documentation for schemas, migration notes from Decision 1, and more examples.<grok type="render_inline_citation" citation_id="39" />

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) (Google Blog, Dec 15, 2026)
- [Gemini Decision 2 model page](https://aistudio.google.com/docs/models/gemini-decision-2) (Google AI Studio)
- [Decisions API overview](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) (Google Cloud)
- [Getting started with the Gemini Decisions API](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api) (Google AI Studio)
