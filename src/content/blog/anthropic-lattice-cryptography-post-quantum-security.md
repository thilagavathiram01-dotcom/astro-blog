---
title: "What Anthropic’s Lattice Findings Mean for Post-Quantum Security"
description: "Anthropic’s Claude found a theoretical quantum algorithm for ML-KEM and ML-DSA. Learn what it means and how to prepare."
pubDate: 2026-12-01T09:30:00
heroImage: "https://images.unsplash.com/photo-1768839722988-91767bb82b10?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "security", "how-to"]
noindex: false
---

On 30 November 2026 Anthropic published four theoretical papers on lattice cryptography. The results come from unreleased Claude models. They describe a quantum algorithm that, in theory, solves certain math problems behind the NIST post-quantum standards ML-KEM and ML-DSA faster than earlier methods—but only for key sizes far larger than any in real use.

The company stated the findings have no practical consequences for today’s security systems. Independent cryptographers reached the same conclusion. This guide explains the results, what they do not change, and the concrete steps you can take to stay ready for post-quantum cryptography.

## What Anthropic Actually Published

Lattice cryptography protects data with hard math problems that even quantum computers are expected to find difficult. NIST selected two lattice-based algorithms as primary post-quantum standards: ML-KEM (FIPS 203) for key encapsulation and ML-DSA (FIPS 204) for digital signatures. Both rely on structured lattices called module lattices.

Anthropic released four papers. The headline result is a quantum algorithm that runs in quasi-polynomial time for certain module-lattice problems when key sizes become extremely large. For the parameter sets actually used in ML-KEM and ML-DSA, the method remains dramatically slower than the best known classical attacks. Anthropic tested whether the technique could be extended into a practical attack on widely deployed schemes and found that it could not.

The company also noted that the other three papers raise its overall confidence in unstructured lattices. Results were shared in draft form with outside cryptographers and the US government before publication. A Lean 4 formalization of the proofs is available on GitHub so others can verify the mathematics.

![Padlock and keys on a computer keyboard representing data protection](https://images.unsplash.com/photo-1768839722988-91767bb82b10?auto=format&fit=crop&w=800&q=80)

## Why This Is Not a Break of Current Encryption

Anthropic described the main algorithm as relevant only for key sizes much larger than those used in reality. At practical sizes the attack is slower than existing methods. The Cryptography Incident Review Group (CIRG), a group of independent cryptographers who reviewed the draft, stated that when applied to the NIST structured-lattice standards the new algorithm still requires vastly more computation than the best previously known attacks.

Cloudflare and other operators that have already deployed hybrid post-quantum TLS confirmed the same point: the research is purely theoretical and does not impact the security of deployed systems. No quantum computer large enough to run the algorithm exists, and even then the resource requirements for real key sizes remain prohibitive.

Anthropic continues to regard ML-KEM and ML-DSA as two of the strongest public-key algorithms available. The results lower long-term confidence in structured lattices as a limited signal that future improvements might appear, but they do not invalidate the standards today.

## How to Read the Findings for Your Systems

Start by confirming which post-quantum algorithms your organization already uses or plans to use. Many TLS libraries now offer hybrid modes that combine classical ECDH with ML-KEM. These hybrids remain unaffected by the theoretical result.

Next, check the exact parameter sets. ML-KEM-512, ML-KEM-768 and ML-KEM-1024 all use key sizes far below the regime where the new algorithm becomes interesting. The same holds for the ML-DSA signature variants. If your deployment stays within the FIPS-approved parameter sets, the practical security level is unchanged.

Then review crypto-agility. Systems that can swap algorithms without rewriting applications handle future research more easily. NIST and the CIRG both recommend continuing the transition to post-quantum cryptography while keeping the ability to switch if any method later shows a practical weakness.

![Smartphone showing a security lock icon on a desk](https://images.unsplash.com/photo-1584433144859-1fc3ab64a957?auto=format&fit=crop&w=800&q=80)

## Practical Steps to Prepare

1. Inventory your public-key cryptography. List every place you use RSA, ECDSA, ECDH or the new ML-KEM / ML-DSA algorithms. Include TLS, code signing, JWT, SSH and VPN.

2. Prefer hybrid constructions for new deployments. A hybrid key exchange that runs both classical and lattice algorithms side by side protects against unknown classical breaks and against future quantum improvements.

3. Enable crypto-agility in libraries and protocols. Choose stacks that let you update algorithm identifiers and key sizes without application changes. Test the update path now so it works under pressure later.

4. Monitor NIST and CIRG statements. NIST continues to maintain the FIPS documents. CIRG has published its initial assessment and will likely comment on further analysis. Treat those documents as primary sources.

5. Test your migration on non-production traffic. Many CDNs and load balancers already support hybrid post-quantum TLS. Run a controlled experiment, measure handshake size and latency, and confirm clients negotiate correctly.

6. Document the decision. Record which parameter sets you use, why you chose hybrid or pure post-quantum, and how you will respond if a future paper changes the risk assessment. This record helps auditors and future engineers.

![Server rack with network cables in a data center](https://images.unsplash.com/photo-1680992046626-418f7e910589?auto=format&fit=crop&w=800&q=80)

## What Developers Should Watch Next

The papers are theoretical. Future work may tighten the constants or extend the technique. Because the results were found with AI models and then formalized, expect more groups to examine the same problems. Open review is the correct response.

Unstructured-lattice constructions received a boost in confidence from the companion papers. If you design long-lived systems, keep unstructured options on the evaluation list even if they are less efficient today.

For Android and mobile developers the same advice applies. Android 17 and later versions include stronger platform protections, but application-level cryptography still needs the same hybrid and agility properties. See our earlier guide on [Android 17 advanced protection features](/blog/android-17-advanced-protection-six-features/) for related platform controls.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/vqY8JJTkRNE"
    title="How lattice encryption works"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Anthropic’s lattice results are a genuine mathematical advance discovered with Claude. They do not break ML-KEM or ML-DSA at the sizes used today, and they do not threaten classical cryptography. The responsible response is the one Anthropic and CIRG both recommend: continue the migration to post-quantum cryptography, prefer hybrid constructions, and keep systems agile enough to switch algorithms if future research requires it.

Start the inventory and hybrid test this week. The mathematics may stay theoretical for years, but the engineering work of preparation does not.

## Sources

- Anthropic announcement on X, 30 November 2026
- Cryptography Incident Review Group, Initial Assessment of Anthropic’s Findings on Lattice Cryptography, 30 November 2026
- Cloudflare Blog, Post-quantum cryptography is still safe, 1 December 2026
- NIST FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA)
- Anthropic formal-math repository on GitHub
