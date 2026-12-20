---
title: "How to Use the New Gemini Agent and Live Duplex"
description: "Step-by-step guide to the free Gemini agent for daily tasks and Gemini Live Duplex 1 full-duplex conversations."
pubDate: 2026-12-20T19:00:00
heroImage: "https://images.unsplash.com/photo-1746286720984-72f386e1872e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google rolled out the new Gemini agent on December 14, 2026. It keeps one continuous conversation that handles quick questions, plans, and background errands. Eligible users in the U.S., Canada, Australia, and South Korea get it free. At the same time, Gemini Live on mobile gained agentic features that finish tasks after you hang up.

This guide shows how to start using both, based on Google’s official announcements. You need a personal Google account and the latest Gemini app or a browser.

## What the New Gemini Agent Does

The agent lives in a new Agent tab. It pulls a morning rundown of priorities, schedule clashes, and inbox updates. Throughout the day it stays quiet unless something needs attention, such as an unpaid invoice or a double-booking.

It works across Gmail, Calendar, Drive, Photos, and the web. You can hand off several tasks at once. Important actions like sending messages or completing purchases require your voice or one-tap confirmation. Background web work runs inside isolated virtual machines.

Calling businesses for quotes or appointments is available in the U.S., Canada, Australia, and New Zealand. Google Pay checkout for monitored deals is U.S. only. Connecting Google Messages for text catch-up is rolling out in beta on Android for Google AI subscribers in the U.S.

Individual focused chats remain available for complex work or coding.

![Person holding a smartphone showing AI apps including Gemini](https://images.unsplash.com/photo-1746286720984-72f386e1872e?auto=format&fit=crop&w=800&q=80)

## How to Set Up and Use the Gemini Agent

1. Update the Gemini app on Android or iOS, or open gemini.google.com on the web, macOS, or Windows.
2. Open the left menu and select the Agent tab. If it does not appear yet, Google is still ramping the rollout.
3. Connect the Google apps you want it to use. Personal Intelligence links Gmail, Calendar, and others you choose.
4. Give it a clear first task in plain language. Example: “Every morning, list my meetings, flag unpaid bills in my inbox, and note any schedule clashes.”
5. Check the Activity view to watch progress, take over the screen, or stop a task.
6. Confirm any send or purchase action when prompted.

Start with read-only requests until you see how it behaves. You can adjust what it monitors by telling it in the same conversation.

The agent expands to more countries in early 2027. Until then, only the listed regions have the Agent tab.

## Using Agentic Features in Gemini Live on Mobile

Gemini Live on Android and iOS now supports handing off tasks that continue after you end the call. This rolls out free in 70+ languages where Gemini Live is available. It is powered by the new Gemini 4 Live model.

Tap the Live icon, share your camera or screen, and speak naturally. You can scan items into a list, inventory a shelf into a Sheet, or compare products while talking. Pause to think, change direction mid-sentence, or list several errands in one breath. Gemini works across connected apps in parallel.

After you hang up or lock the phone, it finishes the job and notifies you when the document, sheet, draft, or research is ready. You still approve sensitive actions.

These Live capabilities are global except in the UK and EEA at launch.

![Hands typing on a smartphone with an AI chatbot interface](https://images.unsplash.com/photo-1762330465857-07e4c81c0dfa?auto=format&fit=crop&w=800&q=80)

## Trying Gemini Live Duplex 1

Gemini Live Duplex 1 is Google’s first full-duplex model. It sees, listens, and talks at the same time. You can interrupt it, drop in a quick “yes,” or share your camera while it keeps speaking and watching.

It is available now in Google AI Studio and via the Live Interactions API (model ID gemini-live-duplex-1). It is optimized mainly for English and supports 2000+ voices. Gemini Live 1, the production-scale model across 70+ languages, powers the mobile Live experience.

To try Duplex 1:

1. Open Google AI Studio and go to the Live section.
2. Select the Duplex 1 experience or model.
3. Allow microphone (and camera or screen if you want vision).
4. Start talking. Test interruption by correcting it mid-answer.
5. Share a camera feed or screen and continue the conversation.

Developers can build with it over WebRTC (recommended) or WebSocket, with async tool calling and Search grounding. Sessions have limits on the free tier.

Watch the official demo from Google for Developers:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Describe the outcome you want rather than every click. Name the apps and the deliverable. Review Activity before approving sends. For developers building voice agents, start with Live 1 for broad language coverage and use Duplex 1 for real-time collaboration experiments.

If you are building Android apps that call Gemini, see our guide on [building Android apps in Google AI Studio](/blog/build-android-apps-google-ai-studio/).

## Conclusion

The new Gemini agent turns daily errands into a continuous conversation that works in the background. Gemini Live now finishes tasks after you hang up. Duplex 1 adds true full-duplex interaction for those who want to try it in AI Studio. All of this is free for eligible users where it has launched.

Start with one clear task in the Agent tab or a short Live session. Check Google’s blog for rollout updates as availability expands.

### Sources

- [Google introduces the new proactive Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)
- [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [The biggest upgrade to Gemini Live yet](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/)
