---
title: "Optimize High-Volume Coding with Gemini Helium Thinking Levels"
description: "Practical guide to using Gemini Helium thinking levels (minimal to xhigh) in AI Studio and API to reduce costs and improve speed for coding workflows."
pubDate: 2026-12-29T21:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "how-to", "productivity"]
noindex: false
---

Google released Gemini Helium on December 18, 2026, as the efficient successor to Gemini 4 Hydrogen. It targets high-volume workloads, parallel subagents, and everyday coding tasks. At its default high thinking level, it matches Hydrogen's top intelligence score while using over 40% fewer output tokens.

Helium uses the model ID `gemini-helium`. It is available in Google AI Studio and the Gemini API on free and paid tiers. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens. Thinking tokens count as output, so the thinking level you choose is the main cost control.

This guide shows how to select and apply the five thinking levels for coding work so you get the right balance of speed, quality, and spend. For Android-specific integration, see our post on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Why thinking levels matter for coding cost

Helium offers five levels: minimal, low, medium, high (default), and xhigh. Higher levels produce more internal reasoning before the final answer. That improves accuracy on hard tasks but raises token use and latency.

Independent measurements from Artificial Analysis on the Intelligence Index v5.1 show clear trade-offs. At xhigh the score reaches 55 with roughly 166k output tokens per task. At high it scores 50 with about 96k tokens. Medium drops to 40 with around 44k tokens. Low and minimal fall further, to 25 and 21, with far fewer tokens and sub-second to low-minute response times.

Google reports that medium thinking cut estimated live-coding costs 20% to 30% versus higher settings, while xhigh finished coding turns up to twice as fast as Hydrogen in internal tests. Matching the level to the task avoids paying for deep reasoning on simple edits.

![Python source code on a computer screen](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=800&q=80)

## Set thinking levels in Google AI Studio

AI Studio is the fastest place to test. Open aistudio.google.com and create a new prompt. Select Gemini Helium from the model picker. The thinking level dropdown appears next to it.

Choose minimal or low for classification, extraction, or short rewrites. Use medium for interactive coding and scoped edits. Keep high as the default for multi-step work. Reserve xhigh for difficult debugging or repository-wide investigations when latency is acceptable.

Run the same prompt at different levels and compare the usage metadata. Note the thoughtsTokenCount and total tokens. This shows the real cost difference before you move the setting into production code.

## Control thinking levels in the Gemini API

In the Google Gen AI SDK, pass a ThinkingConfig. For generateContent calls:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this retry logic to use async locks and add timeout handling.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium",
            include_thoughts=True
        )
    )
)
print(response.text)
print(response.usage_metadata)
```

For the Interactions API:

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="Audit the payment queue for race conditions.",
    generation_config={"thinking_level": "high"}
)
print(interaction.output_text)
```

Valid values are "minimal", "low", "medium", "high", and "xhigh". The default is high if omitted. Minimal is API-only and not available in every surface such as Antigravity.

In JavaScript the pattern is the same with thinkingConfig.thinkingLevel.

## Recommended levels for common coding tasks

Match the level to the job:

- Minimal or low: routing, labeling, simple extraction, or high-volume triage where speed matters more than multi-step reasoning. Watch accuracy; hallucination rates rise sharply at the lowest settings.
- Medium: everyday interactive coding, scoped bug fixes, UI iteration, and parallel subagent work. Google notes lower estimated costs here with strong results on many practical tasks.
- High (default): multi-step coding, tool calling, document analysis, and most agent loops. It matches Hydrogen's peak intelligence with substantially fewer tokens.
- Xhigh: hard debugging, repository sweeps, complex reports, or cases where high falls short. Expect higher latency and token use; use it selectively.

For parallel subagents, run Helium at medium or low while a larger model such as Neon handles planning. This keeps the expensive coordination on the frontier model and the volume work on the efficient one.

![Abstract AI text behind a fence](https://images.unsplash.com/photo-1790939834679-c4ad9487b45c?auto=format&fit=crop&w=800&q=80)

## Measure and adjust in production

Log usage_metadata on every call. Track thoughtsTokenCount separately from the final answer tokens. Set a baseline with the default high level, then drop one level at a time on representative traffic and compare quality, latency, and cost.

Implicit caching applies on the paid tier at $0.075 per million cached input tokens. Structure repeated context so the cache hits. Batch and Flex tiers cut rates in half when latency allows.

Start with medium for most coding pipelines. Raise to high only when metrics show quality gaps. Drop to low or minimal for pure classification or routing layers. Re-benchmark when you migrate existing Hydrogen workloads because medium is calibrated slightly differently.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OT2ugAyFD3c"
    title="New Gemini Helium is INSANE!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for lower spend

Write tight prompts that state the exact output format and constraints. This reduces unnecessary reasoning. Prefer structured outputs (JSON schema) so the model stays on track without extra thinking.

For long documents or video, test automatic processing defaults. Helium processes short clips statically and longer ones agentically when set to auto. Explicit settings can change token counts.

Monitor for higher hallucination at low and minimal levels on factual or knowledge tasks. Prefer medium or high when the answer will be used directly. Combine with Google Search grounding when freshness matters.

In multi-turn agents, replay thought signatures exactly as returned. This keeps the conversation coherent without redoing work.

## Conclusion

Gemini Helium gives developers a direct dial for intelligence versus cost through its five thinking levels. Default high already delivers Hydrogen-level results with over 40% fewer output tokens. Medium often provides the best cost-performance point for high-volume coding, while minimal and low handle latency-sensitive routing. Xhigh remains available for the hardest cases.

Test levels in AI Studio, instrument your API calls, and adjust based on measured token use and quality. The result is faster, cheaper coding workflows without sacrificing the reliability Helium adds over its predecessor.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio: What's new in Gemini Helium
- Google Cloud: Developer's guide to Gemini Helium
- Artificial Analysis Intelligence Index measurements (December 2026)
- Gemini API thinking documentation
