---
title: "How to Run CellGemma for Virtual Cell Drug Screens"
description: "Step-by-step guide to using Google DeepMind's open CellGemma model on Hugging Face or Colab to predict human cell responses to drugs and gene edits."
pubDate: 2026-12-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. The open model predicts how human cells change gene activity after drugs, cytokines, CRISPR edits, or real-world treatments. Researchers can run large virtual screens on a single workstation GPU under an Apache 2.0 license.

This guide shows how to access and run CellGemma for research use. It covers the Hugging Face Space, Colab notebook, and local setup. CellGemma is not a chatbot. It outputs ranked residual differentially expressed genes (+GENE or -GENE) relative to a mean baseline.

![Microscopic view of stained cells under a microscope](https://images.unsplash.com/photo-1631048005681-79a19681e4fd?auto=format&fit=crop&w=800&q=80)

## What CellGemma Does

CellGemma builds on the Gemma 4 E4B architecture. It has about 4.5 billion effective parameters and an 8 billion total with embeddings. The model was trained on more than 564 million cell states. It includes nearly 20,000 dedicated tokens for human protein-coding genes so each gene is one token rather than split pieces.

It represents a cell as a "cell sentence" of its most active genes. The model then predicts only the genes that shift up or down beyond the expected average response to a perturbation. This focuses on treatment-specific signals instead of background noise. Official benchmarks show it beats a mean-shift baseline on all 32 held-out splits across 10 datasets.

In one collaboration, researchers used CellGemma to screen nearly 20,000 genes and 15,000 small molecules. It prioritized drugs that raised GPNMB expression on thyroid cancer cells. Lab tests confirmed the drugs enabled GPNMB-targeted CAR T cells to clear previously resistant tumor cells within 48 hours.

The model is for research only. It is not approved for clinical diagnosis, patient care, or medical decisions. Always validate predictions in the wet lab.

## Access Options

You can try CellGemma without local hardware:

- Hugging Face Space for interactive demos.
- Google Colab notebook with preloaded examples.
- Google AI Studio for browser-based runs.

Weights live at `google/cellgemma-e4b` on Hugging Face. Full bf16 needs roughly 18 GB VRAM. A 16 GB T4 can load a 4-bit version via bitsandbytes.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Step-by-Step: Run in Google Colab

1. Open the official Colab notebook linked from the Gemma model card or DeepMind blog. It is titled something like "Predict cellular perturbations with CellGemma".

2. Sign in with a Google account and enable GPU runtime (Runtime > Change runtime type > T4 or better).

3. Run the first cells to install dependencies:

```
pip install -U transformers torch accelerate safetensors huggingface_hub
```

4. Load the model and tokenizer:

```
from transformers import AutoModelForCausalLM, AutoTokenizer
MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", dtype=torch.bfloat16
).eval()
```

5. Follow the notebook to load an ExpressionDecoder matching your assay (for example, Tahoe for small molecules or Norman for CRISPR). Supply a baseline cell sentence (top expressed genes), the perturbation description, and the average response.

6. Generate the residual gene list. Sample at temperature 0.7 and set max new tokens high enough (around 8192) to match published benchmarks. The output lists genes that move relative to baseline, most changed first.

7. Parse +GENE (up) and -GENE (down) tokens. Compare against known biology or follow up in the lab.

The notebook includes helper code for both drug and genetic knockdown examples. Keep the prompt structure fixed; rewording can degrade results.

![Scientist examining samples under a microscope in a research lab](https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=800&q=80)

## Local Setup with Hugging Face Transformers

For repeated local screens on your own GPU:

1. Create a Python environment with PyTorch and Transformers installed.

2. Download the weights and any needed decoder files from the Hugging Face repo.

3. Use the same load pattern as Colab. For lower VRAM, switch to 4-bit quantization.

4. Prepare input as ordered gene tokens for the untreated cell plus the perturbation context (molecular structure for drugs, protein network for genes).

5. Run inference and decode the residual DEG list. Match the decoder to your dataset type (Tahoe, L1000, Norman, VCC, TISCH, and others ship with the repo).

Because the model is small, a modern workstation GPU handles large batches. This keeps sensitive data private and avoids cloud costs.

If you already run other Gemma 4 models locally, the workflow is similar. See our related guide on [running Gemma 4 on a 16 GB laptop](/blog/how-to-run-gemma-4-12b-locally-on-a-16gb-laptop/) for hardware tips that also apply here.

## Tips for Better Results

- Match the ExpressionDecoder to your exact assay and cell context. Wrong decoder lowers accuracy.
- Use the fixed prompt format from the model card. Do not add system messages or chain-of-thought tokens.
- Start with known perturbations to confirm the setup recovers expected signals.
- Run multiple samples (temperature 0.7 produces variation) and look for consistent high-ranking genes.
- Cross-check predictions with public datasets before committing lab resources.
- Remember the output is residual change versus the dataset average, not absolute expression.

## Limitations and Next Steps

CellGemma captures nearly 50 percent more true biological signal than a simple statistical average, yet it is still a model. Performance varies by dataset and split. It does not replace experimental validation.

The open weights let computational biologists and academic labs screen candidates faster. Pair predictions with orthogonal assays and independent replication.

## Sources

- Google DeepMind blog: CellGemma announcement (December 1, 2026)
- CellGemma model card on Gemma.ai and Hugging Face
- Official Colab notebook and Hugging Face Space
- Preprint: Predicting Transcriptional Responses to Diverse Perturbations with CellGemma
- Google DeepMind YouTube: CellGemma: Simulating how cells respond to drugs (OMJP67YRNXc)
