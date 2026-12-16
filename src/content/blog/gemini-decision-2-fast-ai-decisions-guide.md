---
title: "Using Gemini Decision 2 for Fast AI Decisions in Apps"
description: "Step-by-step guide to Gemini Decision 2 API for calibrated probability scores on text, images, audio, video, and PDFs. Faster multimodal decisions."
pubDate: 2026-12-16T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It returns probability scores instead of generated text. You ask fixed questions against shared input and get calibrated answers in one pass.

Unlike chat models that write token by token, Decision 2 evaluates yes/no, multiple-choice, or rubric questions directly. It supports text, images, audio, video, and PDFs. Latency drops to 120-170 ms. Pricing stays $0.10 per 1M input tokens with zero output cost.

Teams at Google already use it for YouTube quality signals and Shopping offer ranking. External developers scored over 30 billion decisions on the prior model. This update improves long-context, multimodal, and reasoning tasks.

## Why Use a Decision Model

Generative models excel at open-ended writing. Decision models handle closed-set scoring. You define the questions. The model returns probabilities you can threshold in code.

This fits routing, compliance checks, content grading, and agent tool selection. One request scores hundreds of questions against the same input. Shared context is billed once.

For Android or Firebase apps that already call Gemini, see our guide on [adding Gemini 4 models with Firebase AI Logic](/blog/add-gemini-4-carbon-android-firebase-ai-logic/).

![Analytics dashboard showing data metrics](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Get Started with the API

1. Create an API key in [Google AI Studio](https://aistudio.google.com/api-keys).
2. Install the Google GenAI SDK: `pip install google-genai` or the equivalent for JavaScript.
3. Point the client at the Decisions endpoint.

The model name is `gemini-decision-2`. A no-cost tier exists in AI Studio for testing.

Here is a Python example that scores a video for fire, format, and action intensity:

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

The response gives a probability for the yes/no question, the selected choice, and a score with confidence. You can act on high-confidence results and escalate others.

## Key Improvements Over Decision 1

Gemini Decision 2 scores 79 on the Artificial Analysis Decision Index, up 13 points. It ties for the top position. Largest gains appear in multi-step reasoning, 256K context, rubric scoring, multilingual tasks, and native multimodal input.

Practical wins include:

- Long documents: Run dozens of compliance checks on contracts or agent histories up to 256K tokens in one call.
- Visual judgment: Score video frames or screen state without generating text first.
- Agent routing: Decide when to call a tool, switch models, or escalate.
- Ranking: Rerank search results or products in a single request.

YouTube uses it for content quality signals at scale. Shopping teams turn multiple buyer preferences into one offer decision.

## Production Tips

Set resolution to "low" on video when fine detail is unnecessary. This reduces tokens and cost. Always check confidence scores before auto-acting. Route low-confidence cases to a human or a generative model.

Existing Decision 1 users should update the model name and review the [migration guide](https://aistudio.google.com/docs/decisions-api#calibration-migration) for calibration changes.

The API works with OpenRouter, LangChain, Vercel AI SDK, LiteLLM, and others. Enterprise teams can access it in public preview via Gemini for business on Google Cloud.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

![Abstract technology circuit board](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## When to Choose Decision 2 vs Generative Models

Use Decision 2 when the output is a fixed set of options or a score. Use generative Gemini models when you need free-form text, code, or creative content. Many apps combine both: Decision 2 routes or filters, then a generative model produces the final response.

Test prompts in the [Decisions API Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true). Measure latency and confidence on your real data before production.

## Conclusion

Gemini Decision 2 makes probability-based decisions practical at scale. It is faster, more accurate on multimodal and long-context tasks, and priced for high volume. Start with the free tier in Google AI Studio, score a few examples, and integrate the scores into your routing or quality logic.

The model is available now through the Gemini Decisions API.

## Sources

- Gemini Decision 2 announcement, Google Blog, 15 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Gemini Decisions API documentation: https://aistudio.google.com/docs/decisions-api
- Google AI Studio: https://aistudio.google.com/
