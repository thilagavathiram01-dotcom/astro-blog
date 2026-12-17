---
title: "How to Use Gemini Live 1 and Duplex 1 Models"
description: "Step-by-step guide to trying Gemini Live 1 in the Gemini app and building with Gemini Live Duplex 1 full-duplex model in AI Studio."
pubDate: 2026-12-17T10:00:00
heroImage: "https://images.unsplash.com/photo-1659626455502-5f5191dbe474?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models advance real-time voice and video conversation. Live 1 powers production voice agents and rolls out to the Gemini app. Duplex 1 is the first full-duplex model that sees, listens, and talks at the same time.

This guide shows how to try both models today. You will start a Live session in the Gemini app, explore full-duplex interaction in Google AI Studio, and review key differences for developers.

## What Gemini Live 1 and Duplex 1 Offer

Gemini Live 1 is the production-grade real-time dialogue model. It supports more than 70 languages and over 2,000 voices. It improves multilingual task completion and delivers smoother narration while handling multi-step tool calls. On the Artificial Analysis Speech-to-Speech Index it ranks #3.

Gemini Live Duplex 1 is the full-duplex model. It processes incoming audio, live video, and its own speech in one continuous stream. You can interrupt it, receive active listening cues, and share your camera or screen while it continues speaking. It ranks #1 on the same Speech-to-Speech Index and leads Full-Duplex-Bench v1.5 with an 88.4% average. It is primarily optimized for English and supports the same large voice library.

Both models include an imperceptible SynthID watermark on generated audio. Safety evaluations cover continuous interactions so brief listening cues do not affirm harmful content.

![Person holding a smartphone during a voice conversation](https://images.unsplash.com/photo-1659626455502-5f5191dbe474?auto=format&fit=crop&w=800&q=80)

## Try Gemini Live 1 in the Gemini App

Gemini Live 1 is rolling out globally on Android and iOS in the Gemini app. It is free in more than 70 languages where Gemini Live already works. The upgrade lets you talk through tasks, show what you see, and hand off work that finishes after the call ends.

Open the Gemini app on your phone. Tap the Live icon to start a voice session. Speak naturally. You can pause mid-sentence or add short acknowledgments. Gemini Live 1 keeps the conversation moving while it works on tools in the background.

Point the camera or share your screen. Ask it to inventory items on a shelf or compare products. It organizes the information into a Google Sheet or Doc and continues after you hang up. A notification arrives when the result is ready.

If you already use the Agent tab in supported countries, Live sessions connect to that continuous conversation. For the broader agent experience, see our guide on [using the new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## Access Gemini Live Duplex 1 in Google AI Studio

Duplex 1 is available for developers and testers in Google AI Studio. It is not yet in the consumer Gemini app. Open ai.studio and select the Live Duplex experience. You can also call it through the Live Interactions API with the model name gemini-live-duplex-1.

Start a session and turn on your camera or screen share. Talk over the model. It continues watching and listening while it speaks. Drop in a quick "got it" or change direction mid-sentence. It offers short cues such as "mm-hmm" and can interject to catch a mistake or push back on an idea.

The model weaves audio, video, and its own speech into one stream. This removes rigid turn-taking. You can brainstorm a pitch, critique a sketch on a whiteboard, or debate a topic while the model stays engaged.

Implicit context caching is supported on both models with a 95% discount on cached input tokens. This lowers cost for long multi-turn sessions.

![Smartphone showing a speech bubble interface](https://images.unsplash.com/photo-1712002641287-f9c8b7161c8f?auto=format&fit=crop&w=800&q=80)

## Build with the Live Interactions API

Developers can integrate either model via the Live Interactions API. Use WebRTC or WebSocket connections. Duplex 1 supports async tool calling and Google Search grounding. Live 1 is the recommended model for production apps that need broad language coverage.

Platforms including Agora, Fishjam, LiveKit, Pipecat, Stream Agents, and Vercel already integrate the Gemini Live API and handle the real-time media layer. Check the official developer docs for the model comparison table, pricing, and code samples.

Gemini Live 1 is available in the Gemini API under the name gemini-live-1. View the pricing page for token rates. Both models support the new naming scheme introduced with Gemini Transcribe 1.

## Tips for Best Results

Start with short sessions. Duplex 1 responds better when you speak at a natural pace and give it visual context. If it interrupts too often, simply redirect it with a clear instruction.

For multilingual work, prefer Live 1. Duplex 1 is optimized for English. Test tool-calling flows in AI Studio before moving to production.

Review the model cards for full safety details. Supervise continuous video sessions, especially with minors or sensitive content. The feature is available to users 18 and older.

## Conclusion

Gemini Live 1 brings warmer, more reliable voice interaction to the Gemini app today. Gemini Live Duplex 1 lets developers and testers experience true full-duplex conversation where the model sees, listens, and talks at once. Open the Gemini app to try Live 1, or visit Google AI Studio for Duplex 1. Both models mark a clear step toward more natural real-time AI assistants.

## Sources

- Google blog: [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- Google for Developers YouTube: Introducing Gemini Live Duplex 1

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
