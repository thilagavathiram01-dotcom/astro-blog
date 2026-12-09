---
title: "Try Decision Lab in Google AI Edge Gallery"
description: "Explore on-device structured decisions with Photo Check and AI Dino Run in Google AI Edge Gallery using Gemini Nano."
pubDate: 2026-12-09T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "how-to", "gemini"]
noindex: false
---

Google released Decision Lab inside the AI Edge Gallery app on December 8, 2026. It lets developers test calibrated on-device Boolean, Choice, and Score decisions without writing any code. The demos run locally on supported Android devices that have Gemini Nano 4 via AICore.

This guide walks through installing the app, opening Decision Lab, and running the two main showcases: Photo Check and AI Dino Run. You will see how single-pass scoring behaves on real hardware before integrating the ML Kit GenAI Decisions API into your own project.

## Why start with Decision Lab

Full language model generation is slow and battery-heavy when your app only needs a yes/no check or a category. Decision Lab demonstrates the alternative: the model scores a fixed set of options in one forward pass. Google reports 3.8x to 5.5x faster results and about 50 percent lower energy use compared with decoding an equivalent text response.

The experience stays entirely on-device. Photos and game state never leave the phone. This makes it useful for testing privacy-sensitive flows such as passport-style portraits or receipt validation before you ship the same logic in production.

![Person holding a smartphone in a modern office](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Install Google AI Edge Gallery

Download the latest version from Google Play on an Android 12 or higher device that supports Gemini Nano 4. Supported phones include recent Pixel models and other flagships with AICore. If Play Store access is restricted, grab the APK from the GitHub releases page for the google-ai-edge/gallery repository.

Open the app and grant camera permission when prompted. Decision Lab appears as a new tile on the home screen. Tap it and select the model labeled Gemma 4 E2B (Gemini Nano via AICore). The app downloads any required components on first use.

## Run Photo Check for live camera compliance

Photo Check evaluates a multi-rule checklist on the front camera in real time. The demo scores six portrait rules: head framing, eyes open, frontal pose, no glasses, uncovered face, and proper distance. When every rule passes and the frame is stable, the app auto-captures the photo.

Point the front camera at yourself or a test subject. Watch the on-screen checklist update as the model scores each rule. Move closer or farther, tilt your head, or put on glasses to see the scores drop. The sharpness and motion guards prevent capture during blur or blinks.

You can also load sample images or define custom plain-English rules that stay on the device. This is the same multi-question camera mode available through the ML Kit Decisions API.

![Smartphone camera interface showing live preview](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Play AI Dino Run for real-time game control

AI Dino Run is a 60 FPS runner where the on-device model steers the character. It scores four actions—Jump, Duck, Sprint, and Wait—in a single pass against the current game state or a live visual frame. The evaluation stays off the UI thread so the game stays smooth.

Start the demo and watch the action probabilities update live. Drop obstacles such as cacti or low drones onto the track to challenge the AI. Switch to Side-by-Side mode to race against the model yourself. Toggle between text-state scoring and vision-frame scoring to compare the two inputs.

The inspectable JSON schema and probability bars show exactly how the model ranks each action. This is the same pattern you would use for live UI control loops or interactive agents that need sub-second decisions.

## What the demos prove

Both experiences confirm that single-pass scoring finishes in under several hundred milliseconds on warm devices. The calibrated probabilities and confidence scores let you decide whether to act immediately or ask for a better frame. Because the model never generates free-form text, there is no per-token cost and no risk of hallucinated output formats.

The Gallery also exposes the underlying reference code. The open-source implementation in the google-ai-edge/gallery repository shows how the demos call the ML Kit Decisions API and how the MediaPipe Decision Maker path works for other platforms.

## Next steps for developers

After you verify the behavior on a real device, move to production integration. Add the genai-decision dependency, obtain a DecisionMaking client, and issue BooleanQuestion, ChoiceQuestion, or ScoreQuestion items. The same Photo Check checklist and game-action ranking patterns translate directly into app code.

See our full integration guide at [Add Fast On-Device Decisions with ML Kit GenAI Decisions API](/blog/add-on-device-decisions-ml-kit-genai/) for dependency setup, multi-question requests, and error handling. For cross-platform work, explore the MediaPipe Decision Maker task and the browser playground.

Warm the client early, close it when the screen is destroyed, and fall back to the cloud Gemini Decisions API when confidence is low or the device does not support Gemini Nano 4.

## Conclusion

Decision Lab in Google AI Edge Gallery is the fastest way to experience calibrated on-device structured decisions. Install the app, open the new tile, and run Photo Check plus AI Dino Run on a supported phone. The demos confirm the speed, privacy, and reliability of single-pass scoring before you write any production code.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XkwQwBZ_Q8w"
    title="Gemma Playground: AI Edge Gallery"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)
- [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api)
- [Google AI Edge Gallery on Google Play](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery)
- [Google AI Edge Gallery GitHub repository](https://github.com/google-ai-edge/gallery)
