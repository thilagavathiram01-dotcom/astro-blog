---
title: "Build Audio Experiences for Android XR Intelligent Eyewear"
description: "Step-by-step guide to add hands-free audio features for Android XR intelligent eyewear using Jetpack Projected, ML Kit, and Gemini Nano."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1518558406542-3dc7f0e69a40?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "ai", "developer"]
noindex: false
---

Android XR intelligent eyewear from partners like Warby Parker and Gentle Monster is now available for purchase. These glasses work with Pixel and Samsung phones (and iPhones) and rely on your existing Android app running on the phone. Jetpack Projected lets you extend that app with a dedicated activity that drives audio experiences on the glasses.

Users stay hands-free. Voice prompts, short audio cues, and natural speech replace screen taps. Your core logic stays on the phone. The glasses handle the microphone, speakers, and optional camera.

This guide shows how to add a projected activity, connect speech tools, and test the flow. It draws from the official Android Developers Blog post released on 10 December 2026 and the XR Museum Audio Tour sample.

## What Intelligent Eyewear Requires

Intelligent eyewear is designed for all-day wear. It delivers help while the user walks, cooks, or keeps both hands busy. Audio is the primary interface.

Your phone app remains the host. There is no separate glasses APK. A projected activity inside your existing app becomes the entry point on the glasses. The Jetpack Projected library manages the connection, permissions across devices, and hardware access.

Notifications you already send can bridge to the glasses when they meet system rules: high or max importance, a clear title, and respect for Do Not Disturb. Users hear the alert without pulling out the phone.

At launch the glasses pair with Pixel and Samsung phones. An iOS SDK is planned for 2027. Development today focuses on the Android path.

## Add a Projected Activity

Start by adding the Jetpack Projected dependency. The current alpha is listed under `androidx.xr:xr-projected`. Set `minSdk` to 26 or higher as required by the library.

In your manifest, declare a new activity:

```xml
<activity
    android:name=".ProjectedMainActivity"
    android:exported="true"
    android:requiredDisplayCategory="android.hardware.display.category.XR_PROJECTED">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.XR_PROJECTED_LAUNCHER" />
    </intent-filter>
</activity>
```

The `XR_PROJECTED` display category tells the system this activity targets glasses. The special launcher category makes the activity discoverable by Gemini voice commands that use your app name.

Inside the activity, obtain a projected context. Use it for anything that must run on the glasses hardware, such as the camera stream or microphone. Keep phone-owned work (permissions, data, business logic) on the host context.

Launch the activity from your phone code with:

```kotlin
val options = ProjectedContext.createProjectedActivityOptions(this)
startActivity(intent, options)
```

The XR agent skills available through Android CLI give coding assistants the context they need to set up microphone and camera access correctly.

## Shape Voice and Audio Cues

Clear speech plus short non-verbal cues keep the experience useful instead of noisy. Use the ML Kit GenAI Text-to-Speech API for natural offline speech. It supports multiple voices and locales and runs after the initial download without a network.

For user input, request the audio permission, then call the ML Kit GenAI Speech Recognition API. It transcribes commands even offline. Combine it with Gemini Nano 4 through the ML Kit GenAI Prompt API when you need on-device answers about what the camera sees.

For longer conversational flows, stream with the Gemini Live API via Firebase AI Logic. Keep spoken replies short. Follow the updated sound design guidance and earcon guidelines so state changes and confirmations stay light.

Physical buttons and the touchpad on the glasses can trigger actions without voice. The Projected library exposes the events so your activity can respond to taps and swipes.

If you already use on-device decisions or speech recognition in other parts of your app, the same patterns apply here. See our guide on [adding on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/).

![Person holding smart glasses outdoors](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Test with the Android XR Emulator

You do not need physical glasses to start. Open Android Studio, create virtual devices for both the glasses and the host phone, pair them, and run your projected activity.

Use the emulator controls to speak hotwords through your computer microphone or simulate touchpad gestures. Update the Google app on the phone virtual device and grant permissions to test Gemini Live directly on the glasses side.

The XR Museum Audio Tour sample on GitHub shows a complete offline flow. It uses CameraX to stream the glasses camera, processes touchpad taps to identify artwork, and answers questions with Gemini Nano while speaking the reply through Text-to-Speech. Print the sample posters, point the virtual camera, and walk through the interaction.

## Practical Tips

- Keep spoken responses under a few seconds. Long monologues break the hands-free flow.
- Test permission flows on both the phone and the projected context. Users see the prompt on the device that owns the hardware.
- Bridge only high-value notifications. Users ignore constant audio alerts.
- Measure battery impact. Offline speech and Nano models run on the phone; the glasses stay light.
- Start with one clear use case (a museum guide, a cooking timer, a navigation prompt) before adding more.

The sample’s 132 unit tests and clean compile on recent Gradle and AGP versions confirm the libraries are ready for experimentation.

## Next Steps

Intelligent eyewear turns existing Android apps into hands-free helpers. The Projected library, ML Kit speech tools, and Gemini Nano 4 give you the building blocks today. Open the getting-started guides, clone the XR Museum Audio Tour sample, and run it in the emulator.

Users already wear the glasses. Your next audio feature can meet them there without requiring a new screen.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tW3mg0iyi_w"
    title="Building audio-first experiences for intelligent eyewear with Gemini Nano 4"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: Start building audio experiences for intelligent eyewear today (10 December 2026)
- Jetpack Projected library documentation
- XR Museum Audio Tour sample on GitHub
- ML Kit GenAI Text-to-Speech and Speech Recognition docs
- Android XR Emulator guide
