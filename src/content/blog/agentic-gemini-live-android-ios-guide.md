---
title: "How to Use Agentic Gemini Live on Android and iOS"
description: "Step-by-step guide to the new agentic Gemini Live: talk while it works, show your camera, and let tasks finish after you hang up. Powered by Gemini Live 1."
pubDate: 2026-12-17T15:30:00
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
heroImage: "https://images.unsplash.com/photo-1772182150308-7490b57d9e9c?auto=format&fit=crop&w=1200&h=630&q=80"
noindex: false
---

Voice assistants used to wait for you to finish speaking before they answered. The December 2026 update to **Gemini Live** changes that. Powered by **Gemini Live 1**, it can work on multiple tasks while you talk, act on what you show with the camera or screen, and finish jobs after you hang up.

Google rolled the upgrade out globally on Android and iOS in 70+ languages and dialects at no extra cost. Developers also gained access to **Gemini Live Duplex 1**, the first full-duplex model that sees, listens, and speaks at the same time. This guide shows everyday users how to try the new agentic features and points developers to the right starting points.

Earlier Gemini Live models focused on fluid conversation. For a look at the previous generation, see our guide to [Gemini 3.8 Live](/blog/gemini-3-8-live/).

## What changed in Gemini Live

Gemini Live is no longer just a voice chat. According to Google’s product post, daily users of Gemini Live doubled in the six months before the update, and voice responses became more than 30 percent faster. The new version, powered by Gemini Live 1, turns the session into an agent that can:

- Handle several requests in parallel while you keep talking.
- Turn camera or screen shares into actions in Google apps.
- Continue work after you end the call and notify you when finished.
- Speak up with timely updates at natural pauses.

Gemini Live 1 supports 70+ languages and more than 2,000 voices. It also improved multilingual task completion to 88.0 percent on Sierra’s Tau-Bench 3.0 Voice benchmark, up from 79.2 percent for the prior model.

![Person holding a smartphone during a voice conversation](https://images.unsplash.com/photo-1758598306765-10156411ffc4?auto=format&fit=crop&w=800&q=80)

## Start a session on your phone

The rollout began on 14–16 December 2026. Open the Gemini app on Android or iOS and follow these steps:

1. Update the Gemini app if a new version is available.
2. Tap the Live button to start a voice session.
3. Speak naturally. You can list several errands in one breath.
4. Grant camera or screen-share permission when you want Gemini to see what you are looking at.
5. Tap the activity manager at the top of the screen to watch progress in real time.

Example prompts that use the new capabilities:

- “Find a dinner spot near my next calendar event, draft a reply to the latest email from my manager, and add a reminder to buy milk.”
- “Point the camera at these boxes. Make a donation list in Google Sheets for the items I say we should give away.”
- “I’m comparing flights on this screen. Pull the best options into a Google Doc and keep going after I hang up.”

You can interrupt mid-sentence to change direction. Gemini keeps working on the other tasks in the background.

## Show what you see and turn it into action

Camera and screen sharing are built into the Live session. Point the phone at a closet, a shelf of storage bins, or a product page and tell Gemini what to do.

Google’s examples include sorting items into a donation or inventory list in Google Sheets while you talk, or organizing flight, recipe, or gift options into a clean Google Doc. The model can act on visual information while the conversation continues.

For developers, both Gemini Live 1 and Gemini Live Duplex 1 support real-time video and screen understanding. Duplex 1 keeps watching even while it speaks, which is useful for live collaboration or critique.

## Let work continue after you hang up

Once you assign a job, you can end the session, lock the phone, or switch apps. Gemini finishes the work in connected Google apps (Gmail, Calendar, Drive, Docs, Sheets) and on the web, then sends a notification when the result is ready.

When you reopen the conversation later and Memory is turned on, Gemini can recall where you left off and mention finished tasks or open loops. Before it sends an email, edits a shared document, or updates a calendar invite, it asks for permission. You can review transcripts if History is enabled and manage connected apps in settings.

![Young man wearing headphones while using a smartphone](https://images.unsplash.com/photo-1758598303689-0d4b2794fe6d?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Start with a clear goal in one sentence, then add details.
- Speak in a quiet environment or use headphones for clearer audio.
- Use the activity manager to check progress instead of repeating the same request.
- Grant only the permissions you need for the current task.
- For multi-step plans such as a weekend trip, list the steps and let Gemini handle them while you continue talking.

Availability can vary by account and region. Some features require setup or a subscription. Google notes that users should supervise closely and interrupt when needed. The service is intended for ages 18+.

## Gemini Live Duplex 1 for developers

Everyday users get the agentic experience through Gemini Live 1 in the mobile app. Developers can also try **Gemini Live Duplex 1** in Google AI Studio and via the Live Interactions API (WebRTC and WebSocket).

Duplex 1 is Google’s first full-duplex model. It processes continuous audio and video while generating speech, so it can offer brief listening cues (“mm-hmm,” “right”), interject to catch a mistake, and keep watching the camera or screen while it talks. It is primarily optimized for English and supports 2,000+ voices. On the Artificial Analysis Speech-to-Speech Index it ranked #1 overall; Gemini Live 1 ranked #3.

Both models support implicit context caching (95 percent discount on cached input tokens) and carry an imperceptible SynthID watermark on generated audio. Safety evaluations were adapted for continuous audio-visual streams. Full details appear in the model cards on the Google DeepMind site.

To get started as a developer:

1. Open [Google AI Studio](https://aistudio.google.com).
2. Select Gemini Live 1 or Gemini Live Duplex 1.
3. Review the Live Interactions API docs for WebRTC/WebSocket setup, async tool calling, and Google Search grounding.
4. Platforms such as Agora, LiveKit, Pipecat, Stream, Fishjam, and Vercel already integrate the Gemini Live API.

## Watch the official demo

Google for Developers published a short video showing Gemini Live Duplex 1 handling overlapping speech, live critique, and real-time visual guessing.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 2026 Gemini Live update turns a voice conversation into a practical agent. You can list several tasks, show what is in front of you, and walk away while work finishes in Google apps. Gemini Live 1 powers the mobile experience; Gemini Live Duplex 1 gives developers a full-duplex collaborator that listens and speaks at the same time.

Open the Gemini app, start a Live session, and try handing off one multi-step errand today. Check the official posts linked below for the latest availability notes and developer pricing.

## Sources

- [The biggest upgrade to Gemini Live yet](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/) — Google, 14 December 2026
- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Gemini Live Duplex 1 model card](https://deepmind.google/models/model-cards/gemini-live-duplex-1/) — Google DeepMind
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
