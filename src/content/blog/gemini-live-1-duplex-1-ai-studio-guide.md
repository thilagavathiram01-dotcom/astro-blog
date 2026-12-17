---
title: "How to Try Gemini Live 1 and Duplex 1 in AI Studio"
description: "Step-by-step guide to trying Gemini Live 1 and Gemini Live Duplex 1 in Google AI Studio. Compare models and start building real-time voice apps."
pubDate: 2026-12-17T21:30:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models advance real-time audio and video conversations. You can try both today in Google AI Studio.

Gemini Live Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index. Gemini Live 1 sits at third. Both support more natural dialogue than earlier versions.

## What Gemini Live 1 and Duplex 1 Offer

Gemini Live 1 upgrades the production model for voice agents. It covers 70+ languages and more than 2000 voices. Task completion improves, and narration stays smoother during multi-step tool calls.

Gemini Live Duplex 1 is Google’s first full-duplex model. It sees, listens, and speaks at the same time. You can interrupt it, think out loud, or share your camera and screen without waiting for turns. It primarily optimizes for English and also offers 2000+ voices.

Both models build on the Gemini 4 Live foundation. They include warmer voices and better real-time video understanding. Implicit context caching applies a 95% discount on cached input tokens.

![Person interacting with AI voice interface](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Key Differences Between the Models

Gemini Live 1 handles turn-based conversations well. It suits production voice agents that need reliability across many languages. You can interrupt it, but it waits for your turn more strictly.

Gemini Live Duplex 1 shares the conversational floor. It offers active listening cues like “mm-hmm” while you speak. It can interject to catch mistakes or push back during debates. It continues watching video even while speaking.

Use Gemini Live 1 for scalable customer support or multilingual apps. Choose Duplex 1 for brainstorming sessions, live critique, or hands-free visual coaching where natural overlap matters.

Both models lead on Hume’s Real World VoiceEQ leaderboard for natural speech under challenging conditions.

## How to Try the Models in Google AI Studio

Open Google AI Studio in your browser. Sign in with your Google account.

1. Navigate to the Live section or search for the models.
2. Select Gemini Live 1 or Gemini Live Duplex 1 from the model list.
3. Grant microphone and camera permissions if prompted.
4. Start speaking. For Duplex 1, talk over the response or share your screen to test full-duplex behavior.
5. Switch models to compare turn-taking versus continuous conversation.

Gemini Live 1 is also rolling out to Gemini Live in the Gemini mobile app. Duplex 1 stays available through AI Studio and the Live Interactions API for now.

Developers can access both via the Live Interactions API. Gemini Live 1 uses the model name gemini-live-1. Duplex 1 uses gemini-live-duplex-1 and supports WebRTC or WebSocket.

![Developer coding on a laptop](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Better Results

Speak clearly and at a natural pace. For Duplex 1, try pausing mid-sentence or adding short acknowledgments to test active listening.

Share your camera or screen early. Duplex 1 keeps processing video while it replies, so visual context updates in real time.

Test tool calling and Google Search grounding if available in your session. Both models support async tool calls.

Review the model cards for safety details. Audio streams carry SynthID watermarks. Supervise closely and interrupt when needed. The features are for users 18 and older.

If you previously used Gemini Live camera features, check our guide on [Gemini Live Guided Vision on Android](/blog/gemini-live-guided-vision/).

## Getting Started as a Developer

Visit the Live API documentation in Google AI Studio. Review the model comparison guide and pricing page.

Integrate with platforms like LiveKit, Pipecat, Agora, or Vercel that already support the Gemini Live API.

Start with free-tier limits in AI Studio before moving to paid concurrency for production.

Monitor the Full-Duplex-Bench and LiveAV-Bench results if you need to evaluate interruption handling and visual intelligence.

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 make real-time voice interactions more natural. Try them in Google AI Studio today to experience the difference between production-scale dialogue and full-duplex collaboration.

Start a session, share your screen, and test how the models respond when you talk over them. The updates roll out now for mobile users and developers.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google Blog, December 16, 2026
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
- [Gemini Live API documentation](https://aistudio.google.com/docs/live-api) — Google AI Studio
