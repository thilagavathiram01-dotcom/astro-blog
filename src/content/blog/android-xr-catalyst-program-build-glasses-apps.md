---
title: "Android XR Catalyst Program: Build for Glasses"
description: "Discover the Android XR Developer Catalyst Program, featured cohort apps for glasses, and how to start building immersive experiences today."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1758521540703-34409d1f4e04?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials"]
noindex: false
---

Google Play now lists more than 200 differentiated Made for XR apps. The Android XR Developer Catalyst Program helped several of those apps move from early concepts to shipping experiences on wired XR glasses and intelligent eyewear.

The program launched earlier in 2026 to give developers hardware, technical support, and grant opportunities. On 17 December 2026 the Android Developers Blog highlighted teams from the latest cohort. Those examples show what is possible right now with the Jetpack XR SDK, Unity, Unreal Engine, and Godot.

## What the Android XR Developer Catalyst Program offers

The Catalyst Program targets developers who plan to publish Android XR apps within 6–12 months. It supplies development kits for wired XR glasses such as XREAL’s Project Aura and for intelligent eyewear (audio and display glasses). Participants also receive specialized technical resources and support forums aimed at preparing apps for Google Play. Grant requests are available; selected projects can receive non-recoupable funding to speed development.

Applications opened on 19 May 2026 and closed on 30 June 2026. The first cohort is limited. Developers who missed the window can still build with the public SDKs and emulators. Many of the featured apps demonstrate patterns that work without early hardware access.

![Person wearing a VR headset in a home setting](https://images.unsplash.com/photo-1758521540703-34409d1f4e04?auto=format&fit=crop&w=800&q=80)

## Featured apps from the Catalyst cohort

Acrylic Code Inc. created Ling Lang, a language-learning app for wired XR glasses. A Gemini-powered teacher builds a custom plan from an initial assessment across more than 80 languages and surfaces vocabulary from objects in the user’s view. The team highlighted stable inside-out tracking and true 3D depth that keep object-based prompts steady while learners look around.

Ryan Nolan Audio built Fields, a spatial listening experience for intelligent eyewear. Ambient audio and living soundscapes become part of everyday surroundings. The developer noted that the interface can become almost invisible so sound takes center stage.

Prompt Driven Inc. developed Prompt Driven Studio. Creators shape 3D scenes with voice and hand gestures on wired XR glasses, then walk through the space to record camera paths for agentic video workflows. The combination of voice, gestures, and a reviewable draft connects idea to final take.

DeepSight Réalité Augmentée built DeepSight for frontline manufacturing workers. Visual and voice-guided instructions, troubleshooting, and knowledge capture run on wired XR glasses. The team pointed to display quality, performance, and OpenXR support that simplified bringing existing XR workflows onto Android XR.

Reflexion | Flo2Plus created Breathe, a 20-day breathwork program for display glasses. Lumi pacing arcs and onboard sensors adapt the experience to real-time breathing. Using the Jetpack Projected library from the Jetpack XR SDK, the team shipped the full program in about five weeks by keeping heavy rendering on the phone and light UI on the glasses.

The cohort also includes games such as Landing Party and Crystal Frenzy Worlds Awakened, productivity tools, education apps like RouteWalkAR and Virtual Asukakyo XR, and health experiences. These span gaming, education, productivity, and enterprise use cases.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/X5UrQPrhJVk"
    title="What is the Android XR Developer Catalyst Program"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## How to start building for Android XR today

You do not need Catalyst hardware to begin. Install the latest Android Studio and the Android XR SDK. Use the emulator for XR headsets, wired XR glasses, or intelligent eyewear to test layouts and interactions.

For Kotlin and Compose apps, add the Jetpack XR SDK. Spatial panels, orbiters, 3D models, and environments let you differentiate an existing adaptive app. Jetpack Compose Glimmer helps create high-contrast, glanceable UIs for optical see-through displays.

Unity, Unreal Engine, and Godot now have official Android XR support. The Android XR Engine Hub shortens iteration by bringing real-time testing into the engine viewport. OpenXR provides a common API surface for cross-platform work.

If you already have a mobile app, many compatible apps run as 2D panels on XR devices without changes. Add spatial components only where they improve the experience. For intelligent eyewear, focus on audio-first, glanceable interactions that work while users move through the real world.

See our related guide on [building apps for XREAL Aura with the Android XR SDK](/blog/how-to-build-apps-for-xreal-aura-android-xr-sdk/).

![Modern VR headset on a colorful background](https://images.unsplash.com/photo-1696429175928-793a1cdef1d3?auto=format&fit=crop&w=800&q=80)

## Declare XR features for the Made for XR badge

Apps that use dedicated XR capabilities for headsets or wired XR glasses receive the Made for XR badge on Google Play. The badge appears on the homepage, in curated collections, and in search results. Inside the spatial Play Store, users see spatial previews and screenshots.

To qualify, declare the correct XR target features in AndroidManifest.xml. Google Play detects the declaration and applies the badge automatically. Follow the app quality guidelines for Android XR so the experience meets expectations on each form factor.

Test with the emulator first, then on available hardware. Profile performance early—wired glasses and headsets have different thermal and battery constraints than phones. Keep heavy computation on the companion phone when possible, as the Breathe team did with Jetpack Projected.

## Tips from the cohort examples

- Leverage stable tracking and depth for object-anchored content, as Ling Lang does with vocabulary overlays.
- Design for invisible interfaces on audio glasses so sound can lead the experience.
- Combine voice and hand gestures for creation tools; physical movement through space can capture camera paths naturally.
- Use OpenXR when porting existing XR workflows to reduce platform-specific rework.
- Split rendering load between phone and glasses for lighter display-glasses apps.

Start with samples from the Android XR codelabs and the official samples repository. Experiment in the emulator before requesting hardware or waiting for the next cohort.

## Conclusion

The Android XR Developer Catalyst Program has already produced language-learning, spatial-audio, creative, manufacturing, and wellness apps that run on wired XR glasses and intelligent eyewear. Google Play’s Made for XR badge helps users discover these experiences. Whether you joined the first cohort or are starting now, the Jetpack XR SDK, Unity, Unreal, and Godot support give you a clear path to publish differentiated spatial apps.

## Sources

- [Meet the developers shaping the next wave of Android XR apps](https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026) — Android Developers Blog, 17 December 2026
- [Build for the future with the Android XR Developer Catalyst Program — Apply now!](https://developer.android.com/blog/posts/build-for-the-future-with-the-android-xr-developer-catalyst-program-apply-now) — Android Developers Blog, 19 May 2026
- [Android XR Catalyst](https://developer.android.com/develop/xr/catalyst) — Android Developers
- [Develop for Android XR](https://developer.android.com/develop/xr) — Android Developers
- [What is the Android XR Developer Catalyst Program](https://www.youtube.com/watch?v=X5UrQPrhJVk) — Android Developers YouTube
