---
title: "Gemini Decision 2: Fast Decisions API Guide"
description: "Step-by-step guide to Gemini Decision 2 and the Decisions API for calibrated yes/no, choice, and score decisions on multimodal inputs."
pubDate: 2027-01-01T12:00:00
heroImage: "https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Decision 2 on 15 December 2026. It scores fixed questions against shared multimodal input in one pass and returns calibrated probabilities with zero output tokens.<grok type="render_inline_citation" citation_id="39" />

The model ties for the top score of 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1. End-to-end latency drops to 120-170 ms at the same price of $0.10 per million input tokens and $0 for output.<grok type="render_inline_citation" citation_id="39" />

This guide shows how to access it, define the three question types, and call the Decisions API from Python.

![Laptop screen showing code and data charts for AI development](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## What Gemini Decision 2 Does

Generative models write text token by token. Decision models skip that step. You send one shared input plus up to 1,000 independent questions. The model returns probability scores for each option in a single forward pass.

Supported inputs include text, images, audio, video, and PDFs up to 262,144 tokens. Output tokens stay at zero, so billing covers only the input side.<grok type="render_inline_citation" citation_id="39" />

Teams use it for routing tickets, policy checks, tool selection, content quality scoring, and rubric evaluation. YouTube already applies it for recommendation quality signals.

## The Three Question Types

Every request mixes any combination of these types against the same input:

- **noul** (yes/no): Returns a probability from 0 to 1 that the statement holds, plus a confidence score. Optional true and false criteria help calibration.
- **choice**: Selects one option from 2 to 255 candidates. Returns the winning key, a probabilities map, and confidence.
- **score**: Rates the input against an ordered rubric of 2 to 255 levels. Returns a weighted score, probabilities per level, and confidence.

Questions stay independent. One question cannot see the answer of another.

## Set Up Access

1. Open Google AI Studio and create or copy a Gemini API key. The free tier supports prototyping.
2. Install the latest SDK: `pip install -U google-genai` (version 3.2 or later).
3. Set the key in your environment: `export GEMINI_API_KEY="your-key-here"`.

The Decisions API uses the `v1beta` version. Existing Decision 1 users switch the model ID to `gemini-decision-2` and review the migration notes for probability range and confidence changes.<grok type="render_inline_citation" citation_id="61" />

![Abstract geometric structures representing neural networks and data flow](https://images.unsplash.com/photo-1655635643568-f30d5abc618a?auto=format&fit=crop&w=800&q=80)

## Call the API with a Simple Example

The Python client accepts a shared input string or content blocks plus a questions map. Here is a minimal call that checks a customer message for damage and routes it:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Is the item described as damaged or broken?",
        },
        "route": {
            "type": "choice",
            "instructions": "Which team should handle this message?",
            "options": {
                "refunds": "Customer wants money back or a replacement.",
                "shipping": "Issue is about delivery timing or tracking.",
                "other": "None of the above."
            }
        }
    }
)

print(result)
```

The response contains per-question scores you can branch on directly. No text parsing is required.

For images or PDFs, pass content blocks in the input list using the same format as the Interactions API. Shared input is billed once even when you evaluate hundreds of questions.

## Practical Tips

- Test thresholds on your own labeled examples before auto-routing. Confidence is calibrated, but domain shift still matters.
- Add an explicit “none of the above” option on choice questions so the model is not forced to pick a bad match.
- Keep questions independent and self-contained. Instructions are text-only.
- Use the Decisions API Playground in Google AI Studio to export ready code.
- Free-tier data may be used to improve Google products. Switch to the paid tier for production data that must stay private.

Latency stays nearly flat from one question to one hundred at moderate context sizes, which makes batch policy checks practical.<grok type="render_inline_citation" citation_id="60" />

## Watch the Official Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## When to Choose Decision 2 Over a Generative Model

Use it when you need a closed set of answers, consistent calibration, and low latency without paying for output tokens. Generative models remain better for open-ended reasoning, multi-turn chat, or novel generation.

If you already route agent turns or score media at scale, the cost and speed gains are direct. For deeper generative work with the same family of models, see our guide to [adding Gemini Helium on Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Sources

- Google blog: Gemini Decision 2 announcement (15 December 2026)
- Google AI Studio: Decisions API documentation and model card for gemini-decision-2
- Google for Developers YouTube: Multimodal snap decisions with Gemini Decision 2

Start with a single noul question on sample data, measure the probabilities against your labels, then expand the question set. The API surface is small, so the path from prototype to production stays short.
