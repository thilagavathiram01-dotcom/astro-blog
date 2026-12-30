---
title: "How to Run CellGemma Locally for Cell Response Prediction"
description: "Step-by-step guide to setting up and running Google DeepMind's open CellGemma model on a local GPU to predict how cells respond to drugs and CRISPR."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "ai"]
noindex: false
---

Researchers testing new cancer treatments often face a bottleneck. A single drug can trigger complex changes across many genes, and checking every candidate at the lab bench takes months. On 1 December 2026 Google DeepMind released CellGemma, an open model that predicts those changes from a cell's baseline state and a description of the treatment. It runs on a single modern workstation GPU and helped academic partners identify compounds that make resistant tumor cells visible to CAR-T immunotherapy.

This guide shows how to download the weights, load the model, and generate a prediction for a small-molecule drug or CRISPR knockdown. You will need a GPU with roughly 18 GB of VRAM for full bfloat16 inference, Python, and the Hugging Face libraries. For related structure-based work, see our guide to [AlphaFold Kinome kinase predictions](/blog/alphafold-kinome-access-guide/).

## What CellGemma does

CellGemma is built on the Gemma 4 E4B architecture. It has 4.5 billion effective parameters (8 billion total with embeddings) and a 16 000-token context. The model is non-conversational. It does not answer free-form questions. Instead it reads a prompt that contains the cell's top expressed genes and a perturbation, then outputs a ranked list of residual differentially expressed genes marked +GENE (up) or -GENE (down).

The residual design is deliberate. A simple statistical mean-shift already captures responses shared across many treatments. CellGemma only predicts the treatment-specific part that differs from that average. Across 32 held-out splits on ten public datasets it recovered about 49 % of the achievable biological signal, outperforming the mean-shift baseline on every split. The weights are released under Apache 2.0 on Hugging Face as google/cellgemma-e4b.

![Fluorescent cancer cells under a microscope showing DNA damage markers](https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=800&q=80)

## Setup on a local workstation

Install the required packages in a fresh virtual environment:

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Download the model. The first load pulls roughly 15 GB of weights:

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

The repository also ships dataset-specific ExpressionDecoders. These small MLPs turn the ranked gene list into continuous expression and log-fold-change vectors. Load one that matches your assay (for example tahoe for certain small-molecule screens or k562 for CRISPR):

```python
from huggingface_hub import hf_hub_download
import json
import safetensors.torch
from torch import nn

def load_decoder(name: str):
    cfg = json.load(open(hf_hub_download(MODEL_ID, f"decoders/{name}/config.json")))
    # ExpressionDecoder class definition from the official model card
    # (omitted here for brevity; copy the full class from gemma.ai docs)
    decoder = ExpressionDecoder(cfg["input_dim"], cfg["hidden_dims"])
    weights = hf_hub_download(MODEL_ID, f"decoders/{name}/model.safetensors")
    decoder.load_state_dict(safetensors.torch.load_file(weights))
    mean_deltas = json.load(open(hf_hub_download(MODEL_ID, f"decoders/{name}/mean_delta_global.json")))
    return decoder.eval(), mean_deltas

decoder, mean_deltas = load_decoder("tahoe")
```

Full class and helper functions appear in the official model card and inference notebook. Match the decoder to your data type; decoders do not transfer across different normalization methods.

## Building a prompt and generating a prediction

A prompt has four parts: a fixed preamble, the perturbation description, the source cell as a space-separated list of its top 1 000 genes ordered by expression, and the mean-shift baseline in the same format.

```python
PREAMBLE = (
    "Examine how the single-cell sample, captured in 'Source:', responds "
    "transcriptionally to the perturbation under the stated experimental "
    "conditions. You are given the dataset-wide average prediction in 'Mean "
    "Global prediction:' and you need to predict the residual from that mean "
    "to the true final expression."
)

def build_prompt(perturbation_text: str, source_genes: str, baseline_genes: str) -> str:
    return (
        f"{PREAMBLE}\n\n{perturbation_text}\n\n"
        f"Source: {source_genes}\n\n"
        f"Mean Global prediction: {baseline_genes}\n"
        "Target: "
    )

prompt = build_prompt(
    "Drug: Panobinostat, SMILES: ... , concentration: 10 uM",
    "GENE1 GENE2 GENE3 ...",  # top 1000 from control cell
    "GENE4 GENE5 ..."         # mean-shift ranked genes
)

inputs = tokenizer(
    f"<bos><|turn>user\n{prompt}<turn|>\n<|turn>model\n",
    return_tensors="pt",
    add_special_tokens=False,
).to(model.device)

with torch.no_grad():
    outputs = model.generate(
        **inputs,
        max_new_tokens=8192,
        do_sample=True,
        temperature=0.7,
        pad_token_id=tokenizer.pad_token_id,
        eos_token_id=[tokenizer.eos_token_id, tokenizer.convert_tokens_to_ids("<turn|>")],
    )

result = tokenizer.decode(outputs[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True).strip()
print(result)  # e.g. +GPNMB -VIM +BLVRB ...
```

Parse the +GENE / -GENE tokens, then pass them through the ExpressionDecoder to obtain predicted expression and log-fold changes. The official inference guide on gemma.ai contains the complete reconstruction function.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for lab use

Start with the hosted demo on Hugging Face Spaces or the Google AI Studio app if you only need a quick look. For private or large-scale screens, local inference keeps data on your hardware.

Use the correct decoder for your assay. The repository includes 13 pretrained decoders covering small-molecule, CRISPR, cytokine, and clinical datasets. Retrain a decoder if your normalization differs.

Sample at temperature 0.7 with do_sample=True and up to 8 192 new tokens, as recommended in the model card. Higher temperatures increase diversity; lower values produce more deterministic rankings.

Treat every output as a hypothesis. In the CAR-T collaboration, CellGemma prioritized candidates that raised GPNMB on thyroid cancer cell lines. Wet-lab tests confirmed several compounds increased surface protein and enabled CAR-T cells to clear the tumor cells. The model card explicitly states it must not be used for clinical diagnosis or patient care.

![Scientist examining a DNA gel under UV light in a research laboratory](https://images.unsplash.com/photo-1579154392128-bf8c7ebee541?auto=format&fit=crop&w=800&q=80)

## Limits and next steps

CellGemma was trained on more than 564 million single-cell profiles and fine-tuned on ten public perturbation datasets. It covers four intervention classes: small-molecule drugs, cytokines, CRISPR (including combinations), and real-world treatments from patient tumor data. Performance is strongest on held-out splits within those distributions. New assays or cell types outside the training distribution require careful validation.

The residual architecture focuses capacity on treatment-specific signals, which is why it was the only model in DeepMind's study to beat the population mean-shift on all 32 benchmarks. Still, biological systems contain noise and context that no current model fully captures. Pair predictions with orthogonal assays and known pathway knowledge.

You can begin with the Colab notebook linked from the model card, the Hugging Face Space, or the local pipeline above. For collaboration on oncology use cases, DeepMind provides a form on the announcement page. The technical report is available as a preprint on bioRxiv.

## Sources

- Google DeepMind blog, CellGemma announcement, 1 December 2026: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- CellGemma model card: https://gemma.ai/models/cellgemma/model-card/
- Inference guide: https://gemma.ai/models/cellgemma/inference/
- Model weights: https://huggingface.co/google/cellgemma-e4b
- Technical report preprint: https://www.biorxiv.org/content/10.64898/2026.12.02.770332v1
- Official demo video: https://www.youtube.com/watch?v=OMJP67YRNXc
