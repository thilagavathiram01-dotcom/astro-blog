---
title: "How to Choose Gemini Helium Thinking Levels for Coding"
description: "Practical guide to Gemini Helium thinking levels from minimal to xhigh. Balance speed, cost, and quality for coding and high-volume agent tasks."
pubDate: 2026-12-29T17:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of Gemini Hydrogen at the default thinking setting while using over 40% fewer output tokens. Developers get five thinking levels to control latency and cost on coding and agent workloads.

This guide shows how to select the right level for different coding tasks, with setup steps in Google AI Studio and the API. All figures come from the official Google announcement.

## Why thinking levels matter for Helium

Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens with a 1 million-token context window. Output tokens include thinking tokens. Lower thinking levels reduce those tokens and finish turns faster.

Official internal live coding tests showed 20% to 30% lower estimated costs at medium thinking versus Hydrogen. At xhigh, coding turns completed up to two times faster. The model also cut developer cancellations or reverts by 40% in those tests.

Five levels are available:

- minimal (API only): lowest latency for high-volume routing or simple classification.
- low: minimal reasoning for straightforward edits.
- medium: balanced for most debugging and refactors.
- high (default): stronger reasoning for architecture and multi-file work.
- xhigh: maximum depth for complex open-ended coding.

![Laptop screen showing lines of code in a dark editor](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Set thinking levels in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Create a new prompt or open an existing chat.
3. Select the gemini-helium model from the model picker.
4. Open the thinking level control (usually near the model name or in settings).
5. Choose minimal, low, medium, high, or xhigh.
6. Run your coding prompt and note the response time and token usage shown in the interface.

Start with high for a baseline. Switch to medium for repeated refactors and watch the token count drop. Use low or minimal for batch classification of issues or simple comment updates.

## Call Helium with thinking levels via the API

Install the latest Google Gen AI SDK:

```bash
pip install --upgrade google-genai
```

Set your API key as an environment variable. Then use this Python pattern with the GenerateContent endpoint:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle empty lists without changing the public API.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium"
        )
    )
)

print(response.text)
print("Thought tokens:", response.usage_metadata.thoughts_token_count)
```

Change thinking_level to "low", "high", or "xhigh" as needed. Minimal is supported on the API for high-volume paths. The Interactions API also accepts the same thinking_config for multi-turn agent loops.

Implicit context caching is available at $0.075 per million cached input tokens. Explicit caching is not supported on Helium.

## Match levels to coding tasks

Use this mapping based on official performance notes:

- Simple renames, comment cleanup, or issue triage: low or minimal. Expect the lowest token count and fastest replies.
- Bug fixes and single-file refactors: medium. Official tests showed solid cost savings here without large quality drops.
- Multi-file changes, root-cause analysis, or pull-request reviews: high (default). Matches Hydrogen’s top score with fewer tokens.
- Large codebase investigations or parallel subagent research: xhigh. Completes coding turns up to twice as fast in internal tests while leading class benchmarks.

For agent workflows, pair Helium at medium or high as a parallel subagent while a larger model such as Gemini Neon handles planning. Official results on SWE-sweep improved when parallel subagents were used.

![Close-up of a developer’s hands on a keyboard with code on screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Tips for production use

- Log thought token counts for a sample of requests. Switch levels if thinking tokens dominate the bill on simple tasks.
- Prefer medium for most interactive coding sessions. Reserve xhigh for overnight batch jobs or hard debugging.
- Combine with Google Search grounding or code execution tools when the task needs fresh data or test runs.
- Test the same prompt across two levels in AI Studio before locking a production setting.
- Monitor reverts. Official internal data showed 40% fewer cancellations, but your codebase may differ.

For Android integration of the same model, see our guide on [adding Gemini Helium with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium’s thinking levels give direct control over the speed-cost-quality trade-off. Start in AI Studio with the default high setting, then drop to medium or low for high-volume coding work. Move the same configuration into the API once you confirm the token savings on your own prompts.

The model is available today in the Gemini API, AI Studio, and Antigravity. Check the official model card and pricing page for any later updates to levels or rates.

## Sources

- Google Blog: [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) (December 18, 2026, updated December 23)
- Google AI Studio and Gemini API documentation for thinking_config and model ID gemini-helium
- Official Google Gemini YouTube announcement
