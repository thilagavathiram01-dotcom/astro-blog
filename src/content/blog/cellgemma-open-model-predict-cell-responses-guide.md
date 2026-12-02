---
title: "CellGemma Guide: Predict Cell Responses with Open AI"
description: "Learn how Google DeepMind's open CellGemma model predicts human cell responses to drugs and gene edits to speed cancer research."
pubDate: 2026-12-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1766297246931-7b861269dab0?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "tutorials"]
noindex: false
---

Researchers spend years and large budgets testing how cells react to new drugs. Google DeepMind released CellGemma on December 1, 2026, an open model that predicts those responses in silico. It runs on a single modern workstation GPU and already helped identify compounds that make resistant tumor cells vulnerable to CAR T immunotherapy.

This guide explains what CellGemma does, how it works, and where to access it. Facts come only from the official DeepMind announcement and model resources.

## What CellGemma Does

CellGemma is a foundation model built on the Gemma 4 E4B architecture. It predicts transcriptional responses—changes in gene activity—across four types of interventions: small-molecule drugs, cytokines (immune signaling proteins), CRISPR genetic perturbations, and real-world treatments from patient tumor data.

The model was trained on more than 564 million cell states. It treats each cell as a “cell sentence,” an ordered sequence of its active genes. Nearly 20,000 dedicated tokens represent whole human genes so the model does not split unfamiliar gene names into pieces.

It focuses on residual changes relative to the average population response. This isolates treatment-specific shifts rather than generic stress patterns. In DeepMind’s study it was the only broad-coverage model to beat the population-average baseline across all 32 benchmark evaluations, recovering nearly 50 percent more true biological signal than a simple statistical average.

![Scientist examining samples under a microscope in a research laboratory](https://images.unsplash.com/photo-1707944746033-0232ca340fc6?auto=format&fit=crop&w=800&q=80)

## Lab Validation: CAR T Sensitization

DeepMind worked with academic partners, including researchers at the University of Pennsylvania, on an oncology challenge. The goal was to increase expression of the antigen GPNMB on antigen-low or negative thyroid cancer cells so that GPNMB-targeted CAR T cells could recognize and eliminate them.

CellGemma ran more than one million virtual simulations across a genome-wide screen of nearly 20,000 human genes and a chemical screen of 15,000 drugs. It prioritized candidates predicted to boost GPNMB. In subsequent wet-lab tests on thyroid cancer cell lines, several prioritized drugs increased surface GPNMB protein. Pretreating the tumor cells with those drugs allowed human GPNMB CAR T cells to clear the tumor cells, whereas CAR T cells alone could not.

DeepMind describes this as a laboratory proof-of-concept. It is not a clinical treatment.

## How to Access CellGemma

The model is released under the Apache 2.0 license. You can:

1. Download the weights from Hugging Face at google/cellgemma-e4b.
2. Try the interactive demo space on Hugging Face.
3. Run inference examples in Google Colab via the gemma.ai documentation.
4. Explore a bundled app in Google AI Studio.

Because the footprint is small, researchers can run large virtual screens locally on one modern workstation GPU without cloud clusters. This keeps sensitive data private and reduces cost.

Read the full preprint “Predicting Transcriptional Responses to Diverse Perturbations with CellGemma” for technical details. A collaboration interest form is also available if you want to partner with DeepMind.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Researchers

Start with the official model card and benchmark results before scaling a screen. CellGemma outputs ranked gene shifts rather than free-form conversation, so design your pipeline around structured predictions.

Combine virtual results with your existing wet-lab capacity. The GPNMB example shows how a short virtual screen can surface candidates that later validate experimentally.

If you already work with other Google biological models, pair CellGemma with resources such as the [AlphaGenome Atlas variant scoring guide](/blog/alphagenome-atlas-avi-variant-guide/). Both tools help prioritize experiments before you move to the bench.

Monitor the Hugging Face space and gemma.ai pages for updated inference notebooks and community examples.

![Researcher analyzing biological samples in a laboratory setting](https://images.unsplash.com/photo-1576765608741-911f44c98546?auto=format&fit=crop&w=800&q=80)

## Limitations to Keep in Mind

Predictions require independent experimental validation. The model is not intended for clinical decision-making. Performance can vary by cell type, perturbation, and whether the intervention was present in training data. Always consult the model card’s limitations section.

## Conclusion

CellGemma gives computational biologists and oncology researchers a lightweight, open tool to screen thousands of potential treatments virtually. Its design—whole-gene tokens, residual focus, and single-GPU footprint—makes large-scale exploration practical on local hardware. The CAR T sensitization result demonstrates how virtual prioritization can lead to verified lab outcomes.

Download the weights, review the preprint, and run a small pilot screen on a perturbation relevant to your work. The open release puts the capability in the hands of the broader scientific community.

## Sources

- [CellGemma announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- [CellGemma model page](https://deepmind.google/models/gemma/cellgemma/)
- [Official DeepMind YouTube video](https://www.youtube.com/watch?v=OMJP67YRNXc)
- [Preprint PDF](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)
- [Hugging Face model](https://huggingface.co/google/cellgemma-e4b)
