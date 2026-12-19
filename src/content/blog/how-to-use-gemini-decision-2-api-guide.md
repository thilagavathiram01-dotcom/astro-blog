---
title: "How to Use Gemini Decision 2 for Fast Multimodal Decisions"
description: "Step-by-step guide to Gemini Decision 2: call the Decisions API for yes/no, choice, and score questions on text, images, video, and PDFs with zero output token cost."
pubDate: 2026-12-19T16:30:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "ai", "google"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It is a specialized model that returns calibrated probability scores instead of generating text. You send one shared input and up to 1,000 fixed questions. The model answers all of them in a single forward pass.

Unlike generative models, Decision 2 does not write out words. It scores yes/no, multiple-choice, and rubric questions directly. Pricing is $0.10 per million input tokens with $0 for output tokens. End-to-end latency is 120-170 ms. It ties for the top score of 79 on the Artificial Analysis Decision Index.

This guide shows how to access it and run practical examples.

## Access Gemini Decision 2

Open Google AI Studio and create or copy an API key. Install the official SDK with `pip install -U google-genai`. The Decisions API requires version 3.2 or later and the v1beta endpoint.

Free-tier users can prototype in AI Studio. Paid tiers keep content private from training. The model is also available in public preview through Gemini for business on Google Cloud.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Understand the three question types

Every request has one shared `input` and a map of named `questions`.

- **noul** (yes/no): Returns a probability between 0 and 1 plus a confidence score.
- **choice**: Selects one option from 2 to 255 candidates and returns probabilities for each.
- **score**: Rates against an ordered rubric of 2 to 255 levels and returns a weighted expected score.

The shared input can be text, images, audio, video, or PDFs up to about 262,000 tokens. You can mix modalities in one call.

## Make your first API call

Here is a minimal Python example that checks a customer message for damage and routes it:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
        "priority": {
            "type": "choice",
            "instructions": "What support priority should this receive?",
            "criteria": {
                "low": "Minor cosmetic issue, no urgency.",
                "medium": "Functional problem that needs attention soon.",
                "high": "Safety or complete failure requiring immediate action.",
            },
        },
    },
)

print(result.answers["is_damaged"].noul)
print(result.answers["priority"].choice)
```

The model never sees the question keys. Put the full question text in `instructions`. For choice questions, include an `other` catch-all option when appropriate. Options are sorted by UTF-8 byte order.

## Evaluate multimodal inputs

You can score video, images, or PDFs in the same request. This example checks a video for fire, classifies its format, and rates action intensity:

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
        "format": {
            "type": "choice",
            "instructions": "Classify the video format.",
            "criteria": {
                "advertisement": "Product ad or commercial.",
                "tutorial": "How-to guide or walkthrough.",
                "news": "News report or interview.",
            },
        },
        "action_intensity": {
            "type": "score",
            "instructions": "Rate the visual action intensity of the clip.",
            "criteria": [
                "Calm scene with minimal motion.",
                "Moderate movement or cuts.",
                "Fast-paced action with dramatic effects.",
            ],
        },
    },
)
```

Set `resolution` to `low`, `medium`, or `high` (or `ultra_high` for images) to control token spend. Public HTTPS URIs, Google Cloud Storage paths, and inline base64 data are supported within size limits.

![Close-up of computer hardware and circuit boards](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Use it for production routing and scoring

Teams use Decision 2 to replace slower generative classifiers. YouTube evaluates content quality signals at scale for recommendations. Google Shopping scores offers against price and reliability criteria in one pass.

Early adopters run parallel policy checks across emails, photos, and multi-page PDFs. Operations teams score call recordings for compliance without a separate transcription step. Engineering teams grade visual issue severity and reduce false alarms.

Because the input is billed once, you can ask dozens of related questions about the same document or video at almost no extra cost. Confidence scores let you auto-clear high-certainty cases and route uncertain ones to humans.

For agent workflows, pair it with generative models such as Gemini Helium. Use Decision 2 for fast tool selection or routing, then hand complex planning to a larger model. See our guide on [using Gemini Helium for faster coding and agents](/blog/gemini-helium-guide/) for complementary patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable results

Write clear, self-contained instructions. The model does not see question keys or other questions in the same request. Test edge cases in the Decisions API Playground before shipping.

Start with a small number of questions and expand. Monitor confidence scores; low-confidence answers often need human review. For long documents, stay under the 262K token input limit or split the content.

Context caching and the Batch API are not supported, so repeated identical inputs are billed fully each time. Use the free tier for prototyping and switch to paid for production data.

## Conclusion

Gemini Decision 2 gives developers a fast, low-cost way to score fixed questions over multimodal inputs. It returns probabilities instead of text, so you avoid output token charges and parsing errors. Available now in AI Studio and the Decisions API, it is useful for routing, moderation, quality checks, and agent guardrails.

Start with the official Playground, run the Python examples above, and measure latency on your own data. For the latest model card and migration notes from Decision 1, check Google’s documentation.

**Sources**

- Blog.google: Gemini Decision 2: A frontier decision model (December 15, 2026)
- Google AI Studio: Decisions API documentation and Playground
- Google Cloud: Decisions API overview and developer guide
- Artificial Analysis Decision Index
