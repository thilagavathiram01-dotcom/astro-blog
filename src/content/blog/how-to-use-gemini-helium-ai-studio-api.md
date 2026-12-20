---
title: "How to Use Gemini Helium in AI Studio and the API"
description: "Step-by-step guide to Gemini Helium in Google AI Studio and the Gemini API for faster coding, agents, and high-volume tasks."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1750365919971-7dd273e7b317?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini Hydrogen as the efficient model for high-volume work, coding, and parallel subagents. Helium matches Hydrogen’s top intelligence score at its default thinking level while using over 40% fewer output tokens.

It costs the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. The context window is 1 million tokens. Developers can use it today in Google AI Studio, the Gemini API, and Google Antigravity. Free-tier users get access too.

If you already work with Gemini 4 Hydrogen, switching to Helium cuts costs and latency for everyday tasks. This guide shows the exact steps to start.

![Laptop screen showing lines of code next to a coffee mug](https://images.unsplash.com/photo-1763568258557-515962e11f38?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium Improves

Helium targets high-frequency tool calls and coding that larger models handle too slowly or expensively. On Arena’s Code Arena WebDev leaderboard it scores 1,755 versus Hydrogen’s 1,699 and ranks as the fastest model in the top 10.

In Google’s internal live coding tests it lowers estimated costs by 20% to 30% at medium thinking and finishes coding turns up to twice as fast at xhigh. Developers cancel or revert its edits 40% less often than with Hydrogen. It also cuts unrequested actions by more than half and fabricated claims nearly in half.

For multi-step business workflows it scores 52% on Zapier’s AutomationBench v1.5, ahead of some larger frontier models. On the Artificial Analysis Intelligence Index v5.1 it reaches 55 at xhigh thinking, up from Hydrogen’s 50.

These numbers come directly from Google’s announcement. Your results will vary with prompt quality and thinking level.

## Access Helium in Google AI Studio

Google AI Studio is the fastest way to test Helium without writing code.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in with a Google account.
2. Accept the terms if this is your first visit. AI Studio creates a default project and API key automatically.
3. In the model selector, choose **gemini-helium**.
4. Adjust the thinking level. Options run from minimal (lowest latency) through low, medium, high (default), and xhigh.
5. Type a prompt and run it. You can upload images, PDFs, or video for multimodal tests.

Free-tier users can use Helium for input and output at no charge within rate limits. Paid plans raise those limits. Check the API keys page to monitor usage.

For longer agent workflows, enable the Interactions API mode in the playground. It stores conversation state and supports parallel tool calls better than the legacy generateContent endpoint.

## Call Helium from the Gemini API

The model ID is `gemini-helium`. Use the Interactions API for new projects.

Set your API key as an environment variable:

```bash
export GEMINI_API_KEY="your-key-here"
```

Python example with the official SDK:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Explain how AI works in a few words"
)
print(interaction.output_text)
```

JavaScript follows the same pattern after `npm install @google/genai`. You can also send a raw cURL request to `https://generativelanguage.googleapis.com/v1beta/interactions` with the `x-goog-api-key` header.

Minimal thinking works well for routing or classification. Raise the level when the task needs multi-step reasoning or code that must pass tests. Automatic caching discounts repeated prompt prefixes of 4,096 tokens or more by 95%.

## Use Helium for Coding and Agents

Helium shines on scoped edits, bug fixes, and repository investigations. In Google Antigravity you can pair it as a parallel subagent while a larger model such as Gemini Neon handles planning.

Prompt example for a code change:

“Add input validation to the user registration endpoint. Keep the existing response format. Do not rewrite surrounding helper functions.”

Helium tends to make targeted edits rather than rewriting whole files. Combine it with structured tool outputs when you need JSON that matches a schema.

For production agents, start with medium thinking and measure token use. Switch to minimal only after confirming the quality stays acceptable. The model also supports computer-use style tasks and mixed-length video processing by default.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/uuG2Jw5yYAg"
    title="Gemini Helium: All You Need to Know"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

- Give concrete success criteria. “Pass the existing unit tests” works better than “make it better.”
- Break large jobs into subagent calls. Helium handles parallel research and implementation well when a stronger model coordinates.
- Monitor the per-call confirmed-alert rate if you run long agent loops. Google’s live monitoring helps catch misaligned actions before they execute.
- For Android apps, pair Helium with Firebase AI Logic the same way earlier Gemini models work. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

Helium is available in the Gemini app for all users (free accounts via auto model selection) and in AI Mode for Google AI Pro and Ultra subscribers.

## Conclusion

Gemini Helium gives developers the same price as Hydrogen with better speed and lower token use for coding and high-volume workflows. Start in AI Studio to compare outputs side-by-side with Hydrogen, then move the winning prompts into your API code.

Check Google’s model card and safety report for full capability and risk details before you ship production traffic.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [Gemini API documentation](https://aistudio.google.com/docs) — Google AI Studio
- [Gemini Helium: All You Need to Know](https://www.youtube.com/watch?v=uuG2Jw5yYAg) — YouTube
