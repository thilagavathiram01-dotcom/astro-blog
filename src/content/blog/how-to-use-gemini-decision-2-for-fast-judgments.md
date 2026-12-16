---
title: "How to Use Gemini Decision 2 for Fast Judgments"
description: "Step-by-step guide to Gemini Decision 2: run yes/no, multiple-choice, and rubric scores on text, images, video, and PDFs via the Decisions API at $0.10 per 1M input tokens."
pubDate: 2026-12-16T11:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Google released Gemini Decision 2 on December 15, 2026. It returns probability scores for fixed questions instead of generating text. The model ties for the top score of 79 on the Artificial Analysis Decision Index, improves on long-context and multimodal tasks, and keeps the same price as Decision 1: $0.10 per 1 million input tokens with $0 for output.

You can ask up to 1,000 yes/no, multiple-choice, or rubric-scoring questions against one shared input in a single request. End-to-end latency is 120-170 ms. The input can be text, images, audio, video, or PDFs with a 256K token context.

This guide shows how to access it in Google AI Studio and call the Decisions API.


![Abstract visualization of data and neural networks](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)


## What a decision model does

Generative models produce tokens one by one. A decision model evaluates a fixed set of questions against one shared input and returns calibrated probabilities in one step. No output tokens are generated.

Question types:

- **noul**: yes/no (returns a probability)
- **choice**: multiple-choice (returns the selected option and probabilities)
- **score**: rubric scoring (returns a numeric score and confidence)

Your shared input is billed once per request no matter how many questions you include. There is a no-cost tier in Google AI Studio for prototyping.

## Access Gemini Decision 2

1. Open [Google AI Studio](https://aistudio.google.com).
2. Create or select an API key under API Keys if you do not already have one.
3. For interactive testing, go to the Decisions API Playground or start a new prompt with the model set to gemini-decision-2.
4. For code, use the google-genai SDK (version 3.2 or later) or the REST API.

Existing Decision 1 users can update the model ID to gemini-decision-2 and review the migration notes for calibration changes.

## Example: evaluate a video in one call

The following Python example from Google checks a video for fire, classifies its format, and scores action intensity:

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

Replace the URI with your own video, image, or document. Adjust the questions to match your use case. The same pattern works for PDFs, audio recordings, or mixed inputs.


![Developer working at a desk with multiple monitors](https://images.unsplash.com/photo-1504639725590-34d0984388bd?auto=format&fit=crop&w=800&q=80)


## Practical use cases

Google teams already use the Decisions API for production tasks:

- YouTube evaluates multiple content quality signals at once for recommendations.
- Google Shopping reduces more than 10 buyer preferences into a single decision about whether an offer is good.

External teams use it for parallel policy checks across long documents, scoring customer call recordings without a separate speech-to-text step, and grading visual issues in images or video.

You can also use it for agent routing: decide whether to call a tool, switch to a faster model, or escalate to deeper reasoning.

## Tips for better results

Write clear, specific instructions for each question. For choice and score types, provide explicit criteria so the model knows the scale or options.

Start with a small number of questions on a short input while you calibrate thresholds. Then scale to hundreds of questions on longer context.

Because output tokens are free, focus optimization on input length and the number of questions per request.

Test calibration on your own labeled examples. Decision 2 improved scores, but thresholds that worked for Decision 1 may need adjustment.

Monitor latency in your application. The reported end-to-end range is 120-170 ms under typical conditions.

## Conclusion

Gemini Decision 2 gives you a faster, more accurate way to run structured judgments on multimodal inputs without generating text. Access it today through the Decisions API in Google AI Studio, update existing code to the new model ID, and start with a single request that covers multiple question types.

Open AI Studio, grab an API key, and try the playground or the Python example above. The free tier lets you prototype before you move to paid volume.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google Blog, December 15, 2026
- [Gemini Decisions API documentation](https://aistudio.google.com/docs/decisions-api)
- [Decisions API Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y6ufrXn_cZs"
    title="What is Google AI Studio?"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
