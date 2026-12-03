---
title: "How to Configure Thinking Levels in Gemini 4 Live"
description: "Step-by-step guide to set thinking levels on Gemini 4 Live for fast voice replies or multi-step reasoning in AI Studio and the API."
pubDate: 2026-12-03T15:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Gemini 4 Live gives developers one endpoint for real-time voice. You can keep replies fast or add background reasoning for harder tasks. The control is `thinking_level`.

Google announced Gemini 4 Live on December 2, 2026. It cuts time to first audio by more than 3x compared with Gemini 3.8 Live, down to 0.39 seconds in the fast mode. At high thinking it scores 79.6% on the τ-Voice 2 test of agentic customer-service calls, up from 65.1% on the previous model.

This guide shows how to choose and set the thinking level in Google AI Studio and with the Gemini API.

## What the thinking levels do

Gemini 4 Live uses a single model string: `gemini-4-live`. The `thinking_level` parameter switches modes on that endpoint.

- Omit `thinking_level` or set it to `MINIMAL` for the fastest replies. The model answers immediately. This mode supports both blocking and non-blocking function calls.
- Set `LOW`, `MEDIUM`, or `HIGH` for background reasoning. The model speaks short updates while it plans or calls tools. You must declare functions as non-blocking and track `interaction_status`.

`XHIGH` and `thinking_budget` are not available on this model. Designed voices are also not supported; use the extended library of more than 2,000 preset voices or custom voice replication on Tier 3 projects.

![Laptop with code and headphones on a desk](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

The quickest way to hear the difference is in AI Studio.

1. Open [Google AI Studio Live](https://aistudio.google.com/live).
2. Select the Gemini 4 Live model if it is not already active.
3. Choose a voice from the library.
4. Look for the thinking level control. Start with the default (fast / MINIMAL) and ask a simple question.
5. Switch to MEDIUM or HIGH and ask a multi-step question, such as “Compare three flight options to London for next Friday and pick the best one for a business trip.”
6. Notice how the model keeps talking while it works.

You can also toggle proactive video in the same surface. For a deeper look at that feature, see our guide to [using proactive video in Gemini 4 Live](/blog/how-to-use-proactive-video-gemini-4-live/).

## Set thinking levels in the API

Use the Google GenAI SDK. Install it with `pip install google-genai`.

Here is the minimal session for the fast default mode:

```python
import asyncio
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
model = "gemini-4-live"
config = {"response_modalities": ["AUDIO"]}

async def main():
    async with client.aio.live.connect(model=model, config=config) as session:
        print("Fast session started")
        # Send audio or text here

asyncio.run(main())
```

To enable background reasoning, add a `thinking_config`:

```python
from google.genai import types

config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    thinking_config=types.ThinkingConfig(
        thinking_level="MEDIUM",
    ),
)
```

Valid string values are `MINIMAL`, `LOW`, `MEDIUM`, and `HIGH`. You can also pass the enum if your SDK version exposes it.

![Desk with headphones and microphone](https://images.unsplash.com/photo-1656453169670-26dc71a63fe8?auto=format&fit=crop&w=800&q=80)

## Handle tools and session state

When you set thinking to LOW or higher, every function declaration must use `behavior="NON_BLOCKING"`. Blocking calls and response scheduling return errors.

Track the interaction status so your UI knows when the model is still working:

```python
if message.server_content:
    status = message.server_content.interaction_status
    if status == types.InteractionStatus.IDLE:
        # Ready for the next user turn
        set_ui_state("listening")
    elif status == types.InteractionStatus.IN_PROGRESS:
        # Model is reasoning or calling tools
        set_ui_state("thinking")
```

In the fast mode, `turnComplete: true` is enough to know the session is idle. In thinking mode the model can emit several short spoken updates before it finishes, so rely on `interaction_status`.

## Tips for production use

- Start every new agent on MINIMAL. Add thinking only after you measure latency and quality on real traffic.
- Use HIGH for support, booking, or tutoring flows that need multi-step tool use. The model will fill silence with short status updates.
- Audio input must be raw 16 kHz 16-bit PCM. Output is 24 kHz PCM.
- Rate limits and pricing follow the standard Gemini API tiers. Thinking tokens are billed as output tokens.
- For a full session walkthrough, read our [Gemini 4 Live AI Studio and API quickstart](/blog/how-to-start-gemini-4-live-session-ai-studio-api/).

## Watch a real test

The video below runs seven practical tests, including thinking levels, voice library size, and proactive video.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 Live removes the old choice between a fast voice model and a slower thinking model. Set `thinking_level` to match the task. Keep MINIMAL for everyday conversation. Raise it when the agent must plan or call tools. The same endpoint, the same voices, and the same low latency when you need it.

Test a short session in AI Studio today, then move the working config into your API code.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) — Google Blog, December 2, 2026
- [Thinking in the Live API](https://aistudio.google.com/docs/live-api/thinking) — Google AI
- [Gemini 4 Live model page](https://aistudio.google.com/docs/models/gemini-4-live) — Google AI
- [Live API capabilities guide](https://aistudio.google.com/docs/live-api/capabilities) — Google AI
- [Get started with Live API](https://ai.google.dev/gemini-api/docs/live) — Google AI
