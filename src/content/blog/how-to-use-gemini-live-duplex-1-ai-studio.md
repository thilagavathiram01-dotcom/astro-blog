---
title: "How to Use Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to Gemini Live Duplex 1 in Google AI Studio. Try full-duplex voice talks with interruptions and live camera or screen vision."
pubDate: 2026-12-18T14:00:00
heroImage: "https://images.unsplash.com/photo-1678298661282-127049e41eed?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Most voice AI still works like a walkie-talkie. You finish talking, then it answers. Gemini Live Duplex 1 removes that limit. It listens, watches, and speaks at the same time so you can think out loud, drop in a quick "yeah," or interrupt mid-sentence without breaking the flow.

Google released the model on 16 December 2026. It is available now in Google AI Studio and through the Live Interactions API. Everyday users on phones get the related Gemini Live 1 experience in the Gemini app. This guide shows you how to try Duplex 1 yourself in the browser.

For the mobile agentic version that finishes tasks after you hang up, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## What Gemini Live Duplex 1 does differently

Gemini Live Duplex 1 (`gemini-live-duplex-1`) processes continuous audio frames and 1 frame-per-second video while it generates its own speech. A background reasoning model can call tools or Google Search without pausing the conversation.

Key behaviors include:

- Backchannels: Say "uh-huh" or "got it" while it talks and it keeps going.
- Smooth barge-in: Correct it mid-sentence and it adapts immediately.
- Active listening: It offers brief cues such as "mm-hmm" or "right" and can interject to catch a mistake.
- Continuous vision: It keeps watching your camera or screen share while speaking.

It is primarily optimized for English and supports more than 2,000 voices. On the Artificial Analysis Speech-to-Speech Index it ranked first overall. It scored 88.4 percent average on Full-Duplex-Bench v1.5, which measures interruptions, listening cues, and background chatter.

![Person wearing headphones at a desk with a laptop](https://images.unsplash.com/photo-1655947715189-e7edcae154cf?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

You need a Google account. A laptop or desktop works best for the first session because you can use headphones and share your screen easily. The model is available on both free and paid tiers.

1. Open [Google AI Studio](https://aistudio.google.com) and sign in.
2. Go to the Live section or use the direct link for the model.
3. Select `gemini-live-duplex-1`.
4. Allow microphone access when the browser asks. Optionally allow camera.
5. Start the session and say hello.

Test the basics with a known fact: "What is the capital of France?" Confirm it hears you and you hear it with low delay.

Next, ask for a longer reply: "Explain how photosynthesis works in detail." While it answers, interrupt with "Wait, give me the simple version for a ten-year-old." It should yield and adapt.

Try a backchannel. While it speaks, say "mm-hmm" or "right." The model continues instead of stopping.

## Use live vision

Duplex 1 keeps watching at one frame per second even while it talks. Point the camera at a whiteboard sketch, a product, or a document and ask it to react in real time.

You can also share your screen. Ask it to critique a design, debug code on screen, or comment on what you are drawing. The model updates its understanding as the visual changes.

Official docs recommend WebRTC for client apps because it includes acoustic echo cancellation. Use headphones or enable echo cancellation so the model's own voice does not trigger false interruptions.

## Practical tips for better sessions

- Speak in a quiet room or use headphones.
- Start with a clear goal, then think out loud.
- Interrupt deliberately to test barge-in.
- Keep camera frames steady so the 1 FPS stream stays useful.
- End the session cleanly when finished.

Availability can vary. The feature is intended for users 18 and older. Tell others nearby when audio or video is being captured.

![Camera, microphone, and laptop set up for recording](https://images.unsplash.com/photo-1764664035187-e89b27d54c7b?auto=format&fit=crop&w=800&q=80)

## Developers: build with the Live Interactions API

For production apps, use the Live Interactions API on `v1beta`. WebRTC is the recommended transport. Your backend creates an interaction with the model, mints a scoped auth token, and the browser streams audio and optional video directly.

The SDK requirement is `google-genai` 3.11.0 or later (or the JavaScript equivalent). You can set a system instruction, choose a voice, enable Google Search, and control thinking level. Background tools run asynchronously so the voice does not stall.

Handle overlapping transcripts with rolling captions keyed by transcript ID and speaker. Sessions may require reconnection after long periods. Full details, code samples, and current limitations are in the official Gemini API docs.

## Watch the official demo

Google for Developers published a short video that shows Duplex 1 handling overlapping speech, live critique, and real-time visual guessing.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live Duplex 1 turns a voice session into a shared conversation. You can think out loud, interrupt naturally, and show what is in front of you while the model keeps listening and watching. Try it in Google AI Studio today with a simple brainstorm or screen-share critique.

The mobile Gemini app uses the related Gemini Live 1 model for everyday agentic tasks. Developers can build full-duplex experiences with the Live Interactions API. Check the official sources below for the latest pricing, limits, and model card.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio docs
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
