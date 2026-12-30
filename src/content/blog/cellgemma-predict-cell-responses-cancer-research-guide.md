---
title: "CellGemma Guide: Predict Cell Responses for Cancer Research"
description: "Step-by-step guide to Google DeepMind's open CellGemma model that predicts human cell responses to drugs and CRISPR edits to accelerate cancer research on one GPU."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1581594294883-5109c202942f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Researchers testing new cancer treatments face a steep barrier. Physical lab screens of drugs and gene targets take months and cost heavily, so only a small fraction of possibilities ever reach a bench. Google DeepMind released CellGemma on December 1, 2026, an open model that predicts how human cells respond to candidate treatments before any wet-lab work begins.

Built on the Gemma 4 E4B architecture, CellGemma runs on a single modern workstation GPU. It was trained on more than 564 million cell states and covers small-molecule drugs, cytokines, CRISPR perturbations, and real-world patient tumor data. In a collaboration with academic partners, its predictions helped identify drugs that sensitize previously resistant tumor cells to CAR T immunotherapy, a finding confirmed in the lab.

For labs already using structure-based tools, this pairs well with resources such as the [AlphaFold Kinome kinase predictions](/blog/alphafold-kinome-access-guide/).

## Why virtual cell response prediction matters

A drug rarely acts on one isolated target. It triggers chains of pathway changes that depend on cell type and context. Traditional approaches rely on intuition and direct testing of familiar genes. That process is slow, so promising combinations stay unexplored.

CellGemma changes the starting point. Researchers feed it a baseline cell state and an intervention, then receive a ranked list of residual differentially expressed genes. The model focuses only on genes that shift relative to the expected average response. This isolates treatment-specific effects instead of generic stress signals.

The design choices that enable this are straightforward. CellGemma treats nearly 20,000 human genes as whole tokens rather than splitting names. It adds molecular structure for drugs and local protein networks for genes or cytokines. The result is a compact, interpretable output that labs can prioritize for follow-up.

![Scientist examining cells under a microscope in a research laboratory](https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=800&q=80)

## What the CAR T proof-of-concept showed

CAR T therapy engineers immune cells to attack cancer cells that display a specific antigen. It works well in some blood cancers but struggles when solid tumors express little of the target. One antigen under study is GPNMB.

Researchers used CellGemma to run over one million virtual simulations. The screen covered nearly 20,000 human genes and 15,000 drugs, looking for ways to raise GPNMB on tumor cells. Guided by the rankings, partners tested candidates in thyroid cancer cell lines that had low or undetectable GPNMB.

Several prioritized drugs increased surface GPNMB protein. Pretreating the tumor cells with those drugs, then adding human GPNMB CAR T cells, eliminated the tumor cells in the lab. CAR T cells alone could not. This is a laboratory proof-of-concept in cell lines, not a clinical result, yet it shows how the model can surface testable hypotheses that survive wet-lab validation.

## How to access and run CellGemma

Google released the weights under Apache 2.0. Researchers can download them or try hosted demos without managing infrastructure.

Steps to get started:

1. Visit the Hugging Face model page for google/cellgemma-e4b and download the weights if you have a suitable GPU.
2. Open the public Space at huggingface.co/spaces/google/cellgemma for a browser-based trial.
3. Launch a notebook via the Google Colab link listed in the official announcement.
4. Alternatively, open the bundled app in Google AI Studio.
5. Prepare input as a baseline gene-expression sequence (the cell sentence) plus the perturbation description.
6. Run inference and review the ranked list of upregulated and downregulated residual genes.
7. Select top candidates for orthogonal data checks and lab follow-up.

The model is non-conversational. It does not answer free-form questions. It accepts structured biological input and returns structured gene lists. Full bf16 inference needs roughly 18 GB of VRAM; lighter quantizations can fit smaller cards, though official benchmarks focus on the reference setup.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for effective screening

Start with well-characterized cell lines or datasets that match the training distribution. CellGemma covers cancer lines and immune cells strongly; novel primary cells may need extra caution.

Combine predictions with orthogonal evidence. Expression levels, known pathway maps, and localization data help filter which ranked genes are plausible in your context. The residual focus already reduces noise, yet biological knowledge still improves prioritization.

Validate early. The thyroid cancer experiment tested a short list drawn from the virtual screen. Not every high-ranked compound succeeded, which is expected. Treat the output as a ranked hypothesis generator, not a finished result.

Keep data private when needed. Because the model runs locally on one GPU, labs can screen proprietary or sensitive samples without sending raw expression data to a remote service.

Track the license and intended use. Apache 2.0 permits broad research and commercial development of tools built on the model. The model card states it is for research only and is not a diagnostic or clinical decision tool. Predictions require laboratory confirmation.

![Fluorescent cancer cells with glowing nuclei under the microscope](https://images.unsplash.com/photo-1576086639808-ddfd21aa668c?auto=format&fit=crop&w=800&q=80)

## Limits and what comes next

CellGemma is smaller than the earlier 27-billion-parameter Cell2Sentence-Scale model yet captures more true biological signal than a simple average baseline across the reported benchmarks. It still depends on the quality and coverage of the input data. Combinations of many simultaneous perturbations or entirely new cell contexts sit outside the strongest performance region.

The official release includes a preprint with full methods and the lab validation details. Google also invites selected research teams to propose collaborations via a form. For most users the open weights and demos are the immediate path.

Labs can begin screening today by loading the model or using the hosted Space, feeding baseline expression plus a drug or gene target, and ranking the residual gene changes for follow-up. The December 2026 release supplies a practical, local tool that turns large virtual searches into short lists ready for the bench.

## Sources

- Google DeepMind blog, CellGemma announcement, December 1, 2026: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- CellGemma model card and documentation: https://gemma.ai/models/cellgemma/model-card/
- Hugging Face model weights: https://huggingface.co/google/cellgemma-e4b
- Preprint: Predicting Transcriptional Responses to Diverse Perturbations with CellGemma
- Google DeepMind YouTube explainer: https://www.youtube.com/watch?v=OMJP67YRNXc
