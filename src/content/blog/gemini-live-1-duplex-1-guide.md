---
title: "Gemini Live 1 vs Duplex 1: How to Use Them"
description: "Practical guide to Gemini Live 1 and Gemini Live Duplex 1. Try them in AI Studio, compare full-duplex vs turn-based, and start building with the Live Interactions API."
pubDate: 2026-12-21T12:00:00
heroImage: "https://images.unsplash.com/photo-1478737270239-2f02b77fc618?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on 16 December 2026. Both models handle real-time audio and video conversations. Live Duplex 1 is Google’s first full-duplex model that sees, listens, and talks at the same time. Live 1 is the production upgrade for voice agents at global scale.

You can try both in Google AI Studio today. Live 1 is rolling out to Gemini Live in the Gemini mobile app. Developers can build with them through the new Live Interactions API.

This guide shows what each model does, how they differ, how to try them, and the practical steps to start building.

## What Gemini Live 1 and Duplex 1 Do

Both models build on the earlier Gemini 4 Live foundation. They offer warmer, more natural voices and real-time understanding of camera or screen input. They use the new naming style that started with Gemini Transcribe 1.

Gemini Live 1 is the production model. It supports more than 70 languages and over 2,000 preset voices. It improves multilingual task completion and keeps speaking more naturally while it runs multi-step tool calls. It no longer relies on repeated filler phrases like “Let me look that up for you.”

Gemini Live Duplex 1 is optimised mainly for English. It also offers more than 2,000 voices. Its core difference is full-duplex behaviour. It can listen, watch live video, and speak on one continuous timeline. It offers short listening cues such as “mm-hmm” or “right,” can chime in mid-thought, and continues watching the camera or screen while it speaks.

On the Artificial Analysis Speech-to-Speech Index, Duplex 1 debuted at #1 and Live 1 reached #3. Duplex 1 also leads Full-Duplex-Bench v1.5 with an 88.4% average across interruption handling, listening cues, and background chatter. Live 1 improved Tau-Bench 3.0 Voice task completion to 88.0% from 79.2% on the prior model.

![Studio microphone ready for voice recording](https://images.unsplash.com/photo-1567255418477-42066df75420?auto=format&fit=crop&w=800&q=80)

## Key Differences Between the Models

Choose the model based on the job.

**Gemini Live 1** works best for production voice agents that need broad language support. It runs on both the Live Interactions API and the older BidiGenerateContent WebSocket endpoint. It supports discrete text turns, configurable thinking levels, and smoother narration during tool use. It is generally available on free and paid tiers.

**Gemini Live Duplex 1** is built for collaborative, overlapping conversation. It is currently on the v1beta Live Interactions API only. It processes video at about one frame per second and keeps the three streams (user video, user audio, model audio) running in parallel. It is not intended for always-on applications. Language support is focused on English.

Both support implicit context caching with a 95% discount on cached input tokens. This helps control costs on long multi-turn sessions. Audio streams from both models carry an imperceptible SynthID watermark so generated speech can be detected.

Pricing differs. Live 1 is billed per token (audio input around $3 per million tokens, audio output around $12 per million in paid tier examples). Duplex 1 is billed mainly by connected time (roughly $0.09 per minute for audio, $0.105 with video) plus separate thinking tokens.

## How to Try the Models in Google AI Studio

No local install is required.

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Look for the Live entry points or search for the models. Direct links include the Live 1 and Live Duplex experiences.
3. Select Gemini Live 1 or Gemini Live Duplex 1.
4. Grant microphone (and camera if you want vision) permission when the browser asks.
5. Start speaking. For Duplex 1, try pausing mid-sentence, saying a quick “yes,” or pointing the camera at something while it talks. It should continue without forcing a full stop.
6. Share your screen if the interface offers it. Duplex 1 keeps watching while it responds.

Live 1 is also rolling out inside the Gemini app on mobile. Open Gemini Live there to test the updated production experience on your phone.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Building with the Live Interactions API

The Live Interactions API is the recommended path for both models. It supports WebRTC for browsers and mobile clients and WebSockets for server backends. Use interaction-scoped ephemeral tokens so your long-lived API key never reaches the client.

High-level steps:

1. Create a Gemini API key in Google AI Studio (paid tier recommended for production scale).
2. Install the latest SDK: `google-genai` >= 3.11.0 (Python) or `@google/genai` >= 3.11.0 (JavaScript). Always set the API version to `v1beta`.
3. On your backend, create a live interaction with `store: false` and the chosen model (`gemini-live-1` or `gemini-live-duplex-1`).
4. Mint a short-lived auth token tied to that interaction ID.
5. On the client, exchange an SDP offer for WebRTC or connect via WebSocket using the token. Audio travels over RTP tracks (WebRTC) or base64 PCM (WebSocket). JSON events (transcripts, tool calls, status) travel over the data channel or WebSocket.
6. Handle transcripts, function calls, and interruptions. For Duplex 1, design for overlapping speech and continuous 1 FPS video.

Official docs cover the full REST and WebSocket event reference, VAD settings, and model comparison. Platforms such as LiveKit, Pipecat, Agora, Stream, and Vercel already integrate the Gemini Live API, which can speed up media handling.

If you previously built with the older Live API, Live 1 remains available on BidiGenerateContent so migration can be gradual. Duplex 1 requires the new Live Interactions surface.

![Developer working on a laptop with code](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical Tips

- Start in AI Studio to hear the difference before writing code. Duplex 1 feels more like a conversation partner; Live 1 feels more like a reliable agent.
- For multilingual production agents or telephony, prefer Live 1. For English brainstorming, screen co-working, or live critique, try Duplex 1.
- Use ephemeral tokens on any client-side connection. Never embed a long-lived API key in a mobile app or browser.
- Review the model cards for safety notes. Full-duplex and continuous video introduce new evaluation needs; Google adapted guardrails and every stream carries SynthID.
- Monitor costs. Caching helps, but video and thinking tokens add up. Check the current pricing page.
- Session limits and concurrency caps exist. Plan for reconnects and idle behaviour.

If you want background on earlier Gemini Live models and the Live API, see our [Gemini 3.8 Live guide](/blog/gemini-3-8-live/).

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 mark a clear step forward for real-time voice. Live 1 gives developers a stronger production engine across languages. Duplex 1 removes rigid turn-taking so the model can listen, watch, and respond in parallel.

Try both in Google AI Studio this week. Then move to the Live Interactions API when you are ready to ship. Official documentation and the model cards remain the source of truth as the APIs evolve.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Live Interactions API](https://aistudio.google.com/docs/live-api/live-interactions) — Google AI Studio docs
- [Gemini Live API overview](https://aistudio.google.com/docs/live-api) — Google AI for Developers
- Gemini Live 1 and Gemini Live Duplex 1 model cards — Google DeepMind
- Artificial Analysis Speech-to-Speech Index and Full-Duplex-Bench v1.5 results cited in the official announcement
