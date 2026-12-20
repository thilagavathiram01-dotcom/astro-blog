---
title: "How to Use Gemini Helium for Fast Coding and Everyday Tasks"
description: "Guide to Gemini Helium: the efficient Gemini model for high-volume coding, parallel subagents, and multi-step tasks in the app, API, and AI Studio."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google released Gemini Helium on 18 December 2026. It replaces Hydrogen as the default model for everyday and high-volume work. Helium matches Hydrogen's top intelligence scores while using over 40 percent fewer output tokens and completing coding turns up to twice as fast at the highest thinking level.

It is available globally in the Gemini app, Google AI Studio, the Gemini API, Antigravity, and Gemini for business. In the Gemini app it powers the new agent. Pro and Ultra subscribers also see it in AI Mode in Search and selected Workspace features.



![Programmer working at multi-monitor coding setup](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)



## Key capabilities

Helium uses a 1 million token context window. It supports text, images, audio, and video input. Output can reach the full context length. Five thinking levels are available: minimal, low, medium, high (default), and xhigh. The minimal level returns for low-latency, high-volume calls.

It excels at targeted code edits instead of rewriting surrounding files. Parallel subagents let it handle research, lookups, and edits at the same time when paired with larger models. Internal tests showed medium thinking reducing estimated live coding costs by 20 to 30 percent.

Pricing on the paid tier is $1.50 per million input tokens and $7.50 per million output tokens. Free tier access exists in AI Studio and the API with usage limits.

## Use it in the Gemini app

Open the Gemini app on web, Android, or iOS. Helium is the default model for the new agent experience. The agent keeps a single continuous conversation so you can hand off multi-step tasks without starting new chats.

On Android, a beta option lets you connect Google Messages so the agent can catch up on chats and draft replies. Full message history stays private to you. Enable it in Settings when the prompt appears.

For regular chats, simply start talking or typing. The model handles everyday tasks and heavier coding or analysis without extra setup. Switch thinking levels in the model selector if the option is shown.

## Use it in Google AI Studio and the API

In Google AI Studio, select gemini-helium from the model list. Adjust the thinking level in the settings. Free and paid plans both support it.

For the API, use the model ID `gemini-helium`. Recent Google Gen AI SDKs work. Pin the client to the correct API version if needed.

Python example with the Interactions API:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Write a thread-safe token bucket rate limiter in Go.",
    store=False,
)
print(interaction.output_text)
```

To set a thinking level:

```python
from google.genai import types

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function for lower latency.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="minimal")
    ),
)
```

The same model ID works in cURL and the JavaScript SDK. Helium is also available through Antigravity for agentic coding workflows.



![Close-up of code on a computer screen](https://images.unsplash.com/photo-1731839329389-906c44fa1328?auto=format&fit=crop&w=800&q=80)



## Tips for better results

Start with the high thinking level for complex edits. Drop to minimal or low when you need speed on simple requests or high-volume routing.

For coding, give clear file context and ask for targeted changes. Helium prefers precise edits over full rewrites. When using subagents, break larger jobs into parallel research and edit steps.

Monitor token use. Fewer output tokens help keep costs down on paid plans. Test the same prompt across thinking levels in AI Studio before moving to production.

If you work with other Gemini 4 models, see our earlier notes on [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/k1Y_dohjajA"
    title="Go From Idea to Finished Video with Gemini 4 Hydrogen"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium brings faster, more efficient performance to everyday coding, analysis, and multi-step tasks. It is the new default in the Gemini app agent and is ready for developers in AI Studio and the API. Start with the default high thinking level, then adjust based on latency and cost needs. The model is rolling out globally now.

## Sources

- Official announcements from Google AI and DeepMind on 18 December 2026
- [Gemini Helium model documentation](https://aistudio.google.com/docs/models/gemini-helium) — Google AI Studio
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio
- Google Cloud Gemini platform docs for model ID gemini-helium
