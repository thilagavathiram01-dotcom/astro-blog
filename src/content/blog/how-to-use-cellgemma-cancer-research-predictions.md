---
title: "How to Use CellGemma for Cancer Research Predictions"
description: "Step-by-step guide to using Google DeepMind's open CellGemma model to predict human cell responses to drugs and accelerate cancer research."
pubDate: 2026-12-02T15:00:00
heroImage: "https://images.unsplash.com/photo-1714845596426-b794e7b56ae1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. This open model predicts how human cells change gene activity after drugs, cytokines, CRISPR edits, or real-world treatments. Researchers already used it to find compounds that made resistant thyroid cancer cells respond to CAR T immunotherapy in lab tests.

Physical experiments take time and money. CellGemma runs virtual screens on a single modern workstation GPU. You can prioritize candidates before touching a lab bench.

![Microscopic view of stained cells and tissue structures](https://images.unsplash.com/photo-1714845596426-b794e7b56ae1?auto=format&fit=crop&w=800&q=80)

## What CellGemma Does

CellGemma builds on the Gemma 4 E4B architecture. It has about 4.5 billion effective parameters and fits in roughly 18 GB of VRAM in bfloat16. A 4-bit version runs on a 16 GB T4 GPU.

The model treats each cell as a “cell sentence.” It uses nearly 20,000 dedicated tokens so every human gene is one unit instead of broken pieces. It focuses on genes that actually shift up or down relative to the average response. This captures treatment-specific changes and resistance pathways.

It was trained on more than 564 million cell states. Fine-tuning covered 10 public perturbation datasets spanning drugs, cytokines, CRISPR, and clinical samples. On 32 held-out benchmarks it beat a simple population-average baseline across every split.

In one collaboration, researchers ran over one million virtual simulations across nearly 20,000 genes and 15,000 drugs. The goal was to raise GPNMB surface protein on thyroid cancer cells that expressed little of it. Several prioritized drugs increased GPNMB. Pretreating cells with those drugs let human GPNMB CAR T cells eliminate the tumor cells in culture. CAR T cells alone could not.

## How to Try CellGemma

You do not need a local GPU to start. Google provides three ready options.

### 1. Hugging Face Space (fastest start)

Open the [CellGemma Hugging Face Space](https://huggingface.co/spaces/google/cellgemma). Choose a preset drug such as Panobinostat on A549 cells or a CRISPR knockdown like MYC on K562 cells. Click run. You see the predicted residual differentially expressed genes and top up- and down-regulated genes. No code required.

### 2. Google Colab notebook

Use the official Colab linked from the announcement and Gemma docs. It loads `google/cellgemma-e4b`, installs the needed libraries, and shows how to call the prediction pipeline. Free-tier Colab can run the 4-bit path. The notebook includes examples for Tahoe drug screens and K562 gene knockdowns.

### 3. Local Python with Transformers

Install the packages:

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Load the model:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID,
    device_map="auto",
    dtype=torch.bfloat16,
).eval()
```

Weights live at [huggingface.co/google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) under Apache 2.0. The repository also ships dataset-specific decoders. Match the decoder to your assay (for example, Tahoe for certain small-molecule screens).

Google AI Studio offers another no-code entry point. Full inference details and the scientific preprint appear in the [official blog post](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/).

![Scientist examining cells under a microscope in a research lab](https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Run a Simple Prediction

1. Decide your context. Pick a cell type or dataset that has a matching decoder (Tahoe, K562, and others ship with the model).
2. Prepare the input. For a drug, supply the name, SMILES string, and concentration. For a gene knockdown, supply the gene symbol.
3. Load the tokenizer, model, and the appropriate ExpressionDecoder.
4. Format the prompt exactly as the model card and Colab expect. Keep the prompt fixed; rewording can degrade output.
5. Generate with temperature 0.7 and a sufficient max new tokens (benchmarks used 8192).
6. Parse the output. The model returns a compact list of genes that move, marked with direction and magnitude relative to the average response.
7. Rank candidates. Run many perturbations, score the residual changes, and shortlist compounds or edits for wet-lab follow-up.

Because the model is non-conversational, treat it as a specialized predictor rather than a chat system. Output varies slightly across runs due to sampling.

## Lab Validation and Limits

The CAR T experiment is a proof-of-concept in cell culture. Effects varied by cell line. One compound raised GPNMB across three thyroid lines and improved CAR T killing in two of them. Results come from a preprint; they are not yet peer-reviewed clinical data.

CellGemma recovers more true biological signal than a mean-shift baseline, yet absolute correlations remain moderate on some held-out splits. It does not replace experimental validation. Use it to narrow the search space, then confirm in living cells.

Training data include public sets with their own licenses. Check terms before any commercial use.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Productive Screens

- Start with the Hugging Face Space or Colab to learn the output format before writing custom code.
- Use the full-precision path when you need the highest fidelity; reserve 4-bit for quick exploration.
- Combine genetic and chemical screens the way the DeepMind team did for GPNMB.
- Document the exact prompt, temperature, and decoder for every run so results stay reproducible.
- Pair predictions with existing tools. If you already work with Gemini models for other analysis, see how we added [Gemini 4 Hydrogen to Android apps with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Conclusion

CellGemma gives researchers a practical way to run large virtual screens of drugs and gene targets on ordinary hardware. The open weights, Colab, and browser demo lower the barrier. The thyroid cancer CAR T results show the approach can surface candidates worth testing in the lab.

Download the model, run a few example predictions, and compare the ranked residual genes against your own controls. The next useful experiment may already be ranked in the output list.

## Sources

- Google DeepMind blog: CellGemma announcement (1 December 2026)
- Model card and inference notebook on gemma.ai and Hugging Face
- YouTube: CellGemma: Simulating how cells respond to drugs (Google DeepMind)
