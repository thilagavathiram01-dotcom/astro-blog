---
title: "How to Use Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to start full-duplex conversations with Gemini Live Duplex 1 in Google AI Studio, including interrupts and live camera or screen share."
pubDate: 2026-12-30T16:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026. It is the first Gemini model that listens, watches, and speaks at the same time. You can interrupt it mid-sentence, hear brief listening cues like "mm-hmm," and share your camera or screen while the conversation continues without waiting for turns.

This guide shows how to try it today in Google AI Studio. No coding is required for the basic experience.

## What Gemini Live Duplex 1 Does Differently

Traditional voice models wait for silence before they respond. Gemini Live Duplex 1 processes continuous audio and live 1 FPS video while generating its own speech. Google reports it ranked first on the Artificial Analysis Speech-to-Speech Index at launch.

It is optimized primarily for English and supports more than 2,000 preset voices. Sessions run on the Live Interactions API (v1beta). Free and paid tiers both work, with concurrent session limits.

Google warns against always-on use. The model can capture nearby voices and faces, so notify others and obtain any required consent.

For everyday mobile use with background task handoff, see the existing guide on [agentic Gemini Live features](/blog/agentic-gemini-live-android-ios-guide/).

![Person working at a laptop with code on the screen](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Requirements Before You Start

You need a Google account and a modern browser (Chrome works well). A laptop or desktop is best for the first session because you can use headphones, share the screen easily, and manage permissions. Headphones reduce echo.

Allow microphone access when prompted. Optional camera or screen share improves the experience but is not required for audio-only tests.

The free tier allows one concurrent session and a limited number of daily requests. Paid tiers raise those limits.

## Step-by-Step: Start a Session in Google AI Studio

1. Open Google AI Studio and sign in. Navigate to the Live section or go directly to the Duplex 1 experience at the link Google provides in its announcement (ai.studio/live-duplex or the equivalent model-specific page).

2. Select the model `gemini-live-duplex-1` if a picker appears. You may also see Gemini Live 1 nearby; choose Duplex 1 for simultaneous listening and speaking.

3. Grant microphone permission when the browser asks. Start the session and say a simple greeting such as "Hello, can you hear me?"

4. Test a basic response. Ask a short factual question to confirm audio works in both directions.

5. Try an intentional interrupt. Ask for a longer explanation, for example "Explain how photosynthesis works in detail." While it is speaking, say "Wait, give me the simple version for a ten-year-old." It should adjust without restarting the entire turn.

6. Optional: Enable camera or screen share. Point the camera at an object or share a browser tab or document. The model continues watching while it speaks, so you can ask for live feedback on what it sees.

Sessions that sit idle without a connected client end after about 60 seconds. Keep the tab active during testing.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Better Sessions

Use headphones. Built-in acoustic echo cancellation helps, but external headphones make barge-in cleaner.

Start with audio only. Add camera or screen share once basic conversation feels natural.

Speak naturally. Brief acknowledgments like "yeah" or "wait" are handled without cutting the model off completely.

Check transcripts if available in the interface. They help you review what the model heard.

Sessions do not persist across restarts. Plan multi-step work accordingly or switch to Gemini Live 1 for production voice agents that need broader language support.

![Team collaborating around computer screens](https://images.unsplash.com/photo-1552664730-d307ca884978?auto=format&fit=crop&w=800&q=80)

## Limits and What Comes Next

Duplex 1 is on v1beta. Performance outside English can vary. It does not support mid-session text turns or persistent storage between sessions. Always-on applications are not recommended.

Gemini Live 1 (gemini-live-1) is the production model with 70+ languages and is rolling out in the Gemini mobile app. Duplex 1 remains available in AI Studio and via the API for developers who need full-duplex behavior.

Developers can build with the Live Interactions API over WebRTC (recommended for browsers) or WebSocket. Official documentation covers ephemeral tokens, tool calling, and Google Search grounding.

## Conclusion

Gemini Live Duplex 1 lets you hold a conversation that feels closer to talking with a person: you can interrupt, keep going, and show what you are looking at. Open Google AI Studio, select the model, allow the microphone, and try a short exchange. The free tier is enough for initial testing.

Once the experience feels familiar, explore screen sharing for live feedback on documents or camera use for physical objects. For mobile agent features that continue after you hang up, check the linked guide on agentic Gemini Live.

## Sources

- Google Blog: Gemini Live 1 and Gemini Live Duplex 1 announcement (blog.google)
- Google AI Studio documentation for gemini-live-duplex-1 and Live Interactions API
- YouTube: Introducing Gemini Live Duplex 1 (Google for Developers)