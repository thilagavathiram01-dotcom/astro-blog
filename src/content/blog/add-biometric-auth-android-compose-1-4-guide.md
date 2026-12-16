---
title: "Add Biometric Auth to Android Apps with Compose 1.4"
description: "Step-by-step guide to adding fingerprint and face unlock in Jetpack Compose using the new AndroidX Biometric Compose 1.4 library."
pubDate: 2026-12-16T12:30:00
heroImage: "https://images.unsplash.com/photo-1746286720984-72f386e1872e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to", "security"]
noindex: false
---

Android developers can now trigger fingerprint and face authentication directly from Jetpack Compose without FragmentActivity wrappers. Google released the refreshed AndroidX Biometric 1.4.0 and the new AndroidX Biometric Compose 1.4.0 libraries in December 2026. These libraries simplify high-trust flows for banking, payments, passkeys, and account recovery.

The update matches how most apps are built today. Compose is the standard UI toolkit. Devices fold, rotate, and run in split-screen. Older BiometricPrompt code often needed extra workarounds. The new libraries remove those friction points and add compile-time checks plus richer prompt options.

## Why the 1.4 refresh matters

Biometric authentication remains one of the lowest-friction ways to protect sensitive actions. Users already enroll fingerprints or faces for device unlock. Apps can reuse that hardware with consistent behavior across Android versions and manufacturers.

Version 1.4 rebuilds the library into two focused artifacts:

- `androidx.biometric:biometric:1.4.0` for Activities and Fragments
- `androidx.biometric:biometric-compose:1.4.0` for pure Compose apps

Key improvements include:

- Direct launch from any composable or ComponentActivity. No more FragmentActivity casts or duplicate dialog bugs.
- A single clear result callback (Success, Error, or CustomFallbackSelected) instead of three separate methods.
- Compile-time safety that rejects invalid combinations such as weak biometrics with cryptographic keys.
- Automatic continuity across rotation, foldable posture changes, and split-screen.
- Richer prompts: bulleted lists in the body and up to four custom fallback buttons with icons (password, QR code, etc.).
- Expanded crypto support (KeyAgreement and PresentationSession) plus automatic Wear OS credential handling.

Existing BiometricPrompt code continues to work. You can adopt the new APIs on one screen and migrate gradually. If you previously used the experimental biometric-ktx artifact, remove it. Kotlin support is now built in.

![Hand holding smartphone showing AI and security apps](https://images.unsplash.com/photo-1746286720984-72f386e1872e?auto=format&fit=crop&w=800&q=80)

## Prerequisites and dependencies

Add the Compose artifact to your module-level `build.gradle.kts` (or `build.gradle`):

```kotlin
dependencies {
    implementation("androidx.biometric:biometric-compose:1.4.0")
    // Optional if you still need the core library for mixed UIs
    implementation("androidx.biometric:biometric:1.4.0")
}
```

Sync the project. Declare the biometric permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.USE_BIOMETRIC" />
```

Most modern devices already support strong biometrics. Always check availability at runtime because some users disable the feature or use devices without sensors.

## Step-by-step: trigger authentication from Compose

The Compose API follows the Activity Result pattern. You remember a launcher, then launch a request when the user taps a button.

1. **Import the helpers**  
   Use `rememberAuthenticationLauncher` and the request builder from the biometric-compose package.

2. **Create the launcher**  
   Inside your composable:

```kotlin
val launcher = rememberAuthenticationLauncher { result ->
    when (result) {
        is AuthenticationResult.Success -> {
            // Unlock content, authorize payment, etc.
        }
        is AuthenticationResult.Error -> {
            // Show a message or fall back
        }
        is AuthenticationResult.CustomFallbackSelected -> {
            // Handle the specific fallback the user chose
        }
    }
}
```

3. **Build a request**  
   Configure title, subtitle, allowed authenticators, and optional fallbacks:

```kotlin
val request = AuthenticationRequest.Biometric.Builder()
    .setTitle("Confirm payment")
    .setSubtitle("Use fingerprint or face to authorize")
    .setAllowedAuthenticators(Authenticators.BIOMETRIC_STRONG)
    // Optional: add custom fallback buttons
    .build()
```

4. **Launch on user action**  
   Wire a Button:

```kotlin
Button(onClick = { launcher.launch(request) }) {
    Text("Authenticate")
}
```

The prompt appears. On success the callback receives the result on the main thread. The system handles the UI and hardware communication.

For Activities that are not pure Compose, use the core library’s `registerForAuthenticationResult` extension on ComponentActivity or Fragment. The result types stay the same.

## Handling availability and fallbacks

Before launching, check `BiometricManager.canAuthenticate`. Prefer `BIOMETRIC_STRONG` for high-value actions such as payments. Offer device credentials or a custom password button as a fallback when biometrics are unavailable or the user fails too many times.

The new CustomFallbackSelected result makes this clean. You no longer treat the negative button as a generic error. Display up to four options with icons so users can switch to a PIN, password, or QR flow without leaving the prompt context.

Prompts survive configuration changes. If the user rotates the phone or unfolds a foldable while the prompt is visible, the callback still fires correctly. This removes a class of race conditions that older Fragment-based code often hit.

![Smartphone displaying an AI chat interface](https://images.unsplash.com/photo-1762328862557-e0a36587cd3c?auto=format&fit=crop&w=800&q=80)

## Tips for production use

- Test on devices with and without biometrics, and with biometrics disabled.
- Prefer strong authenticators for anything that unlocks money or private data.
- Keep the prompt title and subtitle short and specific so users understand why they are authenticating.
- Log errors without exposing sensitive details. Map common error codes to user-friendly messages.
- For crypto-bound operations (signing a transaction), combine the authentication result with a CryptoObject as documented in the release notes.
- On Wear OS the library now handles credential prompts automatically in many cases.

Migration is incremental. Leave existing screens on the old BiometricPrompt API while you rewrite new screens with the Compose launcher. Once the app is fully on Compose you can drop the older dependency if desired.

## Video walkthrough

The following video demonstrates a practical Compose implementation of fingerprint and face authentication. It covers setup, the prompt, and callback handling:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qAMltd2ISz8"
    title="Implementing Fingerprint and Face ID Authentication with Android and Jetpack Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related reading

For broader Android agent and skill patterns that often pair with secure authentication flows, see our guide on [Android skills for AI agents](/blog/android-skills-ai-agents/).

## Sources

- Android Developers Blog: Introducing the Refreshed AndroidX Biometric Libraries (15 December 2026)
- AndroidX Biometric release notes and API reference
- Official biometric authentication documentation on developer.android.com

These libraries make biometric authentication feel native in Compose apps. Start with one sensitive screen, measure the drop in friction, and expand from there. Users already expect fingerprint or face confirmation for important actions. The 1.4 APIs let you deliver that experience with less code and fewer edge-case bugs.