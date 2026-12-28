---
title: "How to Set Up Hybrid ML-DSA App Signing on Android 17"
description: "Practical steps for hybrid ML-DSA app signing and Keystore keys on Android 17, plus Gemini prompts to speed migration."
pubDate: 2026-12-28T20:40:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "developer", "how-to", "gemini"]
noindex: false
---

Android 17 adds hybrid app signing that pairs classical signatures with NIST ML-DSA. This protects apps against future quantum computers while keeping current installs working. Developers can adopt the scheme through Google Play App Signing or the open-source apksigner tool.

The hybrid approach gives defense in depth. Classical algorithms still secure the package today. ML-DSA adds resistance once large-scale quantum machines arrive. Google’s overall migration target is 2029, so starting now avoids rushed changes later.

![Server racks in a data center with blue lighting](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Why hybrid signing matters for Android apps

APK Signature Scheme v3.2 requires exactly two signers in the hybrid block: one classical (RSA or ECDSA) and one ML-DSA (65 or 87 parameter sets). Android 17 and later verify both. Older platforms ignore the v3.2 block and fall back to earlier schemes.

Google Play generates the hybrid keys for new apps by default. Existing apps can opt in and rotate keys without breaking current installations. Side-loaded apps or those on other stores use Build-Tools 37+ apksigner with a new classical key plus an ML-DSA key.

This matches the hardware-backed chain of trust already shipping on Pixel 11. For background on the platform changes, see our [Post-Quantum Security on Android and Pixel 11 Guide](/blog/android-post-quantum-security-pixel-11-guide/).

## Generate hardware-backed ML-DSA keys in Keystore

Android 17 exposes ML-DSA through the standard KeyPairGenerator API on supported hardware. Keys stay inside the secure element. Use them for app-level signatures or attestation where the device supports it.

Here is the official pattern from Android documentation:

```kotlin
// Requires Android 17 (API 37) and hardware that supports ML-DSA
if (Build.VERSION.SDK_INT >= 37) {
    try {
        val kpg = KeyPairGenerator.getInstance(
            KeyProperties.KEY_ALGORITHM_ML_DSA, "AndroidKeyStore"
        )
        kpg.initialize(
            KeyGenParameterSpec.Builder("signing_key", KeyProperties.PURPOSE_SIGN)
                .build()
        )
        val keyPair = kpg.generateKeyPair()
        // Use keyPair.private for signing
    } catch (e: Exception) {
        // Fall back to EC or RSA on unsupported hardware
        Log.w("Keystore", "ML-DSA unavailable", e)
    }
}
```

Request ML-DSA-65 by default or specify ML-DSA-87. Always check runtime availability. Keep RSA 2048+ or ECC P-384+ paths for older devices. Prefer Play Integrity API for attestation so Google handles future crypto updates.

## Sign APKs with the hybrid scheme

For apps distributed outside Play, create two keystores with JDK 24 or newer. One holds a classical key. The other holds ML-DSA.

```bash
# Generate classical key
keytool -genkeypair -alias classical -keyalg EC -groupname secp384r1 \
  -keystore classical.p12 -storetype PKCS12

# Generate ML-DSA key
keytool -genkeypair -alias pqc -keyalg ML-DSA -groupname ML-DSA-65 \
  -keystore pqc.p12 -storetype PKCS12

# Sign with apksigner from Build-Tools 37+
apksigner sign --ks classical.p12 --ks-key-alias classical \
  --ks pqc.p12 --ks-key-alias pqc \
  --v3-signing-enabled true app-release.apk

# Verify
apksigner verify -v --print-certs app-release.apk
```

Confirm the output lists both certificates and the v3.2 block. Test on an Android 17 device and an older one to confirm fallback behavior. Play Console handles rotation for store-distributed apps automatically once you opt in.

![Close-up of code on a laptop screen](https://images.unsplash.com/photo-1517433456452-f9633a875f6f?auto=format&fit=crop&w=800&q=80)

## Use Gemini to review and migrate code

Gemini models can help audit existing signing and Keystore code for post-quantum readiness. Stick to defensive tasks such as spotting classical-only paths, suggesting hybrid fallbacks, or explaining v3.2 requirements. DeepMind safety policies permit this kind of protective engineering work.

Useful prompts:

- “Review this Android KeyPairGenerator code and suggest a safe ML-DSA fallback path for Android 17+ devices.”
- “Explain the differences between APK Signature Scheme v3 and v3.2 and list the certificates I must keep for older devices.”
- “Generate a Gradle task that runs apksigner verify and fails the build if the hybrid block is missing.”

Feed Gemini only your own code snippets. Verify every suggestion against the official Android documentation and test on real hardware. Gemini does not replace security review, but it speeds up boilerplate and checklist work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y4MAiH_58Hc"
    title="The state of post quantum cryptography on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for a smooth migration

Start with a non-production track or a new app. Measure APK size impact; ML-DSA signatures are larger than ECDSA. Update your backend TLS to prefer hybrid X25519MLKEM768 and drop certificate pinning so future CA rotations succeed.

Keep a classical signing key available until the last device on an older Android version has been retired or updated. Document the key aliases and rotation process so future team members can maintain them. Monitor the Android security blog for expanded ML-KEM Keystore support and Merkle Tree Certificates.

Test attestation flows on both Pixel 11 and non-Pixel Android 17 devices. Hardware support varies. Log every fallback so you know when devices lack ML-DSA.

## Conclusion

Hybrid ML-DSA signing is available today on Android 17. Play App Signing makes the switch low-effort for most developers. Side-loaded apps need a few extra keytool and apksigner steps. Gemini can accelerate the code review and migration checklist, provided you treat its output as a draft and verify against Google’s documentation.

Start with one app, confirm the hybrid block, and expand from there. The 2029 migration window gives time to do this carefully rather than under pressure.

## Sources

- [Post-quantum security on Android: From hardware to applications](https://blog.google/security/post-quantum-security-on-android/) — Google, December 10, 2026
- [APK signature scheme v3.2](https://source.android.com/docs/security/features/apksigning/v3-2) — Android Open Source Project
- [Security for the Quantum Era: Implementing Post-Quantum Cryptography in Android](https://security.googleblog.com/2026/03/post-quantum-cryptography-in-android.html) — Google Online Security Blog, March 2026
- [KeyGenParameterSpec ML-DSA example](https://developer.android.com/reference/kotlin/android/security/keystore/KeyGenParameterSpec) — Android Developers
- [The state of post quantum cryptography on Android](https://www.youtube.com/watch?v=Y4MAiH_58Hc) — Android Dev Summit Extended, November 2026
