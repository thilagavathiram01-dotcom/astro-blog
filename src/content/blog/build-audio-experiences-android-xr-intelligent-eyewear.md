---
title: "Build Audio Experiences for Android XR Intelligent Eyewear"
description: "Step-by-step guide to building hands-free audio apps for Android XR intelligent eyewear with Jetpack Projected, ML Kit TTS, and the XR Museum sample."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1554474051-0256b98c36f8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "ai", "gemini"]
noindex: false
---

Android XR now supports intelligent eyewear from Gentle Monster and Warby Parker, available since December 10, 2026. These frames work with Pixel and Samsung phones (and iPhones) and deliver hands-free help from Gemini. Developers can extend existing Android apps to audio-only glasses using familiar tools.

This guide shows how to build audio experiences that keep users present. You will use Jetpack Projected to bridge the phone to the glasses, ML Kit GenAI Text-to-Speech for natural speech, speech recognition for voice input, and the XR Museum Audio Tour sample as a complete reference.

## Extend your mobile app with Jetpack Projected

Jetpack Projected lets your phone app drive experiences on connected glasses. Core logic stays on the phone. The library handles the connection, hardware setup, and permissions across the host phone and projected device.

Add a projected activity for glasses. Request hardware permissions for the microphone and camera when needed. Existing high-importance notifications can bridge to the glasses when they meet system criteria and respect Do Not Disturb.

XR agent skills on GitHub give coding assistants context for configuring microphones and cameras in projected experiences.

![Person wearing a VR headset](https://images.unsplash.com/photo-1554474051-0256b98c36f8?auto=format&fit=crop&w=800&q=80)

## Shape voice, cues, and on-device speech

Balance clear speech with light cues so the experience feels responsive, not noisy. The ML Kit GenAI Text-to-Speech API produces natural speech and works offline. It is available on supported devices such as recent Pixel and Galaxy models.

For conversational experiences, the Gemini Live API streams input and output through Firebase AI Logic. On-device Gemini Nano 4, ML Kit, and MediaPipe handle natural language and can process camera frames from the glasses.

Use official sound design guidance and earcon guidelines for non-verbal feedback. Integrate physical buttons and touchpad gestures for input. For speech-to-text, follow the same patterns as the [on-device speech recognition guide](/blog/add-on-device-speech-recognition-ml-kit-genai/).

Here is a basic setup for ML Kit Text-to-Speech:

```kotlin
implementation("com.google.mlkit:genai-text-to-speech:1.0.0-alpha2")

val options = SpeechSynthesizerOptions.builder()
    .setLocale(Locale.US)
    .build()
val synthesizer = TextToSpeech.getClient(options)

// Check status, download if needed, then synthesize
synthesizer.synthesize("Welcome to the audio tour.").collect { response ->
    // Play the audio bytes
}
```

![Close-up of wireless earbuds](https://images.unsplash.com/photo-1756902369046-1bcfdb25a776?auto=format&fit=crop&w=800&q=80)

## Test with the Android XR Emulator

You do not need physical glasses to start. In Android Studio, create virtual devices for the glasses and the host phone. Pair them and run your app. Use emulator controls to speak hotwords through your computer microphone or trigger touchpad gestures.

After updating the Google app on the phone side and granting permissions, you can also test Gemini Live directly on the glasses virtual device.

## Explore the XR Museum Audio Tour sample

The XR Museum Audio Tour sample on GitHub demonstrates a complete audio experience. Print artwork, display it, tap the touchpad to identify a piece, then swipe to ask questions. After the first download the app runs fully offline.

It shows:

- Adding a projected activity with Jetpack Projected
- Streaming the glasses camera with CameraX
- Processing touchpad taps and swipes
- Requesting hardware permissions

On-device intelligence powers the tour: Gemini Nano via the ML Kit GenAI Prompt API answers questions about the art. ML Kit GenAI Speech Recognition transcribes spoken questions. ML Kit GenAI Text-to-Speech gives the guide its voice. Artwork identification uses ML Kit Barcode Scanning for QR codes, Object Detection to crop frames, and MediaPipe Image Embedder for photo matching.

Clone the repository and run it against the emulator or physical hardware to see the full flow.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-qyIUguspfk"
    title="Designing audio experiences for AI glasses: The UX essentials"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for audio experiences

Keep spoken responses short and clear. Pair them with brief earcons for confirmations or state changes. Warm up speech models before the first user interaction to reduce latency. Test both online Gemini Live paths and fully offline ML Kit paths. Handle permission flows carefully across the phone and glasses. Respect user preferences for notifications and Do Not Disturb.

Start with an existing app feature that benefits from hands-free access, such as navigation cues, note taking, or media control. Extend it with Projected rather than building a separate glasses-only app.

## Conclusion

Intelligent eyewear is available now, and Android XR tools let you add useful audio experiences to apps you already maintain. Begin with Jetpack Projected, add ML Kit speech capabilities, test in the emulator, and study the XR Museum sample. The same on-device models that power private speech recognition also drive natural spoken responses.

Check the official getting-started guides and sound design resources, then experiment with the sample. The collections from Warby Parker and Gentle Monster are on sale today.

## Sources

- [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today)
- [Jetpack Projected library](https://developer.android.com/jetpack/androidx/releases/xr-projected)
- [ML Kit GenAI Text-to-Speech](https://developers.google.com/ml-kit/genai/text-to-speech/android)
- [XR Museum Audio Tour sample](https://github.com/android/xr-samples/tree/main/augmented-experiences/xr-museum-audio-tour)
- [Android XR Emulator for glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/run/emulator/glasses)
