---
title: "Check and Replace P-256 Certificates Before Chrome's 2027 Deadline"
description: "Learn how to check your TLS certificate chain for ECDSA P-256 CA keys and replace them before Chrome's March 15, 2027 full-page warning."
pubDate: 2026-12-07T14:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["security", "google", "tutorials"]
noindex: false
---

Chrome will stop trusting Certification Authority (CA) keys that use ECDSA P-256 on March 15, 2027. Sites whose certificate chains include one of these keys will show a full-page warning instead of loading normally. The change targets CA keys in the chain, not the leaf certificate on your server.

This guide shows how to check every certificate in your chain, identify affected ones, and replace them before the deadline. Most sites will fix this through normal renewals, but operators should verify now.

## What Chrome Is Changing

On December 3, 2026, the Chrome Security Team announced the plan. Starting at 00:00 UTC on March 15, 2027, Chrome intends to stop trusting CA keys using ECDSA P-256 (also called secp256r1 or prime256v1). Enforcement is expected in Chrome 164 and later.

The rule covers any root or intermediate (subordinate) CA certificate in the chain to a root in the Chrome Root Store, including cross-certificates. A leaf certificate that uses a P-256 key is not affected if no CA above it uses one. No other key types or sizes are impacted at this time.

Chrome has contacted the CAs that use these keys. About 330 subordinate CA certificates and 3 roots in the Chrome Root Store use P-256 keys. They account for roughly 25% of unexpired TLS certificates trusted by Chrome.

![Server room with rows of racks representing certificate infrastructure](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Why This Is Happening

Chrome frames the change as part of an accelerated shift to post-quantum cryptography due to increased urgency. No practical attack on P-256 has been publicly demonstrated, and Google has not stated that the curve is broken. The goal is to move the ecosystem to stronger classical algorithms in the interim, ideally those aligned with the Commercial National Security Algorithm Suite (CNSA) 1.0.

Website operators are also strongly encouraged to migrate their own server keys away from ECDSA P-256 and to adopt hybrid ML-KEM key agreement (X25519MLKEM768). Full post-quantum authentication will rely on Merkle Tree Certificates (MTCs), which Chrome plans to support very early in 2027.

## How to Check Your Certificate Chain

You need to inspect every certificate above your leaf, not just the one installed on your server. Servers typically send the leaf and intermediates but not the root.

Use OpenSSL to pull the live chain:

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null \
| openssl crl2pkcs7 -nocrl -certfile /dev/stdin \
| openssl pkcs7 -print_certs -text -noout \
| grep -E "Issuer:|Subject:|Public-Key|ASN1 OID"
```

Skip the first certificate (your leaf). Look at later certificates. If any shows `ASN1 OID: prime256v1` or a 256-bit EC public key under a CA subject, the chain is affected.

A simpler filter that works on recent OpenSSL builds:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | grep -E "^[ ]*[0-9]+ s:|a:PKEY"
```

Look for lines after the leaf that list `EC, (prime256v1)` or similar for CA certificates.

If your site uses Let's Encrypt, current published CA keys are not P-256. Google Trust Services intermediates such as WE1 and WE2 have been common sources of affected chains.

For multiple hostnames, loop the command. Also check any CDN, load balancer, or secondary domains that present different chains.

![Laptop screen showing security dashboard and padlock icons](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## What to Replace It With

Obtain a new certificate issued by a CA whose full chain contains no P-256 CA key. Google recommends a CA aligned with CNSA 1.0: ECDSA P-384 or RSA with a modulus of at least 3072 bits.

Work with your CA or hosting provider. Many will issue from new intermediates automatically on renewal. Request confirmation that the new chain avoids P-256 CA keys. Install the replacement before March 15, 2027. Certificates issued earlier will still stop working on that date if they chain to a P-256 CA.

After installation, re-run the OpenSSL check to confirm the served chain is clean.

## Additional Steps for Operators

- Migrate server keys away from ECDSA P-256 when renewing. A P-256 leaf remains valid for now, but Google encourages the move.
- Enable hybrid ML-KEM key agreement (X25519MLKEM768) if your TLS stack supports it. Chrome already negotiates this by default for TLS 1.3 and QUIC.
- Monitor Certificate Transparency logs or use tools that scan your domains for chain issues.
- If you manage private PKI, note that Chrome supports ML-DSA in private hierarchies starting with Chrome 150, separate from the public root store changes.

For broader post-quantum preparation, see our guide on [preparing for post-quantum cryptography migration](/blog/how-to-prepare-for-post-quantum-cryptography-migration/).

## Video Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/gO7WdcnEhss"
    title="Chrome will distrust P-256 CA keys on Mar 15, 2027. Nobody set out the math."
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips

Check chains on all environments, including staging and any domains behind CDNs. Document the current chain for each site so you can compare after renewal. Contact your CA early if you need a specific algorithm. The window is roughly 100 days from the December announcement.

## Conclusion

The March 15, 2027 deadline is fixed in the announcement. Sites that still chain to a P-256 CA key will trigger a full-page interstitial in Chrome. Checking with OpenSSL takes minutes. Replacing the chain keeps your site trusted by default and aligns with the longer move toward stronger and post-quantum options.

## Sources

- Chrome Security Team, "Keeping HTTPS Connections Safe in Chrome," blog.google, December 3, 2026.
- Chrome Root Program announcement on the CCADB public group, December 3, 2026.
- Supporting analyses of certificate transparency data on affected intermediates.
