---
title: "How to Use EmbeddingGemma for Biomedicine: Local Private Search Guide"
description: "Run Google's open EmbeddingGemma for Biomedicine locally for private medical image, text, and single-cell search and RAG without sending data to the cloud."
pubDate: 2026-12-27T14:00:00
heroImage: "https://images.unsplash.com/photo-1707944745905-1ba3ef7c0c83?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "google", "developer"]
noindex: false
---

Healthcare teams generate huge volumes of medical images, clinical notes, guidelines, and single-cell profiles. Standard embedding models trained on general web data miss clinical terminology and imaging details. Strict privacy rules often keep this data behind hospital firewalls.

Google DeepMind released EmbeddingGemma for Biomedicine on 17 December 2026. It is an open, lightweight multimodal embedding model that maps medical images, clinical text, and single-cell gene expression into one shared 768-dimensional space. You can run it on your own servers, workstations, or even offline devices so patient records never leave your environment.<grok type="render_inline_citation" citation_id="626" />

This guide shows how to download, run, and use it for local search, classification, and retrieval-augmented generation.

## What EmbeddingGemma for Biomedicine does

The model builds on EmbeddingGemma 2 and the Gemma 4 architecture. It supports:

- 2D and multi-view medical images (radiology, mammography, dermatology, ophthalmology, histopathology)
- Clinical text (notes, EHRs, guidelines, literature)
- Serialized single-cell RNA-seq profiles

All map into the same vector space. The unified checkpoint is 740 million parameters. You can load only what you need: 270 million for text-only (~550 MB) or 440 million for text + vision (~880 MB). An 8,192-token context window handles full radiology reports or multi-view studies in one pass. Matryoshka Representation Learning lets you truncate embeddings to 512 or 256 dimensions to shrink index size by up to 3x.<grok type="render_inline_citation" citation_id="626" />

![Scientists reviewing equipment in a medical laboratory](https://images.unsplash.com/photo-1582719366768-de4481b828ce?auto=format&fit=crop&w=800&q=80)

On benchmarks in the model card, it leads 32 of 33 primary biomedical tasks. It beats MedSigLIP on 26 of 27 imaging and clinical text tasks and tops specialized single-cell models on all six linear-probe benchmarks.<grok type="render_inline_citation" citation_id="626" />

## Where to get the model

Weights are available under the Health AI Developer Foundations (HAI-DEF) Terms of Use on:

- Hugging Face: google/embeddinggemma-biomed
- Kaggle
- Gemini platform Model Garden

On-device quantized builds (starting under 200 MB) live in the litert-community organization for LiteRT-LM. The model works with Hugging Face Transformers, Sentence Transformers, vLLM, SGLang, MLX, llama.cpp, and Ollama.<grok type="render_inline_citation" citation_id="626" />

You must accept the HAI-DEF terms on the model page before downloading.

## Run it locally with Sentence Transformers

Install the required packages:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers torch
```

Load the text + vision configuration (recommended for most medical work):

```python
import torch
from sentence_transformers import SentenceTransformer

MODEL_ID = "google/embeddinggemma-biomed"
dtype = torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float32

model = SentenceTransformer(
    MODEL_ID,
    model_kwargs={"dtype": dtype},
    config_kwargs={"audio_config": None},  # skip unused audio encoder
)

# Text search
query = "task: search result | query: chest x-ray showing pneumonia"
query_emb = model.encode(query, prompt_name="SearchQuery", normalize_embeddings=True)

doc = "Patient presents with fever and productive cough. Chest radiograph demonstrates consolidation."
doc_emb = model.encode(doc, normalize_embeddings=True)

similarity = model.similarity(query_emb, doc_emb)
print(similarity)
```

For images:

```python
image_emb = model.encode({"image": "chest_xray.png"}, normalize_embeddings=True)
```

For multi-view studies (e.g., four-view mammogram), pass a list of images with placeholder tokens in the text. Always normalize embeddings when truncating dimensions with Matryoshka.

Full notebooks for quick starts, retrieval, linear probing, and fine-tuning are in the Google-Health/embeddinggemma-biomed GitHub repository.<grok type="render_inline_citation" citation_id="657" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Build private search and RAG

Because everything stays local, you can index clinical guidelines, prior studies, or your own EHR extracts and retrieve them with a text or image query. Pair the embeddings with MedGemma 2 for on-premises RAG. In Google’s tests, retrieving the top five records with EmbeddingGemma for Biomedicine lifted MedGemma 2 accuracy to 95% on a synthetic longitudinal health-record benchmark, close to the 97.4% upper bound when all relevant records were supplied.<grok type="render_inline_citation" citation_id="626" />

![Researcher examining samples under a microscope](https://images.unsplash.com/photo-1631558554770-74e921444006?auto=format&fit=crop&w=800&q=80)

Interactive demos on Hugging Face Spaces let you try chest X-ray classification, similar-case search, clinical guideline retrieval, and digital pathology outlier detection without installing anything.

For mobile or fully offline use, import a LiteRT-LM bundle and serve embeddings via the local OpenAI-compatible endpoint. This works on Android, iOS, desktops, and WebGPU.

## Practical tips

- Prefer bfloat16 or float32. Float16 can produce NaNs.
- Use task prefixes such as “task: search result | query: …” for best retrieval results.
- Truncate to 256 dimensions for large indexes when quality loss is acceptable.
- Fine-tune on your institutional data with the provided Hugging Face notebooks if domain terminology differs.
- The model outputs vectors only. It is a development tool and not a medical device. Outputs are not for direct clinical diagnosis or treatment decisions.<grok type="render_inline_citation" citation_id="634" />

## Limitations and next steps

Audio and video remain out of scope for the biomedical adaptation (the audio encoder is retained only for tooling compatibility). Performance is strongest on the evaluated public and licensed corpora. Always validate on your own data before production use.

Start with the official get-started guide and notebooks, then adapt the retrieval and classification examples to your local datasets. For related on-device and clinical AI work, see our guide to the [AMIE primary care study](/blog/amie-lancet-primary-care-study-guide/).

EmbeddingGemma for Biomedicine gives health developers a practical way to add private multimodal search and retrieval without shipping sensitive records to external services.

## Sources

- Google Blog: Introducing EmbeddingGemma for Biomedicine (17 December 2026)
- Health AI Developer Foundations: Get started with EmbeddingGemma for Biomedicine
- Google-Health/embeddinggemma-biomed GitHub repository and model card
- Hugging Face model page: google/embeddinggemma-biomed
