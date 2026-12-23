---
title: "How to Use Gemini Helium in App and Studio"
description: "Step-by-step guide to access Gemini Helium in the Gemini app, AI Studio, and API for faster tasks and coding."
pubDate: 2026-12-23T14:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Hydrogen as the faster, more efficient model for high-volume work and everyday agent tasks. At its default thinking level it matches Hydrogen’s intelligence while using over 40% fewer output tokens.

Helium is available today in the Gemini app, Google AI Studio, the Gemini API, Antigravity, and for Pro/Ultra subscribers in AI Mode in Search. Free users reach it through Auto model selection. Paid users can select it directly.

This guide shows exactly how to start using it on each surface.

## What Gemini Helium Changes

Helium focuses on intelligence per token. It leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at xhigh. In internal coding tests it cut estimated costs 20–30% at medium thinking and finished turns up to twice as fast at xhigh compared with Hydrogen.

It is the default model for the new Gemini agent. That means multi-step tasks in one continuous conversation run on Helium for eligible users. Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window.

Five thinking levels are available: minimal (API), low, medium, high (default), and xhigh. Minimal is useful for latency-sensitive routing.

![Person holding a smartphone showing an AI interface](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## Use Helium in the Gemini App

Open the Gemini app on Android, iOS, or the web at gemini.google.com. Sign in with your personal Google Account.

On free accounts leave the model selector on Auto. Google routes multi-step or reasoning-heavy prompts to Helium when appropriate. Most quick lookups still go to lighter models to protect quota.

On Google AI Pro or Ultra plans you can choose Helium manually:

1. Start a new chat.
2. Tap or click the model name near the prompt box.
3. Select Helium from the list.
4. If a thinking level appears, pick Low, Medium, or High. High is the default.

Your choice sticks for that conversation. The Agent tab also defaults to Helium where the feature has rolled out (currently US, Canada, Australia, and South Korea).

After you send a multi-step request—planning a trip, comparing quotes, or turning notes into an outline—Helium works faster and grounds replies better than previous defaults.

## Try Helium in Google AI Studio

AI Studio is the fastest place to test thinking levels and long context without writing code.

1. Go to aistudio.google.com and sign in.
2. Click Create new prompt.
3. Open the model picker in the right panel.
4. Choose Gemini Helium (gemini-helium).
5. Set the Thinking level dropdown to minimal, low, medium, high, or xhigh.
6. Add files, PDFs, or short video if needed, then run the prompt.

You see token counts and can iterate immediately. The free tier works for testing; paid tiers raise rate limits.

## Call Helium from the Gemini API

Developers use the model ID `gemini-helium`. The Interactions API or GenerateContent both work.

Minimal Python example:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Summarize this document and list three action items."
)
print(interaction.output_text)
```

Set thinking level in the request body when you need something other than the high default. Minimal thinking is available only through the API.

The same pricing and 1M context apply. Helium also works well as a parallel subagent under larger models such as Neon or Carbon in Antigravity.

![Laptop and code on a desk for AI development](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Give multi-step prompts rather than single lookups. Auto selection (and Helium itself) performs best when the request needs planning, comparison, or tool use.

Stay on Wi-Fi for large uploads. The 1M context handles long documents, but initial processing still takes time.

Check the model label on replies when your app shows it. That confirms whether Auto chose Helium.

For agent tasks, open the Agent tab instead of a normal chat. Helium is the default there and keeps context across turns.

If you already use the older Messages connector or other Connected Apps, Helium can combine that context with Gmail, Calendar, and Maps once those connectors are active. See the related guide on agentic Gemini Live for voice hand-offs.

## Limitations to Know

Free accounts cannot force Helium on every prompt; Auto decides. Paid plans unlock the manual selector and higher limits.

Availability of the Agent tab is still limited to four countries. AI Mode in Search requires Pro or Ultra.

Thinking-level controls beyond the default are fuller in AI Studio and the API than in the consumer app.

## Conclusion

Gemini Helium is live now for everyday users and developers. Open the Gemini app and leave Auto on, or pick Helium directly if you have a paid plan. In AI Studio select the model and set the thinking level you need. The API uses the straightforward `gemini-helium` ID.

The efficiency gains—fewer tokens, faster turns, stronger multi-step results—show up immediately on real tasks. Start with a practical multi-step request today.

## Sources

- Introducing Gemini Helium, blog.google, December 18, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Gemini Helium model card, Google DeepMind: https://deepmind.google/models/model-cards/gemini-helium/
- Developer's guide to Gemini Helium, Google Cloud: https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini 4 Helium for FREE (2 Platforms)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

For more on agent features, read the [agentic Gemini Live guide](/blog/agentic-gemini-live-android-ios-guide/).
