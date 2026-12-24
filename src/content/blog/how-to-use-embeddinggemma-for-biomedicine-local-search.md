---
title: "How to Use EmbeddingGemma for Biomedicine Local Search"
description: "Step-by-step guide to EmbeddingGemma for Biomedicine: run private local embeddings for medical images, clinical text, and single-cell data."
pubDate: 2026-12-24T09:00:00
heroImage: "https://images.unsplash.com/photo-1631563019701-efcf403bc5fe?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "developer", "google"]
noindex: false
---

EmbeddingGemma for Biomedicine maps medical images, clinical notes, and single-cell profiles into one 768-dimensional space. Released on December 17, 2026, it lets health AI developers build private search and classification tools that keep patient data on local servers or devices.

Unlike general embedding models trained on web text, this one handles radiology reports, mammograms, histopathology patches, and gene expression data. You can run it offline so sensitive records never leave your infrastructure.

![Radiologist reviewing chest X-rays](https://images.unsplash.com/photo-1631563019701-efcf403bc5fe?auto=format&fit=crop&w=800&q=80)

## Why local biomedical embeddings matter

Healthcare data mixes images, notes, and lab results. General models miss medical terminology and abbreviations. Privacy rules often require data to stay inside a hospital network or on a workstation.

EmbeddingGemma for Biomedicine solves both problems. It is modular: load the 270 million parameter text-only version or the 440 million parameter text-and-vision version. Both project into the same embedding space. A full 740 million parameter checkpoint includes an inherited audio encoder for tooling compatibility.

The 8,192-token context window fits a complete radiology report or a four-view mammogram in one pass. Active memory stays around 550 MB for text and 880 MB for text plus images in bfloat16. Quantized on-device builds start under 200 MB with LiteRT-LM.

It outperforms baselines on 32 of 33 primary biomedical benchmarks in the model card. It beats MedSigLIP on 26 of 27 imaging and clinical text tasks. Pair it with MedGemma 2 for on-premises retrieval-augmented generation that cites source documents.

## Download and set up the model

The weights are available on Hugging Face, Kaggle, and Google Cloud Model Garden under the HAI-DEF Terms of Use. On-device LiteRT-LM checkpoints live on the LiteRT Community Hugging Face collection.

For local Python work, install the required libraries:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers torch
```

Accept the license on the Hugging Face page for `google/embeddinggemma-biomed` before downloading. The GitHub repository at Google-Health/embeddinggemma-biomed holds quickstart notebooks for retrieval, linear probing, and fine-tuning.

![Scientists working in a medical laboratory](https://images.unsplash.com/photo-1707944745905-1ba3ef7c0c83?auto=format&fit=crop&w=800&q=80)

## Generate your first embeddings

Load the model with Sentence Transformers. Use bfloat16 on supported hardware to save memory:

```python
import torch
from sentence_transformers import SentenceTransformer

MODEL_ID = "google/embeddinggemma-biomed"
dtype = torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float32

model = SentenceTransformer(
    MODEL_ID,
    model_kwargs={"dtype": dtype},
)

# Clinical text example
texts = [
    "task: search result | query: chest X-ray showing consolidation",
    "task: search document | document: Mild bilateral pleural effusions with no pneumothorax."
]
embeddings = model.encode(texts)
print(embeddings.shape)  # (2, 768)
```

Add task prefixes for better retrieval. The model supports image inputs as well. Pass PIL images or paths when the image encoder is loaded. Truncate embeddings to 512 or 256 dimensions with Matryoshka Representation Learning to shrink your vector index by up to 3x with small quality loss.

## Build a simple local search pipeline

Index a small set of clinical notes or guideline passages, then query them.

1. Embed your documents once and store the vectors in a local database such as FAISS or Qdrant.
2. Embed the incoming query the same way.
3. Compute cosine similarity and return the top matches.

For images, embed a query chest X-ray and search an archive of similar cases. Hugging Face Spaces host interactive demos for CXR classification, similar case search, clinical guideline retrieval, and digital pathology outlier detection.

These demos are illustrative only. Always validate results for clinical use.

## Pair with MedGemma 2 for local RAG

Retrieve relevant passages with EmbeddingGemma for Biomedicine, then pass them to MedGemma 2 for grounded answers. On a synthetic longitudinal health-record benchmark, MedGemma 2 reached 95.0% accuracy using only the top five records retrieved by this embedding model, close to the 97.4% upper bound when all relevant records were supplied.

This keeps the full workflow on-premises. Retrieved chart entries and guidelines stay traceable to their source files.

For voice or camera workflows that continue after the user hangs up, see our guide on [agentic Gemini Live for Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## Practical tips for production

- Start with the text-only checkpoint if your workload is notes and guidelines. Load the vision encoder only when you need images.
- Set `audio_config: None` in Sentence Transformers if you do not need the inherited audio encoder. This reduces memory.
- Use float32 on CPU if bfloat16 is unavailable. Avoid float16, which can produce NaN values.
- Fine-tune on your private dataset with the notebooks in the GitHub repository. The model supports contrastive fine-tuning and linear probing.
- For mobile or edge, switch to the LiteRT-LM quantized builds and pair them with on-device MedGemma 2 E4B.

Test latency and memory on your target hardware before indexing large archives. The long context window reduces the need for aggressive chunking of reports.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/) — Google, December 17, 2026
- [Get started with EmbeddingGemma for Biomedicine](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/get-started) — Google for Developers
- [google/embeddinggemma-biomed on Hugging Face](https://huggingface.co/google/embeddinggemma-biomed)
- [EmbeddingGemma for Biomedicine notebooks](https://github.com/Google-Health/embeddinggemma-biomed) — Google-Health
