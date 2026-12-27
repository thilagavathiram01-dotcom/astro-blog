---
title: "How to Use Gemini Live Duplex 1 for Natural Real-Time Conversations"
description: "Step-by-step guide to Gemini Live Duplex 1 in Google AI Studio. See, listen, and talk simultaneously with natural interruptions and live video."
pubDate: 2026-12-27T14:00:00
heroImage: "https://images.unsplash.com/photo-1758873268550-48f1506510fc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live Duplex 1 on 16 December 2026. It is the first full-duplex model in the Gemini Live family. You can see, listen, and talk at the same time without rigid turn-taking.

This changes how you work with voice AI. You can think out loud, pause mid-sentence, or drop in a quick “yeah” while the model continues. It also watches live camera or screen feeds while it speaks.

The model is available today in Google AI Studio and via the Live Interactions API. Gemini Live 1 powers the updated experience in the Gemini app on mobile. For details on that agentic update, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## What Gemini Live Duplex 1 Does Differently

Traditional voice models wait for silence before they respond. Gemini Live Duplex 1 shares the conversational floor.

It offers brief listening cues such as “mm-hmm” or “right” while you speak. It can interject to catch a mistake or push back during a debate. It keeps watching a live video stream even while it talks.

On the Artificial Analysis Speech-to-Speech Index it debuted at number one. It also scored 88.4 percent average on Full-Duplex-Bench v1.5, which measures interruptions, listening cues, and background chatter.

The model is primarily optimized for English and supports more than 2,000 voices. For broader multilingual production use, Google recommends Gemini Live 1.

![Person wearing headphones and speaking into a microphone](https://images.unsplash.com/photo-1638389745870-20140b3d4237?auto=format&fit=crop&w=800&q=80)

## Try Gemini Live Duplex 1 in Google AI Studio

You need a Google account. No code is required for a first session.

1. Open Google AI Studio and go to the Live page with the Duplex model selected: https://aistudio.google.com/live?model=gemini-live-duplex-1.
2. Sign in.
3. Allow microphone access when the browser asks. Use headphones for cleaner audio and to reduce echo.
4. Start the session and say hello. Test a simple question first to confirm it hears you and replies.
5. Speak naturally. Pause mid-sentence. Say “yeah” or “wait, go back” while it is talking. Notice that it continues instead of cutting off.
6. To add vision, enable the camera or share your screen. Point at an object, sketch, or document and ask it to react while you keep talking.

Sessions on the free tier are limited. Google advises against always-on use because the model continuously captures audio and video. Notify others nearby and obtain any required consent.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Ways to Use It

Pressure-test a pitch. Talk through an idea and let the model interrupt with questions or critiques.

Debug a visual problem. Share your screen while explaining a bug. The model watches the UI as you describe it and can comment in real time.

Brainstorm or debate. Argue a point and invite pushback. The model can interject mid-thought without waiting for a clean turn.

Guess or describe. Show a sketch or object and have it update its answer as the picture develops, while you both talk.

![Professional studio microphone with pop filter](https://images.unsplash.com/photo-1779905980727-9ed38a0daeea?auto=format&fit=crop&w=800&q=80)

## Tips for Better Sessions

Use a quiet room and headphones. Background noise can affect listening cues and interruptions.

Start with audio only, then add video. This helps you learn the conversational rhythm before adding visual complexity.

Speak at a normal pace. The model handles overlapping speech, but clear articulation improves accuracy.

End the session when you finish. On the paid tier, session time is billed from connection until disconnection, including silence. Call complete or disconnect promptly.

For production agents that need 70+ languages or discrete text turns, switch to Gemini Live 1.

## Pricing and Limits

Both models offer a free tier in Google AI Studio for prototyping.

On the paid tier, Gemini Live Duplex 1 bills session time at $0.09 per minute for audio and $0.105 per minute when a 1 FPS video track is active. Billing is per second. Thinking tokens for background reasoning and tool calls are charged separately at $1.50 per million input tokens and $7.50 per million output tokens.

Implicit context caching receives a 95 percent discount on cached input tokens. Sessions require `store: false` and do not persist across restarts. Idle or detached sessions close after 60 seconds.

Google Search grounding is supported. Concurrent session caps vary by tier.

## Build With the Live Interactions API

Developers use the Live Interactions API over WebRTC (recommended for browsers and mobile) or WebSocket. Create an interaction on your backend, mint an interaction-scoped auth token, and connect the client.

The model code is `gemini-live-duplex-1`. It supports async tool calling and Google Search grounding. Official examples are available in the google-gemini/gemini-live-api-examples repository.

Use WebRTC with echo cancellation for clean barge-in. On WebSocket connections, send silence frames every 100–500 ms to keep the session alive.

## Conclusion

Gemini Live Duplex 1 removes the rigid turn-taking that still limits most voice AI. You can collaborate in real time, show what you see, and interrupt naturally.

Try it today in Google AI Studio. Start with a short conversation, test interruptions, then add your camera or screen. Once you understand the flow, explore the API for custom applications.

For the production multilingual experience and background task handling in the Gemini app, review the agentic Gemini Live guide linked above.

## Sources

- Google Blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (16 December 2026)
- Google AI Studio: Gemini Live Duplex 1 model documentation and pricing
- Live Interactions API documentation
- Artificial Analysis Speech-to-Speech Index
- Full-Duplex-Bench v1.5 results reported by Google
