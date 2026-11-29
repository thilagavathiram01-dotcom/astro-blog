---
title: "How to Generate Interactive Worlds with Genie 4 API"
description: "Step-by-step guide to using Genie 4 on the Gemini API and Google AI Studio to create 720p 24fps worlds with native audio and real-time controls."
pubDate: 2026-11-29T16:00:00
heroImage: "https://images.unsplash.com/photo-1531297484001-80022131f5a1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "gemini"]
noindex: false
---

Google has opened Genie 4 to developers through the Gemini API and Google AI Studio. You can now generate continuous interactive worlds at 720p and 24 frames per second, complete with synchronized native audio, and steer them in real time.

This guide walks through access, a quick start in AI Studio, and the core concepts for building with the API. All details come from Google’s official announcement and documentation.

## What Genie 4 Delivers

Genie 4 is Google DeepMind’s most realistic and interactive world model. It starts from a text prompt, a reference image, or both, then produces a live 16:9 video stream. Native audio includes ambient soundscapes, sound effects, and character dialogue that match the scene.

You navigate with standard keyboard controls and send mid-session text prompts to change weather, lighting, objects, or events on the fly. Gemini reasoning keeps the world consistent. Every output carries an imperceptible SynthID watermark.

The model is available via the Interactions API. It is designed for prototyping interactive experiences, visualizing spatial concepts, or creating training environments for robotics and agents.

![Developer workspace with multiple screens showing code and design tools](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Who Can Access Genie 4

Google AI Studio and the Gemini API support Genie 4 for developers. Access follows the same eligibility as other Gemini API models. You need a Google account with API access and a valid billing setup for paid usage.

In Google AI Studio you can open the interactive canvas and starter apps directly. Pricing details are listed in the Gemini API documentation. The consumer-facing Project Genie experience remains available to eligible Google AI Ultra subscribers, while Pro users can join the waitlist.

If you are exploring the non-developer side first, see our guide on [how to access Google Genie 4 interactive worlds](/blog/access-google-genie-4-interactive-worlds/).

## Step-by-Step: Try Genie 4 in Google AI Studio

1. Open Google AI Studio and sign in with your Google account.
2. Select the Genie 4 model from the model picker or navigate to the live interactive canvas.
3. Enter a text prompt that describes the starting scene. Optionally upload a 16:9 reference image.
4. Start the session. The world generates as a continuous 24 fps stream with audio.
5. Use WASD and arrow keys to move and look around. Type additional prompts while the session runs to alter the environment.
6. End the session when finished. Review the output and note any SynthID watermarking.

The Studio interface is the fastest way to test prompts before writing code.

## Building with the Gemini API

Genie 4 uses the Interactions API. You create a session, connect via WebRTC (for browsers) or WebSocket (for Python or Node.js), then send events.

Core flow:
- Create the interaction with model `genie-4`.
- For browser clients, mint a short-lived ephemeral token so your API key stays on the server.
- Connect the live session.
- Send a `world_setup` event with your text prompt and optional image.
- Stream `user_action` events for keyboard movement and `input` events for mid-session text changes.
- Complete the session to stop generation and billing.

Official starter code is available in the Google AI Studio documentation for both JavaScript and Python. The model outputs a 16:9 video stream at 24 fps with matching 48 kHz stereo audio.

![Close-up of a circuit board representing the technical layer of AI systems](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Write clear, causal prompts. Describe how objects should behave and how the camera should move. Include audio cues if specific sounds matter.

Start simple. A short outdoor scene with one moving element is easier to steer than a complex indoor environment with many characters.

Use reference images when you need a specific look. The image should be 16:9.

Monitor latency. Regional delays above roughly 150 ms can affect frame rate and steering responsiveness.

Test safety filters early. Inputs and outputs pass through Google’s safety systems, and some requests may be blocked.

## Limitations and Safety

Genie 4 is still a frontier research model. Camera latency, complex physical interactions, precise real-time audio, and long-term scene permanence remain active challenges. Sessions are continuous but not infinite.

All generated video and audio include SynthID watermarking. Google screens inputs and outputs for safety. Review the official Genie 4 research overview for known limitations before deploying in production.

## Watch the Official Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/EDp4IoAUsXY"
    title="Introducing the new Project Genie, powered by Genie 4"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Genie 4 on the Gemini API lets developers generate and steer interactive worlds with native audio in real time. Start in Google AI Studio to test prompts, then move to the Interactions API with the official starter patterns. Keep sessions short while you learn the controls and limits.

Check the Gemini API documentation and DeepMind’s Genie 4 page for the latest pricing, model details, and safety notes as the feature rolls out more widely.

## Sources

- [Genie 4 is now available on the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/genie-4-in-gemini-api/) — Google Blog, November 19, 2026
- [Genie 4 is now available](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/) — Google Blog, November 18, 2026
- [Genie 4: A new generation of world simulation](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/) — Google DeepMind
- Official Google DeepMind YouTube: Introducing the new Project Genie, powered by Genie 4
