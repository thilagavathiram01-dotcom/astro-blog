---
title: "How to Use Gemini 4 Live in Google AI Studio"
description: "Step-by-step guide to try Gemini 4 Live voice, proactive video, and 2000+ voices in Google AI Studio for real-time AI conversations."
pubDate: 2026-12-03T22:30:00
heroImage: "https://images.unsplash.com/photo-1632800237110-f9c87acc2222?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google released Gemini 4 Live on December 2, 2026. The model cuts time to first audio by more than 3x compared with Gemini 3.8 Live, reaching 0.39 seconds. It also adds proactive video and access to more than 2,000 preset voices.

You can try it today in Google AI Studio without writing code. This guide shows the exact steps to start a live session, switch voices, enable proactive video, and adjust thinking levels.

## What Gemini 4 Live Does

Gemini 4 Live is a native speech-to-speech model. It keeps the conversation moving while it handles multi-step tasks in the background. Developers can set thinking levels so simple turns stay fast and complex requests get more reasoning.

The same model powers Gemini Live in the Gemini app, Search Live (with visual responses rolling out), and voice mode in Antigravity. For the full consumer experience, see our guide to [Gemini 4 Live Translate in Google Translate](/blog/how-to-use-gemini-4-live-translate-google-translate/).

Proactive video is the standout developer feature. When enabled, the model watches a live camera or screen feed and speaks only when the scene changes. Google reports it leads public benchmarks for knowing when to interrupt.


![Person speaking into a microphone while wearing headphones at a computer](https://images.unsplash.com/photo-1659079631822-9611457b1ac5?auto=format&fit=crop&w=800&q=80)


## Step-by-Step: Start a Live Session in AI Studio

1. Open [aistudio.google.com/live](https://aistudio.google.com/live) in a desktop browser. Sign in with your Google account.
2. Select the Gemini 4 Live model if it is not already active. The page shows available Live models.
3. Choose Talk for voice-only, or turn on the camera / screen share options if you want visual input.
4. Grant microphone (and camera) permission when the browser asks.
5. Speak. The model replies in under half a second in most tests.

You can end the session at any time. Free-tier limits apply; paid API keys unlock higher quotas.

## Choose from More Than 2,000 Voices

Google AI Studio now includes a voice library with more than 2,000 production-ready voices. Open the voice picker in the Live interface and audition options.

Select a voice that matches the tone you want—professional, casual, regional accent, or expressive. The choice applies for the current session. For brand-specific voices, custom voice replication is available on Tier 3 projects through the Gemini Live API, with verbal consent checks.

In the consumer Gemini app the same update adds local accent voices for the US, UK, India, Indonesia, South Korea, and Brazil.

## Enable Proactive Video

Proactive video is an opt-in toggle in Google AI Studio.

1. Start a Live session with camera or screen share active.
2. Locate the proactive video control (it appears once a visual feed is connected).
3. Turn it on. The model stays quiet while you work and speaks when something relevant changes in the frame.

Google tested this with Aira for visual assistance. The model can describe new objects that enter the camera view without being asked. Use it for demos, accessibility prototypes, or screen-monitoring tools.


![Two people recording a podcast with microphones and headphones](https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=800&q=80)


## Adjust Thinking Levels

Gemini 4 Live lets you change thinking depth. Low or minimal thinking keeps replies fastest. High thinking improves multi-step reliability and scores 79.6% on the Tau Voice v2 benchmark (up from 65.1% on the previous Live model).

In AI Studio you can usually set this in the session settings or via the API config. For most exploratory chats, start with the default and raise it only when the model needs to call tools or reason across several steps.

## Tips for Better Results

- Use a quiet environment and a clear microphone. Echo reduction is improved, but external noise still affects accuracy.
- Keep instructions short when you want the model to speak first. Long system prompts can delay the initial response.
- For screen share, tell the model what you are showing and when you want it to comment.
- Check the official model card for safety details. Every audio stream carries a SynthID watermark.
- Pair it with the Gemini Live API if you want to embed the same experience in your own app. The model name is gemini-4-live.

## Watch a Hands-On Demo

This video tests Gemini 4 Live across several real scenarios, including proactive video and the voice library.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 Live makes real-time voice conversations practical for both everyday use and developer prototypes. The 3x speed improvement, large voice library, and proactive video remove the old trade-off between latency and capability.

Open Google AI Studio, start a session, and try the features yourself. Official details are in the [Google announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) and the [Live API documentation](https://ai.google.dev/gemini-api/docs/live-api).

## Sources

- Google Blog: Introducing Gemini 4 Live and Gemini 4 Live Translate (2 December 2026)
- Google AI Studio Live page
- Gemini Live API documentation
- Public hands-on tests published 3 December 2026
