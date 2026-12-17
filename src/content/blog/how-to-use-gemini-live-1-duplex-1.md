---
title: "How to Use Gemini Live 1 and Duplex 1 Today"
description: "Step-by-step guide to Gemini Live 1 in the Gemini app and building with Gemini Live Duplex 1 via the Live Interactions API."
pubDate: 2026-12-17T11:30:00
heroImage: "https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on 16 December 2026. These models push real-time voice and video conversation further. Gemini Live 1 upgrades production voice agents. Gemini Live Duplex 1 lets the model see, listen, and talk at the same time.

You can try Gemini Live 1 today in the Gemini app. Developers can experiment with both models in Google AI Studio and build with the Live Interactions API. This guide covers practical steps for users and developers, based only on Google’s official announcements and docs.

## What the two models do differently

Gemini Live 1 is the production model. It supports more than 70 languages and over 2,000 voices. It improves voice quality, keeps the conversation moving while it runs multi-step tool calls, and raises multilingual task completion rates. Google reports 88.0% on Tau-Bench 3.0 Voice, up from 79.2% on the prior model.

Gemini Live Duplex 1 is the first full-duplex model. It processes your audio, live video, and its own speech as one continuous stream. You can pause mid-sentence, drop in a quick “yeah,” or keep talking while it responds. It offers brief listening cues and can interject with feedback. It is primarily optimized for English and also offers more than 2,000 voices.

Both models share an upgraded foundation from Gemini 4 Live, with warmer voices and real-time video and screen understanding. Every audio stream carries a SynthID watermark so generated speech stays detectable.

On the Artificial Analysis Speech-to-Speech Index, Duplex 1 ranks first and Live 1 ranks third. Both lead on Hume’s Real World VoiceEQ leaderboard for naturalness under hard conditions.



![Person holding a smartphone during a voice conversation](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)



## Try Gemini Live 1 in the Gemini app

Gemini Live 1 powers the updated Gemini Live experience on mobile. It is rolling out globally on Android and iOS in more than 70 languages, at no cost.

Open the Gemini app. Tap the Live button to start a voice session. You can share your camera or screen while you talk. Hand off multi-step tasks such as researching a trip or organizing a list. Gemini continues working in the background after you hang up and notifies you when the result is ready in Gmail, Calendar, Docs, Sheets, or the web.

You can also open the new Agent tab in supported countries (United States, Canada, Australia, and South Korea) for a continuous conversation that mixes quick questions and background work. The Agent tab is expanding to more countries early next year.

Useful starting prompts:

- “Find a dinner spot near my next calendar event and add a reminder.”
- “Point the camera at these items and sort them into a Google Sheet while I decide what to keep.”
- “Summarize this long email and star the important ones.”

Interrupt at any time. The model is built for natural back-and-forth. Check the activity manager at the top of the screen to see progress.

For earlier Gemini Live features, see our guide on [Gemini 3.8 Live](/blog/gemini-3-8-live/).

## Try both models in Google AI Studio

Anyone can open Google AI Studio and test the models without writing code first.

1. Go to aistudio.google.com and sign in.
2. Open the Live surface.
3. Select Gemini Live 1 or Gemini Live Duplex 1.
4. Grant microphone (and camera if you want visual input).
5. Speak naturally. For Duplex 1, try overlapping speech or show something on camera while it talks.

AI Studio is the fastest way to feel the difference between turn-based Live 1 and full-duplex Duplex 1.

## Build with the Live Interactions API

Developers use the Live Interactions API (v1beta) for both models. It supports WebRTC (recommended for browsers and mobile) and WebSocket. Sessions require `"store": false`. Use interaction-scoped ephemeral tokens so your long-lived API key never reaches the client.

Gemini Live 1 (`gemini-live-1`) works on Live Interactions and on the older BidiGenerateContent WebSocket path. Gemini Live Duplex 1 (`gemini-live-duplex-1`) is available only on Live Interactions.

### Quick start outline

1. Create an interaction on your backend with `POST /v1beta/interactions` and `"store": false`.
2. Mint a short-lived auth token.
3. Connect the client over WebRTC or WebSocket using the token.
4. Stream 16 kHz mono PCM audio (and 1 FPS JPEG video for visual input).
5. Receive continuous audio output and events.

For Duplex 1, keep playback buffers short (around 250 ms) because the model intentionally omits the old interrupted signal and streams continuously. Live 1 supports discrete text turns and barge-in.

Implicit context caching is available on both models with a 95% discount on cached input tokens. This helps long multi-turn sessions.

Partner platforms such as Agora, LiveKit, Pipecat, Stream, Fishjam, and Vercel already integrate the Gemini Live API, so you can ship faster without building media infrastructure from scratch.



![Developer workspace with laptop and code on screen](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)



## Safety notes

Full-duplex audio and continuous video introduce new safety questions. Google adapted evaluations and guardrails for continuous streams. Brief listening cues must not accidentally affirm harmful content. Review the official model cards for Gemini Live 1 and Gemini Live Duplex 1 for full evaluation details.

Do not use these models for unsupervised medical, legal, or financial decisions. Supervise closely and interrupt when needed. Compatibility varies by device and account. Some features require setup.

## When to choose each model

Use Gemini Live 1 for production voice agents that need global language coverage, reliable multi-step tool calling, and third-party framework support. It is the stable choice for customer support, telephony, and multilingual apps.

Use Gemini Live Duplex 1 when the experience itself is overlapping conversation, live critique, screen co-working, or continuous visual coaching. It is the right model for brainstorming sessions or interactive companions where natural flow matters more than strict turn boundaries.

Both models are available on Free and Paid tiers in AI Studio. Check current pricing and rate limits in the official docs before shipping at scale.

## Tips for better results

- Speak clearly and state the goal in one sentence at the start.
- Grant camera or screen share only when visual context is required.
- For production agents, test tool timeouts and barge-in behavior thoroughly.
- Monitor session length and caching to control cost.
- Always verify important answers with links or tool results rather than relying on spoken output alone.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live 1 is available now in the Gemini app and for production voice agents. Gemini Live Duplex 1 opens full-duplex audio-visual collaboration in AI Studio and via the Live Interactions API. Start with the app or AI Studio to experience the difference, then move to the API when you are ready to build.

The models are early in their rollout. Availability and exact features can change. Always check Google’s official blog and developer docs for the latest status.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Gemini Live API overview](https://aistudio.google.com/docs/live-api) — Google AI Studio
- [Live Interactions API](https://aistudio.google.com/docs/live-api/live-interactions) — Google AI Studio
- [Gemini Live becomes a proactive personal agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/) — Google
