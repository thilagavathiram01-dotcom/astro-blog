---
title: "How to Build Interactive Worlds with Genie 4 API"
description: "Step-by-step guide to generating and controlling real-time interactive worlds with Genie 4 on the Gemini API and Google AI Studio. Paid-tier setup included."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "developer"]
noindex: false
---

Google released Genie 4 for developers on the Gemini API on November 19, 2026. You can now generate continuous 720p worlds at 24 frames per second with synchronized native audio, then navigate and change them in real time.

This guide shows how to access Genie 4 in Google AI Studio and through the Interactions API. It covers the basic lifecycle, prompt patterns, and practical limits so you can prototype interactive experiences without surprises.

![Person coding on laptop at night overlooking city lights](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## What Genie 4 Delivers

Genie 4 is a world model, not a chat model. You seed a scene with a text prompt, an optional 16:9 reference image, or both. The model streams live video and stereo audio. You move with WASD and arrow keys, and you steer events with short text inputs.

Google notes that Gemini reasoning keeps the world state consistent. Every output carries an imperceptible SynthID watermark. The model works well for short prototyping of interactive experiences, design visualization, or agent and robotics training scenarios.

Sessions run on the paid Gemini API tier only. There is no free tier for Genie 4. Maximum session length is 120 seconds. Visual coherence is strongest in the first 45 to 90 seconds.

## Try Genie 4 in Google AI Studio First

Start in the browser before writing code. Google AI Studio provides a live playground at aistudio.google.com/live?model=genie-4.

1. Sign in with a Google account that has billing enabled on a Gemini API project.
2. Open the Genie 4 live canvas.
3. Choose a starter world or write your own world_setup prompt.
4. Click to focus the video area, then use WASD to move and arrow keys to look around.
5. Type short text events such as "Heavy rain starts falling" to change the scene.

The playground lets you test prompts and custom key bindings quickly. Once a world behaves the way you want, move the same prompts into code.

## Set Up the Gemini API Lifecycle

Genie 4 uses the Interactions API on the v1beta endpoint. The model ID is models/genie-4 or genie-4. The recommended flow has four steps.

Create the interaction on your server with interactions.create. For browser clients, mint a single-session ephemeral token with interactions.authTokens.create so the long-lived API key never leaves the backend.

Connect a live session with interactions.connect. Use WebRTC for browser apps or WebSocket for Python, Node.js, or browsers.

Send exactly one world_setup event, then send user_action movement events or short input text events.

Call session.complete() when finished. This stops server-side generation and billing.

Install the latest google-genai Python SDK or @google/genai JavaScript SDK. The Colab notebook and official docs include working examples.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Write Effective World Prompts

Google recommends first-person, grounded language. Start by stating what you are standing on or holding and what you face.

Example world_setup:

I am standing on a narrow wooden pier at dawn, holding a lantern, looking toward a small lighthouse at the far end. Mist on the water, gulls on the posts, wet planks. I hear waves slapping the posts and my boots on the wood.
Rule: when I reach the lighthouse door, the lamp at the top switches on and sweeps across the water.

Keep mid-session text short. Changes take one to two seconds to appear. Avoid long instructions that fracture spatial continuity.

You can also seed from a 16:9 reference image. The model maintains causal rules you embed in the prompt, such as object interactions that alter the scene.

## Pricing and Session Limits

Official pricing lists input at $1.50 per million tokens for text or reference images, text output at $9.00 per million tokens, and video output (including audio) at $17.50 per million tokens. Google converts the video rate to approximately $0.10 per second of streamed world.

A 60-second session costs about $6 in video output. The hard cap of 120 seconds reaches about $12. Always call complete() so billing stops.

Concurrent session limits depend on your API tier. Tier 1 allows two concurrent sessions. Plan for short, focused experiences rather than continuous long worlds.

## Practical Tips for Prototyping

Test prompts in AI Studio before integrating them into an application. This saves tokens and time.

Keep sessions under 60 to 90 seconds for best stability. Looking away for long periods can rearrange objects because the model does not maintain a persistent 3D scene.

Pair Genie 4 with other Gemini models for surrounding logic. For example, use Gemini 4 Neon for complex reasoning or planning that feeds into a Genie world. See our guide on [using Gemini 4 Neon for coding and analysis](/blog/how-to-use-gemini-4-neon-coding-analysis/).

Monitor costs closely during development. A public demo that runs many short sessions can add up quickly.

Every output includes SynthID. Do not attempt to remove it.

## Watch a Genie 4 Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/sFfPkUJd_Jk"
    title="Genie 4: A new generation of world simulation"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Genie 4 on the Gemini API gives developers a practical way to generate and steer short interactive worlds with native audio and real-time controls. Start in Google AI Studio to refine prompts, then implement the four-step Interactions API lifecycle. Respect the 120-second cap and always complete sessions to control costs.

The model opens new options for prototyping spatial experiences, training scenarios, and interactive storytelling. Experiment with grounded first-person prompts and short steering events to get the most consistent results.

## Sources

- Google blog: Genie 4 now available through the Gemini API (November 19, 2026)
- Google AI Studio Genie 4 documentation and pricing page
- Google DeepMind Genie 4 materials
