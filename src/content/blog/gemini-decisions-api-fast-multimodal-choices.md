---
title: "How to Use the Gemini Decisions API for Fast Multimodal Choices"
description: "Step-by-step guide to the Gemini Decisions API: run yes/no, choice, and score decisions on text, images, audio, and PDFs with low latency and zero output tokens."
pubDate: 2026-11-30T15:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Developers often waste tokens and time asking generative models for simple classifications. The Gemini Decisions API, launched November 11 2026, solves this with a dedicated endpoint powered by the gemini-decision-1 model.

It evaluates up to 1,000 independent questions against one shared multimodal input in a single forward pass. Latency stays in the 150-250 ms range end-to-end, and you pay only for input tokens at $0.10 per million with zero output tokens billed.

This guide shows how to call it from Python, mix question types, handle multimodal inputs, and apply confidence thresholds for production routing.

## What the Decisions API actually returns

Gemini Decision 1 does not generate free-form text. It scores closed-set options and returns probabilities plus a confidence score between 0 and 1.

Three question types exist:

- **noul** (yes/no): probability that a condition holds, typically between 0.01 and 0.99.
- **choice**: selects among 2-255 options and returns the winner plus normalized probabilities for every candidate.
- **score**: grades against an ordered rubric starting at 0 and returns a continuous weighted score plus per-level probabilities.

The shared input (text, image, audio, video, or PDF up to 256K tokens) is billed once no matter how many questions you attach. Each question only adds its own instruction and criteria tokens.

![Abstract AI technology visualization](https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=800&q=80)

## Install the client and make your first call

Install the official Google GenAI Python SDK if you have not already:

```bash
pip install -U google-genai
```

Set your API key as an environment variable, then create a client that targets the v1beta endpoint:

```python
from google import genai
import os

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"],
    http_options={"api_version": "v1beta"}
)
```

A minimal text-only example routes a support ticket:

```python
result = client.decisions.create(
    model="gemini-decision-1",
    input="Where is my order #19028? It still has not arrived.",
    questions={
        "department": {
            "type": "choice",
            "instructions": "Which queue should handle this message?",
            "criteria": {
                "order_status": "Tracking or delivery questions.",
                "billing": "Charges, refunds, or invoices.",
                "other": "Anything else."
            }
        },
        "urgent": {
            "type": "noul",
            "instructions": "Does the customer indicate the issue is urgent?"
        }
    }
)

print(result.answers["department"])
print(result.answers["urgent"].noul)
```

The response object contains an `answers` dictionary. For choice questions you receive the selected option and probabilities; for noul you receive the raw probability. Your code decides the threshold (for example, auto-handle only if noul >= 0.80).

## Combine text and image inputs

The input field accepts the same Content blocks used by the Interactions API. Pass a list that mixes types. The official spill example demonstrates all three question types against one image plus a text note:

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
                "wipe_with_cloth": "Small counter spill with a cloth nearby.",
                "dispatch_janitorial": "Large floor hazard or broken glass.",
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

You can adjust image or video resolution (low, medium, high) inside the content block to trade visual detail for lower token cost. Audio and PDF inputs work the same way; the model processes them natively without a separate transcription or OCR step.

![Circuit board close-up representing model routing](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Production patterns that teams already use

Google’s own products treat the Decisions API as a low-latency control plane:

- Gemini Notebook routes each query to the right model tier and thinking level in milliseconds, cutting latency up to 40 % on everyday requests.
- Stitch’s rapid canvas experiment generates playable wireframes and applies voice or tap edits almost instantly.
- CC picks emoji reactions from more than 200 options in a fraction of a second.
- Search uses it as a safety layer that detects adversarial content inside the latency budget.

A practical agent pattern is model routing. Ask one choice question whose options are the model names or thinking levels you support. Use the returned probability to decide whether to fall back to a human or a stronger model when confidence is low.

You can also run safety gates in parallel. Send a shared user message and attach separate noul questions for prompt-injection risk, leaked secrets, and toxicity. Your code inspects the highest-risk score first and blocks or escalates before any downstream action.

## Tips for reliable results

Write criteria that are mutually exclusive and cover the expected distribution of real traffic. Adding an explicit “other” or “none of the above” option reduces forced misclassifications.

Tune thresholds on a labeled sample of your own data rather than using a universal 0.5 cutoff. The API returns raw probabilities; the cutoff lives in your application.

Because the input is billed once, batch related questions into a single request. Measure input-token counts with `result.usage` to confirm savings versus a generative call that would produce explanatory text.

Prefix caching still works. The shared input stays at the start of the prompt, so later turns that only change the questions reuse the cache.

## Watch a walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-On9ZKGiMfA"
    title="Gemini Decision 1: You Don’t Need an LLM to Make a Decision"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## When to choose Decisions over a generative call

Use the Decisions API when the output space is known in advance and you need speed or cost predictability. Tool selection, policy checks, content grading, and routing all fit. Keep a generative model for open-ended reasoning, drafting, or tasks that require explanations.

Pair this with other Gemini features such as [file slicing for large documents](/blog/how-to-use-file-slicing-in-the-gemini-api-for-lower-token-costs/) or tool retrieval when your agent library grows.

## Sources

- Google blog: Introducing the Gemini Decisions API (November 11 2026)
- Google AI Studio documentation: Decisions API overview and code samples
- Official pricing and model page for gemini-decision-1
