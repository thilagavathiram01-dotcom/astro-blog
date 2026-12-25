---
title: "How Gemini Agents Decode Molecular Structures from NMR Data"
description: "Step-by-step guide to Google Research's Gemini 4 Argon agent team that solves NMR structure elucidation at 95% top-1 accuracy using Antigravity."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1603126857599-f6e157fa2fe6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "gemini", "google", "developer"]
noindex: false
---

Chemists spend hours or days matching NMR peaks to possible structures. A single molecular formula can map to millions of isomers, and overlapping signals make the puzzle harder. Google Research just showed a practical fix: a multi-agent system built on Gemini 4 Argon that reads raw experimental NMR data and proposes the correct 2D connectivity plus 3D shape without looking up external databases.

On a 20-compound benchmark drawn from public NMRBank data, the agent team scored 95% exact top-1 matches (19 of 20) and 100% when the right answer was allowed anywhere in its top three candidates. Mean Morgan Tanimoto similarity reached 0.98. That nearly doubles the single-agent Gemini 4 Argon baseline and beats the other frontier models Google tested.

![Colorful molecular model on black background](https://images.unsplash.com/photo-1603126857599-f6e157fa2fe6?auto=format&fit=crop&w=800&q=80)

## Why single models struggle with NMR

Direct prediction models that output one structure in a single shot fail on hard cases. Close isomers produce almost identical spectra. Small prediction errors or overlapping peaks hide the differences that matter. Experienced chemists often need extra 2D experiments to resolve them.

The new system avoids that trap by combining three layers that stay inside the agent loop: strict chemistry rules, physics-informed spectral simulation, and adversarial critic agents that force fixes and re-tests. Everything runs without web searches or chemical-registry lookups.

## How the five-pillar pipeline works

Google describes the system as scientist-guided and built on five pillars:

1. **Strict chemistry rules.** Automated checks reject any candidate that violates valence, geometry, or stereochemistry constraints before it advances.
2. **AI teamwork and simulated testing.** A team of Gemini 4 Argon agents proposes dozens to hundreds of 2D layouts and 3D conformers. A multi-layer simulator (physics principles + cheminformatics libraries + the open NMRNet model built on Uni-Mol) predicts each candidate’s 1D and 2D spectra and scores the match against the experimental data.
3. **Self-correcting critic agents.** An adversarial review team looks for mismatches, flags specific bond or geometry problems, applies targeted repairs, and sends the candidate back through the loop (up to four repair cycles in the evaluated setup).
4. **Final safeguards and evidence.** Chemical-reasoning judges run symmetry, overlap, and solvent checks, then produce a ranked list with an auditable evidence trail.
5. **Interactive workbench.** Built with Gemini 4 Argon, the interface lets chemists explore spectra, test their own structures, and see exactly which peaks separate the top candidates.

The orchestration uses Antigravity’s `/teamwork` multi-agent harness. Researchers can regenerate the full pipeline on a standard laptop by feeding the technical report into Antigravity and running Teamwork.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/afQqqcmLUWw"
    title="Accelerating cheminformatics with Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Reproduce it yourself in Antigravity

You do not need to rebuild the simulator from scratch. Follow these steps:

1. Install the Antigravity app from the official site and sign in.
2. Enable the Science plugin or load the technical report (arXiv 2612.28288) as context.
3. Start a session and invoke `/teamwork` with a prompt that includes the molecular formula, the experimental 1D (and any available 2D) NMR peak lists, solvent, and the instruction to run the full NMR elucidation pipeline with chemistry validators, NMRNet simulation, critic agents, and a ranked evidence trail.
4. Review the ranked candidates and the workbench view that highlights discriminating peaks.
5. Export the top SMILES or 3D coordinates for synthesis or further modeling.

The system already incorporates open tools such as NMRNet (Uni-Mol) and standard cheminformatics libraries, so the main work is orchestration and verification rather than new model training.

For related agentic chemistry workflows already available today, see our guide to [Cheminformatics Skills in Google Antigravity](/blog/agentic-cheminformatics-google-antigravity-guide/).

![Scientists working at computers in a laboratory](https://images.unsplash.com/photo-1766297247924-6638d54e7c89?auto=format&fit=crop&w=800&q=80)

## Benchmark details and limits

The 20 problems came from the public NMRBank dataset (18 of them also in NMRGym’s held-out set). Half were chosen because a single Argon agent struggled; the rest were randomly sampled. All were verified against their original PubMed Central papers. The agent team outperformed single Gemini 4 Argon (50%), Gemini 4 Neon, Gemini 4 Carbon, Claude Opus 5.5, and OpenAI GPT-6-Astra on the same set.

An ablation showed both multi-agent coordination and the verifier matter: an agent team without the verifier dropped to 35%, while a single agent plus verifier reached 65%. The test is small and partly curated, so real-world performance on noisier or incomplete spectra will vary. The output is still a ranked hypothesis that needs experimental confirmation.

## Practical tips for researchers

- Supply clean peak lists and the exact solvent. Ambiguous or unassigned peaks reduce ranking quality.
- Ask for the evidence trail on every top candidate so you can see which peaks decided the ranking.
- Use the interactive workbench to test your own manual proposals against the same simulator.
- Treat the top-1 result as a strong starting point for synthesis planning, not a final structure until you run confirmatory experiments.
- Combine this NMR pipeline with the existing Mass Spec or Cheminformatics Skills when you have multiple analytical techniques.

## Conclusion

Google Research’s agent team moves NMR structure elucidation from a slow expert puzzle to a reproducible, auditable loop that can run on a laptop. The 95% top-1 and 100% top-3 numbers on a hard public benchmark show that pairing Gemini 4 Argon agents with strict chemistry rules and physics-informed simulation works. Researchers can already regenerate the system inside Antigravity’s `/teamwork` feature and start testing it on their own spectra.

## Sources

- Google Research, “Transforming raw NMR spectra into precise molecular structures,” 23 December 2026: https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/
- Technical report: “Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data,” arXiv 2612.28288: https://arxiv.org/abs/2612.28288
- Google Research blog on Antigravity /teamwork: https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/
- NMRNet paper: https://doi.org/10.1038/s43588-025-00783-z
- Uni-Mol: https://openreview.net/forum?id=6K2RM6wVqKu
