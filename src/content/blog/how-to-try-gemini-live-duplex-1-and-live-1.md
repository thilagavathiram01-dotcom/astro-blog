---
title: "How to Try Gemini Live Duplex 1 and Live 1"
description: "Step-by-step guide to test Gemini Live Duplex 1 and Live 1 in Google AI Studio and the Gemini app for real-time voice and video conversations."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1762328862557-e0a36587cd3c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live Duplex 1 and Gemini Live 1 on 16 December 2026. Duplex 1 is the first full-duplex model that sees, listens, and talks at the same time. Live 1 upgrades production voice agents with better multilingual performance and natural narration. Both are available now in Google AI Studio. Live 1 also powers the updated Gemini Live experience in the mobile app.

This guide shows how to access each model, start a conversation, and test the new capabilities. All details come from Google’s official announcement.

## What Gemini Live Duplex 1 and Live 1 Do

Gemini Live Duplex 1 shares the conversational floor. You can pause mid-sentence, drop in a quick “yeah,” or keep talking while it responds. It offers brief listening cues such as “mm-hmm” and can interject to catch a mistake or push back on an idea. It continues watching the camera or screen while it speaks.

Gemini Live 1 targets production use. It supports more than 70 languages and over 2,000 voices. It narrates more smoothly while running multi-step tool calls and improves task completion rates. Both models build on the Gemini 4 Live foundation and include SynthID watermarks on audio streams.

![Person holding a smartphone showing an AI assistant interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## How to Try Gemini Live Duplex 1 in Google AI Studio

Open Google AI Studio in a desktop browser. Sign in with a Google Account that has access to the platform.

1. Go to aistudio.google.com and look for the Live section or the Duplex 1 option.
2. Select Gemini Live Duplex 1 (model ID gemini-live-duplex-1).
3. Allow microphone and camera permissions when prompted.
4. Start speaking. Share your camera or screen if you want visual input.
5. Interrupt freely or let the conversation flow. The model keeps listening and watching while it replies.

You can also build with it via the Live Interactions API over WebRTC or WebSocket. Async tool calling and Google Search grounding are supported. Pricing is time-based for connected minutes plus any thinking tokens.

## How to Try Gemini Live 1

In Google AI Studio, choose Gemini Live 1 (model ID gemini-live-1). The steps match the Duplex flow: open the Live interface, grant permissions, and begin talking. It supports a wider set of languages and is intended for scalable voice-agent work.

In the Gemini mobile app on Android or iOS, open the app and tap the Live icon. The updated experience powered by Gemini Live 1 is rolling out globally. You can talk, share your camera or screen, and hand off tasks that continue after the session ends.

For related agent features that work alongside Live, see our guide to the [new Gemini agent for daily tasks](/blog/how-to-use-new-gemini-agent-daily-tasks/).

![Close-up of a smartphone screen with AI chat options](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Key Differences and Benchmarks

Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index. Live 1 ranks third. Duplex 1 also leads Full-Duplex-Bench v1.5 with an 88.4 percent average across interruptions, listening cues, and background speech. Live 1 raised the Tau-Bench 3.0 Voice task completion rate to 88.0 percent from 79.2 percent on the prior model.

Duplex 1 is primarily optimized for English and supports more than 2,000 voices. Live 1 covers 70-plus languages with the same voice count. Implicit context caching applies to both, with a 95 percent discount on cached input tokens.

## Practical Tips for Testing

Start with a short brainstorming session. Speak naturally and test interruptions. Show an object or sketch to the camera and ask the model to react in real time. For Live 1, try a multi-step request such as researching a topic and summarizing findings while it narrates.

Use a quiet environment and good lighting for camera tests. Confirm the model card details for safety evaluations before relying on either model for sensitive work. Availability and exact pricing can vary; check the current AI Studio docs for the latest limits.

## Conclusion

Gemini Live Duplex 1 and Live 1 move real-time conversation beyond rigid turn-taking. Open Google AI Studio today to test Duplex 1’s simultaneous see-listen-talk behavior or Live 1’s production-grade multilingual agents. The mobile Gemini Live update powered by Live 1 is already rolling out.

## Sources

- Google Blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (16 December 2026)
- Google AI Studio and Live Interactions API documentation
- YouTube: Introducing Gemini Live Duplex 1 (Google for Developers channel)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
