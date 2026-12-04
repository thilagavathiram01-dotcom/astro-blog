---
title: "How to Get Started with CellGemma for Cell Response Prediction"
description: "Step-by-step guide to running Google DeepMind's open CellGemma model on Hugging Face or Colab to predict cell reactions to drugs and CRISPR on one GPU."
pubDate: 2026-12-04T23:30:00
heroImage: "https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google DeepMind released CellGemma on December 1, 2026. It is an open foundation model that predicts how human cells respond to candidate treatments. Built on the Gemma 4 E4B architecture, it runs on a single modern workstation GPU. Researchers used it to screen thousands of drugs and genes virtually, then confirmed hits that sensitize resistant tumor cells to CAR T immunotherapy in the lab.

Drug discovery often relies on slow physical trial-and-error. CellGemma changes that by letting scientists prioritize promising interventions before they reach the bench. It is released under the Apache 2.0 license so academic and industry teams can use it directly.

![Fluorescent cancer cells under a microscope showing DNA damage markers](https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=800&q=80)

## What CellGemma predicts

CellGemma models four types of biological interventions: small-molecule drugs, cytokines (immune signaling proteins), CRISPR genetic perturbations, and real-world treatments from patient tumor datasets. It can also handle combinations of genetic changes.

The model represents a cell as a “cell sentence” — an ordered sequence of its active genes. Nearly 20,000 dedicated gene tokens keep each gene intact instead of splitting names into pieces. It focuses on treatment-specific changes relative to the average response, which helps it beat simple statistical baselines across all 32 evaluation splits in the technical report.

Full bfloat16 inference needs roughly 18 GB of VRAM. A 4-bit path fits on a 16 GB T4 for lighter demos. Sampling temperature is 0.7, so gene lists vary slightly between runs. Keep the prompt structure fixed; rewording the instruction or adding a system prompt can degrade results.

## Access the model

CellGemma is available in three places:

- Hugging Face model weights and Space: `google/cellgemma-e4b`
- Google Colab notebook for inference
- Google AI Studio bundled app

No special approval is required. Download the weights and helper files directly from Hugging Face.

![Scientist analyzing genomic data on a computer in a research laboratory](https://images.unsplash.com/photo-1578496479939-722d9dd1cc5b?auto=format&fit=crop&w=800&q=80)

## Run a prediction in Colab

Open the official Colab notebook linked from the model card. Select a GPU runtime (L4 recommended, T4 for the 4-bit path).

Install the core libraries if they are not already present:

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Load the model:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID,
    device_map="auto",
    torch_dtype="bfloat16",
).eval()
```

Format a perturbation prompt according to the model card. Wrap it in the Gemma 4 turn tokens and generate with temperature 0.7 and a high max_new_tokens value (8192 is used in benchmarks). The first stage returns a ranked list of genes that move up or down. A second stage with the ExpressionDecoder converts that list into numerical log-fold changes.

For a quick no-code trial, open the Hugging Face Space and submit a drug or CRISPR example. Results appear in the browser.

## Hardware and prompt tips

- Use a single GPU with at least 18 GB VRAM for full precision. Cloud instances with an A10 or better work well.
- On free Colab T4, switch to 4-bit loading with bitsandbytes. Google notes this path is for lightweight demos and has not been formally benchmarked.
- Do not alter the instruction preamble. Keep sections in the documented order.
- Start with the provided control cells and decoders for the supported datasets.
- Run multiple seeds if you need a range of possible gene lists.

The same lightweight approach that makes CellGemma practical also appears in other open health models. See our guide on [getting started with MedGemma 2](/blog/how-to-get-started-with-medgemma-2/) for related offline clinical tool patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/JWoXgbLcxxs"
    title="CellGemma Explained: Google's Virtual Cell, Tested"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## From prediction to the lab

In one collaboration, researchers used CellGemma to run over one million virtual simulations across nearly 20,000 genes and 15,000 drugs. The goal was to increase expression of the surface protein GPNMB on thyroid cancer cells that previously showed little or none. Several prioritized drugs raised GPNMB levels. When the pretreated cells were co-cultured with human GPNMB CAR T cells, the tumor cells were eliminated within 48 hours — something CAR T cells alone could not achieve.

This is a laboratory proof-of-concept. CellGemma outputs are predictions that still require experimental validation. The model is not a substitute for wet-lab work or clinical judgment.

## Next steps

1. Read the technical preprint linked from the Google blog post.
2. Try the Hugging Face Space or the Colab notebook with a sample drug or CRISPR knockdown.
3. Load the weights locally if you have a suitable GPU and run a small screen against your own control cells.
4. Validate any high-priority hits at the bench before advancing them further.
5. Check the model card for the exact prompt format and decoder usage.

CellGemma is available today under Apache 2.0 on Hugging Face, with supporting notebooks and a browser demo. Official documentation and the research report contain the full benchmark details and usage constraints.

**Sources**

- Google Blog: CellGemma: Predicting cell responses to help accelerate cancer research (1 Dec 2026) — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- Hugging Face model: google/cellgemma-e4b — https://huggingface.co/google/cellgemma-e4b
- Official Colab inference notebook — https://colab.research.google.com/github/google-gemma/docs/blob/main/docs/notebooks/cellgemma-inference.ipynb
- Technical report PDF linked from the announcement
