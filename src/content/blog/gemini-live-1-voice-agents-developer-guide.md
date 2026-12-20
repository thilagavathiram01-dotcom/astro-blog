---
title: "Build Voice Agents with Gemini Live 1: Developer Guide"
description: "Step-by-step developer guide to Gemini Live 1 using the Live Interactions API for scalable real-time voice agents with tool calling and WebRTC."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1782274265689-4f10a91d4abb?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer", "google"]
noindex: false
---

Google released Gemini Live 1 on 16 December 2026 as the production engine for real-time voice agents. It supports more than 70 languages and over 2,000 voices. Developers build with it through the Live Interactions API on v1beta, using WebRTC for browsers or WebSocket for backends.

This guide shows how to create a session, mint an ephemeral token, and connect a client. You get smoother narration during multi-step tool calls and higher multilingual task completion than the previous Gemini 4 Live model. Gemini Live 1 reaches 88.0% on Sierra Tau-Bench 3.0 Voice, up from 79.2%.

![Professional podcast studio with microphones and headphones](https://images.unsplash.com/photo-1782274265689-4f10a91d4abb?auto=format&fit=crop&w=800&q=80)

## Why Gemini Live 1 for production agents

Gemini Live 1 handles turn-based dialogue with barge-in. It keeps the conversation moving while it reasons or calls tools. The model avoids filler phrases such as “Let me look that up for you.” Implicit context caching discounts cached input tokens by 95%, which helps long multi-turn sessions.

It runs on both the Live Interactions API and the older BidiGenerateContent WebSocket. For new work, Google recommends Live Interactions with interaction-scoped auth tokens so your long-lived API key never reaches the client. Sessions require `store: false`.

Compare it with the full-duplex model in our [Gemini Live Duplex 1 guide](/blog/gemini-live-duplex-1-guide/). Live 1 targets global scale and multilingual reliability. Duplex 1 targets overlapping speech and continuous camera or screen awareness, primarily in English.

## Prerequisites

You need a paid-tier Gemini API key. Free tier works for testing but production limits differ. Install the Google GenAI SDK at version 3.11.0 or later.

```bash
pip install -U google-genai
# or
npm install @google/genai
```

Pin the API version to v1beta on every client. Newer SDK defaults can target v1 and return 404 on Live endpoints.

## Create the session and mint a token

Your backend creates the interaction and returns only the interaction ID plus a short-lived auth token. The token lasts 30 minutes by default and can be extended up to 20 hours.

Here is the Python pattern from the official Live Interactions quickstart:

```python
from google import genai

server_client = genai.Client(http_options={"api_version": "v1beta"})

def create_live_session() -> dict[str, str]:
  interaction = server_client.interactions.create(
      model="gemini-live-1",
      store=False,
      system_instruction="You are a helpful, concise voice assistant.",
      generation_config={
          "thinking_level": "low",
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

The same flow exists in JavaScript with `@google/genai`. Set `thinking_level` to `minimal` (default), `low`, `medium`, or `high`. Higher levels improve multi-step tool reliability while the model continues speaking.

![Close-up of a studio microphone](https://images.unsplash.com/photo-1650513737281-882e597ee5e5?auto=format&fit=crop&w=800&q=80)

## Connect from the browser over WebRTC

The client uses `InteractionWebRTCTransport`. Audio travels as native RTP tracks. Transcripts, tool calls, and status events travel over an “events” DataChannel.

```javascript
import { GoogleGenAI, InteractionWebRTCTransport } from "@google/genai";

export async function connectLiveWebRtc(interactionId, authToken, audioElement) {
  const mediaStream = await navigator.mediaDevices.getUserMedia({
    audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
  });

  const clientAi = new GoogleGenAI({ apiKey: authToken, apiVersion: "v1beta" });
  const session = await clientAi.interactions.connect(
    interactionId,
    {
      transport: new InteractionWebRTCTransport({ mediaStream, audioElement }),
      api_version: "v1beta",
    },
    { timeout_ms: 30_000 },
  );

  // Handle transcripts and status events
  for await (const event of session.receive()) {
    if (event.event_type === "output.transcript.delta") {
      // append event.text
    } else if (event.event_type === "interaction.status_update") {
      console.log("Status:", event.status);
    }
  }

  return session;
}
```

You can mute the microphone without renegotiating by calling `session.transport.setAudioEnabled(false)`. Discrete text turns are supported on Gemini Live 1 with `session.send(text)`.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Server-to-server WebSocket option

For telephony gateways or backend tool execution, open a WebSocket to `wss://generativelanguage.googleapis.com/v1beta/interactions/live`. Stream 16 kHz 16-bit mono PCM audio as base64. The model replies with 24 kHz PCM. Manual voice activity detection is available on WebSocket for Live 1; WebRTC uses automatic VAD only.

Partner platforms such as LiveKit, Pipecat, Agora, and Vercel already integrate the Gemini Live API, so you can ship faster without building media infrastructure yourself.

![Two people recording a podcast with microphones](https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=800&q=80)

## Tool calling and thinking levels

Declare tools at session creation. Gemini Live 1 supports asynchronous function calls. While the tool runs, the model continues natural narration. Set `thinking_level` to `medium` or `high` when you need stronger multi-step completion across languages.

You can update tools mid-session on API-key connections (not on ephemeral-token connections). Google Search grounding is also available.

## Practical tips

Start with `thinking_level: "low"` for low-latency customer-support flows. Raise it only when task completion drops. Monitor usage with the per-turn `usage_update` events. Cache long system instructions to take advantage of the 95% discount. Test interruption handling early; Live 1 emits `output.interrupted` so your UI can clear partial audio cleanly.

For Android or iOS apps, use the same ephemeral-token flow. The mobile Gemini app already rolls out Live 1 for end users, so production agents can match the consumer experience.

## Conclusion

Gemini Live 1 gives developers a stable, multilingual voice model ready for production agents. The Live Interactions API keeps API keys off the client and supports both WebRTC and WebSocket. Start in Google AI Studio to hear the voice quality, then move the session-creation code to your backend and connect a client. You will have a scalable real-time agent that narrates while it works and completes tasks more reliably than the previous generation.

## Sources

- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 16 December 2026
- [Live Interactions API](https://aistudio.google.com/docs/live-api/live-interactions) — Google AI Studio
- [Gemini Live 1 model](https://aistudio.google.com/docs/models/gemini-live-1) — Google AI Studio
- [Gemini Live API overview](https://aistudio.google.com/docs/live-api) — Google AI Studio
- [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek) — Google for Developers
