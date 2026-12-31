---
title: "How to Use Gemini Helium in AI Studio and API"
description: "Step-by-step guide to using Gemini Helium in Google AI Studio and the Gemini API, including thinking levels, pricing, and first code calls."
pubDate: 2026-12-31T18:00:00
heroImage: "https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of Gemini Hydrogen while using over 40% fewer output tokens at the default thinking setting. Developers can use it today in Google AI Studio, the Gemini API, Google Antigravity, the Gemini app, and AI Mode in Search for Pro and Ultra subscribers.

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. It comes with a 1 million token context window and five thinking levels. Pricing sits at $1.50 per million input tokens and $7.50 per million output tokens on the paid tier. The free tier supports it within rate limits.

This guide shows how to select it in AI Studio, create an API key, make your first calls, and choose thinking levels. It also covers basic error handling and when to pair it with larger models.

## What Gemini Helium Offers

Google positions Helium as the efficient successor to Hydrogen for volume work. Internal live coding tests showed 20-30% lower estimated costs at medium thinking and up to 2x faster coding turns at the highest setting. It leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at xhigh thinking.

The model accepts text, images, video, audio, and documents. Output is text. It supports function calling, structured output, code execution, and Google Search grounding. For agent workflows, larger models such as Neon can plan while Helium handles research, file lookups, and scoped implementation as a subagent.

You can read more about adding it to Android apps in our [Gemini Helium Firebase AI Logic guide](/blog/add-gemini-helium-android-firebase-ai-logic/).

![Developer coding on a laptop with code visible on screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Access Helium in Google AI Studio

AI Studio is the fastest way to test prompts and thinking levels before writing code.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in with a Google account.
2. Click Create new prompt or open the Playground.
3. In the model picker, select Gemini Helium (model ID gemini-helium).
4. Choose a thinking level from the dropdown: minimal, low, medium, high (default), or xhigh.
5. Enter a prompt, upload files if needed, and run it. Watch the token counter to see how thinking level affects usage.

Start with high for most coding or analysis tasks. Drop to low or minimal for simple routing or high-volume classification where latency and cost matter most. Compare the same prompt across levels to measure accuracy versus token spend.

Free-tier users can select Helium directly. Paid projects unlock higher rate limits. Create or copy an API key from the API keys page in AI Studio if you plan to call it from code.

## Make Your First API Call

Install the official SDK and set your key as an environment variable. Never hard-code keys.

For Python:

```bash
pip install -U google-genai
export GEMINI_API_KEY="your-key-here"
```

Then run:

```python
from google import genai

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-helium",
    input="Explain how a token bucket rate limiter works in two sentences."
)
print(interaction.output_text)
```

The Interactions API is Google’s recommended path for multi-turn and agent work. For simple one-shot calls you can also use generateContent.

JavaScript users install @google/genai and follow the same pattern. The model ID stays gemini-helium on both free and paid tiers.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XMOlZBVLuyY"
    title="Gemini Helium FREE API Access – 3 Ways to Try Google's New AI Model!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Choose the Right Thinking Level

Thinking levels control how much internal reasoning the model performs before answering. Higher levels improve quality on hard tasks but increase output tokens and latency.

- Minimal and low: Best for classification, extraction, or routing where speed and cost dominate.
- Medium: Good balance for most production coding and analysis.
- High (default): Matches Hydrogen’s top score with fewer tokens on many tasks.
- Xhigh: Use for the hardest multi-step coding or reasoning; internal tests showed the largest speed gains here.

Pass the thinking level in the API request when the SDK supports it, or set it in AI Studio first and observe the token delta. Measure cost per completed task, not just per token, because retries and tool calls add up.

## Tips for Production Use

Store the API key in a secret manager or environment variable. Enable billing on the Google Cloud project before high-volume traffic, because free-tier limits are strict and Google may use free-tier prompts for product improvement.

Log input and output token counts. Helium’s efficiency shows up most clearly when you compare total cost per successful task against Hydrogen or larger models. For agent loops, let Neon or Carbon plan the overall work and hand scoped subtasks to Helium.

Handle rate-limit and transient errors with exponential backoff. The 1 million token context is large, but still split very long documents if you need reliable structured output.

![Laptop showing code in a workspace with plant nearby](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## When to Use Helium vs Larger Models

Use Helium for high-frequency tool calls, parallel subagents, routine coding fixes, document summarization, and any workload where speed and cost matter. Switch to Neon or Carbon when the task needs long-horizon planning, the hardest reasoning, or frontier-level performance that justifies the higher price.

Google’s own numbers show Helium cutting output tokens substantially versus Hydrogen at default settings while holding intelligence steady. Real-world savings depend on your prompt patterns and retry rate, so test on your own data.

## Conclusion

Gemini Helium gives developers a fast, efficient model for volume work without dropping to older Flash tiers. Select it in AI Studio to experiment with thinking levels, then call gemini-helium from the official SDK once you have an API key. Pair it with larger models for planning and keep measurement focused on cost per completed task.

Start with a small set of your existing prompts, compare token use against Hydrogen if you still have access, and adjust thinking levels. The model is available now across AI Studio, the API, Antigravity, and the Gemini app.

## Sources

- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio and Gemini API documentation
- Artificial Analysis Intelligence Index results cited by Google
