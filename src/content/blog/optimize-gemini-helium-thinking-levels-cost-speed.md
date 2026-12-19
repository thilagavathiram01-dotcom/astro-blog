---
title: "Optimize Gemini Helium Thinking Levels for Cost and Speed"
description: "Choose the right Gemini Helium thinking level from minimal to xhigh to cut output tokens by over 40% while keeping strong performance on coding and high-volume tasks."
pubDate: 2026-12-19T10:30:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as a faster, more efficient model for high-volume workloads. At its default thinking setting it matches Gemini Hydrogen’s top intelligence score while using over 40% fewer output tokens.

Helium costs the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. The main lever for cost and latency is the thinking level. Helium offers five levels: minimal, low, medium, high (default), and xhigh.

This guide shows how to select and set those levels in Google AI Studio and the API so you spend less without losing needed quality.

## What Gemini Helium Adds

Helium replaces Hydrogen for many everyday and high-volume uses. It carries a 1 million token context window and supports text, images, audio, video, and PDFs. Implicit context caching is on by default.

In internal tests, Helium lowered estimated live coding costs by 20% to 30% at medium thinking and completed coding turns up to two times faster at xhigh. On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh versus 50 for Hydrogen.

You can access it today in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app (via Auto for free users), and AI Mode in Search for Pro and Ultra subscribers.

![Developer working at a laptop with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Thinking Levels Explained

Thinking is always on. You control how much the model reasons before answering with the `thinking_level` parameter.

- **minimal**: Lowest latency. Best for simple, high-volume calls. Available mainly through the API.
- **low** and **medium**: Everyday tasks where speed matters more than maximum depth.
- **high**: Default. Matches Hydrogen’s top score with far fewer output tokens.
- **xhigh**: Deepest reasoning. Use for hard multi-step coding or analysis.

Start with high for complex work. Drop to medium or low once you confirm quality holds. Reserve xhigh for problems that need extra depth. Always test with your own prompts and a high `max_output_tokens` so the limit does not truncate answers.

## Set Thinking Levels in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com).
2. Select the model **gemini-helium** in Model settings.
3. Choose the Thinking level: Minimal, Low, Medium, High (default), or XHigh.
4. Adjust Output token limit (up to 1,048,576) and any tools such as Grounding.
5. Run your prompt and compare latency and token use against the previous level.

The Studio interface is the fastest way to experiment before you hard-code a level in production.

## Set Thinking Levels in the API

Use the Interactions API or GenerateContent. Here is a minimal Python example with the Google Gen AI SDK:

```python
from google import genai
from google.genai import types

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Explain the difference between minimal and high thinking levels in one short paragraph.",
    generation_config=types.GenerateContentConfig(
        thinking_level="medium",
        max_output_tokens=1024
    )
)
print(interaction.output_text)
```

For the lowest latency on simple calls, set `thinking_level` to `"minimal"`. For long background jobs that may exceed 64K output tokens, pass `background=True` and a higher `max_output_tokens`.

See the official developer guide for full parameter details and migration notes from Hydrogen.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Cost and Speed

- Measure token use on your real prompts before and after changing levels. The 40% reduction is typical at default, not guaranteed on every task.
- Use minimal or low for classification, short summaries, or routing agents. Use high or xhigh for code generation and multi-step reasoning.
- Helium defaults video processing to AUTO (short clips static, long videos agentic). Override per part if needed.
- Combine with implicit caching. Repeated prefixes of 4,096 tokens or more receive a large discount.
- For parallel subagents, medium or high often gives the best balance of speed and reliability.

If you are already on Hydrogen, switching the model ID to `gemini-helium` and keeping the default high level is a low-risk first step. Then dial the thinking level down on non-critical paths.

## Conclusion

Gemini Helium gives you the same price as Hydrogen with stronger efficiency. The thinking levels are the control that lets you trade depth for speed and lower output costs. Test minimal through xhigh on your own workloads, start with high, and drop where quality still meets your bar.

For a broader look at getting started, see our [Gemini Helium quickstart guide](/blog/gemini-helium-quickstart-guide/).

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud Documentation
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio
