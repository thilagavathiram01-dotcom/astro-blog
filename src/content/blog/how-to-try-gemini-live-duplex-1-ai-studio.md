---
title: "How to Try Gemini Live Duplex 1: Full-Duplex AI Conversations"
description: "Step-by-step guide to test Gemini Live Duplex 1 in Google AI Studio for natural full-duplex conversations with interruptions and screen sharing."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai-tools", "google"]
noindex: false
---

Google released Gemini Live Duplex 1 on December 16, 2026, as its first full-duplex model that sees, listens, and talks at the same time. Unlike turn-based voice AI, it shares the conversational floor so you can pause mid-sentence, drop in a quick acknowledgement, or interrupt without forcing a full stop.

You can try it today in Google AI Studio. The model is primarily optimized for English and supports more than 2,000 voices. It also works with live camera or screen share so the conversation stays visual while speech continues.

## What full-duplex changes in practice

Standard Gemini Live waits for you to finish speaking before it replies. Gemini Live Duplex 1 keeps processing incoming audio and video on the same timeline as its own speech. It offers brief listening cues such as “mm-hmm” or “right,” then jumps in when there is a natural opening.

You can brainstorm out loud, critique an idea together, or show a whiteboard sketch while the model updates its response in real time. The model ranks first on the Artificial Analysis Speech-to-Speech Index for task completion, reasoning, and human preference.

![Two people recording a podcast with microphones](https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=800&q=80)

## How to start a session in Google AI Studio

Open Google AI Studio in a desktop browser and sign in with your Google account. Navigate to the Live section or use the direct Duplex link if available. Select Gemini Live Duplex 1 as the model.

Grant microphone access when prompted. For visual tests, also allow camera or screen sharing. Start the conversation by speaking normally. Try pausing mid-sentence or saying “wait, go back” to test interruption handling.

The interface shows live transcripts. Speak at a natural pace and let the model respond while you continue talking. End the session when finished; paid usage bills by connected time.

## Practical tests to run

Share your screen and walk through a document or code while asking for feedback. The model continues watching at roughly one frame per second even while it speaks, so it can react to changes on screen without waiting for a new turn.

Hold a short debate on a topic you know well. Interrupt the model mid-sentence and notice whether it yields cleanly and picks up the new direction. Test active listening by adding quick “yeah” or “got it” cues while it is talking.

Point a camera at an object or sketch and ask it to guess or describe what it sees in real time. The continuous visual stream lets the response update as the scene changes.

![Close-up of a person speaking into a microphone](https://images.unsplash.com/photo-1773243906496-4a1ff77984b2?auto=format&fit=crop&w=800&q=80)

## Differences from Gemini Live 1

Gemini Live 1 is the production-oriented model that powers Gemini Live in the mobile app. It supports more than 70 languages, stronger multilingual task completion, and smoother narration during multi-step tool calls. It remains turn-based with barge-in support.

Gemini Live Duplex 1 is aimed at English-first experiences that need overlapping speech and continuous vision. It is available through the Live Interactions API on the beta endpoint and is not recommended for always-on applications. Choose Live 1 when you need broad language coverage or production scale; choose Duplex 1 when natural back-and-forth and live visual collaboration matter most.

For developers, both models support the Live Interactions API over WebRTC or WebSocket. Implicit context caching applies with a substantial discount on cached input tokens.

## Tips and caveats

Use a quiet environment and a clear microphone for the best interruption detection. Test screen sharing on a desktop browser first, as mobile camera support may vary by device.

All audio from both models carries an imperceptible SynthID watermark so generated speech remains detectable. Safety evaluations cover continuous streams, including brief listening cues that should not affirm harmful content.

Availability is in Google AI Studio and via the API. Gemini Live 1 has rolled out to the Gemini mobile app; Duplex 1 is currently focused on the Studio and API experience. Check the official model cards for the latest safety and usage details.

If you are exploring other Gemini Notebook study tools, see our guide on [adding free textbooks to Gemini Notebook](/blog/add-free-textbooks-gemini-notebook/) for grounded source work.

Watch the official introduction:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live Duplex 1 moves voice AI closer to a natural collaborator that can listen while it speaks and watch while it talks. Start a session in Google AI Studio, test interruptions and screen sharing, and compare the experience with the turn-based Gemini Live 1.

The models shipped on December 16, 2026. Official documentation covers the Live Interactions API, pricing, and model comparison for developers who want to build on either option.

## Sources

- Google Blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (December 16, 2026)
- Google AI Studio documentation for Live Interactions API and Duplex model
- Google for Developers YouTube: Introducing Gemini Live Duplex 1
