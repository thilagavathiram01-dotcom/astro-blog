---
title: "How to Use Gemini Helium in AI Studio and App"
description: "Access Gemini Helium in the Gemini app, AI Studio, and API. Set thinking levels, compare it to Hydrogen, and use it for coding and multi-step tasks."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Helium on 18 December 2026 as a faster, more efficient model for high-volume work and everyday tasks. It replaces Gemini Hydrogen at the same price while using fewer output tokens and finishing coding turns quicker in Google’s tests.

Helium targets developers and everyday users who need reliable results without the latency or cost of larger frontier models. It supports a 1-million-token context window and five thinking levels so you can balance speed and depth.

This guide shows how to access it in the Gemini app, Google AI Studio, and the API, then how to choose thinking levels for different jobs.

## What Gemini Helium Changes

Google states that at its default thinking setting Helium matches Hydrogen’s top intelligence score while using over 40% fewer output tokens. In internal live coding tests it lowers estimated costs by 20–30% at the medium thinking level and completes coding turns up to twice as fast at the highest setting.

On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh thinking, up from Hydrogen’s 50. It also leads its class on Zapier’s AutomationBench v1.5 for multi-step business workflows. The model is priced at $1.50 per million input tokens and $7.50 per million output tokens.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Requirements and Availability

Helium is rolling out in the Gemini API, Google AI Studio (free and paid tiers), Google Antigravity, the Gemini app, and AI Mode in Google Search for Google AI Pro and Ultra subscribers. Free Gemini app users generally receive it via Auto model selection for suitable prompts rather than a manual picker.

You need a Google account. In AI Studio and the API the model ID is `gemini-helium`. Availability can vary by region and account type, so check the model picker in your own session.

## Use Helium in the Gemini App

Open the Gemini app on Android, iOS, or gemini.google.com. Near the input field you will see a model selector (often labelled Auto or the current model).

1. Tap or click the model selector.
2. If you have Google AI Pro or Ultra, choose Gemini Helium from the list. It replaces Hydrogen in the menu.
3. Free accounts usually stay on Auto. Complex or multi-step prompts are more likely to route to Helium.
4. Type your request and send it. Helium is also the default model for the new Gemini agent that handles continuous multi-step tasks.

You can switch models mid-conversation if your plan allows it. Results appear faster on routine requests than with larger models.

## Use Helium in Google AI Studio

Google AI Studio is the fastest place to test Helium with full control over thinking levels.

1. Go to aistudio.google.com and sign in.
2. Start a new prompt or open the Playground.
3. Open the model picker in the right panel and select Gemini Helium (`gemini-helium`).
4. Choose a thinking level from the dropdown: minimal, low, medium, high (default), or xhigh.
5. Paste a real task—summarise a long document, fix code, or plan a multi-step workflow—and run it.

You can upload PDFs, images, or short video clips because Helium accepts text, image, audio, and video inputs within the 1M-token window. Export the prompt as code when you are ready to move to the API.

![Laptop screen showing an AI code editor interface](https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=800&q=80)

## Call Helium from the Gemini API

Developers use the model ID `gemini-helium` in both the GenerateContent and Interactions APIs. The default thinking level is high and the synchronous output limit is 65,536 tokens (up to the full 1M shared context via background decoding).

A minimal Python example with the official client:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Summarise the key points of this project brief and list three next actions."
)
print(interaction)
```

Set thinking level via the API parameters if you need finer control. Repeated long prompts (4,096+ tokens) can receive automatic caching discounts. Check the current pricing and rate limits in the AI Studio documentation before production use.

## Choose the Right Thinking Level

Helium offers five levels so you can trade latency for depth:

- **Minimal / Low** — Fastest replies for simple rewrites, short answers, or high-volume classification.
- **Medium** — Good balance for coding edits and everyday analysis; Google notes lower estimated costs here versus Hydrogen.
- **High** (default) — Stronger reasoning for most multi-step work.
- **xhigh** — Maximum depth; used in the benchmarks that show Helium leading its class.

Start with high for new tasks, then drop to medium or low once you know the quality is acceptable. In Antigravity the presets are Low, Medium, High, and Extra High.

## Tips for Better Results

- Give concrete examples or the exact format you want. Helium is designed to stick to the requested scope rather than rewrite surrounding context.
- For coding, ask for targeted edits and review the diff before accepting. Google reports fewer developer reversals compared with Hydrogen.
- Use parallel subagents in Antigravity by pairing Helium with a larger model for research while Helium handles the edits.
- Check token usage in AI Studio. Because it generates fewer output tokens, long sessions cost less than they did with Hydrogen at the same price per token.
- Free tier limits still apply. If you hit rate limits, wait or move to a paid API key.

If you already use Hydrogen or earlier Gemini models, migration is usually a model-name swap. Official migration notes are available in the AI Studio docs.

## Video Walkthrough

This short tutorial shows Helium in Google AI Studio and Antigravity:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini Helium for FREE (2 Platforms)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you Hydrogen-level intelligence at lower token cost and higher speed for high-volume and agentic work. Start in AI Studio to experiment with thinking levels, then switch to the Gemini app or API for daily use. For related Android and Gemini updates, see our guide to the [Android 17 December update](/blog/android-17-december-update-color-auracast-guide/).

## Sources

- Google blog: Introducing Gemini Helium (blog.google, 18–19 December 2026)
- Google DeepMind model card: Gemini Helium
- Google AI Studio documentation: Gemini Helium model page and What’s new
- 9to5Google coverage of the launch (18 December 2026)
- YouTube: Use Gemini Helium for FREE (2 Platforms) by the channel that demonstrated AI Studio and Antigravity access
