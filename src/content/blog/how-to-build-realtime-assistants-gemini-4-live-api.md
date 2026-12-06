---
title: "How to Build Real-Time Assistants with the Gemini 4 Live API"
description: "Step-by-step guide to using Gemini 4 Live in AI Studio, the Gemini app, and the Live API. Enable proactive video, thinking levels, and 2,000+ voices."
pubDate: 2026-12-06T22:30:00
heroImage: "https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "developer", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini 4 Live on December 2, 2026. The model cuts time to first audio to 0.39 seconds, more than three times faster than Gemini 3.8 Live. Developers get proactive video, adjustable thinking levels, and more than 2,000 preset voices through Google AI Studio and the Gemini Live API.

This guide shows how to try the features in AI Studio and the Gemini app, then connect to the Live API to build real-time voice and video assistants. All details come from Google’s official announcement and documentation.

## Try Gemini 4 Live in Google AI Studio

Google AI Studio is the fastest way to test the model without writing code.

1. Go to aistudio.google.com and open the Live section.
2. Select the Gemini 4 Live model.
3. Choose a voice from the library of more than 2,000 options. You can audition different styles before starting.
4. Share your camera or screen if you want to test vision.
5. Toggle proactive video on. The model stays quiet while you work and speaks only when the scene changes in a useful way.

Start a session and speak normally. The low latency makes the conversation feel immediate. For complex requests, the model can acknowledge you right away and finish multi-step work in the background.

Aira is already testing a proactive video prototype alongside human visual interpreters. It describes surroundings and identifies objects as they enter the frame without requiring repeated prompts.

![Laptop with code and headphones on a desk](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Use It in the Gemini App

Gemini 4 Live is rolling out in the Gemini app for Gemini Live conversations. New local accent voices are available for users in the United States, United Kingdom, India, Indonesia, South Korea, and Brazil.

Open the Gemini app, start a Live session, and talk. You can switch voices in the picker during the conversation. Search Live is also receiving the model, with visual responses appearing on screen alongside the spoken answer.

Proactive video is currently a developer feature in AI Studio and the Live API. It is not a consumer toggle in the Gemini app yet.

## Connect to the Gemini Live API

For production apps, use the `gemini-4-live` model with the Google GenAI SDK. Set the API version to `v1beta`.

Install the package and create a client:

```python
from google import genai
from google.genai import types

client = genai.Client(http_options={"api_version": "v1beta"})
```

Basic session configuration for audio responses:

```python
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
)

async with client.aio.live.connect(model="gemini-4-live", config=config) as session:
    await session.send_realtime_input(text="Hello, how can I help?")
    # Receive and play audio responses
```

Output audio arrives as raw 16-bit PCM at 24 kHz. Handle the chunks yourself or use a playback library.

### Enable Proactive Video

Proactive video is off by default. Turn it on so the model watches a live feed and speaks unprompted when the scene changes.

```python
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    proactivity=types.ProactivityConfig(
        proactive_audio=True,
        proactive_video=True,
    ),
)
```

Send video frames as JPEG or PNG images at a maximum of 1 frame per second:

```python
await session.send_realtime_input(
    video=types.Blob(
        data=frame_bytes,
        mime_type="image/jpeg"
    )
)
```

The model processes every frame for decision-making. Higher frame rates increase token usage. Start with a lower rate and observe when it chooses to speak.

### Set Thinking Levels

Gemini 4 Live uses one endpoint for both fast replies and deeper reasoning. Omit `thinking_level` or set it to `MINIMAL` for the lowest latency. Use `LOW`, `MEDIUM`, or `HIGH` for background reasoning on multi-step tasks.

```python
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    thinking_config=types.ThinkingConfig(
        thinking_level="HIGH",
    ),
)
```

At high thinking, Google reports a 79.6% score on the Tau Voice v2 benchmark, up from 65.1% for Gemini 3.8 Live. When a request needs several tool calls, the model speaks an acknowledgment immediately and continues the work in parallel.

For high thinking levels, declare all tools as non-blocking. Track `server_content.interaction_status` (`IN_PROGRESS` or `IDLE`) to know when background work finishes.

### Choose Voices

Specify a preset voice in the configuration. The library contains more than 2,000 options. Custom voice replication is available for Tier 3 projects with verbal consent verification.

```python
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(
                voice_name="Kore"
            )
        )
    ),
)
```

Browse and test voices in AI Studio before hard-coding a name.

![Laptop displaying code next to a steaming mug](https://images.unsplash.com/photo-1607705703571-c5a8695f18f6?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Developers

Test latency and relevance in AI Studio first. The toggle for proactive video and the voice picker let you validate behavior before writing integration code.

Monitor token usage. Proactive video processes continuous frames, and higher thinking levels add reasoning tokens. Google’s free tier is available for experimentation; paid rates apply beyond that.

Combine proactive video with tool calling. The model can describe a scene change and then call a tool for related data or actions.

Always inform users when a camera or screen share is active. Proactive video is useful for accessibility, repair guidance, or educational demos, but users should control when it runs.

For translation use cases, switch to the `gemini-4-live-translate` model. It supports more than 70 languages and reduces initial wait times from over three seconds to under two seconds.

See our earlier guide on [how to use proactive video in Gemini 4 Live](/blog/how-to-use-proactive-video-gemini-4-live/) for focused testing steps.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 Live gives developers a single model for fast voice conversations and deeper multi-step reasoning. Start in Google AI Studio to test voices and proactive video, try the Gemini app for everyday use, then integrate the Live API with the configurations shown above.

The model is available now in preview. Connect with `gemini-4-live`, enable the features you need, and build assistants that respond at the right moment.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- [Live API capabilities guide](https://aistudio.google.com/docs/live-api/capabilities)
- [Thinking in the Live API](https://aistudio.google.com/docs/live-api/thinking)
- [Get started with Gemini Live API using the Google GenAI SDK](https://aistudio.google.com/docs/live-api/get-started-sdk)
- [Gemini Live API examples on GitHub](https://github.com/google-gemini/gemini-live-api-examples)
