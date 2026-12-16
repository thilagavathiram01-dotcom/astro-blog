---
title: "Gemini Decision 2: Fast Multimodal Decisions Guide"
description: "Learn how to use Gemini Decision 2 and the Decisions API for fast yes/no, choice, and score decisions on text, images, audio, video, and PDFs with zero output tokens."
pubDate: 2026-12-16T20:00:00
heroImage: "https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "google"]
noindex: false
---

When your code needs a yes, a category, or a score instead of a paragraph, waiting for a generative model to write and then parsing the text adds latency and cost. Gemini Decision 2 solves this by scoring fixed questions in one forward pass and returning calibrated probabilities.

Released on December 15, 2026, Gemini Decision 2 ties for the top score of 79 on the Artificial Analysis Decision Index. It improves on Gemini Decision 1 with better long-context reasoning, multimodal accuracy, and lower latency of 120-170 ms end-to-end. Pricing stays the same: $0.10 per 1M input tokens and $0 for output tokens. A free tier is available in Google AI Studio for prototyping.

![Laptop screen showing AI code editor interface](https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=800&q=80)

## What Gemini Decision 2 Does

Unlike generative models that decode text token by token, Decision 2 takes one shared input and a map of up to 1,000 independent questions. It returns probabilities for each option or level without generating any text. Shared input can combine text, images, audio, video, and PDFs up to 262,144 tokens. The input is billed once per request no matter how many questions you attach.

Three question types cover common decision needs:

- **noul** (yes/no): Returns the probability that the statement is true, from 0 to 1.
- **choice**: Scores a fixed set of options (2-255) and returns the winner plus probabilities for every option.
- **score**: Rates against ordered rubric levels (2-255, recommend 2-10) and returns a probability-weighted expected score plus per-level probabilities.

Each answer also includes a confidence score from 0 to 1. Use confidence to decide when to act automatically versus escalate to a human or a generative model. For more on related on-device approaches, see our guide to [on-device decisions with ML Kit](/blog/add-on-device-decisions-ml-kit-genai/).

## Set Up and Make Your First Call

Install the Google GenAI SDK version 3.2 or later. Create an API key in Google AI Studio.

```bash
pip install -U google-genai
```

Set the key as an environment variable or pass it to the client. Then call the Decisions endpoint:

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
    },
)

answer = result.answers["is_damaged"]
print(f"P(yes)={answer.noul:.2f} confidence={answer.confidence:.2f}")
```

The response includes calibrated probabilities and usage metadata. Total output tokens is always 0. For yes/no questions on Decision 2, probabilities cover the full [0, 1] range, unlike the clipped 0.01-0.99 range on Decision 1. Update any client parsers that assume the old bounds.

## Run Multiple Questions in One Pass

Questions are independent and scored in parallel against the shared input. Latency stays nearly flat as you add more questions. Mix types freely.

```python
import json
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

order = {"order": {"id": "8821", "item": "headphones", "price_usd": 240}, "tier": "Gold"}
message = {"message": "Audio cuts out on the left earcup. Fix it today or I cancel my membership."}

result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {"type": "text", "text": json.dumps(order) + "\n"},
        {"type": "text", "text": json.dumps(message)},
    ],
    questions={
        "is_defect": {
            "type": "noul",
            "instructions": "Does the message describe a hardware defect?",
        },
        "next_action": {
            "type": "choice",
            "instructions": "What is the right resolution given tier and order?",
            "criteria": {
                "instant_refund": "Refund without return. Low value or clear fault.",
                "replacement_shipment": "Ship a replacement. Customer returns the original.",
                "troubleshooting_flow": "The issue may be fixable by the customer.",
                "human_escalation": "",
            },
        },
        "churn_risk": {
            "type": "score",
            "instructions": "How likely is the customer to churn if the issue is not resolved now?",
            "criteria": [
                "No churn signal",
                "Mild frustration",
                "Mentions alternatives",
                "Threatens to cancel",
            ],
        },
    },
)

a = result.answers
if a["is_defect"].noul > 0.9 and a["next_action"].confidence > 0.6:
    action = a["next_action"].choice
else:
    action = "human_escalation"

print(action, a["churn_risk"].score)
```

Combine answers in ordinary code with thresholds. Keep questions narrow and single-purpose. For dependent decisions, either make a second call or ask both and ignore the unused answer.

![Close-up of code syntax highlighting on a computer screen](https://images.unsplash.com/photo-1743090661053-3d1feb2beab7?auto=format&fit=crop&w=800&q=80)

## Multimodal Inputs

Pass images, audio, video, or PDFs in the input array. The model scores every question against the full multimodal context in one pass. Use the resolution parameter on media to control token spend.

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

This pattern works for inspecting delivery photos, scoring call recordings, checking PDF contracts for missing signatures, or routing based on screen state.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Production Use

Ask atomic questions and compose logic in code. Calibrated confidence lets you set thresholds that balance automation with accuracy. On Decision 2, noul can reach 0 or 1, and score confidence is spread-aware, so re-calibrate any thresholds carried over from Decision 1.

Shared input is billed once. Adding questions only adds their instruction and criteria tokens. For high-volume routing or quality gates, this keeps costs predictable. Teams at Google already use the API for YouTube content quality signals and Shopping offer ranking.

Start in the Decisions API Playground in Google AI Studio. The same endpoint is available in public preview on Gemini for business via Google Cloud. SDKs also integrate with LangChain, LiteLLM, Vercel AI SDK, and others.

## Conclusion

Gemini Decision 2 gives you a dedicated path for closed-set decisions that need to be fast, cheap, and reliable. Score up to a thousand questions against text, images, audio, video, or PDFs in one call, get calibrated probabilities, and branch in ordinary code. Prototype free in Google AI Studio, then move to production at $0.10 per million input tokens with zero output cost.

## Sources

- [Gemini Decision 2 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api)
- [Gemini Decisions API overview (Cloud)](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions)
- [Getting started with the Gemini Decisions API](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api)
