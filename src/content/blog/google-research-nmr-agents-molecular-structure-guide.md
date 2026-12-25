---
title: "How Google Agents Solve NMR Structures at 95% Accuracy"
description: "Guide to Google Research's multi-agent Gemini 4 Argon system that turns raw NMR spectra into exact molecular structures with 95% top-1 accuracy."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1603126857599-f6e157fa2fe6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "ai", "google", "developer", "tutorials"]
noindex: false
---

Chemists spend hours or days matching NMR peaks to possible molecules. One formula can match millions of structures. Overlapping signals make the puzzle harder. Google Research just showed a multi-agent system that solves 19 of 20 such problems on the first try.

The system uses Gemini 4 Argon agents inside Antigravity’s /teamwork harness. It pairs strict chemistry rules with physics-based spectrum simulation. No external database lookups are needed. On a 20-compound benchmark it reached 95% top-1 exact match and 100% when the correct answer could sit anywhere in the top three. Mean Morgan Tanimoto similarity hit 0.98.

![Laboratory glassware and equipment on a bench](https://images.unsplash.com/photo-1742137587510-389de3549208?auto=format&fit=crop&w=800&q=80)

## Why single-pass models fail on hard NMR problems

A single large language model can propose a structure. It cannot reliably check whether the simulated spectrum matches the measured one. Close isomers produce almost identical peaks. Small prediction errors hide the decisive differences.

Google’s 20-problem set was built to stress this weakness. Half the problems came from cases where a single Gemini 4 Argon agent already failed. The rest were random samples from the public NMRBank database (18 of them also in NMRGym’s held-out set). Standalone models scored between 50% and 80% exact match. A lone Argon agent managed only 50%.

The agent team nearly doubled that baseline. Ablation tests showed both the multi-agent loop and the NMR verifier were required. Single agent plus verifier reached 65%. Agents without the verifier dropped to 35%.

## How the five-pillar pipeline works

The system stays fully self-contained. It never queries PubChem or spectral libraries. Five interlocking pieces keep candidates chemically valid and spectroscopically consistent.

### 1. Strict chemistry rules

Automated checks reject invalid connectivity, impossible stereochemistry, and broken 3D geometry before any spectrum is simulated. Only molecules that obey basic valence and geometric constraints survive.

### 2. Multi-agent simulation loop

Teams of Gemini 4 Argon agents generate dozens to hundreds of candidate 2D graphs and 3D conformers. A multi-layer simulator then predicts the expected ¹H and ¹³C spectra. The simulator combines:

- Physics principles for chemical shifts and couplings
- Cheminformatics libraries for structure handling
- Open neural models, including NMRNet built on Uni-Mol

Each candidate receives a score that measures how closely the predicted peaks match the experimental data.

### 3. Adversarial critic agents

A separate team of critic agents hunts for mismatches. When a peak or coupling looks wrong they propose a targeted bond edit or conformation change and send the molecule back into the simulation loop. The cycle repeats until the residual error falls below threshold.

### 4. Final chemical-reasoning judges

Before ranking, additional judges account for molecular symmetry, signal overlap, and typical laboratory solvent effects. The output is an ordered list of structures plus an auditable evidence trail that shows which peaks drove the ranking.

### 5. Interactive workbench

The same Gemini 4 Argon model powers a workbench where a chemist can drop in a custom structure, overlay experimental and predicted spectra, and zoom in on the exact atoms that separate two close isomers.

![3D molecular model of ATP](https://images.unsplash.com/photo-1777877714195-b7bad9c6ad85?auto=format&fit=crop&w=800&q=80)

## Benchmark numbers you can trust

All figures come from the official Google Research blog and the accompanying arXiv technical report (2612.28288).

- Top-1 exact match: 95% (19/20)
- Top-3 exact match: 100% (20/20)
- Mean Morgan Tanimoto similarity: 0.98
- Forward simulation error: 0.101–0.168 ppm mean absolute error on non-labile ¹H shifts across four datasets

Comparison models on the same set:

- Gemini 4 Neon: 80%
- Claude Opus 5.5: 75%
- Gemini 4 Carbon: 75%
- GPT-6-Astra: 55%
- Single Gemini 4 Argon: 50%

The test is small and deliberately hard. Google selected half the problems because the single agent already struggled. Results are therefore a lower bound on easier routine cases.

## How researchers can reproduce the pipeline

The technical report, benchmark dataset, and Antigravity Teamwork guides are released with the paper. Researchers feed the report into Google Antigravity, enable the /teamwork harness, and pair builder agents with an independent verifier. The entire system can run on a standard laptop. No proprietary databases or cloud-only tools are required.

This continues the pattern seen in other Antigravity science skills. See our earlier guide on [agentic cheminformatics with Google Antigravity](/blog/agentic-cheminformatics-google-antigravity-guide/) for the broader tooling approach.

## Practical tips for chemistry teams

- Start with the released reference specification rather than re-implementing the simulator from scratch.
- Use the interactive workbench to inspect the two or three closest isomers; the decisive peak differences are usually small (0.045–0.069 ppm on ¹H).
- Treat the top-1 structure as a high-confidence hypothesis, not a final assignment, until a chemist confirms the key cross-peaks.
- For novel compounds the system still needs no external library; the verifier works from physics and chemistry rules alone.
- Combine with existing 2D NMR experiments only for the remaining ambiguous cases the agents flag.

## Limitations to keep in mind

The benchmark contains only 20 pure compounds. Performance on mixtures, impure samples, or very large natural products is not yet reported. Stereochemistry assignment still benefits from human review on the closest isomers. The paper notes that localized parity analysis can separate isomers whose global shift errors differ by only a few hundredths of a ppm, but final confirmation remains a chemist’s decision.

## Conclusion

Google Research’s agent team turns the classic NMR inverse problem into a closed loop of proposal, physics-based verification, and adversarial critique. On a deliberately difficult 20-compound set it delivered 95% top-1 accuracy without any database lookup. The full pipeline, including Antigravity guides, is public. Chemistry groups that already use Antigravity can begin testing the system today on their own spectra.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/afQqqcmLUWw"
    title="Accelerating cheminformatics with Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Research blog: Transforming raw NMR spectra into precise molecular structures (23 December 2026)
- arXiv: Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data (2612.28288)
- Google DeepMind: Agentic cheminformatics with Google Antigravity
