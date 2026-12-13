---
title: "Post-Quantum Security on Android and Pixel 11 Guide"
description: "How Android 17 and Pixel 11 add ML-DSA secure boot, Keystore keys, and hybrid Play signing to prepare for quantum threats."
pubDate: 2026-12-13T11:15:00
heroImage: "https://images.unsplash.com/photo-1773226370041-7d13226d4995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "pixel", "google", "developer"]
noindex: false
---

Quantum computers are not breaking phone encryption today, but large-scale machines could threaten classical public-key algorithms in the future. Google started preparing Android for that risk years ago and is now shipping concrete protections from the silicon up.

On December 10, 2026, Google detailed how Pixel 11 and Android 17 form a quantum-resistant chain of trust. The work uses NIST ML-DSA signatures for secure boot, hardware-backed keys, and hybrid app signing. These changes protect device integrity and app authenticity even if quantum computers later weaken current signature schemes.

![Close-up of a smartphone processor chip on a circuit board](https://images.unsplash.com/photo-1773226370041-7d13226d4995?auto=format&fit=crop&w=800&q=80)

## Hardware foundation starts in ROM on Pixel 11

Google took a hardware-first approach because boot ROM and secure elements cannot be patched later like software. The Pixel 11 pairs the custom Tensor G6 processor with the Titan M3 security chip. These are among the first mobile chipsets to support NIST-standardized post-quantum secure boot starting in ROM.

When the device powers on, the immutable root of trust verifies each stage of the boot chain with ML-DSA signatures. This protects device integrity and sensitive data from the moment the phone turns on. Pixel 11 connects this hardware foundation to Android 17’s software chain of trust.

The same approach is being shared with other device makers and chip vendors so future Android devices can add hardware-backed post-quantum cryptography more quickly.

## Android 17 builds the quantum-resistant chain of trust

Android 17, released in March 2026, introduced the first phase of this chain. It added ML-DSA to Android Verified Boot so the software loaded during boot is checked with quantum-resistant signatures. The Android Keystore now supports hardware-backed ML-DSA keys on compatible devices.

Apps can generate ML-DSA-65 and ML-DSA-87 keys through the standard KeyPairGenerator API. These keys stay inside secure hardware, isolated from the main operating system. Google Play App Signing also switched to a hybrid scheme that combines classical and ML-DSA signatures.

New apps get the hybrid signing by default. Existing apps can rotate their signing key through the Play Console without breaking current installs. Developers who distribute outside Play can generate the same hybrid signatures with the apksigner tool from the Android SDK Build-Tools.

![Detailed circuit board with a central microchip](https://images.unsplash.com/photo-1782330136534-6490d16568ea?auto=format&fit=crop&w=800&q=80)

## What Android developers can do today

Google listed clear next steps for app developers:

1. **Adopt hybrid app signing.** Use the quantum-ready APK signature scheme via Google Play App Signing. For side-loaded or alternative stores, use the open-source signing tools that produce the same hybrid classical + ML-DSA blocks.

2. **Leverage hardware-backed ML-DSA keys.** On supported devices, request ML-DSA keys from Android Keystore for digital signatures. Keep RSA 2048+ and ECC P-384+ available for older hardware that lacks post-quantum support.

3. **Keep attestation crypto-agile.** Prefer the Play Integrity API so cryptographic updates happen through Google. For direct Key Attestation, move to PQC key types such as ML-DSA where the device supports them.

4. **Audit TLS and drop certificate pinning.** Move backend key agreement to hybrid X25519MLKEM768. Work with your certificate authority to leave ECDSA P-256 CA keys before Chrome stops trusting them on March 15, 2027. Avoid pinning roots or intermediates so you can rotate certificates later.

These steps protect both the apps you ship and the connections they make. They also keep older devices working while newer phones gain full hardware support.

## Network protections and what comes next

Chrome already announced it will stop trusting ECDSA P-256 CA keys on March 15, 2027. Google Trust Services is shifting issuing intermediates to P-384+ and RSA chains. Android is aligning its timelines so apps and backends transition smoothly.

Android is also adding Merkle Tree Certificates, post-quantum TLS upgrades, ML-KEM support in Keystore, and post-quantum attestation chains. Exact dates for full platform TLS and ML-KEM key agreement are not yet published. Google’s overall migration target remains 2029.

There is no immediate crisis. Recent cryptanalysis progress simply shows why hybrid deployments, cryptographic agility, and regular key rotation matter now. Google and industry partners continue to support the NIST PQC standards.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y4MAiH_58Hc"
    title="The state of post quantum cryptography on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for users and developers

Users on Pixel 11 already receive the hardware root of trust. Keep your device on the latest Android 17 security updates and enable the protections covered in our [Advanced Protection features guide](/blog/android-17-advanced-protection-six-features/). Advanced Protection adds extra controls on top of the platform defaults.

Developers should:

- Test hybrid signing on a new app or a non-production track first.
- Check Keystore support at runtime before requesting ML-DSA keys.
- Update server TLS configurations to prefer hybrid post-quantum key exchange.
- Remove any certificate pinning that would block future CA rotations.
- Follow Google’s post-quantum cryptography hub for playbooks that cover Cloud and other services.

These changes prepare the Android ecosystem without requiring every app to rewrite its cryptography stack overnight. Hardware and platform support mean most of the heavy lifting happens below the application layer.

## Sources

- [Post-quantum security on Android: From hardware to applications](https://blog.google/security/post-quantum-security-on-android/) — Google, December 10, 2026
- [Security for the Quantum Era: Implementing Post-Quantum Cryptography in Android](https://security.googleblog.com/2026/03/post-quantum-cryptography-in-android.html) — Google Online Security Blog, March 2026
- [Keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) — Google, December 3, 2026
- [The state of post quantum cryptography on Android](https://www.youtube.com/watch?v=Y4MAiH_58Hc) — Android Dev Summit Extended, November 2026
- [Google post-quantum cryptography hub](https://cloud.google.com/security/resources/post-quantum-cryptography)
