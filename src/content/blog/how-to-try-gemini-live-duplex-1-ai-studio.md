---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to accessing Gemini Live Duplex 1 in Google AI Studio for full-duplex real-time voice and video conversations that listen while speaking."
pubDate: 2027-01-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1668605335655-2dc1f8bec86b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Live Duplex 1 on 16 December 2026 as its first full-duplex model. It sees, listens, and speaks at the same time instead of waiting for your turn. You can try it today in Google AI Studio without writing code.

This guide shows exactly how to start a session, test the overlapping conversation, add video or screen share, and understand the current limits. Gemini Live 1 powers the consumer Gemini app; Duplex 1 stays in AI Studio and the API for now.

## What Full-Duplex Means in Practice

Traditional voice models wait for silence before they reply. Gemini Live Duplex 1 processes continuous 200 ms audio frames and optional 1 FPS video while generating its own speech. You can pause mid-sentence, say “yeah,” or interrupt with a new direction and it keeps the flow going.

It also offers active listening cues such as “mm-hmm” or “right” and can jump in if it spots a mistake or wants to push back in a debate. The model is primarily optimized for English and supports more than 2,000 voices. On the Artificial Analysis Speech-to-Speech Index it ranked first at launch while Gemini Live 1 placed third.

![Person working at a laptop with headphones and code on screen](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Start a Session in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com) in a desktop browser (Chrome works best) and sign in with a Google account.
2. Navigate to the Live section or use the direct Duplex link if available. Select the model `gemini-live-duplex-1`.
3. Allow microphone access when the browser prompts you. Headphones reduce echo and make barge-in cleaner.
4. Start the session and say a simple test phrase such as “What is the capital of France?” Confirm you hear a reply with low latency.
5. Ask for a longer explanation, for example “Explain how photosynthesis works in detail.” While it is speaking, interrupt with “Skip the chemistry and give me the simple version for a ten-year-old.” The model should adjust without resetting the conversation.

Sessions run on the Live Interactions API (v1beta). Free tier allows one concurrent session and roughly five requests per day. Paid tiers raise concurrent limits to 10–50 depending on tier.

## Add Video or Screen Share

After the audio session feels stable, turn on the camera or share your screen. The model continues watching at about one frame per second even while it speaks. Point the camera at a whiteboard sketch, a product package, or an open document and ask it to comment in real time.

Google’s own demo shows the model reacting to a fast debate, spotting jargon, and commenting on outfits while people talk over each other. You can recreate a lighter version: hold up two objects and ask which one is better for a specific use case while you keep talking.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Pricing and Practical Limits

Audio session time on the paid tier is $0.09 per minute (billed per second); adding 1 FPS video raises it to about $0.105 per minute. Free tier usage is capped. Do not leave the model running as an always-on listener; Google explicitly warns against that because it continuously captures nearby speech and video.

Other current limits include:
- No persistent memory across sessions (`store: false` is required).
- Idle sessions close after 60 seconds without a connected client.
- No voice cloning or translation mode.
- English is the primary language; Gemini Live 1 covers 70+ languages for production agents.

For developers building apps, the recommended transport is WebRTC with the Live Interactions API. A background reasoning model can run tool calls or Google Search without creating dead air.

![Developer at desk with dual screens and headphones](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Tips for Better Sessions

- Use a quiet room and a decent microphone. Background noise makes barge-in less reliable.
- Start with audio only, then add video once you are comfortable with the timing.
- Give clear mid-sentence directions (“Wait, change that to…”) rather than waiting for a full stop.
- Test system instructions if the UI offers them—define a role such as “debate partner who challenges weak claims” to see how proactive it becomes.
- Watch the free-tier request count so you do not hit the daily limit mid-experiment.

If you already use Gemini Live on Android or iOS, note that the consumer app currently runs on Gemini Live 1, not Duplex 1. The full-duplex experience stays in AI Studio for the moment. For related hands-free Gemini features on mobile, see our guide to [agentic Gemini Live on Android](/blog/agentic-gemini-live-android-hands-free-guide/).

## Conclusion

Gemini Live Duplex 1 turns a one-way voice assistant into a real-time collaborator. You can try the difference in Google AI Studio in under five minutes: open the Live section, pick the Duplex model, allow the microphone, and start interrupting. The experience is still in beta with clear usage caps, but the overlapping speech and continuous vision already feel closer to an actual conversation than earlier turn-based models.

## Sources

- Google Blog: [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- Google AI Studio docs: [Full-duplex audio and video with Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex)
- Official demo video: [Introducing Gemini Live Duplex 1](https://www.youtube.com/watch?v=fUG4HaMqnek)
