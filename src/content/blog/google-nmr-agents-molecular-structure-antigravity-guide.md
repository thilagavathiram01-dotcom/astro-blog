---
title: "How to Reproduce Google NMR Agents in Antigravity"
description: "Step-by-step guide to rebuild Google Research's 95% accurate NMR structure elucidation agents using Gemini 4 Argon and Antigravity Teamwork."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1656331797721-b593b8f00297?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer"]
noindex: false
---

Chemists spend hours matching NMR spectra to molecular structures. A single wrong bond can derail a drug candidate. On 23 December 2026 Google Research published a multi-agent system that solves this on a 20-compound benchmark with 95% top-1 exact match and 100% top-3. The system runs on Gemini 4 Argon inside Antigravity’s /teamwork harness. You can reproduce a version on a standard laptop.

The pipeline never looks up external chemical databases. It proposes candidates, simulates their spectra with physics and open models, and has critic agents flag mismatches. This loop nearly doubles single-agent performance.

![White molecular structure 3D render](https://images.unsplash.com/photo-1656331797721-b593b8f00297?auto=format&fit=crop&w=800&q=80)

## Why single models fall short

A molecular formula can map to millions of isomers. Overlapping peaks hide small differences. Direct prediction models that emit one structure without verification struggle on the hardest cases. Google’s benchmark deliberately included problems where a single Gemini 4 Argon agent scored only 50%.

The agent team reaches 95% (19 of 20) top-1 exact match and places the correct structure in its top three every time. Mean Morgan Tanimoto similarity is 0.98. It outperforms the single Argon agent, Gemini 4 Neon, Gemini 4 Carbon, Claude Opus 5.5 and GPT-6-Astra on the same set.

The lift comes from both multi-agent reasoning and the NMR verifier. Ablation results show a single agent with the verifier at 65% and an agent team without the verifier at 35%.

## How the system works

Five pillars keep errors low:

1. Strict chemistry rules. Automated checks reject any molecule that violates valence, geometry or stereochemistry constraints.
2. AI teamwork and simulated testing. Agents generate dozens to hundreds of 2D layouts and 3D shapes. A multi-layer simulator (physics, cheminformatics tools, coding libraries and the open NMRNet model built on Uni-Mol) predicts spectra and scores the match to experimental data.
3. Self-correcting critics. An adversarial team spots mismatches between simulated and measured peaks, proposes bond or geometry fixes, and sends the candidate back through the loop (up to four repair cycles in the evaluated system).
4. Final chemical-reasoning judges. They account for symmetry, signal overlap and lab conditions, then produce a ranked list with an auditable evidence trail.
5. Interactive workbench. Built on Gemini 4 Argon, it lets chemists compare close isomers side-by-side and see exactly which peaks decide the ranking.

The system uses 1D ¹H and ¹³C data plus simulated 2D correlations (COSY, HSQC, HMBC, NOESY) when needed. Forward simulation MAE on non-labile ¹H shifts is 0.101–0.168 ppm across four datasets.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Jh6mgf9M06M"
    title="Gemini 4 Argon: What’s new and what’s next"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Reproduce it in Antigravity

Google released the technical report (arXiv 2612.28288), benchmark dataset and Antigravity Teamwork guides in the supplementary information. You do not need heavy coding experience.

1. Download the Antigravity app from antigravity.google if you do not already have it.
2. Open a new session and enable the Science plugin (or install the open science-skills bundle with `npx skills add google-deepmind/science-skills/`).
3. Feed the technical report PDF or text into the chat. Prompt: “Using the methods in this report, set up a /teamwork session that reproduces the NMR structure elucidation pipeline. Pair builder agents that propose candidates with an independent verifier that audits chemistry rules and simulated spectra.”
4. Provide a molecular formula plus the experimental 1D peak lists (¹H and ¹³C). The agents will not search the web or spectral databases.
5. Run Teamwork. The agents generate candidates, simulate spectra with NMRNet/Uni-Mol and RDKit checks, critique mismatches, and return a ranked list with evidence.
6. Use the interactive workbench to inspect close isomers, test your own SMILES strings, and see which peaks separate the top candidates.

The first run may request package installs (uv, RDKit-related tools). Approve them. Results appear as ranked SMILES, 3D conformers and spectral overlays.

![Scientists in lab coats working with test tubes](https://images.unsplash.com/photo-1758685848587-7bc7487b6e85?auto=format&fit=crop&w=800&q=80)

## Practical tips for your own data

Start with pure, single-compound samples. The benchmark used published open-access NMRBank entries verified against source papers. Mixtures or impure samples will lower accuracy.

Keep the loop tight. Ask the critic agents to focus on the largest residual peaks first. Limit repair cycles if you need faster answers; the evaluated system used at most four.

Export the evidence trail. The judges produce a clear record of which constraints and peaks supported each ranking. This is useful for lab notebooks and peer review.

For related agentic chemistry workflows that already include RDKit and literature skills, see our guide to [Cheminformatics Skills in Google Antigravity](/blog/agentic-cheminformatics-google-antigravity-guide/).

Monitor token use. Helium or lower thinking levels can run the simpler verification steps while Argon handles the open-ended ranking, matching the pattern Google uses for parallel subagents.

## Limitations to keep in mind

The benchmark is small (20 compounds) and partly selected for difficulty. Half the problems were chosen because a single Argon agent struggled; the rest were random. Results have not been independently replicated yet. Stereochemistry is proposed but the primary scoring focused on connectivity.

Novel compounds outside the chemical space of the training data for NMRNet may need extra experimental 2D spectra. Always confirm the top candidate with orthogonal methods before synthesis.

## Conclusion

Google’s NMR agents show that combining rule-based chemistry, physics-informed simulation and multi-agent critique produces reliable structure elucidation without database lookups. You can stand up a working version in Antigravity today by feeding the technical report into a Teamwork session. Start with one of your own pure-compound spectra, keep the chemist in the loop at ranking time, and treat the output as a high-quality hypothesis that still needs experimental confirmation.

## Sources

- Google Research, “Transforming raw NMR spectra into precise molecular structures,” 23 December 2026: https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/
- arXiv preprint 2612.28288, “Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data”: https://arxiv.org/abs/2612.28288
- Google DeepMind, “Advancing science & engineering with Antigravity’s /teamwork”: https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/
- NMRNet paper: https://doi.org/10.1038/s43588-025-00783-z
- Uni-Mol: https://openreview.net/forum?id=6K2RM6wVqKu
- Gemini 4 Argon announcement: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/
