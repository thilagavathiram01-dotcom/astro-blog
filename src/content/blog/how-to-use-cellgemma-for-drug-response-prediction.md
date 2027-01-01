---
title: "How to Use CellGemma for Drug Response Prediction"
description: "Step-by-step guide to running Google DeepMind's open CellGemma model on a single GPU to predict cell responses to drugs, cytokines, and CRISPR."
pubDate: 2027-01-01T12:00:00
heroImage: "https://images.unsplash.com/photo-1631556097152-c39479bbff93?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. The open model predicts how human cells change gene activity after drugs, cytokines, or CRISPR edits. It runs on a single modern workstation GPU and helped identify compounds that make resistant tumor cells vulnerable to CAR T immunotherapy.

Researchers can now screen thousands of candidates virtually before any wet-lab work. This guide shows you how to load the weights, format a prompt, and generate predictions.

## What CellGemma Does

CellGemma is built on the Gemma 4 E4B architecture. It has 8 billion total parameters and 4.5 billion effective parameters. The model is non-conversational. It does not answer free-form questions. Instead it reads a fixed prompt and outputs a ranked list of residual differentially expressed genes.

The residual approach is the key design choice. The model receives a dataset-wide mean-shift baseline and predicts only the genes that move up or down relative to that average. This focuses capacity on treatment-specific signals rather than shared background responses.

Google trained CellGemma on more than 564 million cell states. The training data covers small-molecule drugs, cytokines, CRISPR perturbations (including combinations), and real-world patient tumor treatments. A single checkpoint handles all four modalities. Dataset-specific ExpressionDecoders then convert the ranked gene list into continuous expression and log-fold change values.

![Fluorescent blue cells under a microscope](https://images.unsplash.com/photo-1631556097152-c39479bbff93?auto=format&fit=crop&w=800&q=80)

## Lab Validation and CAR T Results

In collaboration with researchers at the University of Pennsylvania, the team ran a large virtual screen. They looked for drugs and gene targets that increase surface GPNMB on thyroid cancer cells that previously showed little or no expression of the protein. GPNMB is a target of interest for CAR T therapy across multiple cancers.

CellGemma screened nearly 20,000 human genes and 15,000 drugs. Several prioritized compounds raised GPNMB protein on GPNMB-low or negative thyroid cancer cell lines. When researchers pretreated the cells with one of the top compounds and then co-cultured them with GPNMB-targeting CAR T cells, the tumor cells were eliminated. CAR T cells alone could not clear the same cells.

The result is a laboratory proof-of-concept. It shows how the model can prioritize candidates that later succeed in wet-lab tests. The full technical report is available on bioRxiv.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Hardware and License Requirements

The weights are available on Hugging Face as `google/cellgemma-e4b` under the Apache 2.0 license. Full bfloat16 inference needs roughly 18 GB of VRAM. A 4-bit quantization path fits on a 16 GB T4 or similar card, though it is not formally benchmarked by Google.

You can also try the model in Google Colab, Google AI Studio, or a Hugging Face Space without local setup. For private or high-volume work, local inference on a workstation GPU is the intended path.

If you already work with other open Google models, the same Hugging Face Transformers workflow applies here. See our guide on [developer tips for Gemini models](/blog/5-developer-tips-for-working-with-gemini-4/) for general practices around prompting and deployment.

![Scientist examining samples under a microscope in a laboratory](https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Run a Prediction

Install the required packages:

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Load the model and tokenizer in bfloat16:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", dtype=torch.bfloat16
).eval()
```

The prompt must follow the exact template the model was trained on. It includes a preamble, the perturbation description, the top 1,000 expressed genes of the baseline cell (as a space-separated list), and the mean-shift baseline prediction. Changing the wording or adding a system prompt can degrade results.

Wrap the prompt in Gemma 4 turn tokens and generate with temperature 0.7 and up to 8,192 new tokens. The model returns a ranked list of genes prefixed with `+` (upregulated) or `-` (downregulated).

A matching ExpressionDecoder (shipped in the repository under `decoders/`) then maps that list plus the original baseline expression into full expression and log-fold change vectors. The model card on Hugging Face includes complete example code for both a small-molecule drug and a CRISPR knockdown.

## Tips for Best Results

Use the sampling settings from the model card: `do_sample=True`, `temperature=0.7`, and `max_new_tokens=8192`. Tokenize with `add_special_tokens=False` after manually wrapping the prompt so the beginning-of-sequence token is not added twice.

Keep the fixed prompt format. The model was trained on a specific structure that includes the dataset-wide mean-shift baseline. Removing or rewriting that section reduces accuracy.

Start with one of the provided control cell examples in the repository before building your own inputs. The controls include ready-made gene lists and expression values for several datasets.

For large screens, run inference in batches and post-process the ranked gene lists offline. The residual design keeps each prediction relatively compact.

## Conclusion

CellGemma lowers the hardware barrier for virtual cell screens. A single workstation GPU is enough to prioritize drugs and gene targets before any physical experiment. The open weights and dataset-specific decoders let labs integrate the model into existing pipelines.

The CAR T validation shows that some predictions translate to measurable biological effects in the lab. Researchers can now download the weights, follow the official prompt format, and begin testing candidates on their own cell lines.

## Sources

- Google DeepMind blog: CellGemma announcement (December 1, 2026)
- Hugging Face model card: google/cellgemma-e4b
- Technical report on bioRxiv
- Official inference examples in the model repository and Gemma documentation
