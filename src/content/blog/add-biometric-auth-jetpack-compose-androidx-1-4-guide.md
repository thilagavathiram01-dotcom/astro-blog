---
title: "Add Biometric Auth in Jetpack Compose with AndroidX 1.4"
description: "Step-by-step guide to add fingerprint and face authentication in Jetpack Compose apps using the new AndroidX Biometric Compose 1.4.0 library."
pubDate: 2026-12-30T20:30:00
heroImage: "https://images.unsplash.com/photo-1563986768609-322da13575f3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer", "security"]
noindex: false
---

Android developers can now trigger fingerprint and face authentication directly from Jetpack Compose without FragmentActivity wrappers. Google released the refreshed AndroidX Biometric 1.4.0 and the brand-new AndroidX Biometric Compose 1.4.0 libraries in December 2026. These libraries simplify high-trust flows for banking, payments, passkeys, and account recovery.

The update matches how most apps are built today. Compose is the standard UI toolkit. Devices fold, rotate, and run in split-screen. Older BiometricPrompt code often needed extra workarounds. The new libraries remove those friction points and add compile-time checks plus richer prompt options.

This guide walks through adding the dependency, checking availability, launching the prompt from a composable, and handling results. It also covers custom fallback buttons and tips for production use.

## Why the 1.4 libraries matter

Previous biometric flows required a FragmentActivity and three separate callback methods. The new design uses an Activity Result-style launcher. You receive one clear result: Success, Error, or CustomFallbackSelected. Prompts stay connected across screen rotations and foldable posture changes.

Request builders catch incompatible combinations at compile time. For example, pairing a cryptographic key with weak biometrics fails to compile instead of crashing later. You can also add up to four custom fallback buttons with icons, such as password or QR code options. Wear OS credential handling is automatic.

Apps that previously depended on the experimental biometric-ktx artifact can remove it. All Kotlin support lives in the core and Compose libraries. The minimum SDK rose to API 23.

![Close-up of a smartphone screen showing a fingerprint icon over a lock screen](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## Step-by-step implementation

Follow these steps to add biometric authentication to a Compose screen.

1. **Add the dependency.** In your app-level build.gradle.kts or build.gradle, include the Compose artifact:

```kotlin
implementation("androidx.biometric:biometric-compose:1.4.0")
```

Sync the project. If you also need the non-Compose library for Activities or Fragments, add androidx.biometric:biometric:1.4.0 at the same version.

2. **Check biometric availability.** Before showing a prompt, confirm the device can authenticate. Use BiometricManager from the core library:

```kotlin
val biometricManager = BiometricManager.from(context)
when (biometricManager.canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG)) {
    BiometricManager.BIOMETRIC_SUCCESS -> {
        // Proceed
    }
    BiometricManager.BIOMETRIC_ERROR_NONE_ENROLLED -> {
        // Guide user to enroll
    }
    else -> {
        // Show fallback
    }
}
```

Handle each case so users without enrolled biometrics see a clear next step.

3. **Create the authentication launcher.** In your composable, call rememberAuthenticationLauncher and provide a callback that receives the sealed AuthenticationResult.

```kotlin
val launcher = rememberAuthenticationLauncher { result ->
    when (result) {
        is AuthenticationResult.Success -> {
            // Unlock content or complete transaction
        }
        is AuthenticationResult.Error -> {
            // Show message or fallback
        }
        is AuthenticationResult.CustomFallbackSelected -> {
            // Handle the specific fallback the user chose
        }
    }
}
```

4. **Build the request and launch.** Create an AuthenticationRequest with a title, subtitle, and optional description. Add custom fallbacks if needed. Call launcher.launch(request) from a button click.

```kotlin
Button(onClick = {
    val request = AuthenticationRequest(
        title = "Confirm payment",
        subtitle = "Use your fingerprint or face",
        description = "This protects your transaction."
    )
    launcher.launch(request)
}) {
    Text("Authenticate")
}
```

The prompt appears using the system UI. On success the callback fires on the main thread.

5. **Handle cryptographic operations.** For higher-security flows, tie the authentication to a Keystore key via CryptoObject. The 1.4 library expands support for KeyAgreement and PresentationSession. Generate the key with setUserAuthenticationRequired(true) so the key cannot be used without a successful biometric check.

![Abstract digital lock and circuit pattern representing cybersecurity](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Tips for production apps

Test on devices with and without enrolled biometrics. Also test after the user adds or removes a fingerprint, which invalidates related keys. Handle the Error case with a user-friendly message and an alternative path such as PIN or password.

Use strong biometrics (BIOMETRIC_STRONG) for financial or sensitive actions. Weak biometrics are less secure and may not support crypto operations. The compile-time checks help prevent mismatches.

Keep the prompt text clear and specific. Users should understand why authentication is required. Avoid generic titles. Provide at least one custom fallback so users who cannot use biometrics at that moment still have a path forward.

Monitor for prompt cancellation. Users can dismiss the dialog. Treat cancellation as a non-error state and allow them to retry. On foldables and large screens, the prompt continues correctly across configuration changes because of the redesigned lifecycle handling.

If your app already uses the older BiometricPrompt API, migrate gradually. The new launcher works alongside existing code while you update screens. See our earlier guide on [adding biometric authentication with AndroidX Biometric Compose 1.4](/blog/add-biometric-auth-android-compose-1-4-guide/) for complementary patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XxRYPbgUTFU"
    title="Easy Biometric Login For Android Apps Anyone Can Do!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The AndroidX Biometric 1.4 libraries remove long-standing friction for Compose apps. You can launch authentication from any composable, receive a single clear result, and catch configuration mistakes at compile time. Custom fallbacks and better multi-form-factor support make the experience more reliable across the Android ecosystem.

Start by adding the dependency and testing the basic success path on a device with enrolled biometrics. Then layer in crypto binding and fallback options for your highest-trust flows. The official documentation and release notes on the Android Developers site provide the full API reference.

## Sources

- Android Developers Blog: Introducing the Refreshed AndroidX Biometric Libraries (15 December 2026)
- AndroidX Biometric release notes (version 1.4.0)
- YouTube: Easy Biometric Login For Android Apps Anyone Can Do!
