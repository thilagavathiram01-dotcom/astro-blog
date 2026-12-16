---
title: "OpenAI Skydive: Control Your Mac by Voice with ChatGPT"
description: "OpenAI Skydive lets ChatGPT control your Mac in real time via voice or text. Learn how it works, who can access it, and setup steps."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1677691824654-080253698493?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "productivity"]
noindex: false
---

OpenAI launched Skydive on 14 December 2026. It is a new interface in the ChatGPT desktop app for macOS that lets you control your computer by speaking or typing. The system watches a live video feed of your screen, clicks, types, and switches apps while you watch and guide it.<grok type="render_inline_citation" citation_id="285" />

Earlier computer-use tools took a screenshot, waited for the model to decide, acted, then took another screenshot. Skydive streams a continuous live video of the entire desktop and processes your voice as audio tokens. This lets it start the first step of a task while you are still describing the rest.<grok type="render_inline_citation" citation_id="288" />

## How Skydive Works Differently

Skydive runs on GPT-6.1 Terra. OpenAI rebuilt the computer-use loop for speed. The model receives a continuous video feed instead of discrete screenshots, so it sees the screen even while its own actions are happening.<grok type="render_inline_citation" citation_id="278" />

OpenAI measured response time from the moment new information appears on screen to the moment of a click. On the Default tier this is 17 times faster than the previous ChatGPT computer-use feature using the same model. On the Fastest tier it is 26 times faster. In Fastest mode the system can perform more than 300 clicks per minute.<grok type="render_inline_citation" citation_id="279" />

On the OSWorld 2.1 benchmark of real desktop tasks, average completion time dropped from about 11 minutes to about 2 minutes, with similar accuracy. OpenAI says the images, video, and audio from Skydive are never stored or retained.<grok type="render_inline_citation" citation_id="281" />

![MacBook open on a wooden desk showing a dark screen](https://images.unsplash.com/photo-1677691824654-080253698493?auto=format&fit=crop&w=800&q=80)

## Who Can Use Skydive Right Now

Skydive is available in the ChatGPT desktop app for macOS. It is rolling out to all Business Premium users worldwide and to Pro subscribers outside the European Economic Area, the United Kingdom, and Switzerland. Windows support is planned.<grok type="render_inline_citation" citation_id="285" />

There is no separate charge. Skydive draws from the same weekly usage allowances as ChatGPT and Codex. OpenAI estimates the full weekly allowance covers roughly 5 hours on the $100 Pro plan, 10 hours on the $200 plan, and 25 hours on the $500 plan at Default speed. Fastest mode consumes the allowance more quickly (about 2.7 hours on the highest tier). Background listening counts toward the limit.<grok type="render_inline_citation" citation_id="276" />

## How to Start a Skydive Session

1. Update the ChatGPT desktop app for macOS to the latest version.
2. Click the new Skydive icon in the bottom-left corner, next to your profile.
3. Speak or type your request. You can switch between voice and text at any time. The system often begins the first action while you are still talking.
4. Watch the on-screen actions. You keep control of your own cursor. Double-tap Escape or select Stop to end the session at any moment.<grok type="render_inline_citation" citation_id="285" />

Skydive can also draw overlays, circle buttons, or write text directly on the screen to explain steps or highlight UI elements.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PTuBIC_1tmc"
    title="Meet Skydive in ChatGPT"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Daily Use

- Give clear, sequential instructions. You can interrupt and correct mid-task.
- Use Default speed for most work; reserve Fastest for short, high-click tasks so you do not burn the weekly allowance.
- Test on non-sensitive apps first. Confirm the app has the necessary macOS permissions for screen recording and microphone access.
- Pair it with other tools. For example, you can ask Skydive to open a browser, then compare results with on-device agents such as those covered in our [Gemini computer-use guide for Mac](/blog/gemini-computer-use-mac-guide/).

## Limitations to Keep in Mind

Skydive is currently Mac-only. It does not support every gesture (pinch-to-zoom is one noted gap). Accuracy on complex tasks matches the previous computer-use feature rather than exceeding it. Because it consumes shared usage quotas, heavy daily use may require a higher-tier plan or additional credits. OpenAI may retain a text transcript and action log if a safety check flags a session.<grok type="render_inline_citation" citation_id="281" />

![Close-up of a MacBook keyboard and trackpad on a clean white desk](https://images.unsplash.com/photo-1740924874302-0126c4119b5c?auto=format&fit=crop&w=800&q=80)

## What Comes Next

OpenAI has stated it is working to expand Skydive to Pro users in the currently excluded regions and to Windows. The same live-video approach that reduced latency here may appear in other agent products.

Skydive does not invent new model capabilities. It removes the wait between seeing the screen and acting on it. For eligible Mac users the practical difference is that spoken instructions turn into on-screen actions while the sentence is still being spoken.

## Sources

- OpenAI announcement and product details via official X post and referenced coverage (14–15 December 2026).
- Reuters, CNBC, The Register, Mashable, VentureBeat, and TechCrunch reporting on availability, speed benchmarks, and usage limits (14–16 December 2026).
- Official OpenAI YouTube video “Meet Skydive in ChatGPT” (PTuBIC_1tmc).
