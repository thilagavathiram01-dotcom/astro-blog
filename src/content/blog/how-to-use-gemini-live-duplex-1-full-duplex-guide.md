---
title: "How to Use Gemini Live Duplex 1 for Full-Duplex Conversations"
description: "Step-by-step guide to Gemini Live Duplex 1: try full-duplex voice and video in AI Studio and build with the Live Interactions API."
pubDate: 2026-12-24T09:00:00
heroImage: "https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Google released Gemini Live Duplex 1 on 16 December 2026 as its first full-duplex model. It sees, listens, and talks at the same time. You can interrupt it, drop in a quick acknowledgement, or share your screen while it keeps watching and responding without forced turns.

This changes how people collaborate with voice AI. Instead of waiting for silence, the conversation flows more like a phone call. Gemini Live Duplex 1 is primarily optimized for English and supports more than 2000 voices. It is available now in Google AI Studio and through the Live Interactions API.

For related agentic voice work on mobile, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

![Person speaking into a microphone setup](https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=800&q=80)

## What full-duplex means in practice

Traditional voice models wait for you to finish speaking before they reply. Gemini Live Duplex 1 processes continuous audio and live video on the same timeline as its own speech. It offers brief listening cues such as “mm-hmm” or “right” while you talk. It can interject to catch a mistake or push back during a debate. When you share your camera or screen, it keeps watching even while speaking.

Google reports that Gemini Live Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index. It also leads Full-Duplex-Bench v1.5 with an 88.4 percent average score on interruption handling, listening cues, and background chatter. Both models carry an imperceptible SynthID watermark on generated speech.

Gemini Live 1, released alongside it, focuses on production scale across 70-plus languages with warmer voices and stronger multilingual task completion. Duplex 1 prioritizes natural overlapping conversation and continuous visual understanding, mainly in English.

## Try Gemini Live Duplex 1 in Google AI Studio

You need a Google account. Open Google AI Studio in a desktop browser for the best experience. Navigate to the Live section or go directly to the Duplex experience.

1. Sign in at aistudio.google.com.
2. Select Gemini Live Duplex 1 from the model options.
3. Allow microphone access when the browser prompts you. Grant camera or screen-share permission if you want visual input.
4. Start speaking naturally. Pause mid-sentence or say “yeah” while it responds to test continuous flow.
5. Share your screen or point the camera at an object. The model continues watching while it talks.

Test simple cases first: describe what you see, brainstorm an idea out loud, or ask it to critique a sketch as you draw. Note the low latency and ability to interrupt or be interrupted. Sessions support tool calling and Google Search grounding.

Free-tier users can try it with a concurrency limit of one session. Paid usage is billed by connected minute: approximately $0.09 per minute for audio and $0.105 with one-frame-per-second video, charged per second. Thinking tokens add separate cost.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Build with the Live Interactions API

Developers access Gemini Live Duplex 1 through the Live Interactions API using the model identifier gemini-live-duplex-1. The recommended connection is WebRTC for lower latency; WebSocket is also supported. The model runs on the v1beta endpoint.

Install the latest Google GenAI SDK (google-genai version 3.11.0 or later for Python, or @google/genai 3.11.0+ for JavaScript). Create the live interaction on your backend and mint an interaction-scoped auth token. The client streams microphone audio and optional camera or screen frames over RTP with adaptive jitter buffering and acoustic echo cancellation.

The architecture processes 200-millisecond audio frames and 1 FPS video while generating continuous 24 kHz spoken audio. A background reasoning model handles tool calls and Search without creating dead air. Implicit context caching is supported with a 95 percent discount on cached input tokens.

Platforms including Agora, LiveKit, Pipecat, Stream, Fishjam, and Vercel already integrate the Gemini Live API and handle the real-time media layer. Review the official Live Interactions API documentation and model cards for safety evaluations and guardrails adapted for continuous streams.

![Laptop showing code and AI interface](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical tips for better sessions

- Use headphones to reduce echo so the model hears you clearly during overlaps.
- Start with English for the most reliable full-duplex behavior.
- Keep sessions focused; the model performs best when the visual and audio context stays relevant.
- For production agents, start with Gemini Live 1 if you need broad language support and lower per-token costs, then evaluate Duplex 1 for English-heavy interactive use cases.
- Monitor session time on paid tiers because billing includes connected minutes even during silence.
- Review the model cards for details on safety testing around active-listening cues and continuous visual streams.

Availability can vary by region and account type. Users must be 18 or older. Supervise sessions and interrupt when needed.

## Conclusion

Gemini Live Duplex 1 moves voice AI past rigid turn-taking. You can think out loud, show what is in front of you, and keep the conversation moving while the model listens, watches, and responds in parallel. Try it today in Google AI Studio with a free Google account, then explore the Live Interactions API if you want to build your own full-duplex experiences.

The companion Gemini Live 1 model handles production-scale multilingual agents and is already rolling out in the Gemini app. Together they give developers clearer choices between natural overlapping dialogue and reliable global voice agents.

## Sources

- Google blog: [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- Google AI Studio Live Interactions API documentation
- Artificial Analysis Speech-to-Speech Index
- Full-Duplex-Bench v1.5 and LiveAV-Bench research notes
- Model cards for Gemini Live Duplex 1 and Gemini Live 1
