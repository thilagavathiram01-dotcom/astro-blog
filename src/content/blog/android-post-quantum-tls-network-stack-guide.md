---
title: "Prepare Android Apps for Post-Quantum TLS"
description: "Android is rolling out hybrid ML-KEM TLS and distrusting P-256 CA certificates. Here is what developers must do by January 2027."
pubDate: 2026-12-29T18:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "developer"]
noindex: false
---

Android is upgrading its network stack for the quantum era. On 29 December 2026, the Android Developers Blog announced plans to make hybrid post-quantum key exchange the preferred TLS 1.3 mechanism on supported devices and to phase out trust in certain public certificate authority certificates.

This change protects against "store now, decrypt later" attacks, where adversaries record encrypted traffic today and wait for quantum computers to break classical cryptography. App developers who use the default network stack will benefit automatically on many devices, but several steps remain on the server side and for apps with custom TLS configurations.

![Server room with rows of network equipment](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## What is changing in the Android network stack

Google plans three main updates:

- Roll out hybrid post-quantum key exchange (X25519MLKEM768) as the preferred TLS 1.3 key exchange mechanism on supported Android 12 and higher devices through January 2027. The classical fallback order will prefer P-384 ahead of X25519 and P-256.
- Phase out trust in public Certificate Authority (CA) root and intermediate certificates that use ECDSA P-256 shortly after Chrome's transition. Leaf certificates remain accepted.
- Add support for private ML-DSA trust anchors in early 2027, and a post-quantum trust store based on Merkle Tree Certificates later in the year.

These safeguards roll out automatically on supported Android 12 and higher devices without user setting changes. Apps that use the default network stack gain protection as server support expands.

WebView, HttpEngine, Cronet, and Chrome already preferred ML-KEM in 2024-2025. For Conscrypt-based surfaces such as HttpsURLConnection or OkHttp in their default TLS configuration, ML-KEM support and P-384 prioritization are targeted for January 2027 through Google Play system updates.

The default key exchange mechanism order in Conscrypt is planned to change from X25519, P-256, P-384 to X25519MLKEM768, P-384, X25519, P-256 in January 2027.

## Why hybrid key exchange matters

Hybrid key exchange combines a classical algorithm (X25519) with a post-quantum algorithm (ML-KEM-768). The connection remains secure if either algorithm holds. This protects confidentiality against future quantum attacks while maintaining compatibility with current systems.

Android also prefers stronger classical curves (P-384) and will distrust public P-256 CA roots and intermediates as a safety net for servers that do not yet support post-quantum cryptography. ECDSA P-256 leaf certificates remain accepted, but Google strongly encourages migrating them to P-384 as well.

Android plans to distrust public P-256 root and intermediate certificates shortly after Chrome's March 2027 transition. To prepare, ensure your server certificate chains do not rely on ECDSA P-256 public CA certificates (root or intermediate). Migrate to P-384 ECDSA or RSA chains. If you choose P-384 and need compatibility with older devices that do not support it (such as those running Android 7.0), also serve an RSA chain.

Avoid static certificate or root pinning that blocks CA rotation or future Merkle Tree Certificates.

![Abstract digital security concept with lock and shield](https://images.unsplash.com/photo-1563986768609-322da13575f3?auto=format&fit=crop&w=800&q=80)

## Steps for Android app developers

Recommended actions from the Android team:

1. Enroll a test device in the Google system services public beta and test TLS changes in January ahead of the broad rollout.
2. Work with your backend and CDN owners to deploy X25519MLKEM768 key exchange. Both server and client support are needed to protect users' connections.
3. Prefer HttpEngine or clients using Android's default TLS configuration (such as OkHttp). Avoid custom SSLSocketFactory or X509TrustManager overrides, or other customizations to algorithms used for key exchange or authentication, so your app automatically inherits Android's quantum-resistant cryptography and WebPKI updates.
4. Check your dependencies and support for older Android versions. Remove transitive OkHttp versions below 3.12 and other dependencies still limited to TLS 1.2. Keep embedded OkHttp, Cronet, and Conscrypt libraries updated or migrate to platform-managed alternatives. Where applicable, call Google Play services ProviderInstaller on Android 7 through 11 and devices missing the relevant Google Play system updates.
5. Audit certificate pinning and non-HTTP TLS. Remove or update hardcoded pins (including `<pin-set>`, OkHttp CertificatePinner, Cronet public key pins, and HttpEngine public key pins), especially those using P-256 in their chain, before March 2027. If your app bundles a custom TLS library (such as BoringSSL or OpenSSL) or uses raw TLS sockets, update and test those independently since they will not receive platform updates automatically.

App developers should verify that their servers, CDNs, load balancers, and TLS-terminating endpoints are RFC 9846 (TLS 1.3) compliant and correctly handle multi-packet TLS ClientHello messages (split across multiple TCP segments, as well as larger QUIC Initial packets). They should also verify that servers and firewalls (with focus on bot protection and DoS protection solutions) correctly support changing key exchange groups and signature algorithms.

## Testing and verification

You can test the upcoming changes by enrolling a device in the public beta for Google system services. This lets you observe the hybrid key exchange and updated classical preferences before the broad January 2027 rollout.

For servers, confirm support for X25519MLKEM768. Many major CDNs and cloud providers already offer it. Use tools such as OpenSSL 3.5 or later to check negotiation:

```
echo | openssl s_client -connect yourdomain.com:443 -groups X25519MLKEM768 -brief
```

If the output shows the hybrid group, the server is ready.

Also review certificate chains. Tools like SSL Labs or your CDN dashboard can show whether root or intermediate certificates use ECDSA P-256.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y4MAiH_58Hc"
    title="The state of post quantum cryptography on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for a smooth transition

- Coordinate early with backend and infrastructure teams. Client support alone does not protect traffic.
- Document your current TLS configuration and pinning strategy so you can remove or update pins systematically.
- Test on a range of Android versions, including Android 12 and higher where the updates target, and older versions that may rely on ProviderInstaller.
- Monitor Google Play system updates and Conscrypt module updates for the January 2027 changes.
- Review related Android security features, such as those in [Android 17 advanced protection](/blog/android-17-advanced-protection-six-features/), for a broader view of platform hardening.

## Conclusion

Android's post-quantum network upgrades arrive in stages starting January 2027 for hybrid key exchange and later for certificate trust changes. Most apps that rely on the platform's default TLS stack will inherit the improvements automatically once servers support the hybrid group. Developers who customize TLS, pin certificates, or support older Android versions should act now to avoid connection failures and to close the store-now-decrypt-later window for their users.

The changes form part of a larger effort that already includes ML-DSA in Android Verified Boot, Keystore, and Play app signing. Preparing your TLS endpoints and auditing pinning puts your apps in position to benefit as the rollout expands.

## Sources

- Android Developers Blog: Securing Android's network connections for the quantum era (29 December 2026)
- Google Security Blog: Post-quantum security on Android (December 2026)
