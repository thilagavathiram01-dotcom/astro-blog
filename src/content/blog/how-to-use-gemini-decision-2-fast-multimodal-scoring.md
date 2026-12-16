---
title: "How to Use Gemini Decision 2 for Fast Multimodal Scoring"
description: "Step-by-step guide to Gemini Decision 2: evaluate text, images, audio, video, and PDFs with probability scores in one API call."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. The model scores fixed questions against shared multimodal input and returns calibrated probabilities with zero output tokens. It improves on Gemini Decision 1 with a 79 score on the Artificial Analysis Decision Index (up 13 points), lower latency of 120-170 ms, and full 0-to-1 probability range for yes/no checks.<grok type="render_inline_citation" citation_id="166" />

This guide shows how to access it in Google AI Studio, call the Decisions API, and apply it to practical routing, compliance, and ranking tasks. It builds on general Gemini development patterns covered in our [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

![Laptop screen showing code and data charts](https://images.unsplash.com/photo-1763568258367-1c52beb60be7?auto=format&fit=crop&w=800&q=80)

## Set up access in Google AI Studio

Open Google AI Studio and create or select an API key under the API keys section. The Decisions API requires the google-genai SDK version 3.2 or later. Install it with `pip install -U google-genai` for Python or the equivalent for JavaScript.

Select the gemini-decision-2 model in the playground or set it in code. A no-cost tier is available for prototyping. Pricing stays at $0.10 per million input tokens with $0 for output tokens. Shared input is billed once per request no matter how many questions you attach.<grok type="render_inline_citation" citation_id="166" />

## Make your first decision call

The API takes shared input plus a map of questions. Each question has a type: noul for yes/no, choice for single-select, or score for rubric rating. The response includes the top answer, probabilities, and a confidence score. You can act on the numbers directly without parsing generated text.

Here is a minimal Python example that checks whether a customer message describes a damaged item:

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
print(f"P(yes)={answer.noul:.2f} confidence={answer.confidence:.2f}")
```

Gemini Decision 2 returns probabilities across the full 0 to 1 range. Decision 1 capped noul values between 0.01 and 0.99, so update any threshold logic when you migrate.<grok type="render_inline_citation" citation_id="171" />

## Score multimodal inputs

You can pass text, images, audio, video, or PDFs in one request. Use a public HTTPS URI, a YouTube URL for video, the Files API for larger files, or inline base64 data. Set resolution to low when fine detail is unnecessary to reduce tokens.

The official blog demonstrates a single call that evaluates a video for fire presence (noul), format classification (choice), and action intensity (score). Latency stays nearly flat as you add independent questions because they run in parallel against the shared input.<grok type="render_inline_citation" citation_id="166" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

![Abstract digital interface representing AI processing](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Apply it to routing and compliance

Support teams can classify raw call audio into departments without a separate speech-to-text step. One request returns probabilities for billing, technical, shipping, and other categories plus a confidence score. Threshold the confidence to auto-route clear cases and escalate the rest.

For documents, pass multiple PDFs or a long contract and run dozens of compliance checks in parallel. The model handles up to 256K tokens of context and up to 1,000 questions per request. YouTube uses similar scoring for content quality signals, and Google Shopping uses it to evaluate offer quality against more than ten preferences in one decision.<grok type="render_inline_citation" citation_id="166" />

Combine answers in ordinary code. For example, auto-refund only if a defect probability exceeds 0.9 and the chosen resolution confidence is high; otherwise escalate to a human.

## Tips for reliable results

Keep each question narrow and single-purpose. Broad or compound questions reduce calibration quality. Supply clear criteria that define what each option or level means. For choice questions the API sorts options alphabetically, so use descriptive keys rather than positional ones.

Check both the top answer and the confidence score before acting. Low confidence usually means the input is ambiguous or outside the provided options. Test the same prompt set on Decision 1 and Decision 2 if you are migrating, because probability scales changed.

Start in the Decisions API Playground inside AI Studio to iterate on instructions before writing production code. The documentation includes Python, JavaScript, and REST examples plus a migration guide for existing Decision 1 users.<grok type="render_inline_citation" citation_id="171" />

## Conclusion

Gemini Decision 2 gives developers a dedicated endpoint for fast, calibrated judgments over multimodal input. It removes the latency and parsing overhead of generative models when your code only needs a probability or category. Access it today through Google AI Studio with a free prototyping tier, or via Gemini for business in public preview.

Open AI Studio, grab an API key, and run one of the examples above on a real support ticket or video clip. The combination of zero output tokens and parallel question scoring makes it practical for high-volume routing, ranking, and compliance workflows.

**Sources**

- Google blog, Gemini Decision 2: A frontier decision model, December 15, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Gemini Decisions API documentation: https://aistudio.google.com/docs/decisions-api
- Gemini Decision 2 model page: https://aistudio.google.com/docs/models/gemini-decision-2
- Google AI Studio: https://aistudio.google.com/
