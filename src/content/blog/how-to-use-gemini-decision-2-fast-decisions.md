---
title: "How to Use Gemini Decision 2 for Fast Decisions"
description: "Step-by-step guide to Gemini Decision 2 API: run yes/no, choice, and rubric scores on text, images, audio, video, or PDFs in one fast call."
pubDate: 2026-12-16T23:15:00
heroImage: "https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It scores up to 1,000 typed questions against one shared input in a single pass and returns calibrated probabilities with zero output tokens.<grok type="render_inline_citation" citation_id="61" />

Unlike generative models that write text word by word, a decision model takes your input (text, images, audio, video, or PDFs) plus fixed questions and returns probability scores for each option. Latency drops to 120-170 ms end-to-end. Price stays at $0.10 per million input tokens with $0 for output.<grok type="render_inline_citation" citation_id="61" />

Teams at Google and early adopters already use it for content quality signals, offer ranking, audio call review, and document triage. This guide shows you how to access it and run practical examples.

![Laptop screen showing code and data charts](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## What Gemini Decision 2 improves

Gemini Decision 2 ties for the top score of 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1. Largest gains appear on multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding, and native multimodal tasks.<grok type="render_inline_citation" citation_id="61" />

Practical wins include:

- Long-context document and transcript checks across contracts or agent histories up to 256K tokens in one request.
- Stronger image and video judgment so agents can verify screen state or score frames directly.
- Better agentic routing and tool selection.
- Higher ranking accuracy for search and RAG pipelines.

Yes/no (noul) probabilities now cover the full 0 to 1 range. Rubric (score) confidence is spread-aware. Recalibrate any thresholds you tuned on Decision 1.<grok type="render_inline_citation" citation_id="50" />

## Access the Decisions API

You need a Gemini API key from Google AI Studio. The model ID is `gemini-decision-2`. It only works on the Decisions endpoint. Calling generateContent returns an error.<grok type="render_inline_citation" citation_id="42" />

Install the SDK (`google-genai` 3.2 or later) and set the API version to v1beta. A free tier exists in AI Studio for prototyping. Shared input is billed once per request no matter how many questions you ask.<grok type="render_inline_citation" citation_id="61" />

Enterprise teams can try the public preview in Gemini for business on Google Cloud. Third-party support includes OpenRouter, LangChain, Vercel AI SDK, LiteLLM, and others.<grok type="render_inline_citation" citation_id="61" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Run a simple yes/no decision

Start with a text input and one noul question. The API returns a probability and confidence score.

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
print(answer.noul, answer.confidence)
```

This pattern works for policy checks, content filters, or binary routing. You can batch up to 1,000 independent questions against the same input.<grok type="render_inline_citation" citation_id="50" />

![Person coding on a laptop](https://images.unsplash.com/photo-1753613648242-6b6c5b88e4d1?auto=format&fit=crop&w=800&q=80)

## Evaluate multimodal inputs

Gemini Decision 2 accepts text, images, video, audio, and PDFs in one shared input. Combine them in a list of content blocks. The example below scores a video for fire, format, and action intensity in a single call.<grok type="render_inline_citation" citation_id="61" />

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

YouTube uses similar calibrated scores for recommendation quality signals. Google Shopping ranks offers by reliability and total price. Operations teams score call recordings for compliance without a separate speech-to-text step.<grok type="render_inline_citation" citation_id="61" />

## Practical tips for production

Test questions in the Decisions API Playground inside AI Studio before you write code. Export the generated snippet and adapt it.<grok type="render_inline_citation" citation_id="61" />

Keep shared input under the 262,144 token limit. For large media, use the Files API or public URLs. Set resolution to low when full detail is not required to control token cost.

Because noul now spans 0 to 1, remove any client-side clamps that expected the old 0.01–0.99 range. Recalibrate confidence gates on labeled data.<grok type="render_inline_citation" citation_id="50" />

For agent workflows, pair Decision 2 with generative Gemini models. Use the decision model for fast routing and tool selection, then escalate only the uncertain cases. See our guide on [using the new Gemini agent for daily productivity](/blog/how-to-use-new-gemini-agent-live-upgrade/) for related patterns.

## Sources

- Google Blog: Gemini Decision 2 – A frontier decision model (15 December 2026)
- Google AI Studio: Gemini Decision 2 model documentation
- Google AI Studio: Decisions API overview and getting started guide
- YouTube: Make fast multimodal decisions with the Gemini Decisions API
