---
title: "How to Access AlphaFold Kinome Kinase Predictions"
description: "Step-by-step guide to accessing over 150 million AlphaFold Kinome kinase signaling predictions in the AlphaFold Database for non-commercial research."
pubDate: 2026-12-12T10:00:00
heroImage: "https://images.unsplash.com/photo-1532187863486-abf9dbad1b69?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials"]
noindex: false
---

On December 10, 2026, Google DeepMind released AlphaFold Kinome, a model built on AlphaFold 3 that ranks which kinase is most likely to attach a phosphate tag to a given site on a protein. With EMBL-EBI, the team added more than 150 million precomputed predictions to the AlphaFold Database covering six species.

For more than 95% of known phosphorylation sites, researchers still do not know the responsible kinase. Traditional confirmation needs a wet-lab assay. Peptide screens test short fragments and miss how full-length proteins dock in 3D. AlphaFold Kinome models the kinase, the full substrate protein, and cofactors such as Mg2+ and ADP together. It returns a ranked shortlist plus confidence scores so labs can prioritize assays.

If you already work with related genomic tools, see our guide to [AlphaGenome Atlas variant scoring](/blog/alphagenome-atlas-avi-variant-guide/).

## What the release contains

The AlphaFold Database now annotates phosphorylation sites on predicted structures with a ranked list of candidate kinases. The release covers human, mouse, fruit fly, nematode worm, budding yeast, and fission yeast. It includes serine and threonine sites, the class of kinases that add more than 90% of phosphate tags in human cells.

DeepMind evaluated the model on held-out human sites against all 372 active human serine/threonine kinases. A known kinase typically ranked in the top 12, compared with the top 33 for wet-lab peptide screens. That shortens the candidate list a biologist must test by nearly two-thirds. The model also supplies two scores: a pairwise interaction probability for each kinase-site pair, and a site trust score that places the site in one of five tiers from Very High to Very Low.

In the Very High trust tier the true kinase reaches a median rank of 5. On Very Low sites the model flags the prediction for abstention rather than encouraging follow-up on weak calls. The top four trust tiers cover roughly 80% of catalogued human sites.

The model was trained only on human and mouse data yet generalizes. On fission yeast, which diverged from mammals more than a billion years ago, it placed the true kinase at a median rank of 4 out of 109 active kinases with zero yeast training examples. Live-cell experiments at the Francis Crick Institute confirmed newly predicted targets of the cell-division kinase Ark1.

![Scientist reviewing molecular data on a computer in a laboratory](https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=800&q=80)

## How to look up predictions in the AlphaFold Database

Open the AlphaFold Protein Structure Database at alphafold.ebi.ac.uk. Search by UniProt accession, protein name, or sequence. On a structure page, phosphorylation sites appear as annotations. Select a site to view the ranked kinase shortlist, pairwise scores, and the site trust tier.

Steps for a typical lookup:

1. Navigate to alphafold.ebi.ac.uk and enter a UniProt ID such as P04637 for human p53.
2. Open the 3D structure viewer.
3. Locate serine or threonine sites marked with phosphorylation annotations.
4. Click a site to expand the AlphaFold Kinome panel showing candidate kinases ordered by predicted likelihood.
5. Note the trust tier and pairwise probability before deciding which kinases to test.

Predictions link to UniProtKB identifiers so you can cross-reference known annotations. The database also offers downloads and API endpoints for bulk access under the non-commercial terms.

The data uses a CC BY-NC 4.0 license. Commercial use is not permitted. Standard AlphaFold structures remain under CC BY 4.0; only the Kinome annotations carry the non-commercial restriction.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/9ufplEgtq8w"
    title="AlphaFold Server Demo - Google DeepMind"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Using the AlphaFold Kinome Science Skill in Google Antigravity

DeepMind also released an AlphaFold Kinome Science Skill for Google Antigravity. Agents can combine the kinase rankings with expression and localization data and with other models such as AlphaGenome. In one demonstration a Gemini agent traced a tumor-suppressor mutation through kinase signaling to a metabolic regulator and recovered a known pathway that peptide-screen models often miss.

To use the skill, open Antigravity, enable the Structural Biology plugin, and select the AlphaFold Kinome skill. Supply a protein or mutation of interest and ask the agent to rank kinases while incorporating public expression or cancer datasets. The skill returns interpretable hypotheses that still require experimental confirmation.

Model weights and code are not yet public. The preprint states they will accompany the final peer-reviewed publication. Until then researchers work with the precomputed predictions only.

## Practical tips for prioritization

Start with sites in the Very High or High trust tiers. A median rank of 5 in the top tier means the true kinase is usually near the top of a short list. On Low or Very Low sites treat the ranking as exploratory or abstain.

Pair the kinase shortlist with orthogonal data. Expression levels, subcellular localization, and known pathway context help filter which of the top candidates is plausible in a given cell type or condition. The Antigravity skill is designed for exactly this multi-scale combination.

Validate promising pairs in the lab. AlphaFold Kinome reduces the number of assays but does not replace them. The yeast Ark1 experiments show that predictions can identify previously unlinked targets that lose phosphate tags within minutes of kinase inactivation.

Track the license. Any reuse of Kinome annotations must stay non-commercial and include appropriate attribution. Commercial projects should wait for a separate licensed offering or use only the core AlphaFold structures.

![Laboratory glassware and equipment on a research bench](https://images.unsplash.com/photo-1582719471384-894fbb16e074?auto=format&fit=crop&w=800&q=80)

## Limits and next steps

The release covers six species and serine/threonine kinases. Tyrosine kinases and other organisms are outside the current dataset. Confidence scores help, yet some sites remain hard to call. Predictions are hypotheses for research, not clinical decisions.

Researchers can begin immediately by querying the AlphaFold Database for proteins of interest and reading the kinase annotations. Those working with agents can explore the Antigravity skill to link structure-based rankings with expression and genomic data. As the peer-reviewed paper appears, expect additional methods details and, eventually, model weights.

The resource turns a months-long screening task into a ranked shortlist that can be checked in days. For labs studying signaling, disease mechanisms, or model organisms that lack screening reagents, the December 2026 update supplies a practical starting point grounded in 3D structure prediction.

## Sources

- Google DeepMind blog, AlphaFold Kinome announcement, December 10, 2026: https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
- EMBL news, AlphaFold Database to integrate kinase data: https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/
- AlphaFold Protein Structure Database: https://alphafold.ebi.ac.uk/
- Google Antigravity science use cases: https://antigravity.google/use-cases/science/
