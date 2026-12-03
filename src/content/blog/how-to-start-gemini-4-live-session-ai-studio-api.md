---
title: "How to Start a Gemini 4 Live Session in AI Studio"
description: "Step-by-step guide to start a real-time Gemini 4 Live voice session in Google AI Studio or the Gemini Live API for developers."
pubDate: 2026-12-03T14:00:00
heroImage: "https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google released Gemini 4 Live on December 2, 2026. The model cuts time to first audio to 0.39 seconds, more than three times faster than Gemini 3.8 Live. Developers can try it today in Google AI Studio and the Gemini Live API.

This guide shows how to start a session in AI Studio and with the Python SDK. It covers model selection, voice options, and basic audio input.

## What Gemini 4 Live adds for developers

Gemini 4 Live runs on a single endpoint, `gemini-4-live`. It accepts text, audio, images, and video. It outputs native audio and text.

Key improvements include optional thinking levels (MINIMAL for speed, up to HIGH for complex tasks), more than 2,000 preset voices, custom voice replication for Tier 3 projects, and proactive video support. At high thinking it scores 79.6% on Tau Voice v2, up from 65.1% on the previous Live model.

For proactive video details, see our guide to [using proactive video in Gemini 4 Live](/blog/how-to-use-proactive-video-in-gemini-4-live/).

![Developer working at dual monitors with headphones](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## Start a session in Google AI Studio

Google AI Studio offers the fastest way to test Gemini 4 Live without writing code.

1. Open [aistudio.google.com/live](https://aistudio.google.com/live) in a desktop browser. Sign in with a Google account.
2. Select the Gemini 4 Live model from the model dropdown.
3. Choose a voice from the library of more than 2,000 options. Preview a few to match the tone you need.
4. Optional: Enable proactive video if you want the model to speak when the camera or screen feed changes.
5. Click the microphone or start the Live session. Speak a test phrase such as "Summarize the last email in my inbox."

The session streams audio in real time. You can interrupt the model by speaking again. Sessions in the free tier have usage limits that reset periodically.

## Start a session with the Gemini Live API

For production apps, use the Live API via the Google GenAI SDK. It uses WebSockets under the hood.

First install the SDK:

```bash
pip install google-genai
```

Create a minimal Python script:

```python
import asyncio
from google import genai

client = genai.Client(api_key="YOUR_API_KEY", http_options={"api_version": "v1beta"})

model = "gemini-4-live"
config = {"response_modalities": ["AUDIO"]}

async def main():
    async with client.aio.live.connect(model=model, config=config) as session:
        print("Session started")
        await session.send_realtime_input(text="Hello, introduce yourself briefly.")
        # Listen for responses in a real app

asyncio.run(main())
```

Replace `YOUR_API_KEY` with a key from AI Studio. The model responds with audio. For full duplex audio, send raw 16-bit PCM chunks at 16 kHz and receive the same format back.

Set thinking level in the config when you need deeper reasoning:

```python
config = {
    "response_modalities": ["AUDIO"],
    "thinking_level": "HIGH"
}
```

Higher thinking improves multi-step tool use but adds latency. Start with the default for simple conversations.

## Choose and set a voice

In AI Studio you browse voices visually. In the API, pass a voice name in the speech config. Google documents more than 2,000 production voices. Custom voice replication is available for Tier 3 projects after consent verification.

Test a few voices early. A clear, neutral voice works better for customer support agents than a highly expressive one.

![Laptop showing code next to headphones on a wooden desk](https://images.unsplash.com/photo-1631624210938-539575f92e3c?auto=format&fit=crop&w=800&q=80)

## Handle audio input and output

Send audio as PCM:

```python
await session.send_realtime_input(
    audio=types.Blob(
        data=pcm_chunk,
        mime_type="audio/pcm;rate=16000"
    )
)
```

Receive responses by iterating over the session stream. Buffer and play the returned PCM on the client. Handle interruptions by stopping playback when the user speaks.

Add tools or grounding if your agent needs search or function calling. The Live API supports them in the session config.

## Tips for reliable sessions

- Use a quiet environment or noise cancellation for testing. Echo reduction is stronger in Live Translate, but Live still benefits from clear input.
- Monitor token usage. Context is 128K tokens; output up to 64K.
- For web or mobile clients, consider partner solutions such as Daily for browser WebRTC handling instead of raw WebSockets.
- Start with MINIMAL thinking and raise it only for tasks that need multi-step reasoning.
- Check AI Studio rate limits before scaling. Free tier is for experimentation.

## Conclusion

Gemini 4 Live makes real-time voice agents practical for more use cases. Start in AI Studio to hear the 0.39-second latency and 2,000+ voices. Then move the same model ID into the Live API for your app.

Official sources:
- [Google announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- [Gemini Live API docs](https://ai.google.dev/gemini-api/docs/live-api)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
