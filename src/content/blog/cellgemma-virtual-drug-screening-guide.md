---
title: "How to Use CellGemma for Virtual Drug Screening (2026 Guide)"
description: "Step-by-step guide to accessing and running Google DeepMind's open CellGemma model for predicting cellular responses to drugs and gene edits."
pubDate: 2026-12-03T09:00:00
heroImage: "https://images.unsplash.com/photo-1578496479914-7ef3b0193be3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to"]
noindex: false
---

Researchers can now screen thousands of potential drug treatments virtually before stepping into a wet lab. Google DeepMind released CellGemma on December 1, 2026, an open foundation model that predicts how human cells respond to candidate treatments.<grok type="render_inline_citation" citation_id="75" />

Built on the Gemma 4 E4B architecture, the model runs on a single modern workstation GPU. It was trained on more than 564 million cell states and covers small-molecule drugs, cytokines, CRISPR perturbations, and real-world clinical treatments.<grok type="render_inline_citation" citation_id="75" />

This guide shows how to access CellGemma, run basic predictions, and interpret the results for research use.

## What CellGemma Does

CellGemma treats a cell as a "cell sentence" — an ordered sequence of its active genes. Nearly 20,000 dedicated tokens represent whole human genes rather than splitting them into subword pieces. This preserves gene identity and lets the model hold richer biological sequences.<grok type="render_inline_citation" citation_id="75" />

The model predicts residual changes in gene expression relative to a population average response. It focuses on treatment-specific shifts rather than generic stress responses that look the same across many drugs. In collaboration with academic partners, predictions helped identify drugs that sensitize previously resistant tumor cells to CAR T immunotherapy. Lab tests confirmed the results.<grok type="render_inline_citation" citation_id="75" />

![Fluorescent cancer cells under a microscope](https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=800&q=80)

## Access Options

CellGemma is released under the Apache 2.0 license. Weights are available without gating on Hugging Face at `google/cellgemma-e4b`. You can also try interactive demos on a Hugging Face Space, Google Colab, or a bundled app in Google AI Studio.<grok type="render_inline_citation" citation_id="75" />

For local runs, a GPU with roughly 18 GB of VRAM handles the full bfloat16 path. A 4-bit path fits smaller cards such as a 16 GB T4, which is common on free Colab tiers.<grok type="render_inline_citation" citation_id="82" />

## Step-by-Step: Run a Prediction Locally

Start by creating a fresh Python environment and installing the required packages.

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Load the model and tokenizer. The model card provides this pattern:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", dtype=torch.bfloat16
).eval()
```

CellGemma is non-conversational. Stick to the fixed prompt template from the model card. Changing the template, adding a system prompt, or enabling thinking mode degrades prediction quality. Recommended sampling uses temperature 0.7 with sampling enabled and a maximum of 8,192 new tokens.<grok type="render_inline_citation" citation_id="83" />

The pipeline has two stages. CellGemma first predicts ranked residual differentially expressed genes (+GENE for upregulated, -GENE for downregulated). Dataset-specific ExpressionDecoders then convert those rankings into quantitative expression changes. Match the decoder to your assay and cell context. The repository ships decoders for small-molecule screens, CRISPR knockdowns, cytokines, and clinical cohorts.<grok type="render_inline_citation" citation_id="84" />

![Scientist examining samples under a laboratory microscope](https://images.unsplash.com/photo-1630959305790-4c956ce6c0b6?auto=format&fit=crop&w=800&q=80)

## Interpreting Results

Outputs list genes expected to rise or fall, each with a predicted change. A gene knockdown typically finishes in one to two minutes. A drug perturbation takes longer, around nine minutes on typical hardware. Results represent relative shifts from the mean response, isolating treatment-driven effects.<grok type="render_inline_citation" citation_id="78" />

In one published collaboration, the model screened nearly 20,000 genes and 15,000 drugs virtually. It prioritized compounds that raised GPNMB expression on thyroid cancer cells. Subsequent wet-lab tests showed that pretreating cells with the prioritized drugs enabled GPNMB-targeted CAR T cells to clear the tumor cells, while CAR T cells alone could not.<grok type="render_inline_citation" citation_id="75" />

These remain laboratory proof-of-concept findings. They do not constitute clinical evidence or approved treatments.

## Tips for Productive Use

- Pair predictions with the matching ExpressionDecoder for your dataset. Mismatched decoders produce unreliable numbers.
- Start with the official Hugging Face Space or Colab notebook to confirm the workflow before investing in local GPU time.
- Review the full preprint for benchmark details. CellGemma was the only model in the study to beat a simple statistical average across all 32 evaluation splits.<grok type="render_inline_citation" citation_id="75" />
- Note data licensing. Some training datasets carry non-commercial or academic-use restrictions. Check terms before any commercial application.
- For related open AI tools, see our guide to [accessing Genie 4 interactive worlds](/blog/access-genie-4-project-genie-guide/).

## Conclusion

CellGemma lowers the barrier for virtual cellular screening. Researchers can prioritize candidates on a single GPU instead of relying solely on slow, expensive bench testing. Download the weights, try the demos, and read the preprint before designing follow-up experiments.

## Sources

- [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) — Google Blog, December 1, 2026
- [CellGemma model card](https://gemma.ai/models/cellgemma/model-card/) — Gemma Docs
- [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) — Hugging Face

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
