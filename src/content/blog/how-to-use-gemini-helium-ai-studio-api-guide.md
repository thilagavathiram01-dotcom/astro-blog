---
title: "How to Use Gemini Helium in AI Studio and the API"
description: "Step-by-step guide to Gemini Helium. Access it in Google AI Studio, call it via the Gemini API, set thinking levels, and get better speed for high-volume tasks."
pubDate: 2027-01-02T18:00:00
heroImage: "https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of its predecessor, Gemini Hydrogen, while using over 40% fewer output tokens at the default thinking level.<grok type="render_inline_citation" citation_id="70" />

Developers and teams that run high-volume coding, document analysis, or parallel subagent workflows can switch to it today in Google AI Studio and the Gemini API. Free users also reach it through Auto selection in the Gemini app.

This guide shows the exact steps to start using it, based on official documentation from Google.

## What Gemini Helium Offers

Helium is adapted from Gemini 4 Hydrogen. It keeps the same pricing: $1.50 per million input tokens and $7.50 per million output tokens. The context window is 1,048,576 tokens shared across input, thinking, and output.<grok type="render_inline_citation" citation_id="50" />

It supports five thinking levels: minimal (for low-latency calls), low, medium, high (default), and xhigh. Video processing defaults to AUTO. Inputs include text, images, audio, video, and documents such as PDFs.

On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh thinking, up from Hydrogen’s 50. Internal coding tests show lower costs and faster turns at higher thinking levels.

![Laptop displaying code on a wooden desk](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Try Helium in Google AI Studio

Google AI Studio is the fastest way to test prompts before writing code.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in with your Google account.
2. Create a new prompt or open an existing one.
3. In the model picker, select **Gemini Helium** (model ID `gemini-helium`).
4. Choose a thinking level from the dropdown. Start with high for most tasks, or minimal when latency matters more than depth.
5. Upload a file or paste text and run the prompt. The token counter shows usage before you commit to an API call.

Free-tier users can experiment here. Rate limits apply per project. Paid tiers unlock higher quotas and features such as grounding.

If you already have prompts written for Hydrogen, paste them and compare output length and quality. Helium often finishes with fewer tokens for the same result.

## Call Helium from the Gemini API

For production apps, use the official Google Gen AI SDK. The model ID is `gemini-helium`.

Install the Python SDK:

```bash
pip install --upgrade google-genai
```

Set your API key as an environment variable, then run a basic request:

```python
from google import genai

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain how to migrate a workflow from Gemini Hydrogen to Helium in three steps."
)
print(response.text)
```

The same pattern works in the JavaScript SDK (`@google/genai`). Both `generateContent` and the Interactions API support Helium.

You can also set thinking level in the config:

```python
from google.genai import types

response = client.models.generate_content(
    model="gemini-helium",
    contents="Review this pull request for security issues.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="MEDIUM")
    )
)
```

Official docs list five levels: MINIMAL, LOW, MEDIUM, HIGH, and XHIGH. Setting an invalid `thinking_budget` returns an error; use the level string instead.<grok type="render_inline_citation" citation_id="63" />

![Developer workspace with AI tools](https://images.unsplash.com/photo-1485827404703-89b55fcc595e?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

- Use **minimal** or **low** for high-volume classification, summarization of short texts, or subagent lookups. These finish faster and cost less.
- Switch to **high** or **xhigh** when you need multi-step reasoning, code review, or complex document analysis. Helium still uses fewer output tokens than Hydrogen at the same intelligence level.
- For long videos or mixed-length clips, leave video processing on AUTO. Override individual parts only when you need static or fully agentic mode.
- Run Helium as a worker subagent under a larger model such as Gemini Neon or Carbon for open-ended planning, then hand scoped tasks to Helium.
- Monitor token usage in AI Studio first. Thinking tokens count as output, so higher levels increase cost even if the final answer is short.
- Free Gemini app users get Helium via Auto. Paid Pro and Ultra subscribers can select it manually in the model menu.

If you are already using the new Gemini agent for daily tasks, Helium powers many of its background steps. See our earlier guide on [setting up the Gemini Agent in 2027](/blog/how-to-use-new-gemini-agent-2027/).

## Watch the Official Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers the same intelligence as Hydrogen at lower token cost and higher speed. Start in AI Studio to compare outputs, then move the working prompts to the API with the `gemini-helium` model ID.

Check the model card and developer guide for the latest limits and capabilities before you scale a production workflow. Official sources remain the best place to confirm pricing and availability as Google continues to roll out the model.

**Sources**

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [Gemini Helium Model Card](https://deepmind.google/models/model-cards/gemini-helium/) — Google DeepMind
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud Documentation
