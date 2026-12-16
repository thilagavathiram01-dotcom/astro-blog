---
title: "How to Use Gemini Decision 2 for Fast Multimodal Decisions"
description: "Step-by-step guide to Gemini Decision 2: score text, images, audio, video, and PDFs with calibrated probabilities at low latency."
pubDate: 2026-12-16T21:30:00
heroImage: "https://images.unsplash.com/photo-1655635643568-f30d5abc618a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. The model scores structured questions over text, images, audio, video, and PDFs in a single pass and returns calibrated probabilities with zero output tokens.<grok type="render_inline_citation" citation_id="207" />

It ties for first on the Artificial Analysis Decision Index with a score of 79, a 13-point gain over Gemini Decision 1, and lowers end-to-end latency to 120-170 ms. Pricing stays at $0.10 per million input tokens with free output. You can try it in Google AI Studio today and use the public preview in Gemini for business.<grok type="render_inline_citation" citation_id="207" />

This guide shows how to access the model, build a basic request, and apply it to practical tasks such as contract checks or content routing. For related agent workflows that act on decisions, see our guide to the [new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## What Gemini Decision 2 changes

Decision models differ from generative ones. Instead of writing text token by token, they evaluate fixed questions against a shared input and return probability scores for each option. Gemini Decision 2 supports yes/no (noul), single-select choice, and ordered rubric score questions. A single request can evaluate up to 1,000 independent questions over an input of up to 262,144 tokens.<grok type="render_inline_citation" citation_id="241" />

Native multimodal support means you send a PDF, image, or audio clip once, then ask dozens of questions against that same context. Google reports more than 30 billion decisions scored through the Decisions API since its November launch. YouTube already uses the API for content-quality signals in recommendations.<grok type="render_inline_citation" citation_id="207" />

![Abstract visualization of artificial intelligence processing information](https://images.unsplash.com/photo-1655635643568-f30d5abc618a?auto=format&fit=crop&w=800&q=80)

## Access the model in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with a Google account.
2. Select the model dropdown and choose `gemini-decision-2`.
3. Switch to the Decisions API playground if available, or start a new prompt that uses the decisions endpoint.
4. Upload a test file (PDF, image, or audio) and add a few yes/no or choice questions.
5. Run the request and inspect the returned probabilities and confidence scores.

A free tier exists for prototyping. Paid usage bills the shared input once per request at $0.10 per million tokens, regardless of how many questions you attach. Output tokens cost nothing.<grok type="render_inline_citation" citation_id="207" />

## Build a simple Decisions API request

Use the Google Gen AI SDK or REST. The model ID is `gemini-decision-2` and it only works on the Decisions endpoint. Calling generateContent returns an error.<grok type="render_inline_citation" citation_id="241" />

A minimal Python example looks like this:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {"type": "text", "text": "The contract is signed by both parties and dated December 1, 2026."}
    ],
    questions=[
        {"type": "noul", "question": "Is the contract fully executed?"},
        {"type": "choice", "question": "What is the primary risk level?", "options": ["Low", "Medium", "High"]}
    ]
)
print(result)
```

The response contains calibrated probabilities for each option. Use the confidence values to route uncertain cases to a human reviewer.

## Practical use cases

- **Document triage:** Scan batches of PDFs to flag unsigned contracts or missing clauses. Google’s demo showed 100 agreements checked in under a second.<grok type="render_inline_citation" citation_id="207" />
- **Content moderation or quality scoring:** Score video frames or images for policy compliance without generating explanatory text.
- **Support routing:** Classify incoming audio or chat transcripts into categories and escalate low-confidence items.
- **Agent tool selection:** Let an agent pick the next tool by scoring candidate options against the current context.

![Close-up of an AI-labeled computer chip on a circuit board](https://images.unsplash.com/photo-1716436329836-208bea5a55e6?auto=format&fit=crop&w=800&q=80)

## Tips for better results

Keep questions closed-set and mutually exclusive when using the choice type. Provide clear option labels. For long documents, stay under the 262K token limit so the shared input fits in one request. Test calibration on your own data before production routing, because probability quality depends on the domain.

If you already use generative Gemini models for reasoning, Decision 2 works well as a fast gate or scorer in front of them. Pair it with the continuous conversation features in the new Gemini agent for end-to-end workflows.<grok type="render_inline_citation" citation_id="197" />

## Watch a quick overview

The short video below shows how the Decisions API evaluates multimodal inputs and returns scores you can act on immediately.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a specialized tool for high-volume, low-latency structured decisions across modalities. Start in Google AI Studio with a free tier, then move the same request pattern into production once your calibration looks solid. The combination of speed, multimodal input, and zero output-token cost makes it practical for routing, scoring, and gating tasks that previously required slower generative calls or custom classifiers.

## Sources

- Google Blog: Gemini Decision 2: A frontier decision model (December 15, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Gemini Decision 2 documentation in Google AI Studio
- Google Cloud Decisions API overview and developer guide
- Artificial Analysis notes on Decision Index scores
