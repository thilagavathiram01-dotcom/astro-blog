---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to Gemini Live Duplex 1 in Google AI Studio. Full-duplex real-time talk, pricing, limits, and tips from official sources."
pubDate: 2026-12-21T16:00:00
heroImage: "https://images.unsplash.com/photo-1759984782076-2909625b0aa8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Live Duplex 1 on 16 December 2026. It is the first Gemini model that sees, listens, and talks at the same time. You can interrupt it, drop in a quick “yeah,” or keep talking while it responds. Traditional voice models wait for silence. Duplex 1 does not.

This guide shows how to try it today in Google AI Studio. It also covers the difference from Gemini Live 1, official pricing, and practical tips. All details come from Google’s announcement, model docs, and AI Studio pages.

## What Gemini Live Duplex 1 does

Gemini Live Duplex 1 processes your audio, live video (or screen), and its own speech as one continuous stream. You can:

- Pause mid-sentence without stopping it.
- Say “mm-hmm” or “right” while it talks. It keeps going and offers its own brief listening cues.
- Interrupt it to correct a point or change direction.
- Share your camera or screen. It keeps watching even while speaking.

Google says it ranks first on the Artificial Analysis Speech-to-Speech Index. It also leads Full-Duplex-Bench v1.5 with an 88.4% average on interruption handling, listening cues, and background chatter. The model is primarily optimized for English and supports more than 2,000 voices. It runs on the v1beta Live Interactions API.

Gemini Live 1, released the same day, is the production-oriented model. It supports 70+ languages, handles multi-step tool calls more smoothly, and is rolling out in the Gemini mobile app. Duplex 1 is for natural, overlapping conversation and continuous vision. Live 1 is for scalable voice agents.

![Person with headphones speaking into a microphone at a laptop](https://images.unsplash.com/photo-1668605335684-c97ce92cbd76?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

You need a Google account. No code is required for a first test. Desktop or laptop works best so you can use headphones and share a screen easily.

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in.
2. Go to the Live section or the direct Duplex page (ai.studio/live-duplex).
3. Select the model `gemini-live-duplex-1`.
4. Allow microphone access when the browser asks. Optionally turn on camera or screen share.
5. Start the session and say hello.

Test the core behavior right away. Ask for a longer explanation, for example “Explain how photosynthesis works in detail.” While it is speaking, interrupt with “Wait, give me the simple version for a ten-year-old.” It should adjust without restarting the whole turn.

Try a quick acknowledgement while it talks: “Yeah, go on.” It should continue instead of cutting off. Then turn on your camera or share your screen and ask it to comment on what it sees while you keep speaking.

Sessions are free on the free tier (limited to one concurrent session and a small daily request count). Paid tiers raise the concurrent session limits.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Google’s official short video shows the model jumping into a debate, guessing a whiteboard sketch while talking, and reacting to overlapping speech.

## Pricing and practical limits

On the paid tier, Gemini Live Duplex 1 is billed by session time:

- Audio only: $0.09 per minute, billed per second.
- Audio + 1 FPS video: $0.105 per minute, billed per second.
- Thinking tokens (for tool calls or deeper reasoning) are charged separately at standard Gemini rates ($1.50 / $7.50 per million input/output tokens).

Silence while the session is open counts toward the session time. A cheaper standby rate is listed as coming soon. Implicit context caching gives a 95% discount on cached input tokens.

Important limits from the docs:

- Released on v1beta (best-effort service levels).
- Primarily English.
- Not intended for always-on applications (it can capture nearby voices and faces).
- Free tier: 1 concurrent session, low daily request limit.
- Sessions do not resume later. An idle session with no connected client closes after about 60 seconds.

Compare this with Gemini Live 1, which is billed per token and is better suited for long production voice agents across many languages.

![Microphone and laptop setup for voice recording](https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=800&q=80)

## Tips for better sessions

Use headphones to reduce echo. Duplex 1 supports barge-in, but a clean audio path makes interruptions clearer.

Start with audio only. Once the back-and-forth feels natural, add camera or screen share. The model continues watching at 1 FPS while it speaks.

Keep prompts concrete when you want it to interject. “Point out any weak spots while I pitch this idea” works better than a vague “help me.”

If you are building with the API, use the Live Interactions API with WebRTC (recommended) or WebSocket. The model supports async tool calling and Google Search grounding. The Google GenAI SDK (version 3.11.0 or later) includes helpers for it.

For related real-time camera features already available in the Gemini mobile app, see our guide to [Gemini Live Guided Vision on Android](/blog/gemini-live-guided-vision/).

## When to choose Duplex 1 vs Live 1

Choose Duplex 1 when the experience itself is the overlapping conversation: brainstorming, live critique, screen co-working, or hands-free visual coaching. Choose Live 1 when you need production reliability, broader language coverage, or lower per-minute cost for high-volume agents.

Both models carry an imperceptible SynthID watermark on generated audio so AI speech stays detectable. Review the official model cards for safety details.

## Conclusion

Gemini Live Duplex 1 removes the walkie-talkie feel of earlier voice models. You can try the difference in Google AI Studio in a few minutes with a free Google account. Test interruptions, listening cues, and continuous vision before you decide whether it fits a project.

For production voice agents at scale, Gemini Live 1 remains the better default. For natural, real-time collaboration where you and the model share the floor, Duplex 1 is the new option.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Gemini Live Duplex 1 model docs](https://aistudio.google.com/docs/models/gemini-live-duplex-1) — Google AI for Developers
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio
- [Introducing Gemini Live Duplex 1 (official video)](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers
