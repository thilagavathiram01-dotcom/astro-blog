---
title: "How to Prepare Android Apps for Post-Quantum TLS"
description: "Step-by-step guide for developers to prepare Android apps for the hybrid post-quantum key exchange rolling out on Android 12+ in January 2027."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1563986768609-322da13575f3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "tutorials"]
noindex: false
---

Android is upgrading its network stack for the quantum era. Starting through January 2027, supported devices running Android 12 and higher will prefer the hybrid post-quantum key exchange X25519MLKEM768 for TLS 1.3 connections.

This change arrives via Google Play system updates for Conscrypt-based networking. Apps that use the platform defaults get the protection automatically once servers support it. Developers still need to verify their backends, avoid custom TLS overrides, and audit certificate pinning before the March 2027 P-256 distrust deadline.

The hybrid method pairs classical X25519 with NIST’s ML-KEM-768. It protects today’s encrypted traffic against future “store now, decrypt later” attacks. Classical fallbacks remain available when servers do not yet support the hybrid group.

## Why the Change Matters Now

Quantum computers large enough to break current public-key cryptography do not exist yet. Recorded TLS traffic can still be stored and decrypted years later once such machines appear. Hybrid key exchange closes that window for confidentiality.

Google’s Android Developers Blog post from 29 December 2026 outlines the plan. WebView, HttpEngine, Cronet, and Chrome already preferred ML-KEM. Conscrypt surfaces such as HttpsURLConnection and default OkHttp receive the same preference through the January system updates. The planned default order becomes X25519MLKEM768, then P-384, then X25519, then P-256.

Shortly after Chrome’s 15 March 2027 transition, Android will phase out trust in public ECDSA P-256 root and intermediate certificates. Leaf certificates using P-256 stay accepted, but chains that rely on P-256 public CAs will fail. Private ML-DSA trust anchors arrive in early 2027, with Merkle Tree Certificates later in the year.

![Android phone showing security settings](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Step-by-Step Preparation for Your App

Follow these steps to confirm your app inherits the platform protections and that your servers are ready.

### 1. Enroll a Test Device in the Google System Services Public Beta

Join the public beta for Google system services. This lets you test the TLS changes in January before the broad rollout. Install the beta, then exercise every network path in your app that uses HttpsURLConnection, OkHttp defaults, or similar clients.

### 2. Prefer Platform Defaults and Avoid Custom TLS Factories

Use HttpEngine or clients that rely on Android’s default TLS configuration. Avoid custom SSLSocketFactory, X509TrustManager, or algorithm overrides. Custom factories block automatic inheritance of quantum-resistant updates and WebPKI changes.

If you must keep a custom setup, test it separately against servers that advertise X25519MLKEM768. Confirm multi-packet ClientHello handling and larger QUIC Initial packets, as required by RFC 9846.

### 3. Update Dependencies and Support Older Android Versions

Remove transitive dependencies on OkHttp versions older than 3.12 and any libraries still limited to TLS 1.2. Keep embedded OkHttp, Cronet, and Conscrypt copies updated, or migrate to platform-managed alternatives.

On Android 7 through 11, and on devices missing the relevant Play system updates, call Google Play services ProviderInstaller where applicable. This helps older devices receive security provider updates.

### 4. Work with Backend and CDN Teams

Confirm that servers, load balancers, CDNs, and TLS-terminating endpoints support X25519MLKEM768. Both sides must negotiate the hybrid group for the protection to apply. Verify that firewalls and bot-protection rules allow the new key-exchange groups and signature algorithms.

Migrate certificate chains off public ECDSA P-256 roots and intermediates before March 2027. Prefer P-384 ECDSA or RSA chains. Serve an RSA chain as well if you need compatibility with Android 7.0 devices that lack P-384 support. Avoid static certificate or root pinning that would block future CA rotation or Merkle Tree Certificates.

### 5. Audit Certificate Pinning

Remove or update hardcoded pins in network_security_config.xml pin-sets, OkHttp CertificatePinner, Cronet public-key pins, and HttpEngine public-key pins. Pins that include P-256 intermediates will break after the March distrust. Test the updated configuration on the beta device.

If your app bundles its own TLS library (BoringSSL, OpenSSL, or similar) or opens raw TLS sockets, update and test those independently. Platform updates will not reach them.

![Developer reviewing code on a laptop](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Testing Tips

Use a packet capture or TLS logging tool on the beta device to confirm the negotiated group. Look for X25519MLKEM768 when connecting to a server that supports it. Fall back tests should show P-384 preferred over older curves.

Exercise both HTTPS and any non-HTTP TLS paths. Check WebView loads if your app embeds web content. Confirm that certificate errors appear only for the expected P-256 public-CA cases after the March date, not earlier.

Document the results for your team. Share the same checklist with backend and DevOps owners so server support lands before client preference flips.

## Related Reading

For broader Android 17 security features that pair with these network changes, see our guide to the six Advanced Protection features in Android 17: [/blog/android-17-advanced-protection-six-features/](/blog/android-17-advanced-protection-six-features/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y4MAiH_58Hc"
    title="The state of post quantum cryptography on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The January 2027 Conscrypt rollout brings hybrid post-quantum key exchange to the majority of Android apps that already use platform defaults. Your main tasks are to confirm server support, drop custom TLS overrides that block the update, and clean up P-256 pinning before the March distrust.

Test early on the system-services beta. Coordinate with infrastructure teams so the hybrid group negotiates end-to-end. These steps keep user traffic confidential against future quantum threats without requiring changes in most app code.

## Sources

- Android Developers Blog: Securing Android's network connections for the quantum era (29 December 2026)
- Google Security Blog: Post-quantum security on Android: From hardware to applications
- Chrome Security: Keeping HTTPS Connections Safe in Chrome (P-256 distrust timeline)
