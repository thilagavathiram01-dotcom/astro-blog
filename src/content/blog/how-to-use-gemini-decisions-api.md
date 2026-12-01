---
title: "How to Use the Gemini Decisions API for Fast Choices"
description: "Learn how to call the Gemini Decisions API with Python. Score yes/no, choice, and rubric questions on text, images, audio, video, or PDFs in one pass."
pubDate: 2026-12-01T10:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Agents that need to route tickets, check policies, or grade content often waste time and tokens generating full text answers when a simple probability would do. Google released the Gemini Decisions API on November 11, 2026, powered by the new Gemini Decision 1 model. It scores up to 1,000 closed-set questions against one shared multimodal input in a single forward pass.

You pay only for input tokens at $0.10 per million, with zero output tokens billed. Latency stays in the 150-250 ms range end-to-end. This guide walks through setup, the three question types, a complete Python example, and practical tips for production use.

## What the Decisions API does

Gemini Decision 1 does not generate prose. It returns calibrated probabilities and confidence scores for bounded choices. The input can combine text, images, audio, video, and PDFs up to a 256K token context. You attach up to 1,000 independent questions of three kinds:

- **noul**: Yes/no probability that a condition holds.
- **choice**: Select from 2 to 255 options and receive normalized probabilities for each.
- **score**: Grade against an ordered rubric and receive a continuous weighted score plus per-level probabilities.

Every answer includes a confidence value from 0 to 1 so your code can route uncertain cases to a human or fallback model. The shared input is billed once per request no matter how many questions ride on it. Google reports nearly 5x lower cost than Gemini 3.5 Flash-Lite on the same benchmark suite because there are no output tokens.

The feature is available now through the Gemini Developer API (v1beta) in Google AI Studio. A no-cost tier exists for prototyping. Vertex AI support is listed as coming soon.

![Abstract visualization of data flowing through neural network layers](https://images.unsplash.com/photo-1665690399857-9de8bbbeb108?auto=format&fit=crop&w=800&q=80)

## Set up the client

Install the official SDK and create an API key in Google AI Studio:

```bash
pip install -U google-genai
export GEMINI_API_KEY="your-key-here"
```

The Decisions API requires the v1beta endpoint:

```python
from google import genai

client = genai.Client(
    api_key="your-key-here",  # or set GEMINI_API_KEY
    http_options={"api_version": "v1beta"},
)
```

## Call the three question types

The official quickstart mixes all three against one image-plus-text input. Here is a simplified version you can adapt:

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

print(result.answers["has_spill"].probability)
print(result.answers["next_action"].choice)
print(result.answers["severity"].score)
```

The model processes the shared input once, then scores every question in parallel. You branch in code on the returned numbers instead of parsing generated text.

## Practical support-ticket router

A common production pattern is routing customer messages. Send one email body and ask several questions at once:

```python
message = "The blue mug I ordered on Monday arrived cracked on Wednesday. Please refund 40 dollars."

result = client.decisions.create(
    model="gemini-decision-1",
    input=message,
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
        "wants_refund": {
            "type": "noul",
            "instructions": "Is the customer requesting a refund?",
        },
        "queue": {
            "type": "choice",
            "instructions": "Which support queue should handle this message?",
            "criteria": {
                "billing": "Payment, invoice, or refund questions.",
                "replacements": "Damaged, missing, or wrong items.",
                "general": "Product questions and account issues.",
            },
        },
        "urgency": {
            "type": "score",
            "instructions": "Rate how urgent the request is.",
            "criteria": [
                "Low - can wait.",
                "Medium - respond today.",
                "High - respond within the hour.",
            ],
        },
    },
)

# Example routing logic
if result.answers["is_damaged"].probability > 0.8 and result.answers["wants_refund"].confidence > 0.9:
    route = "replacements"
else:
    route = result.answers["queue"].choice

print(f"Route to {route} (urgency score: {result.answers['urgency'].score})")
```

Because the input is billed once, adding more questions costs almost nothing extra. Google uses the same pattern inside Gemini Notebook for real-time model routing and inside Stitch for rapid design iteration.

![Lines of programming code on a dark screen](https://images.unsplash.com/photo-1791486531215-54a15bf1bc17?auto=format&fit=crop&w=800&q=80)

## Tips for reliable production use

- Always check the confidence score. Values below 0.7 often benefit from a generative fallback or human review.
- Keep criteria descriptions short and mutually exclusive for choice questions. Overlapping options lower calibration.
- Prefer the Decisions API for high-frequency branching (routing, policy gates, grading). Reserve full Gemini models for open-ended generation.
- The shared input is not cached across requests, so repeated identical inputs are billed fully each time. Batch related questions into one call.
- Multimodal inputs work out of the box. Pair a PDF claim with damage photos or a call recording with account metadata in the same input list.
- Pin the google-genai SDK version while the endpoint is in preview. Schema details may still shift before general availability.

If you are already using file slicing or Tool Retrieval, the Decisions API slots in cleanly as a low-latency control plane. See our earlier guide on [file slicing controls in the Gemini API](/blog/how-to-use-file-slicing-controls-gemini-api/) for complementary cost-saving patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-On9ZKGiMfA"
    title="Gemini Decision 1: You Don’t Need an LLM to Make a Decision"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini Decisions API turns closed-set judgments into a fast, cheap, and calibrated primitive. One shared multimodal input, up to a thousand questions, zero output tokens, and probabilities your code can trust. Start with a single routing or policy check in Google AI Studio, measure latency and cost against your current generative calls, then expand the question set.

Teams inside Google already use it for model routing, emoji selection, and safety layers. The same pattern works for any agent that spends cycles deciding before it starts generating.

## Sources

- Google blog: Gemini Decisions API: Fast, calibrated multimodal decisions (November 11, 2026)
- Google AI Studio documentation: Decisions API overview and model page for gemini-decision-1
- Official Python SDK examples and playground demos in Google AI Studio
