---
title: "How to Use Gemini Helium in AI Studio and the Gemini App"
description: "Step-by-step guide to select Gemini Helium in Google AI Studio and the Gemini app, set thinking levels, and start free for coding and everyday tasks."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of Gemini Hydrogen while using over 40% fewer output tokens at the default thinking level. You can try it free in Google AI Studio or through Auto mode in the Gemini app.

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. It supports a 1 million token context window shared across input, thinking, and output. Pricing on the paid Gemini API tier is $1.50 per million input tokens and $7.50 per million output tokens.

## What Gemini Helium Offers

Helium improves on Hydrogen for speed and efficiency. Internal tests showed lower estimated coding costs (20–30% at medium thinking) and faster coding turns (up to 2x at xhigh). It scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh thinking, up from 50 for Hydrogen.

Key capabilities include five thinking levels (minimal, low, medium, high as default, and xhigh), agentic video understanding (auto by default), and support for text, images, audio, video, PDFs, and Office documents. It is available in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app, and AI Mode for eligible Google AI Pro and Ultra users.

![Person coding on a laptop with code visible on screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## How to Use Gemini Helium in Google AI Studio

Google AI Studio is the fastest way to test Helium with full control over settings.

1. Open [aistudio.google.com](https://aistudio.google.com) in your browser and sign in with a Google account.
2. Click **Create new prompt** or open the Playground.
3. In the model picker on the right, select **Gemini Helium** (model ID `gemini-helium`).
4. Choose a thinking level from the dropdown: minimal for lowest latency, low, medium, high (default), or xhigh for deeper reasoning.
5. Optionally upload a file (PDF, image, or short video) or enable tools like Grounding with Google Search.
6. Enter your prompt and click **Run**.

Free tier access is available with rate limits. Attach a Cloud Billing account for higher usage. Watch the token counter as you adjust thinking levels—higher levels increase reasoning tokens.

You can also click **Get code** after a successful run to export a snippet for the Gemini API.

## How to Use Gemini Helium in the Gemini App

Everyday users can access Helium without an API key.

1. Open the Gemini app on Android, iOS, or go to [gemini.google.com](https://gemini.google.com).
2. Sign in with your Google account.
3. Start a new chat. Look for the model selector near the prompt box (often labeled Auto or similar).
4. Tap or click the selector. Free accounts typically route multi-step or agent tasks to Helium via Auto. Eligible paid plans (Google AI Plus and higher) let you pick Helium directly.
5. Type your request and send. Helium powers the default Gemini agent for continuous multi-step tasks.

For free users, Auto selects Helium when appropriate. Paid users gain explicit selection and access in AI Mode on Search.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/a8NtWQbQI4E"
    title="Google AI Studio Tutorial - Beginner to Expert in 10 Prompts"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Understanding Thinking Levels

Helium exposes five levels so you can balance speed, cost, and quality:

- **Minimal**: Near-zero thinking tokens, lowest latency. Best for high-throughput extraction or simple chat (API only in some surfaces).
- **Low / Medium**: Moderate reasoning with controlled token use.
- **High** (default): Balanced performance matching prior top scores with fewer tokens.
- **Xhigh**: Maximum reasoning depth for complex analysis or coding.

Start with high for most tasks. Drop to medium or low for speed-sensitive work. Raise to xhigh only when you need deeper multi-step reasoning. Token usage scales with the level.

![Close-up of computer code on a screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

- Upload documents or images when analyzing reports, code, or visuals. Helium handles multimodal input well within the 1M context window.
- For coding or subagent work, try Google Antigravity with Helium selected—it supports parallel tool calls and targeted edits.
- Check official pricing and rate limits in Google AI Studio before large runs. Free tier is for prototyping.
- Combine with existing Gemini features. For example, see our guide on [Gemini Live real-time conversations](/blog/gemini-3-8-live/) for voice workflows that can hand off to Helium-powered agents.
- Review the model card and safety report for known limitations before production use.

## Conclusion

Gemini Helium gives developers and everyday users a faster, more token-efficient model for high-volume and agentic work. Start free in Google AI Studio to experiment with thinking levels, or open the Gemini app and let Auto route suitable tasks to it. Official docs and the model card provide the latest specifications as Google rolls out updates.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google, December 18, 2026
- [Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/) — Google DeepMind
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio
- [The latest AI news we announced in December 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/) — Google
