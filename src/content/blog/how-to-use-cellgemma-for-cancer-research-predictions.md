---
title: "How to Use CellGemma to Predict Cell Responses"
description: "Step-by-step guide to CellGemma, Google's open model that predicts how cells respond to drugs and gene targets for cancer research."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Researchers can now screen thousands of potential cancer treatments in hours instead of months. Google DeepMind released CellGemma on December 1, 2026. The open model predicts how human cells change gene activity after a drug, cytokine, CRISPR edit, or clinical treatment. It runs on a single modern workstation GPU.

This guide shows how to access CellGemma, run a basic prediction, and understand its outputs. All details come from Google’s official announcement and model card.

![Scientist examining samples under a microscope in a laboratory](https://images.unsplash.com/photo-1630959305790-4c956ce6c0b6?auto=format&fit=crop&w=800&q=80)

## What CellGemma Does

CellGemma is built on the Gemma 4 E4B architecture. It has about 4.5 billion effective parameters and an extended vocabulary of nearly 20,000 human gene tokens. The model represents a cell as a “cell sentence”: its top expressed genes listed in order.

Given a baseline cell state and a perturbation description, it outputs a ranked list of residual differentially expressed genes. Residual means the change beyond the dataset’s average response. A separate ExpressionDecoder then converts that list into log-fold-change values for a specific dataset.

The model covers four perturbation types: small-molecule drugs, cytokines, CRISPR genetic edits (single or combinatorial), and real-world clinical treatments from patient data. It was trained on more than 564 million cell states and fine-tuned on ten public perturbation datasets.

In a collaboration with academic partners, CellGemma prioritized drugs that increased GPNMB surface expression on thyroid cancer cells. Lab tests confirmed that pretreated cells became sensitive to GPNMB-targeted CAR T cells, which then eliminated the tumor cells.

## How to Access CellGemma

You do not need special approval. The weights are on Hugging Face under Apache 2.0.

### Fastest way: Hugging Face Space or AI Studio

1. Open the official Space at huggingface.co/spaces/google/cellgemma.
2. Choose a preset (for example Panobinostat on A549 cells or MYC knockdown on K562 cells).
3. Click Run. The demo shows predicted up- and down-regulated genes and radial expression shifts.

Google AI Studio also hosts a CellGemma Studio applet for browser-based trials.

### Google Colab

Google provides a Colab notebook. Open it from the Gemma documentation, select a GPU runtime (L4 or T4), and run all cells. The notebook loads the model and runs example screens.

### Local installation

Install the required libraries:

```bash
pip install -U transformers torch accelerate safetensors huggingface_hub
```

Then load the model:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL_ID = "google/cellgemma-e4b"
tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID,
    torch_dtype="auto",
    device_map="auto"
)
```

A single modern GPU with roughly 18 GB VRAM handles full precision. Quantized versions run on smaller hardware or free Colab.

![Microscopic view of stained cells and tissue structures](https://images.unsplash.com/photo-1714845596426-b794e7b56ae1?auto=format&fit=crop&w=800&q=80)

## Running a Prediction

CellGemma expects a fixed prompt template. Changing the format can degrade results. The structure is:

- Preamble describing the task
- Perturbation details (drug name, SMILES, concentration, or gene knockdown sentence)
- Baseline cell as “Source:” followed by the top 1,000 genes
- Dataset mean shift as “Mean Global prediction:”
- “Target:” for the model to complete

Wrap the prompt in the Gemma turn format and generate. The model returns a compact ranked list such as “+GENE1 -GENE2 +GENE3 …”.

Download the matching ExpressionDecoder for your dataset from the same Hugging Face repository. It maps the residual list back to expression values on that dataset’s scale.

For production-scale screens, deploy the model via Vertex AI Model Garden or run it on your own GPU cluster. Google Cloud documentation includes one-click deployment and HTTP endpoint examples.

## Practical Tips

Use the official prompt template exactly. Gene symbols must be uppercase HGNC symbols. Include SMILES strings for novel compounds so the model can read molecular structure.

Start with the interactive demo or Colab notebook before writing custom code. This confirms the expected output format.

CellGemma is strongest on the cell types and perturbation classes present in its training data (primarily cancer cell lines and immune cells). Validate interesting predictions in the wet lab.

For related open models and agent patterns, see [how to use Gemini Helium for fast coding and agents](/blog/how-to-use-gemini-helium-for-developers/).

## Video: CellGemma in Action

Google DeepMind’s official video explains the challenge of drug discovery and shows how CellGemma performed a virtual screen that led to a lab-validated CAR T sensitization result.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OMJP67YRNXc"
    title="CellGemma: Simulating how cells respond to drugs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

CellGemma gives researchers an open, single-GPU tool for virtual drug and gene screens. Load the weights from Hugging Face, follow the fixed prompt format, and decode the residual gene list with the matching ExpressionDecoder. Test promising hits in the lab. The model is available today under Apache 2.0 for academic and commercial research use.

## Sources

- Google DeepMind: [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) (December 1, 2026)
- CellGemma model card and documentation: gemma.ai/models/cellgemma/
- Hugging Face model: google/cellgemma-e4b
- Technical report: Predicting Transcriptional Responses to Diverse Perturbations with CellGemma (bioRxiv)
