---
title: "How to Run EmbeddingGemma for Biomedicine Locally"
description: "Step-by-step guide to EmbeddingGemma for Biomedicine. Download from Hugging Face, run private local search on medical images and text."
pubDate: 2026-12-18T12:00:00
heroImage: "https://images.unsplash.com/photo-1707944745905-1ba3ef7c0c83?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google released EmbeddingGemma for Biomedicine on December 17, 2026. This open model maps medical images, clinical text, and single-cell data into one shared embedding space. Developers can build private search and retrieval tools that keep patient data on local servers or devices.

The model runs as a modular checkpoint. Load 270 million parameters for text only or 440 million for text plus images. Both project into the same 768-dimensional space. On-device versions start under 200 MB via LiteRT-LM. It supports an 8,192-token context window, enough for a full radiology report or multi-view scan in one pass.

![Scientists examining samples in a modern laboratory](https://images.unsplash.com/photo-1707944745905-1ba3ef7c0c83?auto=format&fit=crop&w=800&q=80)

## Why Use a Local Biomedical Embedding Model

Hospital networks and research labs often cannot send patient records to external APIs. EmbeddingGemma for Biomedicine solves this by fitting inside a firewall or running offline on a workstation. It outperforms specialist baselines on 32 of 33 primary biomedical benchmarks, including beating MedSigLIP on 26 of 27 imaging and clinical text tasks.

You can use it for similar-case retrieval, zero-shot classification, linear probes, or retrieval-augmented generation with models like MedGemma 2. Truncate embeddings to 256 dimensions with Matryoshka Representation Learning to shrink indexes by up to three times with minimal quality loss.

## Download and Install the Model

The weights live on Hugging Face under google/embeddinggemma-biomed. They also appear on Kaggle and Google Cloud Model Garden under the HAI-DEF Terms of Use.

Open a terminal and install the required packages:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers torch
```

Create a Python script and load the model. For text plus vision:

```python
import torch
from sentence_transformers import SentenceTransformer

MODEL_ID = "google/embeddinggemma-biomed"
dtype = torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float32

model = SentenceTransformer(
    MODEL_ID,
    model_kwargs={"dtype": dtype},
    config_kwargs={"audio_config": None},
)
```

This loads the 440M active configuration. Pass `config_kwargs={"vision_config": None, "audio_config": None}` for the lighter 270M text-only version. The full 740M unified checkpoint retains the audio encoder for tooling compatibility, though biomedical audio and video fall outside the intended scope.

## Encode Clinical Text and Medical Images

Text inputs need a task prefix. Use `prompt_name="SearchQuery"` for queries and encode documents without a special prefix.

```python
query = "First-line management for stage 1 hypertension"
document = "title: ACC/AHA Hypertension Guideline | text: First-line agents include thiazide diuretics, CCBs, and ACEi/ARBs."

q_emb = model.encode(query, prompt_name="SearchQuery")
d_emb = model.encode(document)
print(model.similarity(q_emb, d_emb))
```

For images, pass a dictionary. No prefix is required for standalone images:

```python
image_emb = model.encode({"image": "chest_xray.png"})
```

Cross-modal retrieval works the same way. Embed a radiology report and a chest X-ray, then compute similarity. The shared space lets you search images with text or vice versa.

![Medical imaging workstation in a clinical setting](https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=800&q=80)

## Build a Simple Local Search Index

For a small proof of concept, store embeddings in a NumPy array or a lightweight vector store such as FAISS or Chroma running on the same machine.

1. Collect a folder of de-identified reports and images.
2. Embed each item with the appropriate modality path.
3. Save the vectors and metadata to disk.
4. At query time, embed the new input and return the top-k nearest neighbors.

On a GPU the model processes batches quickly. On CPU it still runs for modest collections. For production hospital use, deploy inside a VPC and keep the index encrypted at rest.

Developers who already use EmbeddingGemma 2 can swap the model ID with minimal code changes. The architecture matches, so existing Sentence Transformers, Transformers, vLLM, or SGLang pipelines continue to work.

## On-Device and Offline Options

Compressed LiteRT-LM versions start under 200 MB. They run on Android and iOS via Google AI Edge Gallery. One demo pairs EmbeddingGemma for Biomedicine with MedGemma 2 E4B for offline biosafety document RAG.

Download the quantized bundles from the LiteRT Community on Hugging Face. These fit on mid-range phones and never send data off-device.

## Tips for Reliable Results

- Always apply the correct prompt_name for text queries. Missing it drops retrieval quality.
- Prefer bfloat16 or float32. The model card advises against float16.
- Truncate to 512 or 256 dimensions only after confirming accuracy on your own validation set.
- Fine-tune on institutional data when terminology or imaging protocols differ. Hugging Face notebooks show contrastive and classification recipes.
- This is a research tool, not a medical device. Any clinical workflow needs clinician review and regulatory clearance.

Pair it with MedGemma 2 for grounded answers that cite the retrieved records. In Google’s tests, retrieval with EmbeddingGemma for Biomedicine improved MedGemma 2 accuracy across clinical RAG benchmarks.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Next Steps

Download the model today and test it on a public chest X-ray dataset or your own de-identified notes. For broader Gemini development patterns, see our guide on [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

EmbeddingGemma for Biomedicine gives health developers a practical path to private, multimodal search. Keep data local, start with the official quickstart notebooks, and iterate on your specific clinical use case.

**Sources**

- Google Blog: Introducing EmbeddingGemma for Biomedicine
- Health AI Developer Foundations documentation and model card
- Hugging Face model page for google/embeddinggemma-biomed
