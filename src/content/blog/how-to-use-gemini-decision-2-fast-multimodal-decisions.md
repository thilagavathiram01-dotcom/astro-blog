---
title: "How to Use Gemini Decision 2 for Fast Decisions"
description: "Step-by-step guide to Gemini Decision 2 in Google AI Studio and the Decisions API for yes/no, choice, and scoring tasks."
pubDate: 2026-12-20T19:30:00
heroImage: "https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google"]
noindex: false
---

Most AI models write answers word by word. Gemini Decision 2 skips the writing. You give it one shared input—text, an image, audio, video, or a PDF—and a set of fixed questions. It returns probability scores for every option in a single pass.

Google released Gemini Decision 2 on 15 December 2026. It scores 79 on the Artificial Analysis Decision Index, ties for the top spot, and runs at 120–170 ms end-to-end latency. Pricing stays $0.10 per million input tokens with $0 for output tokens. The free tier in Google AI Studio covers prototyping.

This guide shows how to try it in the Decisions API Playground and how to call it from code. Every step comes from Google’s official documentation and announcement.

## What a decision model does

A decision model evaluates closed-set questions. It does not generate free-form text. You choose the question type and the possible answers. The model scores them and returns calibrated probabilities plus a confidence score.

Three question types exist:

- **Yes/no (noul)**: Returns a probability from 0 to 1.
- **Choice**: Picks among 2 to 255 options and returns per-option probabilities.
- **Score**: Rates against an ordered rubric of 2 to 255 levels.

You can ask up to 1,000 independent questions against one shared input of up to 262,144 tokens. The input is billed once, regardless of how many questions you attach.

![Laptop and smartphone showing analytics dashboards on a wooden desk](https://images.unsplash.com/photo-1790614108104-337c880ec536?auto=format&fit=crop&w=800&q=80)

## Access Gemini Decision 2 in Google AI Studio

Open [Google AI Studio](https://aistudio.google.com/). Sign in with a Google account. Create or select an API key under the API keys section if you plan to call the API later.

For no-code testing, open the [Decisions API Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true). The model selector shows Gemini Decision 2. Sample prompts cover support ticket routing, photo inspection, and receipt checks.

Paste your own text, upload an image, or point to a public URL. Add one or more questions of the three types. Run the request and inspect the probabilities and confidence scores. Export the generated code when the results look correct.

The playground uses the free tier for prototyping. Production calls bill at the published rate.

## Call the Decisions API from code

Install the latest Google GenAI SDK (`pip install -U google-genai` or the equivalent for JavaScript). Set the API version to v1beta.

A minimal Python example evaluates a short text message:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered on Monday arrived cracked on Wednesday.",
    questions={
        "refund": {
            "type": "noul",
            "instructions": "Should the customer receive a refund?"
        },
        "route": {
            "type": "choice",
            "instructions": "Which team should handle this?",
            "criteria": {
                "billing": "Payment or refund issues.",
                "shipping": "Delivery or damage problems.",
                "product": "Item quality questions."
            }
        }
    }
)

print(result.answers["refund"].noul)
print(result.answers["route"].choice)
```

Replace the input with your own text, image URI, audio file, video URL, or PDF. The same request structure works across modalities. Google’s documentation includes full examples for multimodal inputs that combine images, audio, and PDFs in one call.

Existing Decision 1 users update the model name to `gemini-decision-2` and review the calibration migration notes in the docs.

![Person typing on a laptop while coding and analyzing data](https://images.unsplash.com/photo-1753613648242-6b6c5b88e4d1?auto=format&fit=crop&w=800&q=80)

## Practical use cases

Google teams already use the Decisions API at scale. YouTube evaluates content quality signals for recommendations. Shopping prefers reliable, competitively priced offers over listings with high shipping fees. Early adopters run parallel policy checks across chat threads, emails, photos, and multi-page PDFs, or score customer calls directly from audio without a separate transcription step.

Common patterns include:

- Routing support tickets or agent queries to the right queue or tool.
- Running dozens of compliance or safety checks in parallel over one document.
- Grading images, video frames, or PDFs against a rubric.
- Selecting the best tool or model for an agent turn.

Low confidence scores let you escalate edge cases to a human or a generative model. High-confidence results can trigger actions immediately.

If you already analyze data with Gemini in BigQuery, the same idea of structured evaluation applies here. See the guide on [analyzing data with Gemini in BigQuery](/blog/analyze-data-gemini-bigquery-step-by-step/) for a related workflow.

## Tips for reliable results

Write clear, specific instructions for each question. Avoid ambiguous wording that could fit multiple options. Include an “other” or “none of the above” choice when the set of options might be incomplete.

Test with the free tier in the playground before scaling. Check the confidence score on every answer; treat low-confidence results as signals to review rather than automatic decisions.

For video and image inputs, set an appropriate resolution (`low`, `medium`, or `high`) to control token usage. Public YouTube URLs and Files API URIs are supported for media.

Monitor usage in Google AI Studio. The shared input is billed once per request, so packing many questions into one call keeps costs predictable.

## Conclusion

Gemini Decision 2 turns multimodal inputs into fast, calibrated decisions without generating text. Open the Decisions API Playground in Google AI Studio, test a yes/no or choice question on your own content, then move the working request into the Python or JavaScript SDK. The zero-output-token pricing and 120–170 ms latency make it practical for high-volume classification, routing, and scoring.

Start with a single document or short audio clip. Add more questions once the probabilities match what you expect. The same structured approach works whether you need a quick prototype or a production classifier that handles thousands of requests.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google Blog, 15 December 2026
- [Gemini Decisions API documentation](https://aistudio.google.com/docs/decisions-api) — Google AI Studio
- [Getting started with the Gemini Decisions API](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api) — Google AI Studio

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/E02Hngge0zI"
    title="Make fast multimodal decisions with the Gemini Decisions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
