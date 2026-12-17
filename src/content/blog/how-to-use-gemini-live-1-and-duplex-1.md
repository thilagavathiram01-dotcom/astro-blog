---
title: "How to Use Gemini Live 1 and Duplex 1 Models"
description: "Step-by-step guide to trying Gemini Live 1 and Gemini Live Duplex 1 in Google AI Studio and the Gemini app for real-time voice and video conversations."
pubDate: 2026-12-17T18:00:00
heroImage: "https://images.unsplash.com/photo-1759984782172-84281984ce4d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models advance real-time audio and video conversations. Gemini Live Duplex 1 is the first full-duplex model that sees, listens, and talks at the same time. Gemini Live 1 upgrades production voice agents for global scale.

You can try both in Google AI Studio today. Gemini Live 1 is also rolling out in the Gemini app on mobile. Developers build with them through the Live Interactions API.

This guide shows how to access each model, what they do differently, and practical ways to start using them.

## What Gemini Live 1 and Duplex 1 Do

Gemini Live 1 powers production voice agents. It supports more than 70 languages and over 2,000 voices. It improves multilingual task completion and keeps narration smoother while it handles multi-step tool calls.

Gemini Live Duplex 1 works as a real-time collaborator. It shares the conversational floor. You can pause mid-sentence or say quick acknowledgements without stopping it. It offers brief cues such as "mm-hmm" or "right" while you speak. It can interject to catch a mistake or react during a brainstorm.

Both models understand camera and screen input. Duplex 1 continues watching even while it speaks. This keeps the conversation fluid when you show something on camera or share your screen.

On the Artificial Analysis Speech-to-Speech Index, Duplex 1 ranks first overall and Live 1 ranks third. Duplex 1 also leads Full-Duplex-Bench v1.5 with an 88.4 percent average.

![Person holding a smartphone during a conversation](https://images.unsplash.com/photo-1764664281949-f654efb8cc19?auto=format&fit=crop&w=800&q=80)

## How to Try the Models in Google AI Studio

Open Google AI Studio in your browser. Look for the Live section or search for the model names.

Select Gemini Live Duplex 1 to test full-duplex behavior. Grant camera or screen access if you want visual understanding. Start speaking. Notice how it responds while you continue talking or drop in short cues.

Switch to Gemini Live 1 for production-style voice sessions. Test longer conversations and multi-step tasks. Both models support implicit context caching, which discounts cached input tokens by 95 percent on long sessions.

The Live Interactions API lets you build with them. Use model ID gemini-live-duplex-1 for Duplex and gemini-live-1 for Live 1. Duplex 1 runs on the Live Interactions API. Live 1 also works with the existing Live API. Platforms such as LiveKit, Pipecat, Agora, and Vercel integrate the API for media streaming.

## Using Gemini Live 1 in the Gemini App

Open the Gemini app on Android or iOS. Start a Live conversation. Gemini Live 1 powers the updated experience rolling out now.

The upgrade lets Gemini Live handle tasks asynchronously. You can show something on camera, hand off work that continues after you hang up, and manage several to-dos in one session. It finishes jobs across connected Google apps and sends a notification when ready.

These agentic features in Gemini Live are available free in more than 70 languages and dialects on mobile.

## Key Differences Between the Models

Gemini Live Duplex 1 is optimized mainly for English. It supports more than 2,000 preset voices but does not support voice replication. Use it when natural overlapping dialogue, active listening, and continuous live vision matter most. Examples include brainstorming, live critique, or hands-free visual coaching.

Gemini Live 1 targets production voice agents. It covers more than 70 languages and supports voice replication. It fits telephony workflows, customer service agents, and multilingual task completion. Pricing and concurrency limits differ. Check the official model comparison in Google AI Studio docs for current rates.

Both carry an imperceptible SynthID watermark on audio streams. Safety evaluations cover continuous interactions, including brief listening cues and real-time visual streams.

![Developer workspace with multiple screens showing code](https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

Start with short sessions in AI Studio to learn the flow. For Duplex 1, speak naturally and include pauses or quick acknowledgements. Observe how it chimes in without cutting you off.

When using camera or screen share, keep the view steady. Duplex 1 processes continuous 1 FPS video alongside audio. Clear visual context helps it react accurately while speaking.

For production agents with Live 1, define clear tool-calling paths. The model narrates more smoothly during multi-step actions. Provide verification steps so it can confirm progress.

If you work with other Gemini 4 models for coding or long tasks, see the [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). Those practices pair well with voice workflows.

Monitor session length and caching. The 95 percent discount on cached tokens reduces cost on multi-turn voice agents.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limitations and Safety Notes

Duplex 1 is in beta (v1beta). Concurrency is limited. It is primarily optimized for English. Live 1 is generally available for production use.

Full-duplex with live video requires adapted safety checks. Brief cues must not affirm harmful content. Continuous streams are monitored in real time. Review the model cards for Gemini Live Duplex 1 and Gemini Live 1 for evaluation details.

Availability varies by region and account type. Some features need setup or a subscription. Users must be 18 or older. Supervise sessions and interrupt when needed.

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 make real-time voice and video conversations more natural. Duplex 1 removes rigid turn-taking so you can collaborate out loud while sharing what you see. Live 1 scales production agents across languages with better task follow-through.

Try both models in Google AI Studio today. Experience the updated Gemini Live in the mobile app as it rolls out. Developers can integrate via the Live Interactions API with support from several real-time platforms.

**Sources**

- Google Blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (December 16, 2026)
- Google AI Studio: Live Interactions API documentation and model comparison
- Artificial Analysis Speech-to-Speech Index
- Full-Duplex-Bench v1.5 results referenced in Google’s announcement
