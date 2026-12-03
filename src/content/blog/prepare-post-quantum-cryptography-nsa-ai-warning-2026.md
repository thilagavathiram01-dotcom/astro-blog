---
title: "Prepare for Post-Quantum Cryptography After NSA AI Warning"
description: "NSA urges immediate PQC shift after AI disclosures. Inventory TLS, enable hybrid ML-KEM, and follow CNSA 2.0 steps for developers."
pubDate: 2026-12-03T21:30:00
heroImage: "https://images.unsplash.com/photo-1563986768609-322da13575f3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["security", "ai", "developer", "how-to", "tutorials"]
noindex: false
---

On December 2, 2026, the National Security Agency told owners of National Security Systems to immediately accelerate their move to post-quantum cryptography. The trigger was recent discoveries disclosed by frontier AI companies that affect some cryptographic systems already in use. A joint statement with CISA and the White House Office of the National Cyber Director said the advances do not present an immediate and widespread threat. Tech firms including Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a rare joint call supporting the guidance and urging organizations to accelerate the migration as soon as possible.

This is not a full break of current encryption. It is a call to treat harvest-now-decrypt-later risk and new AI-assisted findings as reasons to start the practical work now. NIST finalized ML-KEM (FIPS 203) and ML-DSA (FIPS 204) in 2024. The NSA’s CNSA 2.0 suite uses ML-KEM-1024 and ML-DSA-87 for national security systems. New acquisitions must support the suite by 2027; legacy systems phase out by the end of 2030.

For Android and Google developers the same inventory and hybrid steps apply to APIs, Firebase backends, and any long-lived data you protect today. See our earlier note on [Anthropic’s lattice findings](/blog/anthropic-lattice-cryptography-post-quantum-security/) for the research context.

![Server racks in a data center with blue lighting](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Why the warning matters now

Adversaries already collect encrypted traffic to decrypt later if quantum computers or new algorithms succeed. The NSA advisory (PP-26-4956, Immediate Actions to Push Toward Post-Quantum) lists six ordered steps that deliver interim risk reduction without waiting for a complete hardware refresh. TLS is the highest-reach target because most internet-facing services use it.

The advisory specifically flags elliptic curves other than P-384 or P-521, EdDSA, and deprecated Diffie-Hellman groups. Cryptographers noted this effectively covers common 256-bit curves such as P-256, X25519, and Ed25519. Hybrid key exchange (classical + ML-KEM) is the practical bridge while you finish the full transition.

## Step 1: Inventory where cryptography is used

List every system that establishes keys, signs data, or issues certificates. Include:

- TLS, IPsec, and SSH
- PKI and X.509 certificates
- Code signing and firmware validation
- Wi-Fi and identity credentials

For each entry record the algorithm, key size or curve, product version, patch level, and owner. Flag systems that protect data needing long-term confidentiality, that face the internet, or that other services depend on. Tools that generate a cryptographic bill of materials help, but a simple spreadsheet is enough to start.

Prioritize the flagged systems first. This list becomes the target for every later step.

## Step 2: Move TLS to 1.3 with approved profiles

Identify TLS servers and load balancers from the inventory. Upgrade them to TLS 1.3 where possible. Enable post-quantum or hybrid key exchange settings when the software supports them (IETF RFC 10024 covers hybrid mechanisms). Remove weaker elliptic-curve and deprecated Diffie-Hellman options from the preference list.

Where TLS 1.3 is not available, use TLS 1.2 with CNSA 1.0 algorithms (P-384 or RSA-3072) and record those servers in the mitigation plan. Validate the configuration after the change. Many cloud load balancers and reverse proxies already expose hybrid ML-KEM groups; turn them on and test client compatibility.

![Close-up of a laptop keyboard with a physical padlock resting on it](https://images.unsplash.com/photo-1614064641938-3bbee52942c7?auto=format&fit=crop&w=800&q=80)

## Step 3: Stand up PQC certificate authorities

You need roots of trust that can issue and validate certificates using the new algorithms. If you run your own CA, plan the hierarchy for ML-DSA signatures. If a provider manages it, confirm they support CNSA 2.0 or hybrid issuance. When updating classical roots, verify they use at least 3072-bit RSA or P-384. Some legacy systems still require 2048-bit RSA temporarily; isolate those cases.

## Step 4: Replace certificates and re-sign software

Review every X.509 certificate, trust chain, and signing process. Reissue certificates that rely on deprecated algorithms. Re-sign software, firmware, and update packages with approved algorithms as new hardware allows. Install the vendor updates that teach systems to recognize the new signatures. Track ownership so renewals stay aligned. Any credential that cannot be updated goes into the mitigation plan.

## Step 5: Update products to enable PQC

Apply software and firmware updates that unlock post-quantum algorithms. For products without updates, ask the vendor about readiness timelines and include the answer in procurement decisions. Prioritize internet-facing and widely shared infrastructure. Test in a staging environment first, then configure the product to use only the approved profile. Do not leave classical defaults active after the upgrade.

## Step 6: Triage what cannot be upgraded

Some systems will stay on older cryptography for a while. Isolate them (network segmentation, restricted traffic paths). Create a simple plan of action that lists the product, the weak algorithm, the business impact, and the path forward (hardware refresh or compensating controls). Deploy live traffic detection tuned for residual weak cryptography so you can verify that changes are working.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/O4jvfNaQkf8"
    title="V1a: Post-quantum cryptography (Kyber and Dilithium short course)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for Android and Google developers

Google already deploys hybrid post-quantum TLS in Chrome and on many of its services. Android 17 includes ML-DSA support for APK signing, Verified Boot, and Keystore on capable hardware, but default-on PQC key exchange is still opt-in in Conscrypt. For apps that open their own TLS connections, consider Cronet or a library that bundles a modern TLS stack supporting X25519MLKEM768.

For Firebase or Google Cloud backends, enable hybrid key exchange on load balancers where available and confirm certificate chains. Long-lived data (backups, signed tokens, firmware) needs the inventory treatment above. Cryptographic agility—the ability to swap algorithms without a full redesign—reduces future cost.

## Conclusion

The December 2026 NSA advisory and the supporting statements from CISA, the White House, and major technology companies treat the combination of quantum risk and new AI findings as a reason to accelerate, not to wait. No public document claims an immediate widespread break of deployed cryptography. The concrete work is the six steps: inventory, TLS 1.3 with hybrid or strong classical profiles, PQC roots, certificate and signing updates, product upgrades, and isolation plus monitoring for the rest.

Start with the inventory this week. The rest of the plan becomes clearer once you can see the algorithms you actually use. Official timelines still point to 2027 for new national-security acquisitions and 2030 for legacy phase-out; the new guidance simply says the window for easy migration is shorter than those dates alone suggest.

## Sources

- [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4020000/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-national/) — NSA, December 2, 2026
- [Immediate Actions to Push Toward Post-Quantum (PP-26-4956)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) — NSA Cybersecurity Advisory
- [Joint statement on AI discoveries and cryptography](https://www.cisa.gov/news-events/alerts/2026/12/02/joint-statement-ai-discoveries-cryptography) — NSA, CISA, ONCD
- [NIST Post-Quantum Cryptography Standards](https://csrc.nist.gov/projects/post-quantum-cryptography) — NIST
- [FIPS 203 ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) and [FIPS 204 ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) — NIST
- [V1a: Post-quantum cryptography (Kyber and Dilithium short course)](https://www.youtube.com/watch?v=O4jvfNaQkf8) — Cryptography 101 on YouTube
