---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to test Google's Gemini Live Duplex 1 for full-duplex real-time conversations with camera and screen sharing."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "ai"]
noindex: false
---

Google released Gemini Live Duplex 1 on 16 December 2026. It is the first full-duplex model from the company. You can speak, listen, and show your camera or screen at the same time without rigid turn-taking.

This guide shows how to try it in Google AI Studio. No coding is required for a basic session. You need a Google account and a browser that supports microphone and camera access.

## What Gemini Live Duplex 1 does differently

Most voice models wait for you to finish speaking before they reply. Duplex 1 handles overlapping speech. You can pause mid-sentence, say "yeah," or interrupt while it talks. It continues listening and can chime in with short cues like "mm-hmm" or jump in to correct a mistake.

It also keeps watching live video while it speaks. Point the camera at a whiteboard, a product, or an error on screen and talk through it in real time. The model is primarily optimized for English and supports more than 2,000 voices.

Official testing places it at the top of the Artificial Analysis Speech-to-Speech Index. It also leads Full-Duplex-Bench scores on interruption handling and listening cues.

![Person wearing headphones at a computer setup](https://images.unsplash.com/photo-1734383172613-6b4d3101e0b4?auto=format&fit=crop&w=800&q=80)

## Open Google AI Studio and start a session

1. Go to [ai.studio](https://ai.studio) and sign in with your Google account.
2. Navigate to the Live section or use the direct Duplex link if available: [ai.studio/live-duplex](http://ai.studio/live-duplex).
3. Select the model labeled Gemini Live Duplex 1 or gemini-live-duplex-1.
4. Allow microphone access when the browser prompts you. Headphones reduce echo.
5. Click start or connect. Begin speaking in English.

Test with a simple question first, such as the capital of a country. Confirm you hear a reply and that short interjections do not cut the model off.

The free tier supports limited concurrent sessions and requests. Paid Google AI plans raise those limits. Check current rate limits in the AI Studio documentation before long sessions.

## Add camera or screen sharing

Once audio works, enable the camera or share your screen. The model processes about one frame per second alongside continuous audio.

- Point the camera at a physical object or sketch and ask for feedback while you keep talking.
- Share a browser tab with an error message or design and request live suggestions.
- Switch between front and rear camera if the interface offers the option.

The model continues watching while it speaks, so you can adjust what you show without waiting for a pause. Keep sessions focused; continuous streams use more resources.

![Microphone and laptop setup for voice sessions](https://images.unsplash.com/photo-1668605335684-c97ce92cbd76?auto=format&fit=crop&w=800&q=80)

## Practical ways to test the model

Try these exercises to see the full-duplex behavior:

- **Pitch critique**: Explain a product idea out loud. Pause, add details, and note when the model interjects with questions or pushback.
- **Live debate**: Argue a simple position. Interrupt mid-reply and observe how quickly it adapts.
- **Visual troubleshooting**: Share your screen while describing a bug. The model can reference what it sees without you repeating the description.
- **Thinking aloud**: Start a sentence, stop, and resume. Confirm it does not reset the context.

Each audio stream carries an invisible SynthID watermark so generated speech can be identified later.

## Tips for better sessions

Use a quiet room and a stable internet connection. Full-duplex streaming needs low latency. Headphones help the model hear you clearly and reduce echo from its own speech.

Speak naturally. Short acknowledgements and mid-sentence pauses are features, not problems. If the model drifts, redirect with a clear instruction.

Do not leave the session running unattended. The model listens continuously and can capture nearby voices or faces when the camera is on. Google notes it is not intended for always-on applications.

For developers, the same model is available through the Live Interactions API over WebRTC or WebSocket under the model ID gemini-live-duplex-1. Documentation covers authentication, tool calling, and Google Search grounding.

## Related reading and sources

Gemini Live 1, the production-oriented sibling model, powers the updated Gemini Live experience in the mobile app and supports more than 70 languages. You can explore practical Gemini prompting patterns in our earlier guide: [70 Google AI Tips and Prompts for 2026](/blog/70-google-ai-tips-prompts-2026-practical-guide/).

Official sources:

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google Blog, 16 December 2026
- [Live Interactions API documentation](https://aistudio.google.com/docs/live-api/live-interactions) — Google AI Studio
- [Gemini Live Duplex 1 model details](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Gemini Live Duplex 1 changes how a voice session feels. You can test the difference in a few minutes inside Google AI Studio. Start with audio only, then add the camera once the basics work. The model is still rolling out, so features and limits can shift; check the official AI Studio page for the latest status.
