---
title: "How to Use Gemini Decision 2 for Instant Scoring"
description: "Guide to Gemini Decision 2: score text, images, audio, video, PDFs with probability answers in milliseconds at $0.10/1M tokens."
pubDate: 2026-12-27T18:00:00
heroImage: "https://images.unsplash.com/photo-1665690399857-9de8bbbeb108?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "tutorials", "ai-tools"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It returns calibrated probability scores for fixed questions instead of generating text token by token. The model handles text, images, audio, video, and PDFs in one request and scores up to 1,000 questions against shared input.

Teams at Google already process more than 30 billion decisions through the Decisions API. YouTube uses it for content quality signals. Shopping teams route offers with it. Early adopters run compliance checks on contracts, grade call recordings, and verify screen states before agents click.

![Abstract neural network visualization](https://images.unsplash.com/photo-1738003667850-a2fb736e31b3?auto=format&fit=crop&w=800&q=80)

## Why decision models beat generative calls for scoring

Generative models write answers word by word. Decision models skip that step. They take one shared input plus fixed questions and return probability scores in a single pass. End-to-end latency drops to 120-170 ms. Output tokens cost nothing because the model generates zero text.

Pricing stays at $0.10 per million input tokens, the same as Decision 1. Shared input is billed once no matter how many questions you attach. Context window reaches 262,144 tokens. A free tier in Google AI Studio covers prototyping.

On the Artificial Analysis Decision Index, Decision 2 scores 79. That is 13 points above Decision 1 and ties the current top result. Gains appear strongest on multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding, and native multimodal tasks.

## Three question types

The API supports three question formats:

- **noul**: yes/no question that returns the probability of yes.
- **choice**: selects among 2 to 255 options; probabilities sum to 1.
- **score**: grades against an ordered rubric of 2 to 10 levels and returns a probability-weighted score plus confidence.

One request can mix all three against the same input. Instructions for questions accept text only; media inside questions is not supported.

## Step-by-step: first call in Python

Install the google-genai SDK if you have not already. Grab an API key from Google AI Studio.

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

The example scores a public video for fire presence, format, and action intensity in one call. Set resolution to low when fine detail is unnecessary; it reduces token count and cost.

## Practical use cases

**Document and contract review.** Load multi-page PDFs or long transcripts. Run dozens of compliance and rubric checks in a single request up to 256K tokens. Google’s own demo scans 100 PDF agreements in under one second and flags unsigned contracts.

**Image and video verification.** Agents can confirm screen state before clicking or score video frames directly. Visual grounding improved enough that engineering teams use it to grade issue severity and cut false alarms.

**Audio call scoring.** Operations teams score customer calls from raw recordings. They obtain quality checks, compliance flags, and routing decisions without a separate speech-to-text step.

**Agentic routing.** Better tool-use judgment lets agents decide when to call a tool, route a query to a faster Gemini model, or escalate to deeper reasoning. Ranking accuracy also helps RAG pipelines rerank candidate documents in one request.

![Network cables representing data flow](https://images.unsplash.com/photo-1683322499436-f4383dd59f5a?auto=format&fit=crop&w=800&q=80)

## Tips for production use

Start in the Decisions API Playground inside Google AI Studio. Test question wording; small changes in instructions shift probabilities. Existing Decision 1 users can switch the model string to gemini-decision-2 and follow the migration guide for calibration differences.

Enterprise teams access it in public preview through Gemini for business on Google Cloud. Priority PayGo is available via header. During preview the model does not offer data-residency commitments on US or EU endpoints.

The SDK works with OpenRouter, LangChain, Vercel AI SDK, LiteLLM, Pydantic AI, Pipecat, LiveKit, and OpenCode. Pass media via Files API URI, public YouTube URL (video), signed HTTPS URL, or inline base64. Direct gs:// Cloud Storage URIs are not supported.

## Limitations to know

Thinking, system instructions, structured output, context caching, RAG Engine, and tuning are not supported. Question instructions remain text-only. Output token limit is zero by design. The model is Google-hosted only.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Where it fits next to generative Gemini

Decision 2 does not replace generative models. It complements them. Use it when you need fast, repeatable scores over large volumes of multimodal input. Hand the high-confidence results to a generative model only when you need free-form text or complex reasoning. That pattern already appears inside Google’s own recommendation and shopping systems.

For everyday agent workflows that still need open-ended answers, see our guide on [using the Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## Sources

- Official announcement: [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) (Google Blog, Dec 15, 2026)
- Model card and limits: [Gemini Decision 2](https://docs.cloud.google.com/gemini/platform/models/gemini/decision) (Google Cloud documentation)
- Decisions API reference: [Google AI Studio documentation](https://aistudio.google.com/docs/decisions-api)
- Demo video: [Multimodal snap decisions with Gemini Decision 2](https://www.youtube.com/watch?v=UEAH--23bSs) (Google for Developers)
