---
title: "Gemini Helium Thinking Levels Explained for Developers"
description: "Master Gemini Helium thinking levels from minimal to xhigh. Step-by-step guide for Google AI Studio and API to cut costs while keeping quality."
pubDate: 2026-12-24T12:05:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as the faster, more efficient successor to Gemini 4 Hydrogen. It matches Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens, according to Google’s announcement.<grok type="render_inline_citation" citation_id="21" />

Helium adds a fifth thinking level called minimal. Developers can dial reasoning depth from near-off to maximum on a 1 million token context window. The right setting cuts latency and cost without dropping quality on routine work.

This guide shows how to choose and set thinking levels in Google AI Studio and the Gemini API.

## What Thinking Levels Control

Thinking level sets how much internal reasoning the model performs before answering. Higher levels improve multi-step accuracy. They also increase latency and billed output tokens, since thinking tokens count as output.<grok type="render_inline_citation" citation_id="81" />

Helium supports five levels:

| Level | Best for | Trade-off |
|-------|----------|-----------|
| minimal | Classification, extraction, routing | Lowest latency, near-off thinking |
| low | High-volume subagents, simple rewrites | Light reasoning, fast |
| medium | Interactive coding, live prototyping | Balanced speed |
| high (default) | Most coding, agents, knowledge work | Recommended starting point |
| xhigh | Hard multi-step problems | Deepest reasoning, highest cost |

Start with high. Drop lower when token counts or latency matter. Reserve xhigh for cases where high falls short.<grok type="render_inline_citation" citation_id="81" />

![Developer adjusting AI settings on laptop](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Set Levels in Google AI Studio

AI Studio is the fastest place to test levels before writing code.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in.
2. Create a new prompt.
3. Select Gemini Helium from the model picker.
4. Open advanced settings or the thinking dropdown.
5. Choose minimal, low, medium, high, or xhigh.
6. Run the same prompt at different levels and compare the token counter on the right.

Watch the readout. Moving from medium to xhigh can multiply reasoning tokens on identical input. Free tier rate limits apply; attach billing for higher volume.<grok type="render_inline_citation" citation_id="30" />

## Set Levels in the Gemini API

Use the Interactions API or generateContent. The model ID is gemini-helium.

Install the SDK:

```bash
pip install -U google-genai
```

Python example with the Interactions API:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Classify this support ticket and extract the order ID.",
    generation_config={
        "thinking_level": "minimal"
    }
)
print(interaction.output_text)
```

For generateContent:

```python
from google.genai import types

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function for clarity.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium"
        )
    )
)
print(response.text)
```

Set thinking_level to one of: minimal, low, medium, high, xhigh. Default is high. Output tokens, including thinking, bill at $7.50 per million on the paid tier. Input is $1.50 per million.<grok type="render_inline_citation" citation_id="21" />

![Code on screen with AI workspace](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## When to Choose Each Level

**Minimal** works for narrow, checkable tasks. Pull an order ID, detect language, or route a ticket. Latency stays lowest.

**Low** fits high-throughput subagents that still need light checks. Use it for log triage or bulk classification where full reasoning is unnecessary.

**Medium** suits interactive coding and live UI work. Google’s internal tests showed 20–30% lower estimated coding costs at medium versus Hydrogen.<grok type="render_inline_citation" citation_id="21" />

**High** is the default for complex coding, agent loops, tool calling, and multimodal documents. It matches Hydrogen’s top intelligence score while using fewer tokens.

**Xhigh** is for hard multi-step coding or agent problems where high is insufficient. Expect higher latency and token use. Run evaluations with a high max_output_tokens so the limit does not truncate answers.<grok type="render_inline_citation" citation_id="81" />

Test your own prompts across levels. Measure quality against a known answer set, then pick the lowest level that meets the bar.

## Tips for Production

- Pair Helium with larger models such as Gemini Neon for planning while Helium handles parallel worker tasks.
- Monitor token usage in AI Studio or API responses. Thinking tokens are billed as output.
- For video, Helium defaults to automatic processing. Short clips use a static pass; longer ones use agentic mode, with reported token savings up to 88% on long recordings.
- Free tier works for prototyping. Enable billing before production traffic.
- If you build Android apps, see the related guide on adding Gemini Helium with Firebase AI Logic: [/blog/add-gemini-helium-android-firebase-ai-logic/](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Conclusion

Gemini Helium gives developers fine control over reasoning depth. Choose minimal or low for speed and cost on simple tasks. Stay at high for most work. Use xhigh only when quality demands it. Test in AI Studio, then lock the level in API calls. The result is faster, cheaper high-volume workflows without sacrificing reliability on the jobs that matter.

## Sources

- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio docs: What’s new in Gemini Helium and Thinking guide
- Gemini API model page for gemini-helium

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini 4 Helium for FREE ( 2 Platforms )"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
