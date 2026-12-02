---
title: "How to Use CellGemma for Cancer Research Predictions"
description: "Step-by-step guide to CellGemma from Google DeepMind. Predict cell responses to drugs, run virtual screens on one GPU, and access open weights."
pubDate: 2026-12-02T17:00:00
heroImage: "https://images.unsplash.com/photo-1732046801426-f32529468176?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. It is an open foundation model that predicts how human cells change gene activity after drugs, cytokines, CRISPR edits, or real-world treatments.

Researchers can run large virtual screens on a single modern workstation GPU instead of waiting for slow, expensive wet-lab trials. In early collaboration work, the model helped identify compounds that make resistant tumor cells visible to CAR T immunotherapy.

This guide covers what CellGemma does, how the lab validation worked, and the practical steps to download the weights or try the hosted demos. All facts come from the official DeepMind blog and model card.

## What CellGemma Predicts

CellGemma models transcriptional responses. It takes a cell’s baseline gene-expression state and a treatment, then outputs the genes that shift up or down relative to the average expected response.

It handles four intervention types:

- Small-molecule chemical drugs
- Cytokines (immune signaling proteins)
- CRISPR genetic perturbations, including combinations
- Treatments recorded in patient tumor datasets

The model is built on the Gemma 4 E4B architecture. It has roughly 4.5 billion effective parameters and runs on one GPU. DeepMind trained it on more than 564 million cell states.

Three design choices improve biological signal capture:

- Nearly 20,000 dedicated tokens, one per human gene, so each gene stays intact instead of being split into subword pieces.
- Biological context for new compounds: molecular structure for drugs and local protein networks for genes or cytokines.
- Focus only on treatment-specific gene changes rather than predicting the entire unchanged transcriptome.

These choices let CellGemma recover more true biological signal than a simple population-average baseline across all 32 held-out benchmark splits.

![Scientist examining samples under a microscope in a research laboratory](https://images.unsplash.com/photo-1630959305790-4c956ce6c0b6?auto=format&fit=crop&w=800&q=80)

## Lab Validation With CAR T Therapy

DeepMind worked with academic partners to test predictions in the lab. The challenge was to raise the surface protein GPNMB on thyroid cancer cells that expressed little or none of it. CAR T cells engineered to target GPNMB could then recognize and kill those cells.

Researchers ran more than one million virtual simulations across nearly 20,000 genes and 15,000 small molecules. CellGemma prioritized candidate drugs predicted to boost GPNMB.

In subsequent wet-lab tests on thyroid cancer cell lines, several prioritized compounds increased surface GPNMB. Pretreating the tumor cells with those drugs allowed human GPNMB CAR T cells to eliminate the cancer cells. CAR T cells alone could not clear the same resistant cells.

This remains a laboratory proof-of-concept. It shows how the model can narrow candidates before physical experiments, but it does not replace clinical testing.

## How to Access CellGemma Today

The weights are released under the Apache 2.0 license. You can try the model without downloading anything, or run it locally.

### Option 1: Hosted demos

1. Open the Hugging Face Space: https://huggingface.co/spaces/google/cellgemma
2. Or use the Google Colab notebook linked from the model page.
3. Or open the bundled app in Google AI Studio.

These interfaces let you explore predictions without setting up a local GPU.

### Option 2: Download the weights

1. Visit the model repository on Hugging Face: https://huggingface.co/google/cellgemma-e4b
2. Accept the license terms if prompted.
3. Download the weights with the Hugging Face CLI or Python library.

Example install and load snippet (adjust for your environment):

```python
from huggingface_hub import snapshot_download
snapshot_download(repo_id="google/cellgemma-e4b", local_dir="./cellgemma")
```

DeepMind states that full bf16 inference fits on a single modern workstation GPU. 4-bit quantization can reduce memory further on smaller cards.

### Option 3: Read the technical details

Download the preprint “Predicting Transcriptional Responses to Diverse Perturbations with CellGemma” from the DeepMind media link on the blog post. It contains the full benchmark numbers and architecture notes.

![AI processor chip on a circuit board representing local GPU inference](https://images.unsplash.com/photo-1716436329475-4c55d05383bb?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Researchers

- Start with the hosted demos to confirm the input format before committing GPU time.
- The model outputs residual gene changes relative to a mean baseline, not a full transcriptome. Interpret results accordingly.
- Virtual screens are fast, but always validate top hits in the wet lab. The thyroid cancer example showed that rank order does not guarantee every compound will work in every cell line.
- Because it runs locally, you can keep proprietary patient or compound data on-premises.
- CellGemma is not a chat model. It does not answer free-form questions; it predicts gene-expression shifts given a cell state and treatment.

If you already work with other Google open models, the same Hugging Face and Colab patterns apply. For comparison with interactive world models from the same team, see our earlier guide on [how to access Google Genie 4 interactive worlds](/blog/access-google-genie-4-interactive-worlds/).

## Watch the Official Overview

Google DeepMind published a short video that walks through the virtual screening process and the CAR T lab results.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google blog: CellGemma: Predicting cell responses to help accelerate cancer research (December 1, 2026). https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- Google DeepMind model page and weights: https://huggingface.co/google/cellgemma-e4b and https://deepmind.google/models/gemma/cellgemma/
- Official YouTube overview from Google DeepMind (video ID OMJP67YRNXc).

CellGemma gives computational biologists and oncology researchers a lightweight way to prioritize drug and gene targets before they enter the lab. The open Apache 2.0 weights, single-GPU footprint, and early wet-lab confirmation on CAR T sensitization make it immediately usable for virtual screens. Download the model, run a pilot screen on your cell type of interest, and compare the top hits against known compounds.
