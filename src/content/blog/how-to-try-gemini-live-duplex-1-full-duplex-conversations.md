---
title: "How to Try Gemini Live Duplex 1 Full-Duplex Talk"
description: "Step-by-step guide to trying Gemini Live Duplex 1 in Google AI Studio for natural overlapping conversations with live video and interruption handling."
pubDate: 2026-12-19T15:00:00
heroImage: "https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026. It is the first full-duplex model from the company. You can speak while it speaks, share your camera or screen, and get responses without waiting for silence. It listens, watches, and talks on one continuous timeline.

This guide shows how to try it in Google AI Studio. The model is primarily optimized for English and available for developers and experimenters. Gemini Live 1 powers the consumer Gemini app experience.

![Person working on a laptop in a modern workspace](https://images.unsplash.com/photo-1587620962725-abab7fe55159?auto=format&fit=crop&w=800&q=80)

## What Full-Duplex Means

Traditional voice models wait for you to finish before they reply. If you say "yeah" while they talk, they usually stop. Gemini Live Duplex 1 shares the conversational floor. It offers short cues like "mm-hmm" or "right" while you speak. It can interject to catch a mistake or continue a brainstorm without forcing a pause.

Both models can see your camera or screen with permission. Duplex 1 keeps watching even while it speaks. This lets you point at something, change the view, or react in real time. The model weaves your audio, live 1 FPS video, and its own speech into one stream.

Google reports strong results on speech-to-speech benchmarks and Full-Duplex-Bench. The model leads its class on interruption handling and listening cues.

## Access Gemini Live Duplex 1 in AI Studio

Open Google AI Studio in a desktop browser. Sign in with your Google account. Navigate to the Live section or use the direct Live Duplex experience. Select the model gemini-live-duplex-1.

Allow microphone access when prompted. For video, grant camera or screen-share permission. Headphones help reduce echo. Start with audio only to test the flow, then add video.

The free tier has session and request limits. Paid tiers raise concurrent sessions. Sessions do not persist between visits. A session without a connected client closes after about 60 seconds.

## Run a Test Conversation

Begin with a simple exchange. Say hello and ask a known question to confirm audio works in both directions. Then try overlapping talk. Ask for a longer explanation, such as how photosynthesis works. While the model speaks, interrupt with "skip the chemistry, give the simple version." It should adjust without restarting the whole turn.

Drop in acknowledgements like "got it" or "right" mid-response. The model should continue rather than cut off. Share your screen or camera and ask it to comment on what it sees while it talks. Point the camera at an object or sketch and ask it to guess or describe changes in real time.

Practice pressure-testing a pitch or debating a point. The model can push back or offer cues while you speak. Keep sessions short at first while you learn the rhythm.

## Tips for Better Sessions

Use a quiet room and good microphone. Full-duplex works best when the model can distinguish your voice from its own output and background noise. Headphones reduce feedback.

Start with clear English. The model is optimized for English. Other languages may work less reliably. Avoid very long monologues at first. Short turns with natural pauses help the system stay aligned.

Test interruption intentionally. Mid-sentence redirects show the biggest difference from turn-based models. For video, keep the camera steady or share a clear screen. The 1 FPS rate means rapid motion can be harder to follow.

Check official docs for current rate limits, pricing, and model card details. Audio carries a SynthID watermark. Do not use the model for always-on listening in shared spaces without clear consent.

![Team collaborating around a laptop](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80)

## Build with the Live Interactions API

Developers can integrate the model via the Live Interactions API. Use model ID gemini-live-duplex-1. WebRTC is recommended for browser and mobile clients. The API supports async tool calling and Google Search grounding.

Create an interaction on the server, mint a scoped auth token, and stream audio plus optional video from the client. The model processes continuous audio frames alongside video. Pricing on the paid tier is based on connected minutes plus thinking tokens. Review the latest docs for exact rates and limits.

Gemini Live 1 remains the better choice for production agents that need broad language support and lower per-minute cost. Duplex 1 is aimed at real-time collaborative experiences.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live Duplex 1 lets you talk and listen at the same time. Open AI Studio, select the Duplex model, allow your microphone, and try interrupting a response. Add camera or screen share once the audio flow feels natural.

The experience is still developer-focused and English-optimized. For everyday mobile use, Gemini Live 1 in the Gemini app provides related agentic features. See our guide to [the new Gemini agent and Live upgrade](/blog/how-to-use-new-gemini-agent-live-upgrade/) for more on consumer tools.

Start with a short brainstorm or screen-share session. The difference from turn-based models becomes clear within a few exchanges.

## Sources

- Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1, Google Blog, December 16, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
- Full-duplex audio and video with Gemini Live Duplex 1, Google AI Studio docs: https://aistudio.google.com/docs/live-api/duplex
- Gemini Live Duplex 1 model card, Google DeepMind: https://deepmind.google/models/model-cards/gemini-live-duplex-1/
- Introducing Gemini Live Duplex 1, YouTube: https://www.youtube.com/watch?v=fUG4HaMqnek
