---
title: "How to Use the Gemini Decisions API for Fast Choices"
description: "Step-by-step guide to the Gemini Decisions API. Evaluate yes/no, choice, and score questions on multimodal inputs with zero output tokens and low latency."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Most AI calls generate text you then parse. When your code only needs a yes/no check, a single choice from a list, or a rubric score, that extra generation adds latency and cost. On November 11, 2026, Google released the Gemini Decisions API powered by the gemini-decision-1 model.

The endpoint scores up to 1,000 independent questions against one shared multimodal input in a single forward pass. It returns calibrated probabilities and confidence scores with zero output tokens billed. End-to-end latency stays in the 150-250 ms range for typical requests.

![Analytics dashboard showing charts and metrics on a screen](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## What the Decisions API Does

Gemini Decision 1 processes text, images, audio, video, and PDFs up to a 262,144-token context window. You supply one shared input plus a map of questions. The model scores every question without decoding text tokens.

Three question types exist:

- **noul** (yes/no): Returns the probability that the condition holds, between 0.01 and 0.99, plus a confidence score.
- **choice**: Selects one winner from 2 to 255 options and returns normalized probabilities for all of them.
- **score**: Rates against an ordered rubric of 2 to 255 levels and returns a continuous weighted score plus per-level probabilities.

Every answer includes a confidence value from 0 to 1 so you can route uncertain cases to a human or fallback model. Pricing is $0.10 per million input tokens with $0 for output. The shared input is billed once regardless of how many questions you attach.

## Setup and First Request

Install or update the Google GenAI SDK to version 3.2 or later. Create a client with the v1beta API version and an API key from Google AI Studio. A no-cost tier is available for prototyping.

Here is a minimal yes/no check on a customer message:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-1",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
    },
)

answer = result.answers["is_damaged"]
print(f"P(yes)={answer.noul:.2f} confidence={answer.confidence:.2f}")
```

The response contains an answers map keyed by your question IDs and a usage block that always shows zero output tokens.

## Multimodal Example with All Three Types

You can mix modalities in the shared input and evaluate different question types in one call. The official announcement uses a breakroom photo plus a text note:

```python
result = client.decisions.create(
    model="gemini-decision-1",
    input=[
        {
            "type": "image",
            "uri": "https://storage.googleapis.com/generativeai-downloads/images/spill.jpg",
            "mime_type": "image/jpeg",
        },
        {
            "type": "text",
            "text": "Breakroom counter check before the 9 AM client meeting.",
        },
    ],
    questions={
        "has_spill": {
            "type": "noul",
            "instructions": "Is there an uncleaned liquid spill on the counter?",
        },
        "next_action": {
            "type": "choice",
            "instructions": "Which cleanup action fits the scene?",
            "criteria": {
                "wipe_with_cloth": "Small counter spill with a cloth or towel already nearby.",
                "dispatch_janitorial": "Large floor hazard, broken glass, or active leak.",
                "ready_for_meeting": "Counter is clean and ready.",
            },
        },
        "severity": {
            "type": "score",
            "instructions": "Rate the severity of the counter mess.",
            "criteria": [
                "Clean and ready.",
                "Minor localized spill.",
                "Major spill or safety hazard.",
            ],
        },
    },
)
```

You can also pass media through the Files API, HTTPS URLs, or inline base64 (up to 100 MB per request, 50 MB for PDFs). YouTube URLs and direct gs:// Cloud Storage URIs are not accepted.

![Developer coding on a laptop with code visible on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical Tips

Use noul for policy or safety gates, choice for routing or tool selection, and score for grading or ranking. Keep the most frequent tools or rules undeferred if you also use tool retrieval, and let the Decisions API handle the bounded checks.

Measure latency on your own traffic. Google reports median model compute of 50-100 ms that stays nearly flat from 1 to 100 questions. Because there are no output tokens and no thinking tokens, the cost stays predictable.

The API currently runs only on the Gemini Developer API (v1beta). Context caching, the Batch API, and Flex/Priority inference are not supported, so repeated identical inputs are billed fully each time. Ecosystem support is rolling out to LangChain, Vercel AI SDK, LiteLLM, Pydantic AI, and others.

If you already slice large files before sending them to Gemini, the Decisions API pairs well with that pattern: inspect only the relevant pages or frames, then run many checks in one low-latency call. See our guide on [Gemini API file slicing](/blog/gemini-api-file-slicing-guide/) for the complementary controls.

## Watch a Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/oX4VKtH6NsM"
    title="Gemini Decisions API: Google's First System 1 Model | Explained with Full Demo"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini Decisions API removes the need to generate and parse text when you only need a closed-set decision. You get calibrated probabilities, confidence scores, multimodal inputs, and zero output-token cost in a single fast request. It is available today through the Gemini API in Google AI Studio.

Start by testing a simple noul or choice question in the Decisions Playground. Then move the same pattern into your routing, policy, or grading code. The token and latency savings appear on the first production call.

**Sources**

- [Gemini Decisions API: Fast, calibrated multimodal decisions](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) (November 11, 2026)
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api)
- [Gemini Decision 1 model page](https://aistudio.google.com/docs/models/gemini-decision-1)

Ready to replace brittle text parsing with direct decisions? Grab an API key and try the playground today.
