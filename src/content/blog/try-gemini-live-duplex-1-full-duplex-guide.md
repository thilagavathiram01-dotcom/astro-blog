---
title: "How to Try Gemini Live Duplex 1 Full-Duplex AI"
description: "Step-by-step guide to try Gemini Live Duplex 1 in Google AI Studio. Learn full-duplex voice, live vision, and how it differs from Gemini Live 1."
pubDate: 2026-12-17T15:00:00
heroImage: "https://images.unsplash.com/photo-1758598306765-10156411ffc4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026. It is the first Gemini model that can see, listen, and talk at the same time. You no longer wait for the AI to finish speaking before you reply.

This guide shows how to try it in Google AI Studio, what full-duplex means in practice, and when to choose it over Gemini Live 1.

## What is Gemini Live Duplex 1?

Gemini Live Duplex 1 processes continuous audio and live video while generating its own speech. It does not wait for silence. You can say "yeah" or "got it" mid-sentence and it keeps going. It also offers short listening cues such as "mm-hmm" or a quick laugh.

The model is primarily optimized for English and supports more than 2,000 voices. It ranks #1 on the Artificial Analysis Speech-to-Speech Index. Gemini Live 1 ranks #3 on the same index and supports 70+ languages for production voice agents.

Both models share an upgraded foundation from Gemini 4 Live, including warmer voices and real-time video/screen understanding. Every audio stream carries a SynthID watermark.

![Person speaking during a video call with headphones](https://images.unsplash.com/photo-1759984782172-84281984ce4d?auto=format&fit=crop&w=800&q=80)

## Try Gemini Live Duplex 1 in Google AI Studio

You can test the model immediately without writing code.

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Look for the Live section or go directly to the Duplex experience.
3. Allow microphone and optional camera or screen access when prompted.
4. Start speaking. Pause mid-sentence, drop in a short acknowledgement, or show something on camera.
5. Notice how the model continues speaking while you talk and reacts to visual input in real time.

Use headphones or enable acoustic echo cancellation. Open speakers can cause the model’s own voice to trigger false interruptions.

The model is available on both free and paid tiers in AI Studio. It is not generally available in the consumer Gemini app yet—Gemini Live 1 is the version rolling out to mobile users.

## Key Differences: Duplex 1 vs Live 1

| Feature                  | Gemini Live Duplex 1              | Gemini Live 1                          |
|--------------------------|-----------------------------------|----------------------------------------|
| Conversation style       | Full-duplex (overlapping speech)  | Turn-based                             |
| Vision while speaking    | Continuous                        | Available but pauses for turns         |
| Languages                | Primarily English                 | 70+ languages                          |
| Best for                 | Brainstorming, live critique, visual coaching | Production voice agents, multilingual  |
| Access                   | AI Studio + Live Interactions API | AI Studio, Gemini API, Gemini app      |

Choose Duplex 1 when natural flow and simultaneous vision matter. Choose Live 1 when you need reliable multi-step tool use across many languages or integration with platforms such as LiveKit or Pipecat.

## Build with the Live Interactions API

Developers can integrate Duplex 1 via the Live Interactions API (`v1beta`) using model name `gemini-live-duplex-1`. WebRTC is the recommended transport.

High-level steps:

1. On your backend, create an interaction with the Google GenAI SDK (`google-genai` >= 3.11.0).
2. Mint a short-lived auth token scoped to that interaction.
3. In the browser, connect with `InteractionWebRTCTransport`, stream microphone audio, and optionally attach a camera or screen track at 1 FPS.
4. Handle overlapping transcripts by keying them on `transcript_id` and source rather than alternating chat bubbles.
5. Call `session.complete()` when the call ends.

Background reasoning runs in parallel so the voice model can keep talking while tools or Google Search execute. Thinking levels are low, medium, or high. Minimal is not supported.

Sessions can last up to 60 minutes before requiring reconnection to the same interaction ID. Do not use the model in always-on applications that capture nearby speech or video without clear consent.

![Studio microphone in front of a laptop screen](https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=800&q=80)

## Watch the Official Demo

Google for Developers published a short demonstration showing proactive interruptions, rapid back-and-forth, and continuous vision.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips

- Start with a simple brainstorming prompt such as “Help me pressure-test this product idea.”
- Share your screen while explaining a bug. The model keeps watching while it replies.
- If the model cuts off too easily, check that echo cancellation is enabled or switch to headphones.
- For multilingual or highly structured telephony workflows, stay with Gemini Live 1.
- Review the official model card for safety evaluations and limitations.

If you have already used earlier Gemini Live models, the jump from turn-taking to true overlapping speech is the main change. For comparison with previous versions, see our earlier guide on [Gemini 3.8 Live](/blog/gemini-3-8-live/).

## Conclusion

Gemini Live Duplex 1 removes the walkie-talkie feel of most voice AI. You can think out loud, show what is in front of you, and receive live reactions without waiting for turns. Try it today in Google AI Studio, then explore the Live Interactions API if you want to build on it.

The model is optimized for English and currently limited to developer access. Gemini Live 1 remains the better choice for global-scale production agents.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, December 16, 2026
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio documentation
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
