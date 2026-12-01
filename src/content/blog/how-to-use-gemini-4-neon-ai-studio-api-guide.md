---
title: "How to Use Gemini 4 Neon: AI Studio and API Guide"
description: "Step-by-step guide to Gemini 4 Neon in Google AI Studio and the API. Pricing, thinking levels, and code examples for developers."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini 4 Neon on 18 November 2026. It sits between the fast Hydrogen model and the deeper Carbon model. Neon delivers frontier-level reasoning for coding, knowledge work, and science at lower cost per task than Carbon.<grok type="render_inline_citation" citation_id="41" />

This guide shows how to access Neon in Google AI Studio and call it through the Gemini API. You need a paid Gemini API project or a Google AI Pro or Ultra plan for the Studio chat interface.

![Laptop screen showing colorful code](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## What Gemini 4 Neon Offers

Neon uses the model ID `gemini-4-neon`. It has a 1 million token context window shared across input, thinking, and output. Maximum synchronous output is 65,536 tokens, with long-decode support up to the full window.<grok type="render_inline_citation" citation_id="25" />

Pricing is $3 per million input tokens, $0.15 per million cached input tokens (95% discount), and $15 per million output tokens. Thinking levels are low, medium, high (default), and xhigh. Higher levels increase reasoning depth and token use.<grok type="render_inline_citation" citation_id="22" />

Google positions Neon for complex, high-frequency workflows where Carbon’s full depth is unnecessary but Hydrogen’s speed is not enough. Internal tests show lower fabrication rates than prior models in Antigravity.<grok type="render_inline_citation" citation_id="41" />

## Access Neon in Google AI Studio

Open [Google AI Studio](https://aistudio.google.com). Sign in with a Google AI Pro or Ultra account. Neon appears in the model selector for paid users.

1. Start a new chat or prompt.
2. Select Gemini 4 Neon from the model dropdown.
3. Choose a thinking level if the UI exposes it (high is default).
4. Enter your prompt and run it.
5. Use “Get code” to export the request for your application.

Studio is useful for testing prompts before writing production code. Billing must be enabled on the associated API project for paid model use.

For Android developers, Neon is also selectable in Android Studio when you have the right plan.<grok type="render_inline_citation" citation_id="22" />

## Call Neon Through the Gemini API

Create an API key in Google AI Studio under your project. Enable billing. The paid tier is required for `gemini-4-neon`.

Install the official SDK:

```bash
pip install -U google-genai
```

Here is a Python example that sets a high thinking level:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-4-neon",
    contents="Review this function and suggest a fix for edge cases:\ndef avg(xs): return sum(xs) / len(xs)",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="HIGH"),
    ),
)

print(response.text)
```

The Interactions API also supports Neon. Use it for longer agent-style sessions:

```python
interaction = client.interactions.create(
    model="gemini-4-neon",
    input="Build a single-file HTML rate-limiter simulator with live sliders.",
)
print(interaction.output_text)
```

REST calls work the same way. Place the key in the `x-goog-api-key` header and post to the generateContent or interactions endpoint.<grok type="render_inline_citation" citation_id="25" />

![Person coding on a laptop at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Choose the Right Thinking Level

Start with high for most coding and analysis tasks. Drop to medium or low when you need faster responses and lower cost. Switch to xhigh for the hardest reasoning problems where every extra step helps.

Google reports that Neon at default high thinking costs less per completed task than Carbon while staying close on quality for many workflows. Test your own prompts to confirm.<grok type="render_inline_citation" citation_id="41" />

## Tips for Production Use

- Cache repeated system prompts or large context to use the $0.15 cached-input rate.
- Monitor token counts. Thinking tokens count toward the output price.
- For multi-step agents, consider the Interactions API so state persists server-side.
- Combine Neon with Hydrogen for mixed workloads: Neon for planning, Hydrogen for rapid execution. Antigravity’s Orchestrator already does this automatically.<grok type="render_inline_citation" citation_id="43" />
- Review the official model card for known limitations and safety results before shipping customer-facing features.

If you already integrate other Gemini 4 models, switching to Neon usually requires only a model-ID change. Request schema stays the same.

## Watch a Hands-On Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Q0ShBenKyqo"
    title="Gemini 4 Neon Is Here, And It’s a Beast!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related Reading

See how other Gemini 4 models fit Android apps in our [Gemini 4 Hydrogen Firebase AI Logic guide](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Sources

- Google blog: Introducing Gemini 4 Neon (18 November 2026)
- Google AI Studio: What’s new in Gemini 4 Neon
- Gemini 4 Neon model card, Google DeepMind
- Gemini API pricing and documentation
