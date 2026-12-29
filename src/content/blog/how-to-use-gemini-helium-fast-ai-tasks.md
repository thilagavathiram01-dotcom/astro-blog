---
title: "How to Use Gemini Helium for Fast AI Tasks"
description: "Step-by-step guide to Gemini Helium. Access it in AI Studio and the API, set thinking levels, and get faster, cheaper results on coding and everyday work."
pubDate: 2026-12-29T19:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini 4 Hydrogen as the default fast model for high-volume work. At its default thinking level it matches Hydrogen’s top intelligence score while using over 40% fewer output tokens.

Helium costs the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. It offers a 1 million token context window and five thinking levels. Developers and everyday users can reach it today in Google AI Studio, the Gemini API, Antigravity, the Gemini app, and AI Mode in Search for Pro and Ultra subscribers.

This guide shows how to access Helium, choose the right thinking level, and call it from the API for coding or high-volume tasks.

## What Gemini Helium Improves

Helium focuses on speed and efficiency for parallel subagents, scoped code edits, and multi-step workflows. Google’s internal live coding tests showed 20–30% lower estimated costs at medium thinking and up to 2× faster turns at the highest setting. It also reduced developer cancellations or reverts by 40% in those tests.

On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh thinking, up from 50 for Hydrogen. It leads its class on several practical benchmarks for web development, agent workflows, and long-context document work. The model is the new default for the Gemini agent in the app.

Helium supports text, images, audio, video, and documents. Video processing is automatic by default. Thinking tokens count as output tokens, so the level you choose directly affects cost and latency.

![Person coding on a laptop at night](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## How to Access Gemini Helium

1. **Google AI Studio**: Open aistudio.google.com, start a new prompt, and select gemini-helium from the model list. Adjust the thinking level in the settings panel before you run the prompt.
2. **Gemini app**: Helium is available through automatic model selection for all users. Pro and Ultra subscribers can pick it manually in the model menu.
3. **Gemini API**: Use the model ID `gemini-helium`. Create an API key in AI Studio under Get API key. Both the free tier and paid tier support it.
4. **Google Antigravity**: Helium appears as an executor model for parallel subagents under larger planner models such as Neon or Carbon.

You need a Google account. Work and school accounts may have different availability depending on your organization. Check the model selector after signing in.

## Choosing the Right Thinking Level

Helium has five levels: minimal, low, medium, high (default), and xhigh. Higher levels spend more tokens on reasoning before the final answer. That improves accuracy on hard tasks but raises latency and cost.

- **minimal**: Best for classification, extraction, or routing where speed matters more than depth. Available only via the API.
- **low**: Good for simple rewrites, summaries, or light tool calls.
- **medium**: Balanced for interactive coding and scoped edits. Google reported lower costs versus Hydrogen at this level in live tests.
- **high**: Default. Matches Hydrogen’s peak score with fewer output tokens for most everyday coding and agent loops.
- **xhigh**: Deepest reasoning for complex debugging or multi-document analysis when extra latency is acceptable.

Start with high for most work. Drop to medium or low for high-volume subagent calls. Use xhigh only when high falls short on a specific task.

## Calling Gemini Helium from the API

Install the latest Google Gen AI SDK:

```bash
pip install --upgrade google-genai
```

Set your API key as an environment variable, then run a basic request:

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain how to fix a race condition in this Python queue.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="high",
            include_thoughts=True
        )
    )
)

print(response.text)
```

The same model works with the Interactions API for multi-turn or stateful agent loops. Implicit context caching is supported and reduces cost on repeated prefixes. Explicit caching is not available on Helium.

For production workloads, test the same prompt at medium and high. Measure output tokens and latency before you scale. Helium’s default high setting already cuts token use versus Hydrogen’s top level, so many teams can lower their thinking level without losing quality.

![Laptop screen showing code](https://images.unsplash.com/photo-1516321497487-e288fb19713f?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

- Give clear, scoped instructions. Helium performs best on targeted edits rather than open-ended rewrites of entire files.
- Use it as a subagent. Pair a larger model such as Neon for planning and let Helium handle parallel research or implementation steps.
- Monitor token counts. Thinking tokens are billed at the output rate. Check the usage metadata after each call.
- Enable Google Search grounding only when needed. It is available on the paid tier with monthly free quotas.
- Review safety settings. Helium includes the same family of safeguards as other Gemini models. For cybersecurity-specific work, approved Fairwind accounts can use the Helium for cyber configuration.

If you are already using the Gemini agent for personal tasks, Helium is the model powering those background errands. See our earlier guide on [how to use the new free Gemini agent](/blog/how-to-use-new-free-gemini-agent/) for setup details on the consumer side.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers and users a faster, more token-efficient model for high-volume coding, subagents, and everyday multi-step tasks. It is available now in AI Studio, the API, Antigravity, and the Gemini app at the same price as Hydrogen. Start by selecting gemini-helium, keep the default high thinking level, and measure a few real prompts before you adjust. The combination of fewer output tokens and stronger practical scores makes it the practical default for most production workloads today.

## Sources

- Google Blog: Introducing Gemini Helium (December 18, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Google AI Studio: What’s new in Gemini Helium — https://aistudio.google.com/docs/whats-new-gemini-helium
- Google Cloud documentation: Gemini Helium model guide — https://docs.cloud.google.com/gemini/platform/models/gemini/helium
- YouTube: Gemini Helium is here — https://www.youtube.com/watch?v=MXwKRu3hSow
