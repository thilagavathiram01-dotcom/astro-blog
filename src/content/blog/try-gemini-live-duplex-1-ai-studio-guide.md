---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to Gemini Live Duplex 1 in Google AI Studio. Experience full-duplex real-time audio-visual conversations, pricing details, and practical tips."
pubDate: 2026-12-17T12:00:00
heroImage: "https://images.unsplash.com/photo-1759984782172-84281984ce4d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026. It is the first full-duplex model in the Gemini Live family. Unlike earlier versions that wait for silence before answering, Duplex 1 listens, sees, and speaks at the same time. You can try it today in Google AI Studio.

This guide shows how to start a session, what makes the model different, and what to expect for cost and limits. All details come from Google’s official announcement and AI Studio documentation.

## What Gemini Live Duplex 1 does differently

Standard Gemini Live models operate like a walkie-talkie. You finish speaking. The model waits for silence. Then it replies. If you say “yeah” while it is talking, it usually cuts off.

Gemini Live Duplex 1 removes those rigid turns. It processes continuous audio frames and live video at one frame per second while generating its own speech on the same timeline. Google describes three behaviors that feel closer to talking with a person:

- You can pause mid-sentence or drop in a quick “got it” without stopping the model’s reply.
- It offers short listening cues such as “mm-hmm” or “right” while you speak.
- It can interject to catch a mistake or push back during a debate, then yield when you redirect.

The model is optimized for English and supports more than 2,000 voices. Performance in other languages may vary. Google ranks it number one on the Artificial Analysis Speech-to-Speech Index.

![Person speaking during a video call with headphones on](https://images.unsplash.com/photo-1759984782172-84281984ce4d?auto=format&fit=crop&w=800&q=80)

## How to start a session in Google AI Studio

You need a Google account and an API key with access to the paid or free tier. Free tier limits apply: one concurrent session and five requests per day.

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Go to the Live section or visit the direct link for Duplex 1.
3. Select the model **gemini-live-duplex-1**.
4. Allow microphone access when the browser asks. Optionally turn on camera or screen share.
5. Start speaking. The model can respond while you are still talking.

Google recommends trying it for pressure-testing a pitch, debating an idea out loud, or sharing your screen for live feedback. The same model is available through the Live Interactions API if you want to build an app later.

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
  title="Introducing Gemini Live Duplex 1"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen loading="lazy"></iframe>
</div>

Google for Developers posted this short demonstration showing overlapping speech, live camera reactions, and continuous visual context.

## Pricing and session limits

Gemini Live Duplex 1 bills by session time plus thinking tokens. Official pricing from Google AI Studio:

- Audio only: $0.09 per minute, billed per second.
- Audio plus 1 FPS video: $0.105 per minute.
- Thinking tokens: $1.50 per million input tokens and $7.50 per million output tokens.
- A 95 percent discount applies to cached thinking input tokens.

Silence still counts while the session stays connected. Google notes a cheaper standby rate is coming soon but is not available yet. Free tier sessions are limited. Paid tiers raise concurrent session caps to 10, 25, or 50 depending on the tier.

The model is not intended for always-on applications. Continuous capture can pick up nearby speech and images. Notify users and obtain required consent.

## When to choose Duplex 1 versus Gemini Live 1

Google released both models on the same day. Gemini Live 1 is the production-oriented upgrade. It supports 70-plus languages, stronger multilingual task completion, and smoother narration while running tools. It is already rolling out in the Gemini mobile app.

Use Gemini Live Duplex 1 when overlapping dialogue and continuous live vision matter most—brainstorming, live critique, or hands-free visual coaching. Use Gemini Live 1 for structured agents, multi-step tool use, or languages beyond English.

If you have used earlier Gemini Live features on Android, the camera-sharing flow is documented in our guide to [Gemini Live Guided Vision](/blog/gemini-live-guided-vision/).

![Smartphone showing a live broadcast interface](https://images.unsplash.com/photo-1764162051229-7659f627b72e?auto=format&fit=crop&w=800&q=80)

## Practical tips for better sessions

- Use headphones or enable acoustic echo cancellation. Open speakers can cause the model’s own audio to trigger false interruptions.
- Keep video at 1 FPS. Higher rates are dropped. For screen share, prefer WebRTC video tracks so text stays readable.
- End the session when you finish. Idle time still bills at the full rate until the automatic timeout.
- Test short interactions first. The free tier allows only five requests per day.
- Review the model card for safety details. Audio outputs carry a SynthID watermark.

## Building with the Live Interactions API

Developers can connect via WebRTC or WebSocket on the v1beta Live Interactions API. Your backend creates an interaction and mints a short-lived auth token. The client then streams audio and optional video directly. Official docs include sample code for the Google GenAI SDK (version 3.11 or later) and a Rolling Captions pattern for handling overlapping transcripts.

Async tool calling and Google Search grounding are supported. The background reasoning model can run tools while the voice continues.

## Conclusion

Gemini Live Duplex 1 makes real-time conversation with AI feel less scripted. You can try it immediately in Google AI Studio without writing code. For production voice agents that need broader language support, Gemini Live 1 is the better starting point today.

Check official pricing and rate limits before longer sessions. The model is still on v1beta, so behavior can change as Google iterates.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, December 16, 2026
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio documentation
- [Gemini Live Duplex 1 model card](https://deepmind.google/models/model-cards/gemini-live-duplex-1/) — Google DeepMind
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
