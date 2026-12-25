---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to start full-duplex conversations with Gemini Live Duplex 1 in Google AI Studio. Interrupt, share screen, and collaborate in real time."
pubDate: 2026-12-25T09:00:00
heroImage: "https://images.unsplash.com/photo-1738566062293-02d1bcfe1d3b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "ai"]
noindex: false
---

Gemini Live Duplex 1 lets you talk over the model, share your screen or camera, and keep the conversation flowing without waiting for turns. Google released it on 16 December 2026 as its first full-duplex audio-visual model. You can try it free in Google AI Studio right now.

This guide shows the exact steps to start a session, interrupt mid-reply, and test live vision. It draws only from Google’s official announcement and AI Studio docs.

## What Gemini Live Duplex 1 Does Differently

Most voice models wait for silence before they answer. Duplex 1 runs continuous audio and 1 FPS video on the same timeline as its own speech. You can say “yeah” or “got it” while it talks and it keeps going. It can also jump in with a short cue or a correction.

Google positions it as a collaborator for brainstorming, live critique, or screen co-working. It is primarily optimized for English and supports more than 2,000 voices. Gemini Live 1, released the same day, is the production-scale model for 70+ languages and powers the updated Gemini Live experience in the mobile app.

On the Artificial Analysis Speech-to-Speech Index, Duplex 1 ranked #1 at launch. Google also published LiveAV-Bench results showing strong real-time visual performance while speaking.


![Person speaking into a microphone at a desk](https://images.unsplash.com/photo-1738566062293-02d1bcfe1d3b?auto=format&fit=crop&w=800&q=80)


## Requirements Before You Start

You need a Google account and a modern browser (Chrome works well). A laptop or desktop is easier for the first session because you can use headphones and share your screen cleanly. Headphones reduce echo that can confuse the model.

Duplex 1 is available on both the free and paid tiers of the Live Interactions API (v1beta). Free users get limited sessions per day. Do not use it in always-on apps; it listens continuously and can capture nearby voices and faces.

## Step-by-Step: Start a Duplex Session

1. Open [Google AI Studio](https://aistudio.google.com) and sign in.
2. Go to the Live section or use the direct Duplex link Google provides (ai.studio/live-duplex).
3. Select the model `gemini-live-duplex-1`. You will also see `gemini-live-1` nearby; choose Duplex for overlapping speech.
4. Allow microphone access when the browser asks. Optionally allow camera or screen sharing.
5. Start the session and say a simple test phrase such as “What is the capital of France?” Confirm you hear a reply with low delay.
6. Now test interruption. Ask for a longer explanation (“Explain photosynthesis in detail”). While it is speaking, cut in with “Wait, give me the version for a ten-year-old.” The model should yield and adapt.

You can also drop in short acknowledgements (“mm-hmm”, “right”) without stopping it. Google shows this behavior in its official demo video.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Test Live Vision While Talking

Share your camera or screen from the Live controls. Duplex 1 continues watching at 1 FPS even while it speaks, so visual context stays current. Point the camera at a whiteboard sketch or an error message on screen and ask it to react in real time.

Official docs recommend 640×360 for camera and up to 1280 px on the long edge for screen share so small text stays readable. Frames faster than 1 FPS are dropped.


![Laptop screen showing an AI chat interface](https://images.unsplash.com/photo-1784073829327-76999d522e45?auto=format&fit=crop&w=800&q=80)


## Practical Tips for Better Sessions

Use headphones or enable acoustic echo cancellation. Open speakers can cause the model’s own voice to be transcribed as your speech.

Keep first sessions short. Free-tier limits are low (one concurrent session and a small daily request count). Paid usage is billed per second of audio (roughly $0.09 per minute for audio only according to third-party summaries of Google’s pricing page).

Tell the model the role you want (“You are a sharp brainstorming partner. Keep replies short and natural.”) via the system instruction if the UI exposes it, or just state it out loud.

If the connection drops on a long call, the docs note that sessions can emit a reconnection signal; reconnect to the same interaction ID.

## Duplex 1 vs Live 1: When to Use Each

Choose Duplex 1 when you want overlapping dialogue, proactive interjections, and continuous vision during speech. It is best for interactive brainstorming or live visual coaching.

Choose Live 1 for production voice agents that need strict multi-step tool use, broader language coverage, or integration with third-party media SDKs. Live 1 is already rolling out in the Gemini mobile app.

For mobile agentic features such as handing off tasks that continue after you hang up, see our existing guide on [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## Safety and Limits

Google adapted safety evaluations for continuous streams and watermarks audio with SynthID. Brief listening cues are designed not to affirm harmful content. Still, supervise sessions and interrupt when needed. The model is on v1beta, so behavior can change.

Sessions do not persist memory across separate calls. There is no voice replication or translation mode in Duplex 1.

## Conclusion

Gemini Live Duplex 1 removes the rigid turn-taking that makes most voice AI feel mechanical. In a few minutes inside Google AI Studio you can experience overlapping speech, live vision, and a model that stays engaged while you think out loud. Start with the official demo, then pressure-test your own brainstorming or screen-sharing workflow.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google Blog, 16 December 2026
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio docs
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
