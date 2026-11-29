---
title: "How to Use Gemini 4 Neon: Setup and Thinking Levels"
description: "Access Gemini 4 Neon in the Gemini app, AI Studio and API. Set thinking levels, control costs and complete multi-step tasks faster. Guide for Pro and Ultra users."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini 4 Neon on 18 November 2026. It sits between the fast Hydrogen model and the more deliberate Carbon model. Neon brings frontier-level reasoning to software engineering, knowledge work and science tasks while finishing faster and at lower cost per task than larger alternatives.

This guide shows how to access Neon, choose thinking levels, and avoid common cost surprises. All details come from Google’s official announcement and model documentation.

## What Gemini 4 Neon offers

Neon carries a 1-million-token context window. It accepts text, images, audio and video. Pricing is $3 per million input tokens and $15 per million output tokens. Cached input tokens drop to $0.15 per million (a 95 percent discount). There is no free tier for the model itself.

Google positions Neon for multi-step work that needs accuracy without the full latency of Carbon. Early independent rankings place it near the top of several intelligence and coding-agent indexes when run at its highest thinking setting. In the Gemini app it appears under the label “deeper analysis” for eligible subscribers.

You need a Google AI Pro or Ultra plan to use Neon inside the Gemini app and Google Antigravity. Developers can call it on the paid Gemini API tier via Google AI Studio or directly.

![Laptop showing code in a developer workspace](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Access Neon in the Gemini app

Open gemini.google.com or the Gemini mobile app. Below the prompt box you will see the current model name (often “Auto”). Click it. Select Gemini 4 Neon. A lock icon means your account does not yet have Pro or Ultra access.

The same model menu works in both Chat mode and Task mode. After you pick Neon you can also set the thinking level for that conversation. The choice stays active for the rest of the thread.

If you already use Tasks for multi-step jobs, pairing them with Neon gives stronger reasoning on the same free-to-paid boundary described in our [Gemini Tasks guide](/blog/how-to-use-free-gemini-tasks-guide/).

## Use Neon in Google AI Studio and the API

Developers start at aistudio.google.com. Create a new prompt and choose the model Gemini 4 Neon (model ID `gemini-4-neon`). You need a paid API key. The same model is available in Android Studio for paid Pro and Ultra subscribers.

Key parameter notes from Google’s documentation:

- Thinking levels are `low`, `medium`, `high` (default) and `xhigh`.
- Custom temperature, top_p and top_k values are ignored; the model uses fixed sampling.
- Implicit context caching activates automatically once the prompt exceeds roughly 4,096 tokens.
- Explicit caching is not supported on Neon.
- Max output tokens must be raised (for example to 65,536) because thinking tokens count against the same limit.

A short Python call with the official SDK looks like this in outline: set the model ID, pass `thinking_level="high"`, and raise the output token limit. Check the usage metadata on the second call to confirm cache hits.

## Choose the right thinking level

Google designed the four levels so teams can trade speed and cost against reasoning depth.

- **Low** — fewest tokens, lowest latency. Suitable for bulk processing or straightforward questions.
- **Medium** — balanced for interactive coding, live prototyping and responsive tool calls.
- **High** (default) — recommended for most complex coding, agent runs, multimodal work and tool calling.
- **Xhigh** — reserved for the hardest multi-step engineering, analysis or scientific problems where High is not enough.

Leaving the level unset causes Neon to use High. That can raise the bill because thinking tokens are priced the same as output tokens. For long sessions, start at Medium and raise only when the result needs more depth.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/JvIcxJIzonA"
    title="How to Use Gemini 4 Neon in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for lower cost and better results

Place static context (system instructions, long documents, codebases) at the top of the prompt and the actual question at the end. This improves cache reuse on subsequent calls.

Raise HTTP timeouts to at least 15 minutes or switch long jobs to background mode. Neon can spend several minutes thinking on hard problems.

In Google Antigravity, Neon can act as an orchestrator that directs cheaper Hydrogen sub-agents. This pattern keeps high-judgment steps on Neon while routing bulk work to the lower-cost model.

Review the official model card and safety report before deploying Neon on sensitive workloads. Google notes strong real-time safeguards against cyber and biosecurity misuse while still allowing legitimate work in those domains.

![Close-up of a laptop screen with programming code](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Limits and availability

Neon is not available on free Gemini accounts. Work and school accounts follow the same Pro/Ultra rules as personal accounts for the app surface. Regional availability follows the broader Gemini API and Gemini app footprint.

Context caching is implicit only. You cannot force a cache the way older Gemini models allowed. Monitor the `cached_content_token_count` field in API responses to confirm savings.

If a task fails or produces incomplete output, lower the thinking level or split the work. Provide a thumbs-down in the Gemini app so Google can improve the model.

## Conclusion

Gemini 4 Neon gives Pro and Ultra subscribers a practical middle ground: stronger reasoning than Hydrogen at a lower cost-per-task than Carbon. Select it from the model menu in the Gemini app, set an appropriate thinking level, and use the paid API or AI Studio for production code. Start with Medium or High on a real multi-step job this week and measure both quality and token spend.

## Sources

- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) — Google Blog, 18 November 2026
- Gemini 4 Neon model card and safety report (linked from the announcement)
- Google AI Studio and Gemini API documentation for thinking levels and caching
- [How to Use Gemini 4 Neon in Gemini](https://www.youtube.com/watch?v=JvIcxJIzonA) — The AI Margin
