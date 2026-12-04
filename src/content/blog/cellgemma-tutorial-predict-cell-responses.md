---
title: "CellGemma Tutorial: Predict Cell Responses to Drugs"
description: "Step-by-step guide to Google DeepMind's open CellGemma model. Run virtual screens for drug and gene responses on a single GPU."
pubDate: 2026-12-04T18:00:00
heroImage: "https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Physical lab tests for how cells respond to a new drug take months and large budgets. On December 1, 2026, Google DeepMind released CellGemma, an open model that predicts those responses in silico. It runs on a single modern workstation GPU and already helped academic partners identify drugs that made resistant thyroid cancer cells respond to CAR T therapy.

This guide shows what CellGemma does, how it differs from earlier models, and the practical ways to start a virtual screen today. Results stay research-only; they do not replace lab validation.

If you work with other DeepMind biology models, see our earlier notes on [prioritizing DNA variants with AlphaGenome Atlas](/blog/alphagenome-atlas-avi-variant-guide/).

## What CellGemma predicts

CellGemma takes a cell's baseline gene expression and a perturbation, then outputs the genes that shift up or down relative to the average response. It covers four intervention types in one checkpoint:

- Small-molecule chemical drugs
- Cytokines (immune signaling proteins)
- CRISPR genetic perturbations, including combinations
- Real-world treatments drawn from patient tumor datasets

The model is non-conversational. It does not answer free-form questions. It returns a ranked list of residual differentially expressed genes (+GENE or -GENE).

Trained on more than 564 million cell states, it is built on the Gemma 4 E4B architecture. Total parameters are about 8 billion (4.5 billion effective). Context length is 16K tokens. DeepMind states it captures nearly 50% more true biological signal than a simple population-average baseline and is the only model in their study to beat that baseline across all 32 evaluation settings.

![Microscopic view of cells under high magnification](https://images.unsplash.com/photo-1706647155713-f23dae2a6ac7?auto=format&fit=crop&w=800&q=80)

## Three design choices that improve signal

Standard language models split gene names into subword tokens. CellGemma extends the tokenizer with nearly 20,000 dedicated tokens, one per human protein-coding gene. A cell becomes a "cell sentence" of ordered active genes. This preserves identity and packs richer sequences into the context window.

For new drugs the model has never seen, it pairs the cell sentence with biological context: molecular structure for chemicals and local protein networks for genes or cytokines.

Instead of predicting thousands of unchanged background genes or generic stress responses, CellGemma predicts only the residual change from the mean-shift baseline. The mean shift captures shared responses; the model focuses on treatment-specific shifts. That is why it recovers more true signal on a smaller parameter count than last year's 27-billion-parameter cell model.

## Lab validation with CAR T therapy

DeepMind worked with academic partners, including researchers at the University of Pennsylvania, on an oncology challenge. Many solid tumors express too little surface antigen for CAR T cells to recognize them. The team screened nearly 20,000 genes and 15,000 drugs virtually to find candidates that raise GPNMB on thyroid cancer cells.

CellGemma prioritized compounds. In the lab, several of those drugs increased GPNMB protein on previously low-or-negative cell lines. When researchers pretreated the tumor cells and then added human GPNMB-targeted CAR T cells, the combination cleared the cancer cells within 48 hours. CAR T cells alone did not. The result is a proof-of-concept that virtual ranking can surface testable hypotheses; it is not a clinical claim.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Start a virtual screen today

CellGemma is released under Apache 2.0. Weights and an interactive Space live on Hugging Face. Documentation and a Colab notebook are on the Gemma site. An app is also available in Google AI Studio.

### Option 1: Hugging Face Space (no local setup)

1. Open the CellGemma Space at huggingface.co/spaces/google/cellgemma.
2. Choose a baseline cell profile or upload expression data in the expected format.
3. Select a perturbation type (drug, cytokine, or genetic knockdown).
4. Run the prediction. The interface returns the ranked residual gene list.
5. Export the top genes for your own enrichment or pathway analysis.

This path is the fastest way to check whether the model responds to a compound you already know.

### Option 2: Local inference on a workstation GPU

Full bfloat16 inference needs roughly 18 GB of VRAM. 4-bit loading can fit smaller cards, though DeepMind has not formally benchmarked every configuration.

1. Install the Hugging Face Transformers library and download the google/cellgemma-e4b weights.
2. Follow the official inference notebook on gemma.ai/models/cellgemma/inference/ or the linked Colab.
3. Prepare your input: baseline expression as a cell sentence plus the perturbation descriptor.
4. Load the model and the dataset-specific ExpressionDecoder.
5. Run inference and parse the +GENE / -GENE output.
6. Rank candidates by predicted residual magnitude before you queue any wet-lab assay.

Because the model is small, a single modern GPU can process large virtual screens overnight. Keep patient-level data on hardware you control.

### Option 3: Google AI Studio app

AI Studio hosts a bundled CellGemma app for quick experiments without managing weights. Sign in, open the app, and follow the same input pattern as the Space. This is useful for sharing a short demo with collaborators.

![Scientist reviewing computer results next to laboratory equipment](https://images.unsplash.com/photo-1766297247924-6638d54e7c89?auto=format&fit=crop&w=800&q=80)

## Practical tips for better screens

- Start with a perturbation whose wet-lab outcome you already know. Confirm the model ranks the expected genes before you trust it on novel compounds.
- Use the residual focus. Ignore genes that only appear in the mean-shift baseline; they are shared stress responses.
- Combine genetic and chemical screens the way the CAR T example did. A drug that raises a surface marker is more useful when you already know the marker matters.
- Watch memory. If you hit VRAM limits, drop to lower precision or batch smaller cell sentences.
- Cite the preprint when you publish. DeepMind links the full scientific report on the announcement page.
- Do not treat any prediction as a therapeutic recommendation. Every high-ranking hit still needs independent lab confirmation.

## Limits to keep in the methods

CellGemma predicts transcriptional residuals, not clinical endpoints. It does not forecast patient survival or drug toxicity. Performance varies by dataset and perturbation type; the model card lists the 32 held-out splits. Open weights let any lab run screens, but training data and evaluation details remain in the accompanying paper.

Commercial teams can use the Apache 2.0 license, yet DeepMind also invites selected research partnerships via a short form. Check current terms before you incorporate outputs into a regulated pipeline.

## Conclusion

CellGemma lowers the cost of asking "what if this drug or gene change hits this cell type." Because it runs locally and focuses on treatment-specific residuals, a computational biologist can rank thousands of candidates before booking bench time. The CAR T sensitization result shows the loop works when predictions are followed by careful experiments.

Download the weights, try the Space or Colab, and run one screen against a compound you already understand. That single comparison tells you whether the model adds signal for your cell system.

## Sources

- Google blog, CellGemma announcement, December 1, 2026: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- Google DeepMind CellGemma page: https://deepmind.google/models/gemma/cellgemma/
- Model card and inference guide: https://gemma.ai/models/cellgemma/
- Hugging Face model: https://huggingface.co/google/cellgemma-e4b
- Preprint: Predicting Transcriptional Responses to Diverse Perturbations with CellGemma (linked from the announcement)
