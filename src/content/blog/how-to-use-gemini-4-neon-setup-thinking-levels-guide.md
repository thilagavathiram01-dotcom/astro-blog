---
title: "How to Use Gemini 4 Neon: Setup, Thinking Levels, and Tips"
description: "Step-by-step guide to accessing Gemini 4 Neon, choosing thinking levels, and getting better results in the app, AI Studio, and API."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1695144244472-a4543101ef35?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Gemini 4 Neon arrived on November 18, 2026 as Google’s balanced model for complex coding, knowledge work, and science tasks. It sits between the fast everyday Hydrogen and the deeper Carbon models, delivering frontier-level results with lower latency and cost for many workloads.

This guide shows exactly how to access Neon, set its thinking levels, and use it effectively in the Gemini app, Google AI Studio, and the API. All details come from Google’s official announcement and documentation.

## What Gemini 4 Neon offers

Neon brings a 1 million-token context window and supports text, images, audio, and video inputs. It ranks near the top on several independent benchmarks for coding agents, legal research, finance, and scientific reasoning while finishing tasks faster than larger models.

Pricing on the paid tier is $3 per million input tokens and $15 per million output tokens (including thinking tokens). Cached input tokens receive a 95% discount. Neon is not available on the free tier.

It works well for multi-file code changes, dense document analysis, spreadsheet work, and long-running agent sessions. In Google Antigravity it can act as an orchestrator that directs parallel Hydrogen sub-agents.

![Neon AI sign glowing on a circuit board](https://images.unsplash.com/photo-1695144244472-a4543101ef35?auto=format&fit=crop&w=800&q=80)

## Where you can use Neon

Google rolled Neon out on the same day to several surfaces:

- Gemini app for Google AI Pro and Ultra subscribers (listed as Deeper analysis or Gemini 4 Neon in the model picker)
- Google AI Studio on paid plans
- Gemini API on the paid tier (model ID `gemini-4-neon`)
- Google Antigravity for Pro and Ultra subscribers
- Gemini for business on Google Cloud

If you see a lock icon next to Neon, your current plan does not include it. Upgrade to AI Pro or Ultra to unlock it in the consumer app.

## How to switch to Neon in the Gemini app

1. Open gemini.google.com or the Gemini mobile app and sign in with a Pro or Ultra account.
2. Look at the model name at the bottom (or top) of the chat box. It often shows Auto or another model.
3. Tap or click the model name to open the picker.
4. Select Gemini 4 Neon or Deeper analysis (4 Neon).
5. Optionally choose a thinking level if the picker exposes it.
6. Start a new conversation or continue an existing one. Neon stays selected for that chat.

You can attach files, images, or spreadsheets with the plus button. Neon handles long documents and multi-step requests better than earlier models when the thinking level is set appropriately.

## Understanding the four thinking levels

Neon is the first Gemini 4 model with four thinking levels: low, medium, high (default), and xhigh. The level controls how much reasoning the model performs before answering. Higher levels improve quality on hard tasks but increase latency and token cost.

- **low** — Fewest tokens and lowest latency. Use for high-volume classification, simple extraction, or latency-sensitive chat.
- **medium** — Faster responses for interactive coding, live prototyping, and responsive tool calls.
- **high** (default) — Balanced choice for most complex coding, agent work, and knowledge tasks.
- **xhigh** — Deepest multi-step reasoning. Reserve for the hardest engineering, analytical, or scientific problems when high is not enough.

Start with high. Test all four levels on your real workload with a high max_output_tokens limit, then keep the lowest level that meets your quality bar. xhigh is useful for long-horizon debugging or research but costs more.

In the API you set it like this (Python example using the Interactions API):

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-4-neon",
    input="Audit this payment retry queue for race conditions and rewrite the lock logic.",
    generation_config={
        "thinking_level": "xhigh"
    }
)
print(interaction.output_text)
```

## Quickstart in Google AI Studio and the API

Open Google AI Studio, create a new prompt, and select the gemini-4-neon model from the dropdown. Paste a complex request and adjust the thinking level in the advanced settings if available.

For the API, install the latest google-genai SDK (version 2.34.0 or later is recommended), set your GEMINI_API_KEY from a paid project, and call the model as shown above. Neon supports both generateContent and the Interactions API.

Remove temperature, top_p, and top_k parameters if you are migrating from Gemini 3.x. Explicit caching is not supported; implicit caching applies automatically on longer prompts and discounts cached input by 95%. Set client timeouts to at least 15 minutes for hard prompts.

For outputs longer than 64K tokens, set background=true and raise max_output_tokens (up to the remaining context window).

![Developer workspace with multiple code screens under neon lighting](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Give Neon a clear success criteria and a way to verify its work. Point it at your test suite, ask it to write a verification script, or request screenshots for visual tasks. It iterates more reliably when it can check its own output.

Use it as an orchestrator in Antigravity. Let Neon plan and review while Hydrogen handles routine edits in parallel. This stretches your quota and keeps cost down.

Attach reference images or short screen recordings when describing UI or visual bugs. Neon extracts details from multimodal inputs more precisely than text-only prompts.

If you already work with other Gemini 4 models, see the related guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). The same alignment, verification, and skill-capture practices apply directly to Neon.

Watch token usage. Thinking tokens bill as output. Lower the thinking level or use Hydrogen for high-volume sub-tasks when Neon’s extra reasoning is not required.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Q0ShBenKyqo"
    title="Gemini 4 Neon Is Here, And It’s a Beast!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 Neon gives you frontier-level intelligence at a speed and price that fits everyday complex work. Switch to it in the Gemini app if you have Pro or Ultra, or call it from AI Studio and the API with model ID gemini-4-neon. Start with the default high thinking level, test xhigh only when needed, and give it clear verification signals.

The model is available today on the surfaces listed above. Check Google’s official announcement and the AI Studio what’s-new page for the latest model card and migration notes.

**Sources**

- Introducing Gemini 4 Neon — Google Blog, November 18, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- What’s new in Gemini 4 Neon — Google AI Studio documentation
- Gemini 4 Neon model card and safety report (linked from the announcement)
