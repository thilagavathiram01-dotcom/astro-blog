---
title: "How to Run CellGemma for Virtual Drug Screening"
description: "Step-by-step guide to load Google DeepMind’s open CellGemma model and run virtual drug and gene perturbation screens on a single GPU."
pubDate: 2026-12-06T22:30:00
heroImage: "https://images.unsplash.com/photo-1576091160651-e028ca26a943?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "google", "developer"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. The open model predicts how human cells change gene expression after a drug, a cytokine, a CRISPR edit, or a recorded clinical treatment. It runs on a single modern workstation GPU and ships under Apache 2.0.

Researchers already used it to screen more than a million virtual conditions. The work pointed to small-molecule drugs that raised a surface marker on thyroid cancer cells so CAR T cells could clear them in the lab. This guide shows the practical path: load the weights, format a cell as a “cell sentence,” generate residual gene ranks, and decode them into numbers.

![Laboratory researcher preparing genetic samples for analysis](https://images.unsplash.com/photo-1576091160651-e028ca26a943?auto=format&fit=crop&w=800&q=80)

## What CellGemma actually predicts

CellGemma is built on Gemma 4 E4B. It adds nearly 20,000 dedicated tokens so each human protein-coding gene is one unit instead of being split into subwords. A cell becomes a ranked list of its most active genes.

The model does not predict every gene from scratch. It receives a dataset-wide mean response and predicts only the residual—the genes that move up or down beyond that average. A second stage, a small dataset-specific ExpressionDecoder, turns the ranked residual list into continuous expression values and log-fold changes.

It covers four perturbation types: small-molecule drugs, cytokines, CRISPR genetic changes, and real-world treatments from patient tumor data. The checkpoint is about 8 billion total parameters (4.5 billion effective). A 24 GB GPU is a comfortable starting point.

Google’s own benchmarks show it recovers more true biological signal than a simple statistical average across 32 held-out splits. Results are research outputs. They are not diagnoses or treatment recommendations.

## Set up a local environment

You need Python 3.11 or later and a GPU with roughly 16–24 GB of VRAM for full-precision inference. A free Google Colab with an L4 or T4 also works for the 4-bit path.

Create a clean environment and install the required packages:

```bash
python -m venv cellgemma-env
source cellgemma-env/bin/activate
pip install -U transformers torch accelerate safetensors huggingface_hub
```

The official weights live at `google/cellgemma-e4b` on Hugging Face. The repository is not gated. Download starts as soon as you load the model.

You can also open the zero-install Hugging Face Space or the bundled Google AI Studio app for a quick browser test before you write code.

## Load the model and a decoder

The following pattern follows the model card. It loads CellGemma and one ExpressionDecoder (here the Tahoe small-molecule decoder).

```python
import json
from huggingface_hub import hf_hub_download
import torch
from torch import nn
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", torch_dtype=torch.bfloat16
).eval()

def load_hf_json(filename: str):
    with open(hf_hub_download(MODEL_ID, filename), encoding="utf-8") as f:
        return json.load(f)

class ExpressionDecoder(nn.Module):
    def __init__(self, input_dim, hidden_dims, max_exp_arg=88.0):
        super().__init__()
        self.max_exp_arg = max_exp_arg
        self.bn0 = nn.BatchNorm1d(input_dim + 1)
        layers, d = [self.bn0], input_dim + 1
        for h in hidden_dims:
            layers += [nn.Linear(d, h), nn.ReLU()]
            d = h
        self.mlp = nn.Sequential(*layers, nn.Linear(d, 1))

    def forward(self, features, control_expression):
        eps, ctrl = 1e-6, control_expression.view(-1, 1)
        x = self.mlp(torch.cat([features, ctrl], dim=1))
        ctrl_safe = ctrl - torch.where(x >= 0, eps, -eps)
        exp_term = (x / ctrl_safe).clamp(max=self.max_exp_arg)
        neg_delta = ctrl_safe * (torch.exp(exp_term) - 1.0)
        return torch.where(x > 0, x, neg_delta) + eps

def load_decoder(name: str):
    cfg = load_hf_json(f"decoders/{name}/config.json")
    decoder = ExpressionDecoder(cfg["input_dim"], cfg["hidden_dims"])
    weights = hf_hub_download(MODEL_ID, f"decoders/{name}/model.safetensors")
    decoder.load_state_dict(torch.load(weights, map_location="cpu"))
    mean_deltas = load_hf_json(f"decoders/{name}/mean_delta_global.json")
    return decoder.eval(), mean_deltas
```

The full model card on gemma.ai contains the complete reconstruction helpers. Start with the Tahoe or K562 decoder while you learn the prompt format.

![DNA double helix structure against a dark background](https://images.unsplash.com/photo-1628595351029-c2bf17511435?auto=format&fit=crop&w=800&q=80)

## Run a first virtual screen

A minimal prompt needs three pieces:

1. A short preamble that tells the model to predict the residual.
2. The perturbation description (drug name, SMILES, concentration, or gene target).
3. The baseline cell as a space-separated list of its top expressed genes, plus the mean-shift baseline.

The model then generates a ranked list of residual genes marked `+GENE` or `-GENE`. Pass that list plus the baseline expression into the matching ExpressionDecoder to recover continuous values.

For a quick browser trial, open the official Hugging Face Space linked from the DeepMind post. It already contains sample controls and runs both drug and knockdown examples without a local GPU.

When you move to your own data, keep the same gene ranking order the training data used. A mismatched baseline produces noisy residuals.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips and limits

- Use the provided sample controls first. They match the decoder’s expected gene order.
- Temperature around 0.7 and a long max-new-tokens setting (several thousand) appear in the official examples.
- The model is research-only. Predictions still need wet-lab confirmation.
- Apache 2.0 lets academic and commercial groups download and adapt the weights, but always check dataset licenses for the original training data.
- For very large screens, batch the residual generation and run the lightweight decoder on CPU.

If you already work with other open biology models, the same local-first pattern used for [AlphaGenome Atlas variant ranking](/blog/alphagenome-atlas-avi-variant-guide/) applies here: keep computation on your own hardware and treat outputs as hypotheses.

![Glowing DNA helix rendered in 3D](https://images.unsplash.com/photo-1732046801426-f32529468176?auto=format&fit=crop&w=800&q=80)

## Next steps

1. Open the Hugging Face Space and run the Panobinostat example.
2. Clone the official inference notebook from gemma.ai and run it on Colab.
3. Load the local weights and replace the sample control with one of your own ranked gene lists.
4. Compare the residual ranks against a known perturbation before you scale to thousands of compounds.
5. Cite the DeepMind preprint and model card in any publication.

CellGemma is available today on Hugging Face, Google Colab, and Google AI Studio. The full technical report and model card contain the exact prompt templates, decoder list, and benchmark tables.

**Sources**

- Google DeepMind blog, CellGemma announcement, 1 December 2026: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- CellGemma model card: https://gemma.ai/models/cellgemma/model-card/
- Hugging Face weights: https://huggingface.co/google/cellgemma-e4b
- Official preprint (linked from the announcement)
