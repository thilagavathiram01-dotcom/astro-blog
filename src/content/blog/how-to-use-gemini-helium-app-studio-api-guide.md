---
title: "How to Use Gemini Helium: App, Studio & API Guide"
description: "Step-by-step guide to using Gemini Helium free in the Gemini app, Google AI Studio, and API. Covers thinking levels, pricing, and tips."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1762328862557-e0a36587cd3c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of its predecessor Hydrogen at the default thinking level while using over 40% fewer output tokens. Developers and everyday users can access it today through the Gemini app, Google AI Studio, and the Gemini API.

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. It carries a unified 1 million-token context window and five thinking levels. Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens on the paid tier.

This guide shows exactly how to start using it on each surface.

## What Gemini Helium Offers

Helium scores 55 on the Artificial Analysis Intelligence Index v5.1 at its xhigh thinking level, up from 50 for Hydrogen. Internal coding tests show 20% to 30% lower estimated costs at medium thinking and up to twice the speed on coding turns at xhigh. It also cuts unrequested actions by more than half and fabricated claims nearly in half compared with Hydrogen.

Inputs include text, images, audio, video, and documents (PDF, Office, OpenDocument). Output is text. Maximum synchronous output is 65,536 tokens by default, with long decode up to the full 1M context window available in the background. Thinking levels run from minimal (API only) through low, medium, high (default), and xhigh.

Helium is the default model for the new Gemini agent that rolled out earlier in December. Google AI Pro and Ultra subscribers can also use it in AI Mode in Search.

![Person holding a smartphone displaying code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Use Helium in the Gemini App

The Gemini app is the fastest way for most people to try Helium.

1. Open the Gemini app on Android or iOS, or visit gemini.google.com in a browser.
2. Sign in with your Google account.
3. Look at the model selector near the prompt box. Free accounts stay on Auto. Google routes suitable prompts to Helium automatically when the task fits.
4. On Google AI Plus, Pro, or Ultra plans, tap the model name and select Helium from the list. You can also adjust the thinking level for that conversation.

Free users cannot force Helium on every prompt in regular chat, but Auto already uses it for many everyday tasks. Paid subscribers get manual selection. Helium also powers Tasks and the Agent tab.

For Android developers integrating Gemini features, see our guide on [adding Gemini Helium to Android apps with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Use Helium in Google AI Studio

AI Studio gives full control over the model and thinking level, even on the free tier.

1. Go to aistudio.google.com and sign in.
2. Start a new prompt or open an existing one.
3. In the model selector, choose gemini-helium.
4. Set the thinking level: Minimal, Low, Medium, High (default), or Xhigh.
5. Optionally enable Google Search grounding or other tools.
6. Enter your prompt and run it.

AI Studio is ideal for testing document analysis, code generation, or long-context tasks before moving to production. The free tier covers Helium with standard rate limits. Paid API keys unlock higher quotas.

## Call Helium Through the Gemini API

Developers use the model ID `gemini-helium` in the Interactions API or GenerateContent.

Here is a minimal Python example with the Google Gen AI SDK:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")

interaction = client.interactions.create(
    model="gemini-helium",
    input="Summarize the key points of this document in five bullets.",
    thinking_level="high"  # or minimal, low, medium, xhigh
)

print(interaction.output)
```

Install the SDK with `pip install -U google-genai`. Get an API key from AI Studio under API keys. The same model works in JavaScript, Java, Go, and REST.

Helium supports code execution, function calling, structured outputs, computer use, and Google Search grounding. Implicit context caching applies automatically on shared prefixes of 4,096 tokens or more (95% read discount). Explicit caching is not supported.

For production workloads, Helium works as a parallel subagent under larger models such as Gemini Neon or Carbon. It handles scoped edits, bug fixes, and high-frequency tool calls that would be slower or more expensive on a frontier model.

![Lines of source code on a screen](https://images.unsplash.com/photo-1557562645-4eee56b29bc1?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Choose Medium or High thinking for factual or multi-step work. Lower levels trade accuracy for speed.
- Attach documents or images when the answer depends on specific content. Helium handles multimodal inputs natively.
- Ask it to flag unverified details or say “not stated” when information is missing.
- For agent workflows, let a larger model plan and dispatch Helium workers for parallel research or implementation steps.
- Monitor token usage. Fewer output tokens at the same intelligence level reduce cost on high-volume runs.

If you are building voice or Live experiences, check our earlier guide on [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## Conclusion

Gemini Helium gives everyday users and developers a faster, more efficient model without raising the token price. Free access through Auto in the Gemini app and full selection in AI Studio lowers the barrier. API users get the same capabilities with configurable thinking levels and a 1M context window.

Start with a simple prompt in the app or Studio today, then move to the API once you confirm the results meet your needs. Official details remain at the [Gemini Helium announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) and the [AI Studio model page](https://aistudio.google.com/docs/models/gemini-helium).

## Sources

- Introducing Gemini Helium, Google Blog, 18 December 2026
- Gemini Helium model documentation, Google AI Studio
- Developer's guide to Gemini Helium, Google Cloud
- Google Gemini official YouTube announcement

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
