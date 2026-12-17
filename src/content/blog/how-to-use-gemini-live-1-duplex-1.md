---
title: "How to Use Gemini Live 1 and Duplex 1 for Real-Time Talk"
description: "Practical steps to try Gemini Live 1 and Gemini Live Duplex 1 in the Gemini app and Google AI Studio for natural, overlapping conversations and background tasks."
pubDate: 2026-12-17T18:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models upgrade real-time voice and video conversations so you can talk, show your camera or screen, and hand off tasks without rigid turn-taking.

Gemini Live 1 powers the updated experience in the Gemini app on Android and iOS. Gemini Live Duplex 1 is the first full-duplex model that sees, listens, and speaks at the same time. Both are available to try in Google AI Studio today.

This guide shows how to start using them for everyday tasks and more fluid conversations. If you already use camera sharing, see our earlier guide on [Gemini Live Guided Vision](/blog/gemini-live-guided-vision/).

## What Changed with Gemini Live 1 and Duplex 1

Gemini Live 1 is the production model for global scale. It supports more than 70 languages and over 2,000 voices. It handles multi-step tool calls with smoother narration and stronger multilingual task completion. On the Artificial Analysis Speech-to-Speech Index it ranks #3.

Gemini Live Duplex 1 is optimized mainly for English. It ranks #1 on the same index. It keeps watching your camera or screen while it speaks. It offers brief listening cues like "mm-hmm" and can interject mid-thought. It leads Full-Duplex-Bench v1.5 with an 88.4% average.

Both models build on the Gemini 4 Live foundation with warmer, more natural voices and real-time video understanding. Implicit context caching is supported with a 95% discount on cached input tokens.

![Person holding a smartphone showing an AI chat interface](https://images.unsplash.com/photo-1682941664177-7920d0e59418?auto=format&fit=crop&w=800&q=80)

## How to Start Gemini Live in the App

Open the Gemini app on Android or iOS. Tap the Live button to start a voice session. The updated Gemini Live 1 features are rolling out globally for free in 70+ languages.

You can hand off several tasks while you keep talking. For example, ask it to find a dinner spot near your next appointment, reply to an email, and add a calendar reminder. Interrupt mid-sentence if you need to change a detail. Gemini continues the other tasks in the background.

Point your camera at items in a closet or garage. Gemini can sort them into a Google Sheets inventory or donation list while you talk. Share your screen while comparing flights or recipes. It can organize options into a Google Doc.

Once you assign a job, you can hang up or lock your phone. Gemini finishes work across Gmail, Calendar, Drive, Docs, Sheets, and the web. You get a notification when it is ready. Tap the activity manager at the top of the screen to see step-by-step progress. Gemini asks for permission before sending an email or editing a shared document.

## Trying the Models in Google AI Studio

Developers and power users can test both models in Google AI Studio.

For Gemini Live Duplex 1, open the live-duplex path or select the model. Pressure-test a pitch, debate an idea out loud, or share your screen for live feedback. It supports async tool calling and Google Search grounding.

For Gemini Live 1, use the live-1 path. It is ready for production voice agents that need global scale and reliable task completion.

Both are available via the Live Interactions API. Check the developer docs for WebRTC and WebSocket options, model comparison, and pricing. Platforms such as LiveKit, Pipecat, Agora, and Vercel already integrate the Gemini Live API.

## Step-by-Step: Run a Multi-Task Session

1. Update the Gemini app if needed.
2. Tap Live to open the session.
3. Speak a multi-step request: "Find a quiet cafe near my 4pm meeting, draft a short reply to the project email, and set a reminder to review the notes tomorrow."
4. Keep talking or interrupt if priorities change.
5. Tap the camera icon to show items or the screen-share button for a webpage or document.
6. Watch the activity manager for progress.
7. Hang up when ready. Check the notification later and resume the conversation if Memory is on.

You stay in control. Review transcripts when History is enabled and manage connected apps in settings.

![Smartphone displaying an AI chatbot interface with action buttons](https://images.unsplash.com/photo-1762330467475-a565d04e1808?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Speak naturally. Pause or drop in short acknowledgements with Duplex 1; it treats them as part of the flow rather than a full interruption.

Grant camera or screen access only when you need visual input. The model keeps watching while speaking with Duplex 1.

Connect the Google apps you want it to use. Permissions are requested before sensitive actions.

For long sessions, the caching discount helps keep costs lower on the API side.

If you are building agents, start with the Live Interactions API docs and test in AI Studio before scaling.

## Safety and Limits

Full-duplex audio and continuous video introduce new safety considerations. Google adapted evaluations and guardrails for continuous streams. Every audio stream carries an imperceptible SynthID watermark so generated speech stays detectable.

Availability varies. Some features require setup. Supervise closely and interrupt when needed. The models are for users 18+.

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 move voice from simple Q&A to collaborative, action-oriented sessions. You can talk through a plan, show what is in front of you, and let tasks finish in the background.

Start in the Gemini app today or open Google AI Studio to test the full-duplex experience. The official announcement and model cards give further technical details if you need them.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, December 16, 2026
- [The biggest upgrade to Gemini Live yet](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/) — Google, December 14, 2026
- [Gemini Live Duplex 1 model card](https://deepmind.google/models/model-cards/gemini-live-duplex-1) — Google DeepMind
- [Gemini Live 1 model card](https://deepmind.google/models/model-cards/gemini-live-1) — Google DeepMind

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
