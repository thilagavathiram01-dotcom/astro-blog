---
title: "How to Use Gemini Decision 2 for Fast Multimodal Scoring"
description: "Score yes/no, choice, and rubric questions over text, images, audio, video, or PDFs with Gemini Decision 2 in 120-170 ms."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer"]
noindex: false
---

Most generative models write answers token by token. Gemini Decision 2 skips the writing. It evaluates up to 1,000 closed-set questions against one shared multimodal input and returns calibrated probabilities in a single pass.

Google released Gemini Decision 2 on December 15, 2026. It scores 79 on the Artificial Analysis Decision Index, up 13 points from Gemini Decision 1, and cuts end-to-end latency to 120-170 ms. Pricing stays at $0.10 per million input tokens with zero output tokens billed. You can try it now in Google AI Studio (no-cost tier for prototyping) and in public preview via Gemini for business.

This guide shows how to set it up, make your first calls, handle multimodal inputs, and apply it to real routing and compliance tasks.

## Set up Google AI Studio and the SDK

Open [Google AI Studio](https://aistudio.google.com) and create an API key if you do not already have one. The Decisions API requires the google-genai SDK version 3.2 or later.

Install it with:

```bash
pip install -U google-genai
```

Set your key as an environment variable:

```bash
export GEMINI_API_KEY=your-key-here
```

The client must target the v1beta API version. That is the only place the Decisions endpoint lives today.

![Laptop screen showing lines of code in a dark editor](https://images.unsplash.com/photo-1763568258330-039d2f3dfc76?auto=format&fit=crop&w=800&q=80)

## Make your first Decision 2 call

A request has three parts: the model name, the shared input, and a map of questions. Question keys are arbitrary. Answers come back under the same keys.

Here is a minimal Python example that checks a support message for damage and routes it:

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
        "queue": {
            "type": "choice",
            "instructions": "Which support queue should handle this message?",
            "criteria": {
                "billing": "Payment, invoice, or refund questions.",
                "shipping": "Delivery or tracking issues.",
                "returns": "Damaged, missing, or wrong items.",
            },
        },
    },
)

print(result.answers["is_damaged"].noul)
print(result.answers["queue"].choice)
```

The `noul` type returns a probability between 0 and 1. The `choice` type returns the top option plus probabilities for every option. A third type, `score`, evaluates ordered rubric levels and returns a weighted score plus confidence.

You can ask all three types in one request. The shared input is billed only once, no matter how many questions you attach.

## Handle multimodal inputs

Gemini Decision 2 accepts text, images, audio, video, and PDFs natively. Pass them as a list of content blocks. For video and images you can set resolution to control token cost.

```python
result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {
            "type": "video",
            "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
            "mime_type": "video/mp4",
            "resolution": "low",
        }
    ],
    questions={
        "has_fire": {
            "type": "noul",
            "instructions": "Does the video show fire or flames?",
        },
        "intensity": {
            "type": "score",
            "instructions": "Rate the visual intensity of any action.",
            "criteria": {
                "low": "Calm or static scene.",
                "medium": "Moderate movement or action.",
                "high": "Intense or dramatic action.",
            },
        },
    },
)
```

PDFs work the same way. Upload via the Files API for large documents or pass a public URL. The model handles up to 256K tokens of context, so long contracts or chat histories stay in one call.

![Close-up of a printed circuit board with gold pathways](https://images.unsplash.com/photo-1617839625591-e5a789593135?auto=format&fit=crop&w=800&q=80)

## Use it for routing and compliance

Decision models shine when you need many independent checks on the same material. YouTube already uses the Decisions API to score content quality signals for recommendations. Google Shopping uses it to evaluate buyer preferences against offers.

For your own systems:

- Route support tickets by scoring urgency, topic, and required skill in one pass.
- Flag unsigned contracts by checking dozens of PDF agreements against a signature rule.
- Gate agent tool calls by scoring whether the current screen or document meets a policy.
- Grade technical answers against a rubric without generating new text.

Because output tokens are free and latency stays under 200 ms, you can run these checks on every request instead of sampling.

If you are already on Gemini Decision 1, update the model name to `gemini-decision-2`. The request shape is unchanged. Google published a migration guide in the Decisions API docs.

## Tips for production use

Keep question instructions short and criteria mutually exclusive. Vague criteria produce lower confidence scores.

Use the confidence field to decide when to escalate to a human or a generative model. High-confidence answers can drive automation. Low-confidence answers can fall back to a chat model or a person.

Batch related questions on the same input. Shared context is billed once, so more questions usually lower the cost per decision.

For high-volume traffic, consider Priority PayGo on Google Cloud if standard capacity is not enough. During preview, data residency is not guaranteed on the us or eu endpoints.

Pair Decision 2 with ordinary generative models for the final action. Let the decision model choose the path, then hand the chosen option to a chat model only when you need generated text. Our earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) covers patterns that work well alongside this scoring layer.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google, 15 December 2026
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api) — Google AI Studio
- [Gemini Decision 2 model card](https://aistudio.google.com/docs/models/gemini-decision-2) — Google AI Studio
- [Decisions API developer guide](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions/developer-guide) — Google Cloud
- [Artificial Analysis Decision Index](https://artificialanalysis.ai) — Independent benchmark results cited by Google
