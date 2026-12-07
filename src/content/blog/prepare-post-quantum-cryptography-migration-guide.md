---
title: "How to Prepare for Post-Quantum Cryptography Migration"
description: "Practical steps to inventory cryptography and enable hybrid ML-KEM after OpenAI and Anthropic findings."
pubDate: 2026-12-07T13:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["security", "ai", "tutorials", "how-to"]
noindex: false
---

OpenAI and Anthropic announced on December 5, 2026 that researchers at both companies separately found weaknesses in some of the mathematics that protects internet traffic. The joint statement says the weaknesses have always existed, do not affect NIST post-quantum standards, and pose no immediate public threat. Both labs are moving their own systems to post-quantum cryptography by the first half of 2027.

This changes the timeline for everyone else. Harvest-now-decrypt-later attacks already collect encrypted traffic today for later decryption. NIST IR 8547, finalized in October 2026, deprecates quantum-vulnerable public-key algorithms after 2030 and disallows them after 2035. Federal high-value systems face earlier deadlines. The AI findings add urgency without inventing new math problems.

![Server racks in a data center](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Understand what the findings change

The companies reported the issues to the US government. They restricted access to the research and increased safeguards on their models. NIST’s post-quantum standards (ML-KEM for key establishment, ML-DSA and SLH-DSA for signatures) use different mathematical foundations and are not affected. Symmetric algorithms such as AES remain strong against known quantum attacks.

The practical result is faster migration planning. OpenAI and Anthropic support the December 2 joint call from major technology companies to accelerate adoption of the NIST standards. Organizations that handle data with long secrecy lifetimes should treat key-exchange upgrades as a current priority.

## Inventory your cryptographic uses first

Start by listing every place your systems rely on RSA, ECDH, ECDSA, or EdDSA. Include TLS endpoints, VPN tunnels, SSH servers, code-signing certificates, document signatures, hardware security modules, and third-party services. Record the algorithm, key size, protocol version, and how long the protected data must stay confidential.

Tools that generate a cryptographic bill of materials help, but a simple spreadsheet works for the first pass. Prioritize systems that protect data expected to remain sensitive past 2030. Key establishment appears in almost every connection; signatures matter for long-lived certificates and firmware.

## Enable hybrid key exchange where it is already supported

Hybrid key exchange combines a classical algorithm with a post-quantum one. The session key requires breaking both. TLS 1.3 with the X25519MLKEM768 group is the most common first step. Many browsers, CDNs, and libraries already negotiate it by default or with a configuration change.

OpenSSH 10.0 and later uses the hybrid mlkem768x25519-sha256 key exchange by default. Check your server and client versions. Enable TLS 1.3 if you have not already done so. Confirm that your load balancers, reverse proxies, and cloud providers offer the hybrid groups. Clients that do not support them fall back to classical groups, so interoperability is preserved.

![Padlock resting on a computer keyboard](https://images.unsplash.com/photo-1767972464040-8bfee42d7bed?auto=format&fit=crop&w=800&q=80)

## Plan signature and certificate transitions next

Signatures cannot be attacked retroactively in the same way as key exchange, but they take longer to replace. ML-DSA (FIPS 204) is the primary lattice-based signature standard. SLH-DSA provides a hash-based alternative based on different mathematics. Stateful hash-based schemes such as LMS and XMSS remain options for firmware where state can be managed carefully.

Build crypto-agility into new designs so algorithms can be swapped without rewriting applications. Test hybrid certificates in non-production environments. Coordinate with certificate authorities and device vendors on timelines. NIST IR 8547 provides the deprecation schedule that most organizations will follow.

## Address long-lived data and third-party dependencies

Data that must stay secret for a decade or more is the highest priority for key-exchange upgrades. Review contracts with SaaS providers and ask about their post-quantum timelines. Cloud providers have published migration roadmaps; confirm which of your services already use hybrid TLS.

Firmware on devices that cannot receive updates is a separate problem. Inventory those systems early. Where possible, move sensitive operations to platforms that already support the NIST standards. For Android-focused environments, review device security features such as those covered in our [Advanced Protection guide](/blog/android-17-advanced-protection-six-features/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/NsJiMrUOUc8"
    title="What Is Post-Quantum Cryptography?"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical first actions this quarter

1. Complete a cryptographic inventory focused on key establishment and long-lived data.
2. Upgrade servers and clients to versions that support hybrid ML-KEM groups and enable them.
3. Confirm TLS 1.3 is the minimum version for external connections.
4. Document which third-party services already negotiate post-quantum hybrids.
5. Assign an owner and a target date for the highest-risk systems.
6. Review NIST IR 8547 and the official OpenAI/Anthropic statements for the exact scope of the findings.

Do not wait for a perfect plan. Enabling hybrid key exchange on existing TLS and SSH endpoints reduces the harvest-now risk immediately. Signature migration and full crypto-agility can follow on a longer schedule.

## Tips for staying current

Monitor NIST and NSA guidance for any updates to the transition schedule. Test new library versions in staging before production. Keep symmetric key lengths at 256 bits where feasible, since quantum computers only quadratically reduce their strength. Record the date you enable each hybrid group so you can demonstrate progress to auditors or partners.

The AI findings did not break existing production systems. They did show that research progress can move faster than expected. Organizations that inventory their cryptography and turn on hybrid key exchange now will be in a stronger position when the 2030 deprecation dates arrive.

## Sources

- [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/) — OpenAI, December 5, 2026
- [NIST Report Provides Guidelines for Transition to Post-Quantum Cryptography Standards](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography) — NIST, October 27, 2026
- [Post-quantum cryptography](https://www.nist.gov/pqc) — NIST
- [What Is Post-Quantum Cryptography?](https://www.youtube.com/watch?v=NsJiMrUOUc8) — KodeKloud on YouTube
