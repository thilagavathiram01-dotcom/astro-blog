---
title: "How Google NMR Agents Decode Molecular Structures"
description: "Step-by-step guide to Google Research's agentic NMR system that elucidates molecular structures from spectra using Gemini 4 Argon and Antigravity."
pubDate: 2026-12-24T16:00:00
heroImage: "https://images.unsplash.com/photo-1758685848587-7bc7487b6e85?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "ai"]
noindex: false
---

Chemists spend hours matching NMR spectra to possible molecular structures. One formula can match millions of isomers. Google Research just released a scientist-guided AI system that solves 95 percent of a tough 20-problem benchmark on the first try.

The system pairs Gemini 4 Argon agents with rule-based chemistry checks, 3D simulation, and Antigravity’s teamwork harness. It never looks up external databases. Researchers can rebuild a version by feeding the technical report into Antigravity.

This guide walks through how the pipeline works, what the results show, and how to start reproducing it.

## Why NMR Structure Elucidation Is Hard

Nuclear Magnetic Resonance spectroscopy measures how atomic nuclei respond to magnetic fields. The resulting peaks reveal chemical environments and connectivity. Turning those peaks into an exact 2D structure and 3D shape is the inverse problem.

Close isomers often produce nearly identical spectra. Overlapping signals and prediction error hide the small differences that distinguish them. Experienced chemists still need extra 2D experiments for complex molecules.

Direct single-pass models struggle here because they cannot verify candidates against simulated spectra. The new system closes that loop.

![Scientists in lab coats examining test tubes in a chemistry laboratory](https://images.unsplash.com/photo-1758685848587-7bc7487b6e85?auto=format&fit=crop&w=800&q=80)

## How the Agentic Pipeline Works

The system runs entirely offline from the formula and experimental 1D ¹H and ¹³C data. It rests on five pillars described in the December 23, 2026 Google Research post and the accompanying arXiv paper.

Strict chemistry rules enforce valid 2D connectivity and 3D geometry at every step. Automated tools reject impossible configurations before simulation begins.

An agents team proposes dozens to hundreds of candidate layouts and shapes. Each candidate is scored by a multi-layer simulator that combines physics, cheminformatics libraries, and the open NMRNet model built on Uni-Mol. The simulator predicts the spectrum and measures how closely it matches the experimental data.

Adversarial critic agents then inspect mismatches. They flag errors, adjust bonds or geometry, and send the candidate back for another verification round. The loop runs up to four repair cycles.

Final chemical-reasoning judges apply checks for symmetry, signal overlap, and laboratory conditions. The output is a ranked list of structures with proposed stereochemistry and an auditable evidence trail.

An interactive workbench built with Gemini 4 Argon lets chemists compare close isomers side by side and see exactly which peaks decide the ranking.

![Colorful molecular model of a chemical compound on a dark surface](https://images.unsplash.com/photo-1603126857599-f6e157fa2fe6?auto=format&fit=crop&w=800&q=80)

## Benchmark Results from Official Sources

Google tested the agents team of Gemini 4 Argon against a single Argon agent, GPT-6 Astra, Gemini 4 Carbon, Claude Opus 5.5, and Gemini 4 Neon. The benchmark contains 20 curated experimental problems drawn from the public NMRBank dataset and verified against their source papers. Half were chosen because the single agent found them difficult.

The agentic system achieved 95 percent top-1 exact match (19 of 20) and 100 percent top-3. Mean Morgan Tanimoto similarity reached 0.98. That nearly doubles the single-agent baseline and exceeds the other frontier models tested.

An ablation on Gemini 4 Argon shows both pieces matter: a single agent with the NMR verifier scored 65 percent; the agents team without the verifier scored 35 percent. The combination is required for the full lift.

All numbers come directly from the Google Research announcement and the technical report “Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data.”

## Reproduce It with Antigravity Teamwork

Google released the reference specification, benchmark dataset, and Antigravity Teamwork guides in the paper’s supplementary information. Researchers can regenerate a variant of the pipeline on their own machines.

1. Open Google Antigravity and enable the Science plugin or load the technical report.
2. Invoke the /teamwork harness so multiple Gemini 4 Argon agents collaborate on candidate generation, simulation, and critique.
3. Supply the molecular formula and the experimental 1D peak lists.
4. Let the agents run the verification loop. Review the ranked candidates and evidence trail in the interactive workbench.
5. For remaining close isomers, use the simulated 2D correlations (COSY, HSQC, HMBC, NOESY) to plan a focused follow-up experiment.

The pipeline queries no spectral libraries, PubChem, or other external registries. Everything stays grounded in chemistry rules and forward simulation.

If you already use Antigravity for cheminformatics workflows, pair this NMR system with the earlier agentic skills described in our [agentic cheminformatics guide](/blog/agentic-cheminformatics-google-antigravity-guide/).

## Tips for Chemists and Developers

Start with pure, single-compound samples. The benchmark used published open-access data for pure compounds only.

Keep the verification loop enabled. Removing the critic agents or the simulator drops accuracy sharply, as the ablation demonstrates.

Use the evidence trail. The ranked output includes the specific spectral features that separate winning candidates from near-misses. That transparency helps chemists trust and refine results.

For production lab use, treat the system as a high-quality hypothesis generator. Confirm top candidates with orthogonal methods or a targeted 2D experiment before committing to synthesis.

Monitor token and compute cost. Multi-agent loops with repeated simulation are more expensive than a single forward pass, but the accuracy gain on hard problems is large.

## Conclusion

Google’s agentic NMR system shows how multi-agent reasoning plus physical verification can solve a classic inverse problem that single models still miss. On a deliberately hard 20-compound set it reaches 95 percent top-1 accuracy without any database lookup.

Researchers can begin reproducing the approach today with the published technical report and Antigravity’s teamwork features. The same pattern—propose, simulate, critique, rank—applies to other structure-elucidation and materials tasks where verification is possible.

## Sources

- Google Research: Transforming raw NMR spectra into precise molecular structures (23 December 2026) — https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/
- Technical report: Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data (arXiv:2612.28288)
- Google DeepMind: Agentic cheminformatics with Google Antigravity (related prior work)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/afQqqcmLUWw"
    title="Accelerating cheminformatics with Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
