---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to trying Gemini Live Duplex 1 and Gemini Live 1 in Google AI Studio for natural full-duplex voice and video conversations."
pubDate: 2026-12-17T09:00:00
heroImage: "https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai"]
noindex: false
---

Google released Gemini Live Duplex 1 and Gemini Live 1 on December 16, 2026. These models advance real-time audio-visual conversations. Gemini Live Duplex 1 acts as a full-duplex collaborator that sees, listens, and speaks at the same time. Gemini Live 1 upgrades production voice agents with better multilingual performance.

You can try both models right now in Google AI Studio without writing code. This guide shows the exact steps to start a live session, test full-duplex behavior, and share your camera or screen.

## What Makes Gemini Live Duplex 1 Different

Most voice AI still uses turn-taking. You speak, then wait. Gemini Live Duplex 1 removes that barrier. It processes continuous audio and live 1 FPS video while generating its own speech on the same timeline.

You can pause mid-sentence, drop in a quick "yeah" or "got it," or interrupt naturally. The model stays engaged with brief cues like "mm-hmm" and can chime in with reactions or corrections. It also watches your camera or screen feed even while it is speaking.

Google reports that Gemini Live Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index. Gemini Live 1 ranks third. Both models support over 2,000 voices. Duplex 1 is primarily optimized for English, while Live 1 covers 70+ languages.

![Person speaking into a studio microphone during a recording session](https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Start a Session in Google AI Studio

Open Google AI Studio in a desktop browser. Sign in with your Google account. Free and paid tiers both support these models, though concurrent session limits apply.

1. Go to aistudio.google.com and select the Live experience, or navigate directly to the Duplex 1 or Live 1 entry points linked from the official announcement.
2. Choose the model. Select **gemini-live-duplex-1** for full-duplex collaboration or **gemini-live-1** for the upgraded production voice model.
3. Grant microphone access when the browser prompts you. For video features, also allow camera or screen sharing.
4. Start speaking. The model begins listening immediately. With Duplex 1 you do not need to wait for a turn boundary.

The interface shows live transcripts and lets you control the session. Sessions use interaction-scoped tokens under the hood so your API key stays server-side.

## Testing Full-Duplex Behavior

Once the session is active, try these interactions to see the difference from traditional voice AI:

- Talk through a rough idea while the model follows with short acknowledgments.
- Pause mid-sentence and resume without the model cutting off.
- Interrupt with a quick correction or question while it is speaking.
- Share your camera or screen and describe what you see. Duplex 1 continues watching even as it replies.
- Debate a topic. The model can push back or react in the moment rather than waiting for silence.

These behaviors come from continuous audio frames (around 200 ms) and 1 FPS video running in parallel with the model's own audio output. A background reasoning process handles tool calls and search without creating dead air.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Gemini Live 1 in the Gemini App

Gemini Live 1 is also rolling out to Gemini Live on mobile in the Gemini app. On Android and iOS it supports more fluid conversations while handling tasks. You can assign multiple items, show the camera, and let work continue after you end the call.

Availability starts in supported regions and expands over time. Check the Gemini app for the updated Live experience. Developers building production agents should use the Live Interactions API with model ID `gemini-live-1` for multilingual scale.

If you are already building Android apps with Gemini, review our earlier guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/) for related backend patterns.

## Tips for Better Sessions

Use a quiet environment and a clear microphone. Background noise can affect continuous listening. For video, point the camera at the object or screen you want the model to discuss.

Start with short sessions to learn the interaction style. Full-duplex feels different from chat or traditional voice modes. Explicitly steer the conversation when you want to change direction—the model responds quickly to redirects.

Watch for safety notes in the official model cards. Continuous audio and video capture means you should inform anyone nearby and obtain consent where required. Do not use Duplex 1 for always-on monitoring applications.

Pricing and rate limits differ by tier. Check current Gemini API pricing for duration-based audio and video rates. Implicit context caching is available on both models and reduces cost for longer multi-turn sessions.

## Building with the Live Interactions API

If you want to integrate these models into your own apps, use the Live Interactions API on `v1beta`. It supports WebRTC for browsers and mobile clients and WebSocket for server-side connections.

Create an interaction with `store: false`, mint an ephemeral auth token, then stream audio and optional 1 FPS video. Duplex 1 requires the Live Interactions API; Live 1 works on both the new API and existing Live endpoints. Official examples are available on GitHub under google-gemini/gemini-live-api-examples.

Supported platforms include Agora, LiveKit, Pipecat, Stream, Fishjam, and Vercel for faster deployment of real-time voice agents.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live Duplex 1 and Gemini Live 1 mark a clear step forward for natural AI conversation. You can experience full-duplex collaboration and improved voice quality today in Google AI Studio. Start a session, share your camera, and test how the models handle interruptions and live visual context.

For production work, move to the Live Interactions API and review the official model documentation and safety cards. The combination of continuous listening, real-time vision, and smoother narration opens new possibilities for voice agents and collaborative tools.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google Blog, December 16, 2026
- [Gemini Live Duplex 1 model documentation](https://aistudio.google.com/docs/models/gemini-live-duplex-1) — Google AI Studio
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio docs
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
