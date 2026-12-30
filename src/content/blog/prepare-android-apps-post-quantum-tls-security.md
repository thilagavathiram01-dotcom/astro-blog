---
title: "Prepare Android Apps for Post-Quantum TLS Security"
description: "Android is upgrading TLS with hybrid post-quantum key exchange. Follow these verified steps to update your app, servers, and certificate setup before the 2027 changes."
pubDate: 2026-12-30T09:00:00
heroImage: "https://images.unsplash.com/photo-1754494977432-425fb917df70?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "developer", "how-to"]
noindex: false
---

Android is upgrading its network stack to resist future quantum computing threats. The changes protect the confidentiality and authenticity of connections that apps make every day. Developers need to act now so their apps continue to work and stay secure as the updates roll out.

The official Android Developers Blog detailed the plan on December 29, 2026. Hybrid post-quantum key exchange becomes preferred on Android 12 and higher devices. Public Certificate Authority trust rules also tighten. These steps keep user data private even if powerful quantum computers arrive later.

![Android phone used at a secure access point](https://images.unsplash.com/photo-1754494977432-425fb917df70?auto=format&fit=crop&w=800&q=80)

## Why Post-Quantum Protection Matters for Apps

Classical cryptography that secures most TLS connections today relies on math problems that large quantum computers could solve quickly. Attackers can already record encrypted traffic today and decrypt it years later once those computers exist. This "store now, decrypt later" risk affects credentials, messages, and financial data sent by Android apps.

Android addresses this by preferring the hybrid key exchange group X25519MLKEM768. It combines the well-tested X25519 algorithm with the post-quantum ML-KEM standard from NIST. The connection stays safe if either algorithm holds. The platform also prefers stronger classical curves like P-384 and will stop trusting certain weaker public CA certificates.

These protections activate automatically for apps that use Android’s default network stack. No user setting changes are required. Apps that customize TLS behavior may miss the upgrades or break if they pin certificates that become untrusted.

## Timeline of Android Network Security Changes

Google outlined a clear sequence of updates:

- Through January 2027, hybrid X25519MLKEM768 becomes the preferred TLS 1.3 key exchange on supported Android 12 and higher devices. The classical fallback order changes to prefer P-384 ahead of X25519 and P-256.
- Shortly after Chrome’s transition in March 2027, Android phases out trust in public CA root and intermediate certificates that use ECDSA P-256. Leaf certificates that use P-256 remain accepted.
- Early 2027 brings support for private ML-DSA trust anchors. Later in the year, a post-quantum trust store based on Merkle Tree Certificates arrives.

WebView, HttpEngine, Cronet, and Chrome already preferred ML-KEM key exchange in 2024 and 2025. For Conscrypt-based clients such as HttpsURLConnection and default OkHttp, the changes arrive through Google Play system updates in January 2027.

## Steps for App Developers

Follow these actions in order to prepare your app and backend.

### 1. Prefer Platform Default TLS Configuration

Use HttpEngine or standard clients like OkHttp that rely on Android’s TLS stack. Avoid custom SSLSocketFactory or X509TrustManager overrides. Custom algorithm lists can prevent the app from inheriting the new hybrid key exchange and updated trust rules.

If your app must set named groups explicitly, place X25519MLKEM768 at the top of the list once support is confirmed. Test on devices enrolled in the Google system services public beta before the broad January 2027 rollout.

### 2. Update Servers and CDNs

Coordinate with your backend, CDN, load balancer, and TLS termination teams. Confirm they support RFC 9846 (TLS 1.3) and correctly handle multi-packet ClientHello messages. Larger hybrid key shares split across TCP segments or appear in bigger QUIC Initial packets.

Deploy X25519MLKEM768 on the server side. Both client and server must offer the group for the hybrid exchange to negotiate. Verify that firewalls and bot-protection tools accept the new groups and signature algorithms. The default order in Conscrypt will shift from X25519, P-256, P-384 to X25519MLKEM768, P-384, X25519, P-256.

### 3. Migrate Certificate Chains

Android plans to distrust public P-256 root and intermediate certificates shortly after Chrome’s March 2027 change. Audit your server certificate chains. Move away from ECDSA P-256 public CA certificates for roots and intermediates. Prefer P-384 ECDSA or RSA chains.

If you need compatibility with older devices that do not support P-384 (such as Android 7.0), also serve an RSA chain. Avoid static certificate or root pinning that would block future CA rotations or Merkle Tree Certificates. ECDSA P-256 leaf certificates remain accepted, but migrating them to P-384 is strongly recommended.

### 4. Review Certificate Pinning

Hardcoded pins that include P-256 certificates in the chain will cause connection failures after the trust change. Remove or update pins defined in network_security_config.xml, OkHttp CertificatePinner, Cronet public key pins, or HttpEngine public key pins before March 2027.

If your app bundles its own TLS library such as BoringSSL or OpenSSL, or uses raw TLS sockets, update and test those independently. Platform updates will not reach them automatically.

### 5. Clean Up Dependencies

Remove transitive dependencies on OkHttp versions older than 3.12 and any libraries still limited to TLS 1.2. Keep embedded OkHttp, Cronet, and Conscrypt libraries updated, or migrate to platform-managed alternatives. On Android 7 through 11, call Google Play services ProviderInstaller where applicable so devices receive the relevant security provider updates.

![Smartphone showing a lock screen with fingerprint icon](https://images.unsplash.com/photo-1782908423699-112c1d740242?auto=format&fit=crop&w=800&q=80)

## Testing Recommendations

Enroll a test device in the Google system services public beta and exercise TLS connections in January ahead of the broad rollout. Capture handshakes and confirm the negotiated group is X25519MLKEM768 when the server supports it. Test fallback behavior against servers that only offer classical groups.

Check certificate validation after simulating the upcoming P-256 distrust. Verify that apps using default configuration continue to connect while pinned or customized configurations surface clear errors.

For a deeper look at the current state of post-quantum cryptography on Android, including boot, keystore, and signing topics, watch this overview from Android Dev Summit:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y4MAiH_58Hc"
    title="The state of post quantum cryptography on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Additional Tips

- Monitor the Android Developers Blog and security bulletins for final dates and testing guidance around Merkle Tree Certificates.
- Coordinate internal security and infrastructure teams early. Server-side changes often take longer than app updates.
- Document your current TLS configuration and pinning strategy so the migration is repeatable across app modules.
- Review related Android security features such as those covered in the [Android 17 Advanced Protection guide](/blog/android-17-advanced-protection-six-features/).

## Conclusion

Android’s network security updates give apps a practical path to quantum-resistant connections without requiring user action. Developers who prefer platform defaults, update server support, migrate certificate chains, and remove brittle pinning will inherit the protections automatically. Acting before the January and March 2027 milestones keeps apps reliable and user data protected as the quantum era approaches.

## Sources

- Android Developers Blog: Securing Android's network connections for the quantum era (December 29, 2026)
- Google Security Blog: Post-quantum security on Android
- Android Developers Blog: related Chrome transition announcements
