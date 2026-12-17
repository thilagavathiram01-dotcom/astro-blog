---
title: "How to Use Gemini Decision 2 for Fast Multimodal Decisions"
description: "Step-by-step guide to Gemini Decision 2 in Google AI Studio: score yes/no, choice, and rubric questions on text, images, audio, video, and PDFs."
pubDate: 2026-12-17T10:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It returns calibrated probability scores instead of generated text. You feed it one shared input—text, images, audio, video, or PDFs—and ask up to 1,000 fixed questions in a single call. Latency stays in the 120–170 ms range. Output tokens are free.<grok type="render_inline_citation" citation_id="340" />

This guide shows how to try it in Google AI Studio and call it from code. Developers use it for routing, policy checks, ranking, and severity grading. Teams at YouTube and Google Shopping already rely on the Decisions API for production signals.<grok type="render_inline_citation" citation_id="340" />

## What Gemini Decision 2 does differently

Generative models write tokens one by one. Decision models skip that step. They score predefined options directly and return probabilities you can branch on in code.

Gemini Decision 2 ties for the top score of 79 on the Artificial Analysis Decision Index, up 13 points from Decision 1. It improves long-context handling up to 256K tokens, native multimodal understanding, and rubric scoring. Pricing remains $0.10 per million input tokens with $0 for output. A free tier exists in Google AI Studio for prototyping.<grok type="render_inline_citation" citation_id="340" />

Three question types exist:

- **Yes/no (noul)**: Returns a probability from 0 to 1 and a confidence score.
- **Choice**: Picks one option from a fixed list and returns per-option probabilities.
- **Score**: Rates input against an ordered rubric and returns a weighted score plus confidence.

Questions run in parallel against the shared input. They cannot see each other’s results. Latency stays nearly flat as you add more questions.

![Abstract blue digital wave representing data flow](https://images.unsplash.com/photo-1780729995825-72df7dba4ceb?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

Open [aistudio.google.com](https://aistudio.google.com) and sign in. Navigate to a new prompt and select the model `gemini-decision-2`. The Decisions API Playground is also linked from the official announcement.

1. Paste or upload your input. Text, a PDF, an image, a short video, or audio all work.
2. Add one or more questions. Choose the type, write clear instructions, and supply criteria when needed.
3. Run the request. Review the probabilities and confidence for each answer.
4. Adjust thresholds in your own logic. High confidence means safe to automate. Low confidence means escalate to a human or a generative model.

Start with a single yes/no question on a short customer message. Then expand to mixed types on the same input. The free tier covers experimentation. Paid usage follows the $0.10 rate only on input tokens.

## Call the Decisions API from code

Install the latest Google Gen AI SDK (`pip install -U google-genai` or the equivalent for JavaScript). Set your API key from Google AI Studio. Use the `v1beta` API version.

Here is a minimal Python example that checks a support message:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="The blue mug I ordered arrived cracked.",
    questions={
        "is_damaged": {
            "type": "noul",
            "instructions": "Did the item arrive damaged?",
        },
    },
)

print(result.answers["is_damaged"].noul)
```

The response contains the probability, confidence, and token usage. Output tokens stay at zero. Shared input is billed once even if you ask dozens of questions.

For video or multiple questions, pass a list of input parts and a map of questions. Official docs include full examples for choice and score types, plus migration notes from Decision 1. Decision 2 returns probabilities across the full 0–1 range, so update any parsers that assumed the older 0.01–0.99 bounds.<grok type="render_inline_citation" citation_id="358" />

![Developer workspace with laptop and code on screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Write narrow questions. One clear check per question works better than compound logic. Combine the answers yourself with ordinary if statements.

Supply criteria for ambiguous cases. For yes/no, describe what true and false mean. For choice, map each option ID to a short description. For score, list ordered levels from lowest to highest.

Threshold on confidence. A high probability with low confidence may still need review. YouTube uses the API for content-quality signals at scale because the calibrated scores are faster and more consistent than generative calls.<grok type="render_inline_citation" citation_id="340" />

Native audio and video support removes extra transcription or frame-extraction steps. Route a call by department or grade severity on a screenshot without intermediate models.

If you already use the Gemini agent for multi-step work, Decision 2 fits as the fast routing layer before you hand off to a generative model. See our guide on [using the Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/) for complementary workflows.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a dedicated endpoint for fast, calibrated decisions across modalities. It is available today in Google AI Studio and in public preview via Gemini for business. Start with the free tier, test a few mixed question types, and measure the latency on your own inputs.

The model does not replace generative Gemini for open-ended writing. It replaces the brittle parse-the-text pattern when your code only needs a probability to branch on.

## Sources

- Official announcement: [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- Decisions API documentation: [Google AI Studio](https://aistudio.google.com/docs/decisions-api)
- Model page and pricing details in the same docs
