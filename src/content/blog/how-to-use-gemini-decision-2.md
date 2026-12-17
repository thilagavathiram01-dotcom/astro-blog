---
title: "How to Use Gemini Decision 2 for Fast Decisions"
description: "Practical guide to Gemini Decision 2 and the Decisions API: yes/no, choice, and score questions on text, images, audio, video, or PDFs with code examples."
pubDate: 2026-12-17T18:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It scores 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1, and returns calibrated probabilities in 120-170 ms. You pay $0.10 per million input tokens and nothing for output.

Unlike generative models that write tokens one by one, a decision model takes one shared input and fixed questions, then scores every option in a single pass. You can evaluate up to 1,000 yes/no, choice, or score questions against the same text, image, audio, video, or PDF.

This guide shows how to access it, what the three question types return, and how to call the Decisions API with the official Python SDK.

## What Gemini Decision 2 Does Differently

Gemini Decision 2 improves accuracy on multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding, and native multimodal tasks. It supports inputs up to 262,144 tokens and evaluates questions without generating any output tokens.

Teams at Google already use it for YouTube content quality signals and Shopping offer ranking. Early adopters run parallel policy checks on chat threads, score audio call quality, and grade visual issues from images or video.

You can try it today in Google AI Studio (including a no-cost tier for prototyping) and via public preview in Gemini for business.

![Analytics dashboard showing data visualization](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Get Access and Set Up

1. Sign in to [Google AI Studio](https://aistudio.google.com/) and create an API key.
2. Install the latest SDK: `pip install -U google-genai` (version 3.2 or later).
3. Set the environment variable `GEMINI_API_KEY` to your key.
4. In code, create the client with `http_options={"api_version": "v1beta"}`.

The model ID is `gemini-decision-2`. It only works on the Decisions endpoint. Calling generateContent or the Interactions API against it returns an error.

Enterprise teams can also access it through Gemini for business on Google Cloud with the same pricing.

## The Three Question Types

Every request sends one shared `input` and a map of named questions. Answers come back under the same keys with a value and a confidence score from 0 to 1.

- **noul** (yes/no): Returns a probability from 0 to 1 that the condition is true, plus confidence. Use for binary checks like "Is this item damaged?" or "Does the contract have a signature?"
- **choice**: Selects one option from 2 to 255 candidates. Returns the winning key, a probabilities map, and confidence. Add an "other" option when needed.
- **score**: Rates against 2 to 255 ordered rubric levels. Returns a numeric score and confidence. Use for intensity, severity, or quality grading.

Keep each question atomic. Combine results with ordinary if statements in your code.

## Code Example: Multimodal Decision

Here is the official pattern from Google for evaluating a video with all three question types in one call:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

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

print("has_fire:", round(result.answers["has_fire"].noul, 2))
print("format:", result.answers["format"].choice)
intensity = result.answers["action_intensity"]
print(f"intensity={intensity.score:.2f} confidence={intensity.confidence:.2f}")
```

You can replace the video URI with text, an image, audio, or a PDF document. The shared input is billed once no matter how many questions you attach.

For images and video, set `resolution` to `low`, `medium`, or `high` (or `ultra_high` on images) to control token spend.

## Practical Tips

Use confidence scores to route low-confidence cases to a human or a generative model. Because output tokens are always zero, this is far cheaper than asking a full Gemini model to classify the same inputs repeatedly.

Batch related checks: one request can score a PDF contract for signature presence, clause completeness, and risk level at the same time. YouTube uses similar patterns for recommendation quality signals.

If you already use Decision 1, update the model name to `gemini-decision-2` and review the [calibration migration notes](https://aistudio.google.com/docs/decisions-api#calibration-migration).

The model integrates with OpenRouter, LangChain, Vercel AI SDK, LiteLLM, Pydantic AI, Pipecat, LiveKit, and OpenCode.

For related Gemini developer practices, see our [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

![Circuit board close-up representing technology](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Limitations and Safety

Gemini Decision 2 does not support thinking, system instructions, structured output, context caching, or RAG. It is available only through the Decisions API. Rate limits and quotas follow standard Gemini platform rules.

All outputs include the usual Google safety filters. Review high-stakes decisions (legal, medical, financial) with human oversight, especially while the model is in preview on the enterprise side.

## Conclusion

Gemini Decision 2 gives developers a fast, low-cost way to run hundreds of structured checks on multimodal inputs in one call. Start in Google AI Studio with the free tier, then move the same code to production.

Grab an API key, copy the Python example above, and replace the video with your own content. The Decisions API documentation has full schemas and REST examples if you prefer other languages.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google, 15 December 2026
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api) — Google AI for Developers
- [Gemini Decision 2 model page](https://aistudio.google.com/docs/models/gemini-decision-2) — Google AI Studio
- [Getting started with the Gemini Decisions API](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api) — Google AI Studio
- [Decisions API overview](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) — Google Cloud
