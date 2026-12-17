---
title: "How to Try Gemini Live 1 and Duplex 1 Models"
description: "Step-by-step guide to accessing Gemini Live 1 and Gemini Live Duplex 1 in Google AI Studio and the Gemini app for real-time voice conversations."
pubDate: 2026-12-17T09:00:00
heroImage: "https://images.unsplash.com/photo-1714960328089-aa3ed89bafd9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "google"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models advance real-time audio and video conversations. Live Duplex 1 is the first full-duplex model that sees, listens, and talks at the same time. Live 1 powers production voice agents and rolls out in the Gemini app.

This guide shows how to try both models today. You will open them in Google AI Studio, start a session, and understand the differences. Developers can also check the Live Interactions API. Related agent features appear in our [guide to the new Gemini agent app](/blog/how-to-use-new-gemini-agent-app/).

## What the New Live Models Do

Gemini Live 1 upgrades the production dialogue model. It supports 70+ languages and more than 2000 voices. Voice quality improves. Narration stays smooth while the model runs multi-step tool calls. Task completion rises on multilingual benchmarks.

Gemini Live Duplex 1 removes rigid turn-taking. You can pause mid-sentence or say a quick “yeah” without cutting it off. It offers brief listening cues like “mm-hmm.” It can interrupt to catch a mistake or push back in a debate. Continuous vision means it watches your camera or screen even while it speaks.

Both models build on the Gemini 4 Live foundation. They carry SynthID watermarks on audio. Safety evaluations cover continuous streams and active-listening cues.

![Person speaking into a microphone during a conversation](https://images.unsplash.com/photo-1764160750163-b23b9b722999?auto=format&fit=crop&w=800&q=80)

## Try the Models in Google AI Studio

Google AI Studio is the fastest place to test both models. No local setup is required.

1. Open [Google AI Studio](https://aistudio.google.com/). Sign in with a Google account.
2. Look for the Live section or search for Gemini Live 1 and Gemini Live Duplex 1.
3. Select Gemini Live Duplex 1 if you want full-duplex behavior. Choose Gemini Live 1 for the production-style experience.
4. Grant microphone and camera permissions when prompted.
5. Start speaking. For Duplex 1, talk over it or show something on camera. It keeps listening and watching.
6. Test tool use. Ask it to search or perform a simple action while you continue talking.

Sessions run in the browser. Free tier access exists for prototyping. Paid usage follows standard Gemini API rates. Implicit context caching applies with a large discount on cached input tokens.

## Differences Between Live 1 and Duplex 1

Live 1 focuses on scale and reliability. It maintains natural voice quality across long conversations. It narrates while thinking and executing tools. Multilingual task completion improved to 88 percent on Tau-Bench 3.0 Voice.

Duplex 1 prioritizes fluid collaboration. It ranks first on the Artificial Analysis Speech-to-Speech Index. It leads Full-Duplex-Bench scores on interruptions and background speech. Vision stays active during speech, so live critique or guessing games feel immediate.

Use Live 1 for voice agents that must run reliably in many languages. Use Duplex 1 for brainstorming, live feedback, or hands-free visual coaching where overlapping talk helps.

## Use Gemini Live 1 in the Gemini App

Gemini Live 1 rolls out in the Gemini mobile app on Android and iOS. Open the Gemini app. Tap the Live button. Start talking and share your camera or screen.

The upgrade lets you hand off multi-step tasks that continue after you hang up. Daily usage of Gemini Live has grown, and response speed improved in prior updates. New agentic capabilities pair with the model so voice sessions can act across Gmail, Calendar, and other apps.

Availability varies by region and account. Check the app for the latest Live experience.

## Build with the Live Interactions API

Developers access both models through the Live Interactions API. Model names are gemini-live-1 and gemini-live-duplex-1. WebRTC is recommended for Duplex 1. WebSocket also works.

Key points from official docs:

- Duplex 1 processes continuous 200 ms audio frames and 1 FPS video while generating speech.
- Async tool calling and Google Search grounding are supported.
- Both models work on free and paid tiers in v1beta.

Review the [Live Interactions API documentation](https://aistudio.google.com/docs/live-api/live-interactions) and the full model comparison guide before production use. Platforms such as LiveKit, Pipecat, and Vercel already integrate the Gemini Live API.

## Tips for Better Sessions

- Speak naturally. With Duplex 1, do not wait for silence. Drop short acknowledgments.
- Share your screen or camera early so visual context stays current.
- For Live 1 in the app, test task handoff. Ask it to research something then end the call and check the result later.
- Monitor costs. Long sessions benefit from context caching.
- Review safety model cards before sharing sessions with others. Continuous streams need the same care as text chats.

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 are available now in Google AI Studio. Live 1 also reaches the Gemini app. Duplex 1 brings true full-duplex conversation with live vision. Start a session today to see the difference in flow and responsiveness.

For developers, the Live Interactions API provides the path to production voice agents. Official sources remain the best place for the latest pricing and regional availability.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex)
- [Gemini Live becomes a proactive personal agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/)
