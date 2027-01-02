---
title: "Use Gemini Helium in Google AI Studio for Faster Coding"
description: "Step-by-step guide to select Gemini Helium in Google AI Studio, set thinking levels, and run efficient coding and document tasks with lower token use."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258244-9d5aa9c3ce45?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of Gemini Hydrogen at its default thinking level while using over 40% fewer output tokens. Developers get the same $1.50 input and $7.50 output pricing per million tokens, plus a 1-million-token context window.

Helium targets high-volume workloads, parallel subagents, and everyday coding. It is available now in Google AI Studio on both free and paid tiers. You can test prompts, adjust thinking levels, and export code without leaving the browser.

## What Gemini Helium Changes for Developers

Helium improves on Hydrogen in three practical ways. At the default high thinking level it matches Hydrogen’s intelligence score with far fewer output tokens. Internal live coding tests showed 20–30% lower estimated costs at medium thinking and up to 2× faster coding turns at the xhigh level.

It also reduces unrequested actions by more than half and cuts fabricated claims nearly in half compared with Hydrogen. Developers cancel or revert its edits 40% less often in live tests. For long or complex tasks you can run Helium as a worker subagent under larger models such as Gemini Neon or Gemini Carbon.

Thinking levels are minimal, low, medium, high (default), and xhigh. The minimal level returns near-zero thinking tokens and suits high-throughput extraction or fast chat. Automatic video processing defaults to auto: short clips use static mode and long videos use agentic mode.

![Laptop screen showing lines of code next to a coffee mug](https://images.unsplash.com/photo-1763568258557-515962e11f38?auto=format&fit=crop&w=800&q=80)

## Open Google AI Studio and Select Helium

1. Go to [aistudio.google.com](https://aistudio.google.com).
2. Sign in with your Google account. Free and paid plans both support Helium.
3. Start a new prompt or open an existing chat.
4. In the model selector (top of the prompt area) choose **gemini-helium**.
5. Open Model settings if you need to change the thinking level, temperature, or output token limit.

The model ID is exactly `gemini-helium`. No “4” prefix appears in the name. Once selected, every message in that chat uses Helium until you switch models.

## Run a Coding Task Step by Step

Start with a small, scoped edit so you can see the difference in speed and token use.

1. Paste a short function or a 20–50 line code snippet into the prompt box.
2. Add a clear instruction: “Add input validation and return a typed error object. Keep the rest of the function unchanged.”
3. Set thinking level to **medium** for a balance of quality and speed.
4. Enable code execution if the Studio offers it for your task.
5. Send the prompt and wait for the reply.

Helium tends to make targeted edits rather than rewriting surrounding code. Check the response for the exact changes you requested. If the output is longer than expected, lower the thinking level to minimal or low on the next try.

For multi-file work, upload a ZIP or paste several files. The 1-million-token window handles most medium-sized codebases without truncation. You can also ask Helium to generate a migration plan from an older Gemini model and then apply the steps yourself.

![Developer workspace with multiple monitors showing code under neon lighting](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Adjust Thinking Levels for Cost and Speed

Thinking level controls how much internal reasoning the model performs before answering.

- **Minimal**: Lowest latency. Best for extraction, classification, or simple rewrites.
- **Low / Medium**: Good default for most coding and document tasks. Medium reduced estimated live coding costs 20–30% versus Hydrogen in Google’s tests.
- **High** (default): Matches Hydrogen’s top intelligence score while using over 40% fewer output tokens.
- **XHigh**: Highest quality. Completes coding turns up to twice as fast as Hydrogen at this level in internal tests.

Change the level in Model settings before you send the prompt. You cannot change it mid-turn. For batch or high-volume work, start with minimal or low and raise it only when the output quality drops.

## Tips for Better Results

Give Helium a clear scope. “Update only the `validateEmail` function” produces tighter edits than “improve the whole file.” Include the expected return type or error format in the prompt so the model stays consistent.

Use the long context for document work. Upload a PDF or long Markdown file and ask Helium to extract tables, summarize sections, or convert the content into structured JSON. GraphWalks scores improved nearly 30 points over Hydrogen on 256k–1M token inputs.

If you already integrate Gemini in an Android app, see the guide on [adding Gemini Helium with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/). The same model ID works in the API and in Studio.

Watch the official short video for a quick overview of Helium’s everyday capabilities.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## When to Choose Helium Over Other Models

Choose Helium when you need speed and lower token cost for repeated coding or document tasks. Use Neon or Carbon when the job requires longer planning, multi-agent coordination, or the highest reasoning depth. Helium pairs well as a parallel worker under those larger models.

Helium is not the right model for pure image generation or specialized cybersecurity work that needs the Fairwind allowlist. For those cases check the separate Helium for cyber variant.

## Conclusion

Gemini Helium gives developers a faster, more token-efficient option that still matches the intelligence of its predecessor at the default setting. Select it in Google AI Studio, pick a thinking level that matches your latency and quality needs, and start with scoped coding prompts. The combination of lower output tokens and stronger discipline on edits makes it practical for daily high-volume work.

## Sources

- Google blog: Introducing Gemini Helium (December 18, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Google AI Studio docs: What’s new in Gemini Helium — https://aistudio.google.com/docs/whats-new-gemini-helium
- Google Cloud developer guide: Gemini Helium — https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium
- Official Google Gemini YouTube video — https://www.youtube.com/watch?v=MXwKRu3hSow
