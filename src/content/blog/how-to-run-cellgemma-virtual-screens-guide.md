---
title: "How to Run CellGemma Virtual Screens for Research"
description: "Step-by-step guide to using Google DeepMind's open CellGemma model on Hugging Face, Colab, or AI Studio to predict cell responses for cancer research."
pubDate: 2026-12-03T10:00:00
heroImage: "https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google DeepMind released CellGemma on 1 December 2026. The open model predicts how human cells respond to drugs, cytokines, CRISPR edits, and real-world treatments. Researchers can run large virtual screens on a single workstation GPU before committing time and budget to the wet lab.

This guide covers official access paths and a practical starting workflow. It draws only from the Google blog announcement, the model card on Hugging Face, and the linked Colab notebook.

## What CellGemma Does

CellGemma is built on the Gemma 4 E4B architecture. It is roughly one-sixth the size of DeepMind’s earlier 27B cell model yet captures nearly 50 percent more true biological signal on internal benchmarks. Training covered more than 564 million cell states.

The model represents a cell as a “cell sentence”—an ordered sequence of its active genes—using nearly 20,000 dedicated gene tokens. It then predicts residual changes relative to the average response across a dataset. Outputs are compact lists of genes that move up or down, not full expression profiles.

Supported interventions include:

- Small-molecule drugs
- Cytokines
- CRISPR perturbations (single and combinatorial)
- Treatments drawn from patient tumor datasets

In one collaboration, researchers used CellGemma to screen nearly 20,000 genes and 15,000 drugs. A prioritized compound raised surface GPNMB on resistant thyroid cancer cells. Subsequent lab work showed CAR T cells eliminated those pretreated cells within 48 hours.

The model is non-conversational. It expects a fixed prompt template. Changing the wording, adding a system prompt, or enabling thinking mode degrades results.

![Scientist examining cells under a microscope in a research laboratory](https://images.unsplash.com/photo-1630959305790-4c956ce6c0b6?auto=format&fit=crop&w=800&q=80)

## Access Options

Three official routes exist:

1. **Hugging Face** — Download weights (`google/cellgemma-e4b`) under the Apache 2.0 license. Full bfloat16 inference needs about 18 GB VRAM. A 4-bit path fits a 16 GB T4 for lighter demos (accuracy not formally benchmarked at 4-bit).

2. **Google Colab** — Official notebook at the Gemma docs repository. Free-tier T4 GPUs work with the 4-bit configuration.

3. **Google AI Studio** — Browser-based exploration without local setup. Suitable for quick checks before moving to code.

A Hugging Face Space also offers a no-code demo. The model card and preprint (“Predicting Transcriptional Responses to Diverse Perturbations with CellGemma”) contain the full technical details.

CellGemma is intended for research. The model card excludes clinical diagnosis, patient care, and medical decisions. Independent wet-lab validation of any predictions remains essential.

## Run a First Prediction in Colab

Open the official notebook:

https://colab.research.google.com/github/google-gemma/docs/blob/main/docs/notebooks/cellgemma-inference.ipynb

Sign in with a Google account and enable a GPU runtime (T4 is sufficient for the documented 4-bit path).

Install the required packages if the notebook does not already do so:

```python
!pip install -U transformers torch accelerate safetensors huggingface_hub bitsandbytes
```

Load the model. For free Colab, use 4-bit:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
import torch

MODEL_ID = "google/cellgemma-e4b"
bnb_config = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_compute_dtype=torch.bfloat16)

tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID,
    quantization_config=bnb_config,
    device_map="auto"
).eval()
```

The notebook ships dataset-specific ExpressionDecoders (for example, Tahoe for small-molecule screens or K562 for CRISPR). Match the decoder to your assay and cell type. Follow the notebook’s prompt construction exactly—do not rewrite the template.

Generate with temperature 0.7 and up to 8,192 new tokens to align with the published evaluation settings. The output lists residual genes (`+GENE` for upregulated, `-GENE` for downregulated).

For a local workstation with ≥18 GB VRAM, omit the BitsAndBytesConfig and load in bfloat16.

![Researcher working at a laboratory bench with scientific equipment](https://images.unsplash.com/photo-1707944746033-0232ca340fc6?auto=format&fit=crop&w=800&q=80)

## Tips for Useful Screens

Keep prompts fixed. Small wording changes alter predictions.

Start with public benchmark conditions before testing novel compounds or cell lines. The model was fine-tuned on ten public perturbation datasets; performance on held-out splits is reported in the preprint.

Run multiple samples (temperature 0.7 introduces variation) and look for genes that appear consistently.

Combine with existing open biology tools. For example, the AlphaGenome work covered in our earlier guide can supply variant context that CellGemma can then evaluate under different perturbations. See [Access DeepMind models for European researchers](/blog/access-deepmind-models-european-researchers-raise/).

Monitor VRAM and batch size. Large virtual screens are feasible on one GPU precisely because the model is small, but memory still grows with sequence length and batch size.

Treat every prediction as a hypothesis. The thyroid-cancer result required wet-lab confirmation.

## Watch the Official Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

CellGemma lowers the cost of asking “what if” about cellular responses. A graduate student can open the Colab notebook this afternoon. A lab with a single modern GPU can run systematic screens overnight. Because the weights are open under Apache 2.0, teams can also fine-tune or integrate the model into private pipelines without sending proprietary compound lists to an external API.

Start with the official notebook or the Hugging Face Space. Compare a known drug or knockdown against published data, then design the next experiment around the genes that move. The model does not replace the bench—it helps decide which experiments are worth running.

## Sources

- [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) — Google Blog, 1 December 2026
- [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) — Hugging Face model card and weights
- Official Colab notebook linked from the announcement and Gemma documentation
- DeepMind CellGemma page and preprint “Predicting Transcriptional Responses to Diverse Perturbations with CellGemma”
