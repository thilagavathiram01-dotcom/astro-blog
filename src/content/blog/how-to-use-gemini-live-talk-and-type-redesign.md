---
title: "How to Use the Gemini Live Talk and Type Redesign"
description: "Step-by-step guide to the Gemini Live redesign that lets you type prompts while a voice session stays active on Android and iOS."
pubDate: 2026-12-13T21:00:00
heroImage: "https://images.unsplash.com/photo-1516321497487-e288fb19713f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "android"]
noindex: false
---

Google rolled out a redesign of Gemini Live in the Gemini app that lets you type prompts while a voice session stays open. You no longer need to end Live to enter an address, model number, or exact spelling.

The update builds on the Gemini 4 Live model released on December 2, 2026. That model cuts time to first audio to 0.39 seconds—more than three times faster than Gemini 3.8 Live. It is already available in the Gemini app and is rolling out in Search Live.

![Person holding a smartphone in a modern workspace](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## What the redesign changes

The new interface appears when you start Live from the Gemini app homepage on Android or iOS. It uses a pill-shaped bar that matches the regular prompt box. The bar includes a plus menu for attachments, a camera share button, a microphone mute button, and a close button.

Tap “Ask Gemini” in the center. The bar expands into a rectangular text field. The Live sound wave stays visible in the background so you know the session remains active. You can type a prompt and send it. Live continues listening for voice commands.

You can also interrupt by voice while Gemini reads the answer to a typed prompt. This matches the interruption behavior of the previous voice-only Live experience.

On Android, launching Live from the overlay (the floating interface over other apps) still shows the older design with a floating pill and two buttons on each side. Start from the app homepage to see the new layout.

## How to start a talk-and-type session

1. Open the Gemini app on your Android phone or iPhone.
2. Make sure you are on the homepage with the main prompt box visible.
3. Tap Live (or swipe left on some versions) to begin the voice session.
4. Speak normally if you want to start with voice.
5. Tap the “Ask Gemini” field in the center of the control bar when you need to type.
6. Enter your text and send it. The session stays open.
7. Return to speaking at any time. You can interrupt a spoken response with a new voice question.

Update the Gemini app through the Play Store or App Store if the new controls do not appear. Rollout is gradual but was reported as wide on December 12–13, 2026.

## Why the mixed input helps

Voice works well for open questions and hands-free use. Typing is faster for precise details that are hard to say clearly: street addresses, product SKUs, email addresses, or technical terms. Previously, switching required ending Live and starting a text chat. Context could be lost.

With the redesign, one continuous session keeps the conversation history intact. You can start with a voice question about dinner options, then type a specific restaurant name and location, then ask a follow-up by voice while Gemini is still speaking.

The underlying Gemini 4 Live model also improves reliability on multi-step tasks. Developers can adjust thinking levels. At high thinking it scores 79.6% on Tau Voice v2, up from 65.1% on the previous model. For everyday users in the app, the main gains are lower latency and the new voices with local accents for the U.S., U.K., India, Indonesia, South Korea, and Brazil.

![Close-up of a smartphone screen with app interface](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Related features from Gemini 4 Live

Search Live now shows glanceable visual responses alongside the spoken answer. Ask about a recipe or product comparison and key details appear on screen while the voice conversation continues. This is rolling out globally.

Proactive video is available to developers in Google AI Studio and the Live API. The model can watch a camera or screen feed and speak up when something changes, without waiting for a new prompt. Custom voice replication is also available for eligible Tier 3 projects.

Gemini 4 Live Translate, released at the same time, cuts initial translation latency nearly in half across more than 70 languages. It is rolling out in the Google Translate app and Google Meet for eligible users.

For developers building voice agents, the same model is available via the Gemini Live API and in Antigravity. Over 2,000 preset voices are available in AI Studio.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

- Start Live from the app homepage so you get the new control bar.
- Use typing for names, numbers, and addresses. Use voice for follow-up questions and open discussion.
- Mute the microphone when you type in a noisy place if background audio interferes.
- Share the camera from the new bar when you want Gemini to see what you are looking at during the same session.
- Check voice settings in the Gemini app to try the new local-accent voices.
- Confirm the Gemini app is updated. Older versions may still show the previous Live layout.

If you work with long audio files, the separate Gemini Transcribe 1 model offers batch transcription with timestamps and speaker labels. See our guide on [using Gemini Transcribe 1 for accurate transcripts](/blog/how-to-use-gemini-transcribe-1-for-accurate-transcripts/).

## Conclusion

The Gemini Live redesign removes the forced switch between voice and text. You keep one session, type precise details when needed, and interrupt by voice at any point. Combined with the faster Gemini 4 Live model, conversations feel more continuous and practical for everyday tasks.

Open the Gemini app, start Live from the homepage, and try typing a short prompt while the session stays active. Official details on the model are on the Google blog announcement from December 2, 2026.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) (Google Blog, December 2, 2026)
- [Search Live adds visual responses to voice conversations](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/) (Google Blog, December 10, 2026)
- 9to5Google reporting on the Live redesign rollout (December 12, 2026)
- Gemini app behavior observed across Android and iOS reports
