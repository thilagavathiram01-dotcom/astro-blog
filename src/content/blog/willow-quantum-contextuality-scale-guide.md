---
title: "Willow Proves Quantum Contextuality at Scale"
description: "Google's Willow processor wins the magic square game 98.3% of the time, beating classical limits and testing contextuality up to 105 qubits."
pubDate: 2026-11-30T15:00:00
heroImage: "https://images.unsplash.com/photo-1728042153273-8f9eefe78590?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["google", "ai", "developer"]
noindex: false
---

Google Quantum AI published research on the cover of *Science* on November 19, 2026, showing that quantum contextuality survives at scale on the Willow processor. The 105-qubit chip won a coordination game at a rate impossible for classical strategies and completed tasks across its full qubit array.

Contextuality means a measurement outcome can depend on which other compatible measurements run at the same time. Properties are not fixed in advance. This differs from entanglement, which often receives more attention as the source of quantum advantage. Theory suggests contextuality may power certain quantum algorithms. Earlier demonstrations used only a few particles. Willow tested whether the effect holds in larger systems.

## The Magic Square Game Result

The team ran the Mermin-Peres magic square game on Willow. Two players receive a row and a column from a 3	imes3 grid. They must fill their line so each row multiplies to +1 and each column multiplies to −1. They win if their answers match at the shared square. Any pre-written classical table succeeds on at most eight of the nine possible assignments, or 88.9% of rounds.

Willow used two shared Bell pairs and measured according to a prearranged plan. The team executed each of the nine input pairs 100,000 times, for a total of 900,000 rounds. The qubits won 98.30% ± 0.0001 of the rounds. Noise caused roughly one loss in sixty. The result exceeds the classical ceiling by a statistically significant margin.

![Close-up of a computer chip under blue lighting](https://images.unsplash.com/photo-1728042153273-8f9eefe78590?auto=format&fit=crop&w=800&q=80)

## Measuring Contextuality with a Bell-Kochen-Specker Inequality

The researchers also quantified contextuality with a Bell-Kochen-Specker inequality. The test produces a single number χ. Any non-contextual model with predetermined outcomes scores at most 4. Quantum theory allows up to 6. The inequality is state-independent, so it probes the hardware rather than a specially prepared input state.

Measuring it required sequencing row and column products on the same qubits without disturbing them. An ancilla qubit recorded intermediate results. The team performed 540 measurements in sequence and repeated the sequence 1,000 times. Willow returned χ = 5.590 ± 0.008. The score sits well above the classical bound and 7% below the quantum maximum.

## Scaling to Larger Systems

Two further experiments checked whether contextuality persists as the number of qubits grows. In the GHZ parity game, up to 71 players share one entangled GHZ state. Each receives a one-bit question and returns a one-bit answer. The parity of the answers must match a rule set by the questions. The best classical strategy starts at 75% for three players and approaches 50% as more players join. A shared GHZ state wins every round in theory.

Willow stayed above the classical bound at every size tested up to 71 qubits. The team also confirmed genuine multipartite entanglement across 45 qubits. Noise reduced the win rate with each added qubit, yet the quantum strategy retained its advantage.

A separate shallow-circuit task solved a two-dimensional hidden linear function problem. The circuit depth stayed fixed while the grid grew. Willow ran the problem on grids of up to 105 qubits, occupying the entire chip. Success probability remained above the estimated classical bound of 0.5 even at full scale. These bounded-resource separations do not claim unconditional quantum advantage over unrestricted classical computers. They show that contextuality produces measurable performance gaps on current hardware when classical strategies face similar resource limits.

![Rows of electronic circuit boards in a research facility](https://images.unsplash.com/photo-1781330169795-9d98a072ca1f?auto=format&fit=crop&w=800&q=80)

## Why These Tests Matter for Hardware

Randomized benchmarking can miss coherent phase drifts and systematic errors. Contextuality tasks demand exact multi-qubit coordination. Small deviations in control or crosstalk drop the success rate below the classical line. The researchers note that these games therefore serve as sensitive diagnostics. They help identify hardware imperfections that other methods overlook.

Google released the experimental data and code through Zenodo and the ReCirq library. Independent groups can reproduce the circuits and compare results on other processors. The work builds on earlier Willow results, including magic-state cultivation that reduced certain errors by roughly 40 times.

## Practical Takeaways for Developers and Researchers

1. Treat contextuality tests as additional benchmarks when evaluating quantum hardware. They expose error sources that random circuits may hide.
2. Review the open-source implementations in ReCirq if you work with superconducting qubits or error-mitigation techniques.
3. Follow the Science paper and the Google Research blog for the exact circuit parameters and statistical details.
4. Combine these results with ongoing error-correction progress. Willow previously demonstrated error rates that improve as the code distance increases.

For developers building AI applications on classical hardware today, Google continues to expand Gemini model access. One recent guide covers [adding Gemini 4 Carbon to Android apps with Firebase AI Logic](/blog/add-gemini-4-carbon-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1RPbQgd2qWI"
    title="Demonstrating quantum contextuality at scale on the Willow processor | Google Quantum AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Willow’s results show that quantum contextuality is measurable and useful at the scale of a 105-qubit superconducting processor. The chip cleared classical limits in the magic square game, scored 5.59 on a contextuality inequality, and maintained advantage in coordination tasks up to its full size. These experiments supply both a new diagnostic for hardware and concrete evidence that a deeper quantum resource survives the noise of current devices. Further work on error correction and algorithm design will determine how far that resource can be pushed toward practical applications in chemistry and materials science.

**Sources**

- Google Research blog: “A game you cannot win unless you have a quantum computer,” November 19, 2026.
- *Science* paper: “Quantum-classical separation in bounded-resource tasks arising from measurement contextuality,” Vol. 394, Issue 6826, pp. 870–874, DOI: 10.1126/science.aec3042.
- Google Quantum AI YouTube video: “Demonstrating quantum contextuality at scale on the Willow processor.”
