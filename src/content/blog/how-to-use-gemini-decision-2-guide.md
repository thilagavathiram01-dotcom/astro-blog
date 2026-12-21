---
title: "How to Use Gemini Decision 2 for Instant Classification"
description: "Call Gemini Decision 2 via the Decisions API for yes/no, choice and rubric scores. $0.10/1M input tokens, zero output cost."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer", "how-to"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It scores up to 1,000 structured questions against one shared input in a single pass and returns calibrated probabilities with zero generated output tokens.

Unlike generative models that write text word by word, Decision 2 takes text, images, audio, video or PDFs plus fixed questions and returns probability scores immediately. End-to-end latency drops to 120-170 ms. It ties for the top score of 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1.

You pay $0.10 per million input tokens and nothing for output. A free tier exists in Google AI Studio for prototyping.

## What Gemini Decision 2 is for

Use it when you need fast, bounded decisions rather than open-ended generation.

Common cases include request routing, policy checks across many rules, candidate scoring against a rubric, tool selection, and low-latency classification over media streams.

The model evaluates three question types in one request:

- **noul** (yes/no): Returns a probability from 0 to 1 and a confidence score.
- **choice**: Selects among 2 to 255 options and returns the winner plus per-option probabilities.
- **score**: Rates against 2 to 255 ordered rubric levels with spread-aware confidence.

Shared input is billed once no matter how many questions you attach. Input limit is 262,144 tokens. Output tokens are always zero.

![Laptop showing code in a development environment](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How to access Gemini Decision 2

1. Open [Google AI Studio](https://aistudio.google.com/) and create an API key.
2. Install the latest SDK: `pip install -U google-genai` (version 3.2 or later).
3. Call the Decisions API with model ID `gemini-decision-2`.

The model works only on the Decisions endpoint. Calling generateContent or chat completions returns an error.

It is available in Google AI Studio (including the free tier) and in public preview via Gemini for business on Google Cloud.

## Step-by-step: first API call

Set your API key as an environment variable, then run this minimal example that asks two questions about one customer message:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?"
        },
        "priority": {
            "type": "choice",
            "instructions": "What support priority should this receive?",
            "options": ["low", "medium", "high"]
        }
    }
)

print(result)
```

The response contains calibrated probabilities for each question. Shared input is counted once.

For images, audio, video or PDFs, pass an input list with content blocks that include URI or inline data plus MIME type.

## Tips for production use

Start with the free tier in AI Studio to test question phrasing. Move to paid when you need higher rate limits.

Decision 2 extends yes/no probabilities to the full 0–1 range. Remove any client-side checks that reject values outside 0.01–0.99 if you migrate from Decision 1.

Prefer many independent questions in one request over sequential calls. Latency stays nearly flat as question count grows.

Teams at Google already use the Decisions API for content quality signals in YouTube recommendations and other large-scale classifiers.

If you also work with generative models, see our guide on [how to use Gemini Helium](/blog/how-to-use-gemini-helium-guide/).

![Abstract visualization of data flows and decision points](https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80)

## Watch a quick overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a dedicated, low-latency endpoint for classification, routing and scoring. With zero output token cost and native multimodal support, it fits high-volume decision pipelines that previously required custom classifiers or slower generative checks.

Prototype free in Google AI Studio, then scale with the same model ID. The shared input billing and flat latency make it practical for hundreds of questions per request.

## Sources

- Google blog: Gemini Decision 2 announcement (December 15, 2026)
- Google AI Studio documentation: Gemini Decision 2 model page
- Google Cloud documentation: Decisions API overview
