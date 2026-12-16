---
title: "How to Use Gemini Decision 2 for Fast Multimodal Decisions"
description: "Step-by-step guide to Gemini Decision 2 API: setup, code examples for yes/no, choice, and score on text, image, video, audio, and PDFs."
pubDate: 2026-12-16T09:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It scores 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1, and cuts latency to 120-170 ms while keeping the price at $0.10 per 1M input tokens with zero output cost.

Unlike generative models that produce free-form text, Decision 2 takes one shared input (text, image, audio, video, or PDF up to 256K tokens) plus up to 1,000 typed questions and returns calibrated probabilities in a single pass. This makes it ideal for routing, policy checks, rubric scoring, and classification where you need speed and confidence scores, not paragraphs.

If you already work with Gemini models, check our [5 developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for complementary practices.

## What is Gemini Decision 2?

Gemini Decision 2 is a specialized multimodal model available only through the Gemini Decisions API. It supports three question types:

- **noul** (yes/no): Returns a probability from 0 to 1.
- **choice**: Selects among 2-255 options with per-option probabilities.
- **score**: Rates against ordered rubric levels (2-255) with a confidence score.

It handles native multimodal input without a separate transcription or description step. Teams at Google already use it for YouTube content quality signals and Shopping offer ranking. Since the Decisions API launched, developers have scored more than 30 billion decisions.

Access it today in [Google AI Studio](https://aistudio.google.com/prompts/new_chat?model=gemini-decision-2) or via the Gemini API, and in public preview for Gemini for business on Google Cloud.

![Close-up of code on a laptop screen](https://images.unsplash.com/photo-1699885960867-56d5f5262d38?auto=format&fit=crop&w=800&q=80)

## Set up the Gemini Decisions API

1. Go to [Google AI Studio](https://aistudio.google.com/) and create an API key under API keys.
2. Install the Google GenAI SDK: `pip install google-genai` (or the JS equivalent).
3. Test in the [Decisions API Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true).

There is a free tier for prototyping. Production use bills only the shared input tokens once per request, no matter how many questions you attach.

## Code example: multimodal video decisions

Here is the official Python pattern from Google's announcement. It evaluates a video with mixed question types in one call:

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

Swap the input for an image URI, audio file, PDF, or plain text. The same structure works for all modalities.

## Practical use cases

- **Document triage**: Run dozens of compliance and rubric checks on contracts or long PDFs in one request.
- **Agent routing**: Decide whether to call a tool, route to a faster model, or escalate based on the input.
- **Media scoring**: Grade video frames or audio calls for quality, compliance, or category without intermediate steps.
- **Ranking**: Rerank search or RAG candidates by scoring relevance in a single pass.

Latency of 120-170 ms end-to-end and zero output tokens keep costs predictable for high-volume workloads.

![Developer workspace with laptop and code](https://images.unsplash.com/photo-1763568258330-039d2f3dfc76?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Write clear, specific instructions and criteria. The model scores against the fixed options you provide.
- Batch independent questions on the same input to amortize the token cost.
- Use the returned confidence or probability to set thresholds for automatic actions versus human review.
- For existing Decision 1 users, switch the model name to `gemini-decision-2` and review the [migration notes](https://aistudio.google.com/docs/decisions-api#calibration-migration).
- Combine with generative Gemini models for hybrid workflows: Decision 2 for the fast gate, a full model for the open response.

## Watch a demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a fast, calibrated way to make structured decisions over multimodal content without paying for generated tokens. Start in Google AI Studio with the free tier, then move the same code to production.

Sources:
- [Gemini Decision 2 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api)
- [Artificial Analysis Decision Index details](https://artificialanalysis.ai/)

Ready to try it? Grab an API key and run the example above.
