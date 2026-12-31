---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to using Gemini Live Duplex 1 for natural full-duplex conversations in Google AI Studio. Tips for voice and video."
pubDate: 2026-12-31T15:00:00
heroImage: "https://images.unsplash.com/photo-1714893656818-9bd2b65c11ba?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026. It is the first Gemini model that sees, listens, and speaks at the same time. You can try it today in Google AI Studio without writing code.

Unlike earlier voice models that wait for silence before responding, Duplex 1 processes continuous audio and optional video while it talks. This creates overlapping conversation that feels closer to talking with a person.

![Person speaking into a microphone with headphones](https://images.unsplash.com/photo-1714893656818-9bd2b65c11ba?auto=format&fit=crop&w=800&q=80)

## What Gemini Live Duplex 1 Does Differently

Gemini Live Duplex 1 uses model ID `gemini-live-duplex-1` on the v1beta endpoint. It streams 200 ms audio frames and 1 FPS video while generating 24 kHz spoken audio on the same timeline.

It supports backchannels (short acknowledgments like "yeah") and smooth barge-in so you can interrupt without the model stopping completely. A parallel reasoning model handles tool calls and Google Search grounding in the background.

The model is optimized for English and offers more than 2,000 voices. On the Artificial Analysis Speech-to-Speech Index it ranks #1 overall. Gemini Live 1, the production turn-based model, ranks #3 and supports 70+ languages.

Google warns that Duplex 1 listens continuously and can capture speech and images of people near the microphone or camera. Do not use it in always-on applications. Notify users and obtain any required consent.

## Try Gemini Live Duplex 1 in Google AI Studio

No API key is required for a first session. Use a desktop browser for the best experience.

1. Open [Google AI Studio](https://aistudio.google.com) and sign in with a Google account.
2. Navigate to the Live section or go directly to the Duplex experience.
3. Select the model labeled Gemini Live Duplex 1.
4. Allow microphone access when the browser asks. Use headphones to reduce echo.
5. Optionally enable camera or screen sharing for visual input.
6. Start speaking. Interrupt freely or let the conversation continue. The model keeps listening and watching while it replies.

Begin with audio only to feel the overlapping flow. Then add camera or screen share so the model can react to what it sees.

Google suggests testing by pressure-testing a rough pitch, debating an idea out loud, or sharing your screen for live feedback.

![Developer coding on a laptop at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Sessions

Use a quiet room and a good microphone. Background noise reduces accuracy even though the model handles some chatter.

Speak at a normal pace. Short acknowledgments like "uh-huh" or "yeah" should not force the model to stop if you want it to continue.

When using video, point the camera at the relevant object or share the exact screen region. The 1 FPS stream provides regular visual updates rather than high-frame-rate motion tracking.

Session limits apply. Free tier allows limited concurrent sessions and daily requests. Paid tier supports higher concurrency. Sessions end after a period of no connected client.

For multilingual production agents that finish tasks after you hang up, use Gemini Live 1 instead. See the guide on [agentic Gemini Live for Android and iOS](/blog/agentic-gemini-live-android-ios-guide/) for related mobile workflows.

## Build with the Live Interactions API

Developers access Duplex 1 through the Live Interactions API. WebRTC is the recommended transport because it includes adaptive jitter buffering and acoustic echo cancellation for clean barge-in.

Install the latest Google GenAI SDK (version 3.11.0 or later). Create the interaction on your backend, mint an interaction-scoped auth token so the API key never reaches the client, then stream audio and optional 1 FPS video.

The model supports asynchronous tool calling and Google Search grounding. Generated audio carries a SynthID watermark.

Pricing on the paid tier is $0.09 per minute for audio session time and $0.105 per minute when video is included, billed per second. Free tier is available with rate limits.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limitations to Know

Duplex 1 is primarily English-optimized. Performance and voice quality may vary in other languages. Use Gemini Live 1 for broader language coverage.

It does not support mid-session discrete text turns or static file uploads during an active session. History seeding is available only at create time in silent mode.

The model is on v1beta and may change. Do not rely on it for always-on listening applications.

## Conclusion

Gemini Live Duplex 1 makes voice conversations feel more natural by removing rigid turn boundaries. Open Google AI Studio, select the model, and start speaking. Use headphones, test interruptions, and add visual input once the audio flow is clear.

For production multilingual agents, switch to Gemini Live 1. Developers can extend the experience with the Live Interactions API over WebRTC.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Gemini Live Duplex 1 model docs](https://aistudio.google.com/docs/models/gemini-live-duplex-1) — Google AI for Developers
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers
