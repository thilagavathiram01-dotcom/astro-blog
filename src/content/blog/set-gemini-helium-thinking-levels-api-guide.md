---
title: "How to Set Gemini Helium Thinking Levels in the API"
description: "Choose minimal, low, medium, high or xhigh thinking levels on Gemini Helium to cut API costs while keeping results strong."
pubDate: 2026-12-30T16:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on 18 December 2026. The model matches the top intelligence score of its predecessor Gemini Hydrogen at the default thinking level while using over 40 percent fewer output tokens. Pricing stays the same: $1.50 per million input tokens and $7.50 per million output tokens. The unified context window holds 1 million tokens.<grok type="render_inline_citation" citation_id="140" />

Helium adds a fifth thinking level called minimal. You control how much the model reasons before it answers. Higher levels improve quality on hard tasks but raise latency and token use. Thinking tokens bill at the output rate, so the level you pick directly affects cost.<grok type="render_inline_citation" citation_id="155" />

## What the five thinking levels do

Gemini Helium supports minimal, low, medium, high (default), and xhigh. Minimal is available only through the API. Google Antigravity does not offer it. Medium and high were retuned for better accuracy with fewer tokens than on Hydrogen.<grok type="render_inline_citation" citation_id="155" />

| Level | Typical use | Token and speed trade-off |
| --- | --- | --- |
| minimal | Classification, extraction, routing | Near-off thinking, lowest latency and spend |
| low | Simple rewrites, log triage, light tool calls | Few tokens, fast responses |
| medium | Interactive coding, scoped edits | Balanced; Google reports 20-30% lower coding costs vs Hydrogen |
| high | Everyday coding, multi-step agents, document analysis | Default; matches Hydrogen top score with >40% fewer output tokens |
| xhigh | Complex debugging, multi-document reports | Deepest reasoning, highest latency and token use |

Start with high for most work. Drop to medium or low when speed or volume matters more than peak quality. Reserve xhigh for cases where high falls short.<grok type="render_inline_citation" citation_id="158" />

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Set the level in the Google Gen AI SDK

Install or upgrade the SDK first:

```bash
pip install --upgrade google-genai
```

Create a client, then pass a thinking_config in the GenerateContent call. The model ID is gemini-helium.<grok type="render_inline_citation" citation_id="195" />

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle null inputs and add a unit test.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="MEDIUM",  # MINIMAL, LOW, MEDIUM, HIGH (default), XHIGH
        ),
    ),
)

print(response.text)
```

For the Interactions API, set thinking_level inside generation_config:

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="List the three main bugs in this snippet and show only the corrected lines.",
    generation_config={"thinking_level": "low"},
)
print(interaction.output_text)
```

You can also enable thought summaries with include_thoughts=True if you want to inspect the reasoning path. Thought signatures must be replayed on multi-turn function-calling flows.<grok type="render_inline_citation" citation_id="195" />

## Match the level to the task

Use minimal for high-volume classification or JSON extraction where latency dominates. Check accuracy carefully; independent tests show higher hallucination rates at the lowest setting. Low works for straightforward summaries and light routing. Medium fits live coding sessions and interactive agents where you need speed without a big quality drop.<grok type="render_inline_citation" citation_id="163" />

High is the safe default for most production coding and document work. It already delivers the efficiency gains Google advertised. Step up to xhigh only for hard multi-step debugging or long analytical reports when you can accept longer waits and higher bills. Helium finishes coding turns up to twice as fast at xhigh in Google's internal tests compared with Hydrogen.<grok type="render_inline_citation" citation_id="160" />

![Hands typing code on a laptop](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for lower spend

Keep prompts focused. Ask for the exact output format you need instead of open-ended explanations. Helium skips long preambles when the request is precise. For parallel subagents, run Helium workers at medium or high under a larger planner model such as Neon. This pattern keeps the expensive reasoning on the coordinator and the volume work on the efficient model.<grok type="render_inline_citation" citation_id="195" />

Test a representative set of prompts at two adjacent levels before you lock a production setting. Measure both quality and total tokens. Implicit context caching (95% discount on shared prefixes starting at 4,096 tokens) further reduces cost on repeated prefixes. Helium does not support explicit caching.<grok type="render_inline_citation" citation_id="195" />

If you already have guides for the Gemini app or AI Studio, see the related post on [accessing Gemini Helium for cyber workloads](/blog/access-gemini-helium-for-cyber-fairwind-guide/). The same thinking_level parameter works across the API surfaces.

## Conclusion

Gemini Helium gives you a single model ID with five thinking levels. Default to high for quality and efficiency. Drop to medium or low for volume, and use xhigh only when the extra depth pays for itself. The change is one parameter in the Google Gen AI SDK. Start with a small test set, measure tokens, and scale from there.

## Sources

- Google Cloud: Developer's guide to Gemini Helium
- Google AI Studio: Gemini Helium model page and thinking documentation
- Google blog: December 2026 AI updates and Helium launch details
