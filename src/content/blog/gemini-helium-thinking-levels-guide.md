---
title: "Gemini Helium Thinking Levels: How to Choose the Right Depth"
description: "Guide to Gemini Helium's five thinking levels from minimal to xhigh. Learn when to use each for cost, speed, and quality in AI Studio and the API."
pubDate: 2026-12-23T16:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Gemini Helium gives developers fine control over how deeply the model reasons before answering. Released on December 18, 2026, it succeeds Gemini Hydrogen with the same pricing while using over 40% fewer output tokens at the default thinking level. Helium supports five thinking levels: minimal, low, medium, high (default), and xhigh.

Choosing the right level balances quality, latency, and cost. Thinking tokens are billed at the output rate of $7.50 per million tokens on the standard paid tier. Higher levels increase both response time and token use. This guide shows how to select and apply the levels in Google AI Studio and the Gemini API.

For Android integration details, see our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

![Abstract AI technology visualization](https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80)

## The five thinking levels

Helium defaults to high. Google reintroduced the minimal level for developers migrating latency-sensitive work from earlier Flash models. Minimal is available via the API but not in Google Antigravity.

Here is how the levels differ:

| Thinking level | Token use | Best for |
|----------------|-----------|----------|
| minimal | Near-off thinking, lowest latency | Fast chat, extraction, classification, latency-sensitive turns |
| low | Few tokens, low latency | High-throughput processing, routing, simple summaries |
| medium | Lower token use, faster responses | Interactive coding, live UI prototyping, tool calls |
| high (default) | Balanced intelligence and speed | Most tasks, complex coding, agentic execution, multimodal work |
| xhigh | Most tokens, deepest reasoning | Hard multi-step coding and agentic problems |

Start with high for complex work. Drop to medium, low, or minimal when optimizing for speed and cost. Reserve xhigh for cases where high falls short and you can accept higher latency.

Official guidance notes that medium and high on Helium are retuned for higher accuracy with fewer tokens compared with Hydrogen. Always rebenchmark existing workloads when migrating.

## When to use each level

Use minimal or low for high-volume labeling, triage, request routing, and classification. These levels keep latency low for production pipelines. Check accuracy carefully when stepping down to minimal, especially on video inputs. Google recommends verifying results for these workloads.

Medium works well for interactive coding sessions, scoped code edits, and responsive chat. Internal tests show Helium lowers estimated coding costs by 20% to 30% at medium thinking versus Hydrogen while remaining fast.

High is the recommended default for most everyday development, agentic execution, tool calling, and knowledge work. At this setting, Helium matches Hydrogen's top intelligence score while using over 40% fewer output tokens.

Xhigh is for hard multi-step coding, deep debugging, or complex agentic tasks. It scores 55 on the Artificial Analysis Intelligence Index v5.1, five points above Hydrogen. Coding turns complete up to two times faster at xhigh in Google's internal live tests. Expect higher token use and latency.

For parallel subagents, pair Helium (at high or medium) with a larger planner model such as Neon. Helium handles research, file lookups, and scoped implementation while the larger model coordinates.

![Close-up of computer code on a screen](https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=800&q=80)

## Set thinking levels in Google AI Studio

Google AI Studio is the fastest way to test levels:

1. Open aistudio.google.com and sign in.
2. Create a new prompt and select gemini-helium from the model picker.
3. Open run settings and choose the Thinking level dropdown (minimal, low, medium, high, or xhigh).
4. Run your prompt and compare token counts and response quality across levels.
5. Export the working prompt as code once results meet your quality bar.

The studio shows token usage so you can measure cost impact before deploying. Use the same evaluation set across levels to find the lowest setting that meets your accuracy needs.

## Set thinking levels in the API

Use the Interactions API or GenerateContent. Here is a Python example with the Interactions API:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Audit this payment retry queue for race conditions and rewrite the lock logic.",
    generation_config={
        "thinking_level": "medium"
    }
)

print(interaction.output_text)
```

For GenerateContent:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Write a thread-safe token bucket rate limiter in Go.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="HIGH"
        ),
    ),
)

print(response.text)
```

Note that thinking_budget is deprecated and returns an HTTP 400 error on Helium. Use thinking_level instead. Helium supports optional thought summaries by setting include_thoughts=True.

The unified context window is 1,048,576 tokens covering input, thinking, and output. Default max output is 65,536 tokens per request. Use long decodes or background execution for longer outputs.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/mQ9aD1d_2ow"
    title="How to Use Google AI Studio (2026): Complete Beginner’s Guide"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production use

Measure token use and latency on your own evaluation set. Artificial Analysis data shows large spreads: xhigh uses around 166,000 output tokens per task while minimal uses about 10,800. Costs scale accordingly.

Prefer medium or high for coding agents. Low and minimal score poorly on coding benchmarks such as Terminal-Bench, so reserve them for classification and routing.

Enable App Check and monitor usage if you integrate via Firebase AI Logic. Set budget alerts on paid projects. Implicit caching applies on prompts of at least 4,096 tokens and discounts cached input by 95%.

For video, Helium defaults to automatic processing: short clips use static mode and long videos use agentic mode. Override per part if needed.

Test edge cases including empty responses, safety blocks, and timeouts. Provide clear fallback messages for users.

## Conclusion

Gemini Helium's five thinking levels let you match reasoning depth to the task. Use minimal and low for high-volume, latency-sensitive work. Stay at the default high for most coding and agentic tasks. Move to xhigh only when deeper reasoning is required and higher cost is acceptable. Always evaluate on your own data before locking in a level.

Helium is available today on free and paid tiers in Google AI Studio, the Gemini API, Antigravity, and the Gemini app. Start with the default high setting, measure results, and adjust.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio: What's new in Gemini Helium
- Google Cloud: Developer's guide to Gemini Helium
- Google DeepMind: Gemini Helium model card
