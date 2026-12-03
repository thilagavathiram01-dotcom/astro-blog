---
title: "How to Use CellGemma for Virtual Cancer Screens"
description: "Step-by-step guide to running Google DeepMind's open CellGemma model locally to predict cell responses to drugs and prioritize cancer treatment candidates."
pubDate: 2026-12-03T14:00:00
heroImage: "https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "google"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026 as an open foundation model that predicts how human cells respond to candidate treatments. Researchers can now screen thousands of drugs and gene targets on a single workstation GPU before committing time and resources to wet-lab experiments.

This guide walks through what the model does, how to access it, and practical steps to start a virtual screen. All details come from the official Google Blog announcement and the accompanying model resources.

## What CellGemma Does

CellGemma models cellular responses across four types of interventions: small-molecule chemical drugs, immune signaling proteins called cytokines, CRISPR genetic perturbations, and real-world treatments drawn from patient tumor datasets. It can also handle combinations of genetic changes to explore how multiple genes interact.

The model is built on the Gemma 4 E4B architecture. At roughly one-sixth the size of DeepMind’s earlier 27B cell model, it still captures nearly 50 percent more true biological signal than a simple statistical average. It was trained on more than 564 million cell states.

Instead of predicting every gene, CellGemma focuses on the genes that shift up or down relative to the expected average response. This isolates treatment-specific changes and makes the output more useful for prioritizing candidates.

![Scientist examining cells under a microscope in a research laboratory](https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=800&q=80)

## Access the Model

CellGemma is released under the Apache 2.0 license. You can download the weights, run it in a notebook, or try a hosted demo:

1. Download the model weights from Hugging Face at the official CellGemma repository.
2. Open the Google Colab notebook linked from the model page for a ready-to-run example.
3. Use the Google AI Studio app for a browser-based trial without local setup.
4. Read the scientific preprint for the full methodology and benchmark results.

A modern workstation GPU is sufficient for large-scale screens. Full bf16 inference needs approximately 18 GB of VRAM; quantized versions fit smaller cards.

## Run a Basic Virtual Screen

Start with a baseline cell state and a candidate intervention. Represent the cell as a “cell sentence”: an ordered list of its most highly expressed genes. Pair that with the drug’s molecular structure or the relevant protein network for a gene or cytokine target.

Feed the pair into CellGemma. The model returns a compact ranked list of residual differentially expressed genes—genes predicted to increase or decrease specifically because of the treatment, not as part of a generic stress response.

Compare the predicted changes against known pathways or prior experimental data for your cell type. Rank candidates by the strength and relevance of the predicted shifts. For example, look for drugs predicted to raise surface expression of a target antigen that CAR T cells can recognize.

In a published collaboration, researchers used CellGemma to screen nearly 20,000 genes and 15,000 drugs for ways to increase GPNMB expression on thyroid cancer cells. Several prioritized compounds raised the protein in lab tests, enabling GPNMB-targeted CAR T cells to clear the tumor cells that they could not eliminate alone.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Researchers

Keep your input cell profiles consistent with the formats used in training. The model expects gene symbols as single tokens, so verify that your expression data maps cleanly to the expanded vocabulary of nearly 20,000 human genes.

Run screens locally when data privacy matters. Because the model fits on a single GPU, sensitive patient-derived profiles do not need to leave your institution.

Treat predictions as prioritization tools, not final answers. The University of Pennsylvania collaboration confirmed several hits in the lab, but not every top-ranked compound worked across every cell line. Always follow virtual results with experimental validation.

If you are exploring related AI tooling on mobile devices, see our earlier guide on [Android 17 Expert Features for scam protection](/blog/android-17-expert-features-scam-protection-guide/).

![Close-up microscopic view of fluorescently labeled cancer cells](https://images.unsplash.com/photo-1576086639808-ddfd21aa668c?auto=format&fit=crop&w=800&q=80)

## Limitations and Next Steps

CellGemma is a non-conversational model. It does not answer free-form questions; it produces ranked gene lists for a given cell state and intervention. Dataset-specific Expression Decoders sit on top of the shared checkpoint, so match the decoder to your data distribution when possible.

Performance varies by split. On some held-out benchmarks it substantially exceeds the mean-shift baseline; on others the margin is smaller. Review the model card and preprint for the exact numbers on the 32 evaluations.

For collaboration opportunities, DeepMind provides a form to propose use cases. Academic and industry teams can request access to discuss joint projects.

## Conclusion

CellGemma gives researchers a practical way to filter large chemical and genetic libraries on commodity hardware. Download the weights, load a representative cell profile, and generate ranked predictions for the interventions most relevant to your disease model. Validate the strongest hits in the lab.

The combination of open weights, modest compute requirements, and demonstrated lab confirmation on a CAR T sensitization task makes the model immediately usable for oncology groups that want to reduce the cost of early screening. Start with the Colab notebook or Hugging Face demo today and adapt the pipeline to your own datasets.

## Sources

- [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) — Google Blog, December 1, 2026
- [CellGemma model page](https://deepmind.google/models/gemma/cellgemma/) — Google DeepMind
- [Predicting Transcriptional Responses to Diverse Perturbations with CellGemma](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf) — preprint
- [CellGemma on Hugging Face](https://huggingface.co/google/cellgemma-e4b) — model weights
