---
title: "How to Use Proactive Video in Gemini 4 Live"
description: "Step-by-step guide to enable proactive video in Gemini 4 Live with Google AI Studio for real-time camera and screen assistance."
pubDate: 2026-12-03T10:00:00
heroImage: "https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini 4 Live on December 2, 2026. The model cuts time to first audio by more than 3x compared with Gemini 3.8 Live, down to about 0.39 seconds. It also adds proactive video. This lets the model watch a live camera or screen feed and speak up when something relevant changes, without waiting for a new prompt.<grok type="render_inline_citation" citation_id="0" />

Developers can try the feature today in Google AI Studio. The same capabilities are available through the Gemini Live API in preview. This guide shows the practical steps to turn on proactive video, choose a voice, and test real-time visual responses.

![Person working at a laptop with code on the screen](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## What proactive video does

Proactive video analyzes a continuous video stream from your camera or shared screen. The model stays quiet while you work. It speaks only when the scene changes in a way that matches your instructions or when it can offer useful help. Google notes that this matches high scores on public benchmarks such as OmniInteract and ProactiveVideoQA for knowing when to speak without unnecessary interruptions.<grok type="render_inline_citation" citation_id="150" />

Examples include describing new objects that enter the frame for accessibility tools, spotting a dropped item, or guiding you through a visual task while you keep your hands free. Aira is already testing a prototype that describes surroundings for people who are blind or have low vision.

## Open Google AI Studio Live

1. Go to [aistudio.google.com/live](https://aistudio.google.com/live) and sign in with a Google account.
2. Select the Gemini 4 Live model if it is not already active.
3. Allow microphone and camera permissions when the browser asks. Use a quiet room and a stable internet connection for the best results.

The interface shows a live session area, voice selector, and settings for thinking level and proactive video.

## Enable proactive video and pick a voice

In the session settings, toggle proactive video on. This switches the model into a mode that monitors the video feed continuously.

Next, open the voice library. Gemini 4 Live offers more than 2,000 preset voices in AI Studio. Browse or search for one that fits your use case. Local accent options are also available in the Gemini app, but the full library is in AI Studio for developers. Select a voice and confirm it before starting the stream.

You can adjust the thinking level from minimal (fastest responses) to high (better multi-step reasoning). High thinking improves reliability on complex tasks while the model still acknowledges you quickly and continues speaking updates.<grok type="render_inline_citation" citation_id="20" />

## Test a live camera session

Start the session and point your camera at a simple scene. For example, hold up objects one by one or change what is on your desk. The model should stay silent until something new appears, then describe it or offer help according to any system instructions you set.

Try these checks:
- Move an object into the frame and wait for a response.
- Ask a question while the camera stays on to confirm it can mix speech and vision.
- Share your screen instead of the camera and open a document or webpage. The model can comment when relevant content changes.

Keep sessions short at first while you learn the latency and interruption style. Proactive video is still rolling out, so behavior can vary by region and account tier.

![Hands holding a smartphone](https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=80)

## Build with the Live API

For production apps, use the Gemini Live API with the model name `gemini-4-live`. Set `response_modalities` to include AUDIO. Enable proactive video through the session configuration or the equivalent toggle available in the API preview.

Send audio as raw 16-bit PCM at 16 kHz. Video frames go as image blobs. Track `interaction_status` so your app knows when the model is thinking versus speaking. Function calling works in non-blocking mode when you raise the thinking level.

A minimal Python connection looks like this (replace with your API key):

```python
import asyncio
from google import genai

client = genai.Client(api_key="YOUR_API_KEY", http_options={"api_version": "v1beta"})
model = "gemini-4-live"
config = {"response_modalities": ["AUDIO"]}

async def main():
    async with client.aio.live.connect(model=model, config=config) as session:
        print("Session started")

asyncio.run(main())
```

Official docs on the Live API and capabilities page cover full streaming setup, voice selection, and tool use. Check the current rate limits before you scale.<grok type="render_inline_citation" citation_id="23" />

If you are already building Android apps with Gemini, you can combine this with Firebase AI Logic. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Tips for better results

- Give clear system instructions about when to speak. For example: “Describe new objects that enter the frame. Stay quiet otherwise.”
- Use a well-lit scene so the model can see details.
- Test both camera and screen share. Screen share works well for coding or document review sessions.
- Monitor latency. The 0.39-second first-audio target is for the default fast mode. Higher thinking levels add some delay but improve accuracy on multi-step work.
- Review privacy settings. Video streams stay within the session. Delete history if your account supports it.

Custom voice replication is available for Tier 3 projects if you need a specific brand voice. It requires verbal consent verification.

## Availability and next steps

Gemini 4 Live is available now in Google AI Studio, the Gemini app, and Antigravity. It is rolling out in Search. Gemini 4 Live Translate (a separate model for live speech translation across 70+ languages) is rolling out in Google Translate and Google Meet. Both are coming to intelligent eyewear and Gemini for business.

Start with a short session in AI Studio to judge quality for your use case. Once it fits, move the same configuration to the Live API. For longer agent workflows, pair it with the thinking level controls and non-blocking function calls.

Watch a recent hands-on test of the model and proactive video features:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google blog: Introducing Gemini 4 Live and Gemini 4 Live Translate (December 2, 2026)
- Google AI Studio Live API documentation
- Gemini Live API get-started guide

Proactive video turns a fast voice model into a quiet assistant that notices changes around you. Try it in AI Studio today and adapt the session settings to the tasks you need.