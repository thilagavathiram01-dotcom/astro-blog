---
title: "Build Full-Duplex Voice Agents with Gemini Live Duplex 1"
description: "Step-by-step guide to building real-time full-duplex audio-visual agents with Gemini Live Duplex 1 and the Live Interactions API."
pubDate: 2026-12-21T16:00:00
heroImage: "https://images.unsplash.com/photo-1758874384131-6b1802ea9f26?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Most voice agents still work like walkie-talkies. The user finishes speaking, the system waits for silence, then the model replies. Gemini Live Duplex 1 changes that. Released on 16 December 2026, it is Google’s first full-duplex model that listens, sees, and speaks at the same time.

This guide shows how to build a real-time audio-visual agent with the Live Interactions API. Everyday users already get agentic features through Gemini Live in the mobile app; see our [guide to the agentic Gemini Live experience](/blog/agentic-gemini-live-android-ios-guide/). Developers get Duplex 1 for overlapping conversation and continuous vision.

## What full-duplex changes

Gemini Live Duplex 1 processes continuous 16 kHz audio and 1 FPS camera or screen frames while generating 24 kHz speech on the same timeline. A background reasoning model handles tool calls and Google Search without creating long pauses.

Key behaviors include:

- Backchannels (“yeah,” “uh-huh”) do not interrupt the model.
- Smooth barge-in lets the user jump in mid-sentence.
- The model can offer brief listening cues or interject proactively.
- Continuous vision keeps visual context current while speech continues.

Use Duplex 1 for brainstorming, live critique, screen co-working, or hands-free visual coaching. For strict multi-step tool flows, 70+ languages, or telephony, prefer Gemini Live 1.

![Person holding a smartphone showing an AI chatbot interface](https://images.unsplash.com/photo-1762330467475-a565d04e1808?auto=format&fit=crop&w=800&q=80)

## Prerequisites

- A paid-tier Gemini API key (required for Live Interactions).
- Google GenAI SDK: `google-genai >= 3.11.0` (Python) or `@google/genai >= 3.11.0` (JavaScript).
- Backend that can create interactions and mint short-lived auth tokens.
- Browser or mobile client that supports WebRTC.

Duplex 1 is available on both free and paid tiers with concurrent-session limits. It is not intended for always-on applications. Notify users when audio or video is captured and obtain any required consent.

## Create the session on the backend

All Live Interactions calls use the `v1beta` API and must set `store: false`. Create the interaction and return only the interaction ID and auth token to the client.

```python
from google import genai

server_client = genai.Client(http_options={"api_version": "v1beta"})

def create_duplex_session():
    interaction = server_client.interactions.create(
        model="gemini-live-duplex-1",
        store=False,
        system_instruction=(
            "You are a sharp, collaborative brainstorming partner. "
            "Keep replies short, natural, and conversational."
        ),
        tools=[{"type": "google_search"}],
        generation_config={
            "thinking_level": "medium",
            "speech_config": [{"voice": "Fola", "language": "en-US"}],
        },
        api_version="v1beta",
    )
    token = server_client.interactions.auth_tokens.create(
        interaction.id,
        api_version="v1beta",
    )
    return {"interactionId": interaction.id, "authToken": token.auth_token}
```

Thinking levels are `low`, `medium` (default), or `high`. `minimal` is not supported. Default voice is Fola for English; other languages may vary in quality.

## Connect from the browser over WebRTC

WebRTC is the recommended transport. It handles adaptive buffering, acoustic echo cancellation, and continuous silence frames automatically.

```javascript
import { GoogleGenAI, InteractionWebRTCTransport } from "@google/genai";

export async function startDuplexCall(interactionId, authToken, audioElement, enableCamera = false) {
  const mediaStream = await navigator.mediaDevices.getUserMedia({
    audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
    video: enableCamera ? { width: 640, height: 360, frameRate: 1 } : false,
  });

  const clientAi = new GoogleGenAI({ apiKey: authToken, apiVersion: "v1beta" });
  const session = await clientAi.interactions.connect(
    interactionId,
    {
      transport: new InteractionWebRTCTransport({ mediaStream, audioElement }),
      api_version: "v1beta",
    },
    { timeout_ms: 30000 },
  );

  (async () => {
    for await (const event of session.receive()) {
      if (event.event_type === "error") {
        console.error("Session error:", event.error);
      }
      // Handle transcripts, tool calls, etc.
    }
  })();

  return {
    session,
    setMuted: (muted) => session.transport.setAudioEnabled(!muted),
    stop: async () => {
      try { await session.complete(); }
      finally { mediaStream.getTracks().forEach(t => t.stop()); }
    },
  };
}
```

Enable acoustic echo cancellation or use headphones. Without it, model audio can bleed into the microphone and trigger false barge-ins.

![Coder’s workspace with keyboard and screens](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Handle overlapping transcripts

Full-duplex dialogue produces concurrent transcripts. A simple chat bubble list becomes unreadable. Use a rolling captions approach: track streams by `transcript_id` and source, append to the current row for the same speaker unless silence exceeds roughly 900 ms or the row exceeds about 13 words, and keep only the last three rows.

Ignore interim deltas or style them differently. Official examples in the Gemini Live API examples repository show a ready-to-use rolling captions helper.

## Stream video and use tools

Attach a camera or screen track to the WebRTC transport, or send JPEG frames at 1 FPS over the events DataChannel with `input.video.append`. Prefer 640×360 for camera and up to 1280 px longest edge for screen share so small text stays readable. Frames faster than 1 FPS are dropped.

Declare tools (custom functions or Google Search) when creating the interaction. The background reasoning model executes them asynchronously while the voice model continues speaking. Interrupting speech does not cancel an in-flight tool call.

## Practical tips

- Reconnect on `interaction.requires_reconnection`. Stream legs can last up to 60 minutes but often need renewal sooner.
- Ignore unrecognized step events; they can echo client inputs.
- Billing is per minute of session time (higher with video) plus thinking tokens. Silence is billed.
- Free tier allows limited concurrent sessions; paid tiers scale to 10/25/50.
- Test in Google AI Studio first, then move to the Live Interactions API.
- Platforms such as Agora, LiveKit, Pipecat, Stream, Fishjam, and Vercel already integrate Gemini Live models.

## Watch the official demo

Google for Developers published a short video that shows Duplex 1 handling overlapping speech, live critique, and real-time visual guessing.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Live Duplex 1 lets you build voice agents that feel like a collaborative partner instead of a turn-based assistant. Create a session on the backend, connect over WebRTC from the client, stream continuous audio and optional 1 FPS video, and handle concurrent transcripts. Start with the official examples, enable acoustic echo cancellation, and test barge-in and tool calls early.

Try it in Google AI Studio today, then integrate the Live Interactions API for production. Check the model card and API docs for the latest limits and pricing.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex) — Google AI Studio
- [Live Interactions API](https://aistudio.google.com/docs/live-api/live-interactions) — Google AI Studio
- [Gemini Live API examples](https://github.com/google-gemini/gemini-live-api-examples) — GitHub
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers, YouTube
