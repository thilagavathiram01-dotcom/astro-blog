---
title: "How to Use Gemini Decisions API for Fast Multimodal Choices"
description: "Step-by-step guide to the Gemini Decisions API and gemini-decision-1 for yes/no, choice, and scoring decisions on text, images, audio, and PDFs."
pubDate: 2026-12-13T10:00:00
heroImage: "https://images.unsplash.com/photo-1763568258492-9569a0af2127?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Developers often need a fast yes, a category, or a score. Full language model generation adds latency and output-token cost for these closed-set tasks. Google released the Gemini Decisions API on November 11, 2026. It is powered by the new Gemini Decision 1 model (gemini-decision-1) and returns calibrated probabilities in a single forward pass.

This guide shows how to get an API key, call the endpoint from Python, mix the three question types, and apply the results in production. The API evaluates up to 1,000 independent questions against one shared multimodal input of text, images, audio, video, or PDFs.

## Why the Decisions API exists

Token-by-token decoding is the slow and expensive part of generative models. Gemini Decision 1 skips decoding. It scores your candidate options and returns probabilities plus a confidence score (0 to 1). Median model compute stays between 50 and 100 ms, with end-to-end latency of 150 to 250 ms. Output tokens are free. Shared input is billed once at $0.10 per 1M tokens no matter how many questions you attach.

Google reports the model leads benchmarks for agent routing, ranking, and multimodal understanding, with the lowest calibration error in the suite. Teams inside Google already use it for model routing in Gemini Notebook, emoji selection, and safety checks.

For Android apps that need the same pattern offline, see our guide on the [on-device ML Kit GenAI Decisions API](/blog/add-on-device-decisions-ml-kit-genai/).

![Laptop screen showing code with a colorful background](https://images.unsplash.com/photo-1763568258492-9569a0af2127?auto=format&fit=crop&w=800&q=80)

## Get an API key and set up the client

Open Google AI Studio, sign in, and create an API key under the API Keys page. Store it in an environment variable. Install or upgrade the google-genai package to version 3.2 or later. The Decisions API currently requires the v1beta endpoint.

```python
pip install -U google-genai
export GEMINI_API_KEY="your-key-here"
```

Create the client with the beta version flag:

```python
from google import genai
import os

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"],
    http_options={"api_version": "v1beta"},
)
```

You can also try the official Decisions Playground, Doorstep Parcels, Speed Sketch, and Find the Zoo Keeper demos inside Google AI Studio before writing code.

## Call the API with three question types

Pass one shared input and a dictionary of questions. The three supported types are:

- **noul**: yes/no probability that a condition holds
- **choice**: pick one option from 2 to 255 candidates and return probabilities for every option
- **score**: grade against an ordered rubric and return a continuous weighted score

Here is the official example that checks a breakroom photo plus a text note:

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
print(result)
```

The response contains the selected answer or score, the probability distribution, and a confidence value for every question. Use the confidence score to route low-confidence cases to a human reviewer or a full generative model.

![Developer working at a desk with multiple screens and headphones](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Practical patterns and production tips

Start with a single noul question as a gate. If the probability and confidence both exceed your threshold, proceed. Otherwise fall back. Batch related questions on the same input to keep latency flat and input cost low.

Tune image and video resolution to control token cost. The model accepts up to 256K tokens of shared input. Questions are independent, so adding or removing one never changes the scores of the others.

Ecosystem support is already available through OpenRouter, LangChain, Vercel AI SDK, LiteLLM, and the official google-genai SDKs. A free tier exists in Google AI Studio for prototyping.

Watch the video below for a full walkthrough of the three question types and side-by-side comparison against a regular Gemini model.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-On9ZKGiMfA"
    title="Gemini Decision 1: You Don’t Need an LLM to Make a Decision"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini Decisions API turns closed-set multimodal checks into a low-latency, zero-output-token primitive. Get an API key, install google-genai 3.2+, and send one shared input with as many noul, choice, or score questions as you need. Use the returned probabilities and confidence scores to route, gate, or grade without waiting for generated text.

## Sources

- [Gemini Decisions API announcement](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api)
- [Google AI Studio Decisions Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true)
- [Codelab: Getting Started with the Gemini Decisions API](https://codelabs.developers.google.com/getting-started-with-gemini-decisions-api)
