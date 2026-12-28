---
title: "Gemini Decision 2: Fast Multimodal Decision Guide"
description: "Use Gemini Decision 2 via the Decisions API for calibrated yes/no, choice, and score decisions on text, images, audio, video, and PDFs at $0.10 per million input tokens."
pubDate: 2026-12-28T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. The model scores frontier on the Artificial Analysis Decision Index at 79, up 13 points from Decision 1. It handles native text, images, audio, video, and PDFs. Latency drops to 120-170 ms. Pricing stays $0.10 per million input tokens with zero output-token cost.

Unlike generative models that produce text token by token, Decision 2 takes one input plus fixed questions and returns probability scores in a single step. You can evaluate up to 1,000 independent questions against the same input. Teams at Google and external developers have already scored more than 30 billion decisions through the API since the prior version launched.

This guide shows how to access the model, structure questions, and apply it to practical workflows. For related efficient coding with Gemini Helium, see our guide on [using Gemini Helium for faster coding](/blog/how-to-use-gemini-helium-for-faster-coding/).

![Laptop screen showing code and data analysis charts](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## Access Gemini Decision 2

Open Google AI Studio and create or copy an API key. Install the google-genai Python SDK or use the REST endpoint. Set the model to `gemini-decision-2`.

A no-cost tier in AI Studio supports prototyping. Shared input is billed once per request no matter how many questions you attach. Existing Decision 1 users update the model name and follow the calibration migration notes in the docs.

Enterprise teams access it in public preview through Gemini for business on Google Cloud. The model also works through OpenRouter, LangChain, Vercel AI SDK, LiteLLM, and other frameworks.

## Structure Questions Correctly

Decision 2 supports three question types in one request:

- **noul**: Yes/no probability between 0 and 1 plus a confidence score.
- **choice**: Select one option from a fixed dictionary of up to 255 choices, with probabilities and confidence.
- **score**: Rate against ordered rubric criteria and return a numeric score with confidence.

Pass the input once (text string, image URI, audio, video, or PDF) and list the questions. The API returns answers keyed by your question names.

Here is a Python example that evaluates a video for fire presence, format, and action intensity:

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

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Use Cases

Long-context document checks improve with better multi-step reasoning. Run dozens of compliance or rubric questions over contracts, multi-page PDFs, or agent transcripts up to 256K tokens in one call. Calibrated confidence scores let you auto-clear obvious non-matches and reduce manual review.

Image and video judgment supports stronger visual grounding. Agents can verify screen state before a click or score video frames directly. Engineering teams grade issue severity from screenshots and cut false alarms.

Audio call review works without a separate speech-to-text step. Operations teams score quality, compliance flags, and routing from the recording itself.

Agentic routing benefits from improved tool-use judgment. Decide whether to call a tool, route to a faster Gemini model, or escalate to deeper reasoning. Search and RAG pipelines rerank candidate documents or products in a single request.

YouTube uses the Decisions API for content quality signals in recommendations. Google Shopping prefers reliable, competitively priced offers over listings with high shipping fees. Early adopters sort mixed documents, triage emails and photos, and grade visual issues at production scale.

![Close-up of programming code on a laptop screen](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## Tips for Reliable Results

Write clear, closed-set instructions. Ambiguous prompts produce less stable probabilities. Provide explicit criteria for choice and score questions so the model maps options consistently.

Start with a small set of questions in the AI Studio playground. Compare confidence scores against your own labels on a held-out sample before scaling.

For multimodal inputs, choose resolution settings that balance quality and cost. Low resolution works for many video checks. Test edge cases such as partial documents or noisy audio early.

Monitor calibration over time. The migration guide notes adjustments from Decision 1. Re-run a fixed evaluation set after model updates.

Combine Decision 2 with generative models. Use it for fast routing or filtering, then hand complex cases to Helium or larger models for open-ended work.

## Conclusion

Gemini Decision 2 delivers faster, more accurate closed-set judgments across text and multimodal inputs at fixed low cost. Access it today in Google AI Studio or Gemini for business. Structure noul, choice, and score questions against a shared input to replace custom classifiers and reduce latency in production pipelines.

Start with the playground and a short Python script. Scale the same pattern to document triage, call review, or agent routing.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google Blog, December 15, 2026
- [Getting Started with the Gemini Decisions API](https://codelabs.developers.google.com/getting-started-with-gemini-decisions-api)
- [Multimodal snap decisions with Gemini Decision 2](https://www.youtube.com/watch?v=UEAH--23bSs) — Google for Developers
- Gemini Decisions API documentation in Google AI Studio
