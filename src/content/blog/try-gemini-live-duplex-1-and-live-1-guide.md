---
title: "How to Try Gemini Live Duplex 1 and Live 1"
description: "Step-by-step guide to trying Gemini Live Duplex 1 full-duplex conversations in AI Studio and Gemini Live 1 in the app."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1758874384148-8f8c60b0ba1d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "google"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on 16 December 2026. These models advance real-time audio and video conversations. Duplex 1 handles full-duplex interactions where it sees, listens, and speaks at the same time. Live 1 powers production voice agents and updates Gemini Live in the mobile app.

You can try both in Google AI Studio today. Live 1 is also rolling out in the Gemini app on Android and iOS. This guide covers practical steps to start conversations, share your camera or screen, and understand the differences.

![Person speaking to a smartphone camera setup for a live session](https://images.unsplash.com/photo-1758874384148-8f8c60b0ba1d?auto=format&fit=crop&w=800&q=80)

## What Gemini Live Duplex 1 does differently

Gemini Live Duplex 1 is Google’s first full-duplex model. It processes your audio and live video while generating its own speech on a continuous timeline. You do not wait for turns.

It stays engaged while you speak. It offers brief cues such as "mm-hmm" or "right". It can chime in when there is an opening. You can pause mid-sentence or add a quick "yeah" without forcing a stop. It can interrupt to catch a mistake or push back during a debate.

With camera or screen sharing turned on, it keeps watching even while it talks. This supports live feedback on what you show it. The model is primarily optimized for English and supports more than 2,000 voices. All audio carries a SynthID watermark.

Gemini Live 1 focuses on production scale. It covers 70+ languages, improves multilingual task completion, and provides smoother narration during multi-step tool calls. It is the model behind the updated Gemini Live experience in the app.

## Try Gemini Live Duplex 1 in Google AI Studio

Open Google AI Studio and go to the Live page with Duplex selected. Sign in with a Google account. The interface lets you start a voice session immediately.

Speak naturally. Test interruptions by talking over the response. Drop in acknowledgements while it speaks. Share your screen or camera to give live visual context. Google suggests pressure-testing a rough pitch, debating an idea, or getting feedback on what is on screen.

The session runs through the Live Interactions API under the hood. Duplex 1 uses continuous 1 FPS video and overlapping audio. It is available on both free and paid tiers with concurrent-session limits. It is not designed for always-on use.

## Use the updated Gemini Live 1 in the Gemini app

Gemini Live 1 is rolling out globally in the Gemini app on Android and iOS. Open the app and tap the Live icon to start a conversation. The update brings more fluid dialogue and stronger handling of tasks while you talk.

You can hand off work that continues after you hang up. It acts on what you show via camera or screen. It supports the same 70+ languages and thousands of voices. Some advanced agentic features may require a Google AI Pro or Ultra subscription, and availability varies by region and device.

For developers building voice agents, Gemini Live 1 is the recommended model for multilingual production use, telephony-style flows, and strict multi-step tool calling. Duplex 1 is better when natural overlapping dialogue and continuous live vision are the priority.

![Smartphone showing an AI chat interface](https://images.unsplash.com/photo-1762330467475-a565d04e1808?auto=format&fit=crop&w=800&q=80)

## Build with the Live Interactions API

Developers access both models through the Live Interactions API. Use model code `gemini-live-duplex-1` for full-duplex sessions and `gemini-live-1` for the production model.

Preferred transport is WebRTC for browsers and mobile clients. WebSocket is also supported for backends. Create the interaction on your backend, mint an interaction-scoped auth token, and connect the client. This keeps API keys off the client.

Duplex 1 requires `store: false` and supports async tool calling plus Google Search grounding. Sessions have idle timeouts. Implicit context caching applies with a large discount on cached input tokens. Partner platforms including LiveKit, Pipecat, Agora, and Vercel already integrate the API.

Review the official developer docs for exact session requirements, thinking levels, and safety settings before deploying.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for productive sessions

Start with short sessions to learn the interaction style. For Duplex 1, speak in English for the most consistent results. Grant camera or screen permission only when you need visual feedback. Interrupt clearly when you want to redirect.

Check History settings if related features are missing. The models are for users 18 and older. Supervise closely and interrupt if needed. Audio is watermarked so generated speech remains detectable.

If you are already using earlier Gemini Live models in apps, compare the new Live 1 upgrade for better task follow-through. See the [agentic Gemini Live guide](/blog/agentic-gemini-live-android-ios-guide/) for related mobile agent features.

## Conclusion

Gemini Live Duplex 1 lets you collaborate in real time without rigid turns. Gemini Live 1 brings stronger production voice capabilities and is arriving in the Gemini app. Both are available to try in Google AI Studio right now.

Open AI Studio, start a Duplex session, and test interruptions or screen sharing. Update the Gemini app to experience Live 1 on your phone. Check the official Google blog and AI Studio docs for the latest availability and pricing details.

Sources: Google DeepMind announcement on 16 December 2026, Google AI Studio documentation, and the Gemini Live model cards.
