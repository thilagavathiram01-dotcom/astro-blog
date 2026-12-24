---
title: "How to Use Gemini Decision 2 for Fast Multimodal Scoring"
description: "Step-by-step guide to Gemini Decision 2: score text, images, audio, video, and PDFs in one API call at $0.10 per million input tokens."
pubDate: 2026-12-24T10:00:00
heroImage: "https://images.unsplash.com/photo-1758519289022-5f9dea0d8cdc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "tutorials", "ai-tools", "developer"]
noindex: false
---

Most AI models write long answers. Gemini Decision 2 does the opposite. It takes one input—text, an image, audio, video, or a PDF—and returns probability scores for fixed questions in a single fast pass. No generated text. No output token charges.

Google released Gemini Decision 2 on 15 December 2026. It ties for the top score of 79 on the Artificial Analysis Decision Index, improves on long-context and multimodal tasks, and keeps the same low price of $0.10 per million input tokens with zero cost for output. Latency drops to 120–170 ms end to end. This guide shows developers how to start using it for routing, grading, compliance checks, and visual verification.

For agentic workflows that still need generative models, see our earlier guide on [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/).

## Why a decision model beats generative calls for closed questions

Generative models decode text token by token. That works for open answers but wastes time and money when you only need a yes/no, a choice among options, or a score on a rubric. Gemini Decision 2 evaluates up to 1,000 independent questions against one shared input in one forward pass. The shared input is billed once, regardless of how many questions you ask.

Question types:

- **noul** (yes/no): returns a probability between 0 and 1.
- **choice**: picks from a list of options and returns probabilities.
- **score**: grades against an ordered rubric and returns a weighted score plus confidence.

Each answer includes a confidence value so your code can route uncertain cases to a human or a generative model. Google teams already use the Decisions API for YouTube content quality signals and Shopping offer ranking. External early adopters score long documents, audio calls, and visual severity without separate classifiers.

![Team reviewing documents on a laptop](https://images.unsplash.com/photo-1760346546839-aced24accdff?auto=format&fit=crop&w=800&q=80)

## Get access and make your first call

Gemini Decision 2 is available today in Google AI Studio (free tier for prototyping) and in public preview via Gemini for business on Google Cloud. The model ID is `gemini-decision-2`. It only works on the Decisions API endpoint—sending it to a normal generateContent call returns an error.

Steps to start:

1. Create an API key in [Google AI Studio](https://aistudio.google.com/api-keys).
2. Install or update the `google-genai` SDK (Python or JavaScript).
3. Open the Decisions API Playground in AI Studio to test questions before writing code.
4. Call `client.decisions.create` with the model, input content blocks, and a questions dictionary.

Here is a minimal Python example that scores a video for fire, format, and action intensity:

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

The same pattern works for text, images, audio, and PDFs. Upload files via the Files API or pass HTTPS URLs or inline bytes. Question instructions accept text only. The API rejects YouTube URLs and direct `gs://` Cloud Storage URIs.

## Practical use cases

**Long-context document checks.** Feed a contract or multi-page PDF once and run dozens of compliance, signature, or policy questions in parallel. Gemini Decision 2 improved 256K long-context evaluation and multi-step reasoning. One reported example scanned 100 PDF agreements in under a second to flag signed versus unsigned contracts.

**Image and video verification.** Agents can confirm screen state before a click or score video frames for safety or relevance. The model handles native multimodal input without a separate transcription or description step.

**Agentic routing and tool selection.** Decide whether to call a tool, route to a faster Gemini model, or escalate to deeper reasoning. Better tool-use judgment reduces unnecessary generative calls.

**Audio call scoring.** Operations teams score customer calls directly from recordings for quality, compliance, and routing without a speech-to-text pipeline first.

![Video conference on a laptop](https://images.unsplash.com/photo-1606770347238-77fcfd29906c?auto=format&fit=crop&w=800&q=80)

## Tips for production use

- Batch as many independent questions as possible against one input. The shared input is billed only once.
- Use confidence scores to set thresholds. Route low-confidence cases to a generative model or human review.
- Keep question instructions clear and short. The model does not generate explanations unless you ask a generative model separately.
- Test in the free AI Studio tier first. Paid pricing is $0.10 per million input tokens with $0 output.
- For existing Gemini Decision 1 users, switch the model name to `gemini-decision-2` and review the migration notes for calibration changes.
- Enterprise teams should check Google Cloud preview limits: no customer-managed encryption keys, no single-region endpoints, and no ITAR/IL5 projects.

Frameworks that already support the model include OpenRouter, LangChain, Vercel AI SDK, LiteLLM, Pydantic AI, Pipecat, LiveKit, and OpenCode.

## Watch the official walkthrough

Google published a short demo showing multimodal decisions with Gemini Decision 2.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a fast, cheap way to turn multimodal inputs into calibrated scores without generating text. Use it for compliance checks, content ranking, visual verification, call scoring, and agent routing. The free tier in Google AI Studio lets you prototype immediately. Update your model ID, batch your questions, and measure the latency and cost savings against generative alternatives.

Start with one high-volume closed-question workflow today. Check the official announcement and Decisions API docs for the latest limits and examples.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google, 15 December 2026
- [Gemini Decisions API documentation](https://aistudio.google.com/docs/decisions-api) — Google AI Studio
- [Multimodal snap decisions with Gemini Decision 2](https://www.youtube.com/watch?v=UEAH--23bSs) — Google, YouTube
- [Gemini Decision 2 model availability and pricing](https://aistudio.google.com/docs/models/gemini-decision-2) — Google AI Studio
