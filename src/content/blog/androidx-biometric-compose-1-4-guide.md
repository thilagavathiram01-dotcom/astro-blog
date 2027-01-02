---
title: "How to Use AndroidX Biometric Compose 1.4 for Secure Auth"
description: "Step-by-step guide to implementing biometric authentication with AndroidX Biometric Compose 1.4 on modern Android apps."
pubDate: 2027-01-02T20:00:00
heroImage: "https://images.unsplash.com/photo-1767972464040-8bfee42d7bed?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "security", "developer"]
noindex: false
---

Android apps handling sensitive data need reliable authentication. Fingerprint and face unlock reduce friction while raising the bar for unauthorized access. On December 15, 2026, Google released AndroidX Biometric 1.4.0 and the new AndroidX Biometric Compose 1.4.0 libraries. These updates target Jetpack Compose apps and modern device form factors.

The new libraries remove FragmentActivity requirements, add compile-time checks, and support richer prompts. Developers can trigger authentication directly from composables. Callbacks return a single result instead of multiple methods. Prompts survive configuration changes on foldables and split-screen.

This guide shows how to add biometric authentication to a Compose app using the 1.4.0 libraries. We cover dependency setup, request builders, launching the prompt, and handling results. All steps follow the official Android Developers Blog announcement from December 15, 2026.

## Why the Refresh Matters

Previous versions of the Biometric library worked well with Fragments. Compose apps often wrapped authentication in a FragmentActivity or used experimental extensions. That approach led to duplicate dialogs and lifecycle issues. Version 1.4.0 solves those problems with first-class Compose support.

Request builders now catch incompatible combinations at compile time. For example, pairing a cryptographic key with weak biometrics fails to compile rather than crashing at runtime. Prompts stay connected across screen rotations and foldable posture changes. Custom fallback buttons with icons are supported, up to four options. Cryptographic support expanded to KeyAgreement and PresentationSession. Wear OS credential handling is automatic.

Existing BiometricPrompt code continues to work. You can adopt the new APIs incrementally on one screen while the rest of the app stays unchanged. If you used the experimental biometric-ktx artifact, remove it. Kotlin support lives in the core libraries.

## Add the Dependencies

Open your app-level build.gradle.kts or build.gradle file. Add these lines inside the dependencies block:

```kotlin
implementation("androidx.biometric:biometric:1.4.0")
implementation("androidx.biometric:biometric-compose:1.4.0")
```

Sync the project. The Compose library depends on the core library, so both are required for full features. Minimum SDK remains compatible with older devices through the library's backward compatibility layer. Check the official AndroidX Biometric release notes for the complete changelog and API signatures.

## Build a Secure Request

The redesigned builders prevent invalid configurations. Create a request that asks for strong biometrics and allows a device credential fallback.

In a ViewModel or a dedicated class, define the prompt info and the authenticator:

```kotlin
val promptInfo = BiometricPromptInfo.Builder()
    .setTitle("Confirm payment")
    .setSubtitle("Authenticate to complete the transfer")
    .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG or BiometricManager.Authenticators.DEVICE_CREDENTIAL)
    .build()
```

For cryptographic operations, attach a CryptoObject. The builder rejects combinations that the platform does not support. This catches mistakes before the app reaches users.

## Launch from a Composable

In your Compose UI, obtain a launcher and call it from a button click. The library provides an Activity Result-style API that works with rememberLauncherForActivityResult or the dedicated Compose helper.

A minimal example looks like this:

```kotlin
@Composable
fun SecureActionButton() {
    val biometricLauncher = rememberBiometricLauncher { result ->
        when (result) {
            is BiometricResult.Success -> {
                // Proceed with the protected action
            }
            is BiometricResult.Error -> {
                // Show a message based on error code
            }
            is BiometricResult.CustomFallbackSelected -> {
                // Handle the custom button the user chose
            }
        }
    }

    Button(onClick = {
        biometricLauncher.launch(promptInfo)
    }) {
        Text("Authenticate")
    }
}
```

The callback receives one sealed result. You no longer implement three separate methods. Configuration changes do not drop the pending authentication. The prompt reappears correctly after rotation or fold.

## Handle Results and Fallbacks

Success means the user authenticated with a strong biometric or device credential. Proceed with the sensitive operation, such as confirming a payment or decrypting a key.

Error results include codes for canceled prompts, hardware unavailable, or lockouts. Map common codes to user-friendly messages. Offer a retry or an alternative path.

CustomFallbackSelected lets you present up to four extra buttons. A banking app can show “Use password” or “Scan QR code” inside the system prompt. The result tells you which button the user selected so your app can continue the flow without a second dialog.

Test on a physical device with enrolled biometrics. Emulators support limited biometric simulation. Verify behavior on foldables by rotating or changing posture mid-prompt. The library maintains the connection automatically.

## Tips for Production

Prefer BIOMETRIC_STRONG when the operation involves cryptography or high-value transactions. Strong biometrics resist spoofing better than class 2 sensors. Combine with device credential so users without biometrics can still complete the flow.

Avoid calling System.gc() or relying on Runtime.totalMemory() to guess collection timing. The same principle applies here: let the platform manage prompt lifecycle. Do not hold strong references to the launcher across process death.

For older Android versions that miss system updates, the library falls back to compatible behavior. Call ProviderInstaller from Google Play services if your app must support Android 7 through 11 and you need the latest security provider.

Audit any existing certificate pinning or custom TrustManagers. The biometric library does not replace TLS configuration. Keep network security separate. See our related guide on [adding biometric auth with Jetpack Compose](/blog/add-biometric-auth-jetpack-compose-androidx-1-4-guide/) for earlier patterns.

## Conclusion

AndroidX Biometric Compose 1.4.0 brings biometric authentication into the Compose era. First-class composable support, compile-time safety, and richer prompts reduce boilerplate and edge-case bugs. Incremental adoption means you can upgrade one screen at a time.

Start by adding the two dependencies, build a prompt with the new builders, and launch it from a button. Handle the single result type and test across form factors. Official release notes and the Android Issue Tracker are the places to check for updates or report problems.

These changes help banking, fintech, and any app that protects user data with biometrics. The platform handles the hard parts of hardware differences and configuration changes so your code stays focused on the business logic.

**Sources**

- Android Developers Blog: Introducing the Refreshed AndroidX Biometric Libraries (15 December 2026)
- AndroidX Biometric release notes and API documentation

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qAMltd2ISz8"
    title="Implementing Fingerprint and Face ID Authentication with Android and Jetpack Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

![Padlock on a computer keyboard representing device security](https://images.unsplash.com/photo-1767972464040-8bfee42d7bed?auto=format&fit=crop&w=800&q=80)

![Developer working on a laptop with code related to app security](https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=800&q=80)
