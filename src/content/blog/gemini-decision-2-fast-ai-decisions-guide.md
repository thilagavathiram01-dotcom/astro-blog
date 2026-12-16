---
title: "Using Gemini Decision 2 for Fast AI Decisions in Apps"
description: "How to integrate Gemini Decision 2 via the Decisions API for low-latency multimodal yes/no, choice, and scoring decisions in production apps."
pubDate: 2026-12-16T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "ai"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. The model scores 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1, and delivers end-to-end latency of 120-170 ms. It accepts text, images, audio, video, and PDFs up to a 256K token context and returns calibrated probabilities with zero output tokens billed.

Unlike generative models that decode text token by token, Decision 2 evaluates up to 1,000 fixed questions against one shared input in a single forward pass. Teams at YouTube and Google Shopping already use the Decisions API for quality signals and offer ranking. External developers can access it today through Google AI Studio and in public preview via Gemini for business at $0.10 per million input tokens.

This guide shows how to call the Decisions API with Gemini Decision 2, handle the three question types, and apply the results in application logic.

## Why use a decision model

Generative models excel at open-ended text but add latency and parsing fragility when your code only needs a binary check, a category, or a numeric score. Decision models skip generation entirely. The shared input is processed once. Each question returns a probability and confidence score that your code can branch on immediately.

Gemini Decision 2 improves multi-step reasoning, long-context accuracy, rubric scoring, multilingual understanding, and native multimodal performance over Decision 1. noul probabilities now span the full 0 to 1 range. Confidence on score questions accounts for probability spread.

For Android or Firebase-based apps that already call other Gemini models, Decision 2 fits as a fast routing or validation layer before heavier generative calls. See our earlier guide on [adding Gemini 4 Carbon to Android with Firebase AI Logic](/blog/add-gemini-4-carbon-android-firebase-ai-logic/) for full generative workflows.

![Analytics dashboard showing data metrics](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Set up the client

Install the latest Google GenAI SDK (version 3.2 or later):

```bash
pip install -U google-genai
```

Create a client that targets the v1beta endpoint:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
```

Obtain an API key from Google AI Studio. The same key works for the Decisions endpoint.

## Call decisions.create()

Pass the model name, shared input, and a dictionary of questions. Each question needs a type and instructions. Optional criteria refine the scoring.

Here is a support-ticket example that mixes all three types:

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
            "instructions": "Which queue should handle this?",
            "criteria": {
                "replacements": "Damaged, missing, or wrong items.",
                "billing": "Payment or refund issues.",
                "general": "Product questions and account updates.",
            },
        },
        "urgency": {
            "type": "score",
            "instructions": "How urgent is this request?",
            "criteria": [
                "Low: can wait 48 hours.",
                "Medium: resolve within one business day.",
                "High: immediate action required.",
            ],
        },
    },
)

damaged = result.answers["is_damaged"]
print(f"P(damaged)={damaged.noul:.2f} confidence={damaged.confidence:.2f}")
print(result.answers["queue"].choice)
print(result.answers["urgency"].score)
```

The response contains typed answers under the keys you supplied, plus usage metadata. Output tokens are always zero.

## Multimodal inputs

Input can be a plain string or a list of content blocks. Supported blocks include text, image, audio, video, and PDF. For video, set resolution to "low" when fine detail is unnecessary:

```python
result = client.decisions.create(
    model="gemini-decision-2",
    input=[{
        "type": "video",
        "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
        "mime_type": "video/mp4",
        "resolution": "low",
    }],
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
    },
)
```

Images and PDFs follow the same block format. You can mix modalities in one request. The shared input is billed once regardless of how many questions you attach.

![Abstract circuit board representing technology](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Handle answers in code

Use the returned probabilities and confidence to decide next steps. High-confidence results can trigger automation. Low confidence can route to a human reviewer or a deeper generative model.

```python
a = result.answers
if a["is_damaged"].noul > 0.9 and a["queue"].confidence > 0.7:
    action = a["queue"].choice
else:
    action = "human_review"
```

For score questions, the score is a probability-weighted average of level indices. Inspect the per-level probabilities when the expected value sits between levels.

## Tips for production

Keep questions narrow and independent. Combine answers with ordinary conditionals in your application code rather than asking compound questions.

Set confidence thresholds based on your risk tolerance. Decision 2's expanded probability range means you may need to recalibrate thresholds if you migrate from Decision 1.

Monitor input token usage. Context windows reach 256K tokens, but larger inputs increase cost even though the input is billed only once per request.

Test with the Decisions API Playground in Google AI Studio before wiring the calls into production. For enterprise workloads, the public preview on Gemini for business uses the same model via Google Cloud endpoints.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a specialized, low-latency endpoint for closed-set judgments across text and multimodal inputs. At the same $0.10 per million input tokens as Decision 1 and with zero output cost, it is practical for high-volume routing, moderation, quality scoring, and agent tool selection. Update your model string to gemini-decision-2, adjust any probability bounds in client parsers, and start evaluating questions in a single API call.

**Sources**

- Blog.google: Gemini Decision 2: A frontier decision model (December 15, 2026)
- Google AI Studio: Decisions API documentation
- Artificial Analysis Decision Index scores referenced in the announcement
