---
title: "How to Run EmbeddingGemma for Biomedicine Local Search"
description: "Run EmbeddingGemma for Biomedicine locally for private medical search and RAG with 440M active params. Step-by-step code guide."
pubDate: 2027-01-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1666214277657-e60f05c40b04?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "developer"]
noindex: false
---

EmbeddingGemma for Biomedicine maps medical images, clinical notes, longitudinal EHRs, literature, and single-cell RNA-seq profiles into one shared 768-dimensional space. Released by Google DeepMind on 17 December 2026 as part of Health AI Developer Foundations (HAI-DEF), it lets teams keep patient data on hospital servers or workstations while building search, classification, and retrieval-augmented generation (RAG) pipelines.

The model builds on EmbeddingGemma 2 (itself based on Gemma 4). Active parameters stay low: 270 million for text-only (~550 MB in bfloat16) or 440 million for text plus vision (~880 MB). The full unified checkpoint is 740 million parameters and includes an unadapted audio encoder for tooling compatibility. Context reaches 8,192 tokens, enough for full radiology reports or multi-view studies in one pass.

## Why local biomedical embeddings matter

Sending scans or notes to external APIs creates compliance and latency issues. EmbeddingGemma for Biomedicine runs on your hardware. Official evaluations show it wins 32 of 33 primary biomedical tasks against specialist baselines, including 26 of 27 versus MedSigLIP (nearly twice its active image-and-text size) and all six human single-cell linear-probe tasks versus scFoundation.

Pair it with MedGemma 2 for RAG: retrieve relevant notes or images first, then generate grounded answers without leaving your network. Matryoshka Representation Learning lets you truncate vectors to 512 or 256 dimensions for up to 3× smaller indexes with roughly 0.7 points average drop on biomedical tasks.

![Doctors reviewing medical imaging scans on computer monitors](https://images.unsplash.com/photo-1666214280391-8ff5bd3c0bf0?auto=format&fit=crop&w=800&q=80)

## Prerequisites and access

You need a Hugging Face account to accept the HAI-DEF Terms of Use on the model page. The weights are also on Kaggle and Google Cloud Model Garden. Install the libraries:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers
```

Use bfloat16 on supported GPUs (L4, A100, H100) or float32 on CPU. Avoid float16; it produces NaN values.

## Load the model and encode text

Sentence Transformers provides the simplest path. Load the text-plus-vision configuration (recommended for most clinical work) by skipping the audio encoder:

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

query = "First-line management for stage 1 hypertension"
document = (
    "title: ACC/AHA Hypertension Guideline | text: First-line "
    "agents include thiazide diuretics, CCBs, and ACEi/ARBs."
)
q_emb = model.encode(query, prompt_name="SearchQuery")
d_emb = model.encode(document)
print(model.similarity(q_emb, d_emb))
```

Task prefixes improve retrieval. Use `prompt_name="SearchQuery"` for queries and format documents as `title: ... | text: ...`. For text-only loads, pass `config_kwargs={"vision_config": None, "audio_config": None}`.

## Encode medical images and multi-view studies

Standalone images need no prefix. Multi-view inputs use bare `<|image|>` placeholders in canonical order:

```python
image_emb = model.encode({"image": "chest_xray.png"})
text_emb = model.encode(
    "bilateral pleural effusion with cardiomegaly",
    prompt_name="SearchQuery",
)
print(model.similarity(text_emb, image_emb))

mammo_emb = model.encode({
    "text": "<|image|><|image|><|image|><|image|>",
    "image": ["lcc.png", "lmlo.png", "rcc.png", "rmlo.png"],
})
```

Default image tokenization uses 280 soft tokens (configurable 70–1,120). Four-view mammograms fit comfortably inside the 8,192-token window.

![Server racks in a data center suitable for local model hosting](https://images.unsplash.com/photo-1506399558188-acca6f8cbf41?auto=format&fit=crop&w=800&q=80)

## Truncate with Matryoshka and build a simple index

Truncate at load time and re-normalize:

```python
model_256 = SentenceTransformer(
    MODEL_ID,
    truncate_dim=256,
    model_kwargs={"dtype": dtype},
    config_kwargs={"audio_config": None},
)
emb_256 = model_256.encode([query, document], normalize_embeddings=True)
```

Store the vectors in FAISS, Chroma, or any local vector database. Query with the same dimension and normalization. For high-throughput serving, use vLLM or SGLang with `--dtype bfloat16` and image limits.

On-device options exist via LiteRT-LM quantized bundles starting under 200 MB. Import a `.litertlm` file and serve an OpenAI-compatible `/v1/embeddings` endpoint for mobile or edge retrieval.

## Pair with RAG and single-cell data

Retrieve top-k chunks or images with EmbeddingGemma for Biomedicine, then pass them to MedGemma 2. Official RAG tests show large gains on longitudinal FHIR EHRQA and imaging tasks when the generator receives retrieved context.

Single-cell profiles are serialized as text: filter to canonical HGNC genes, apply norm10k + log1p, add a histogram header, and list up to 2,048 expressed genes. Encode in text-only mode without task prefixes. Linear probes on these embeddings outperform specialized single-cell models on cell-type, disease, and tissue tasks.

## Tips for production use

- Accept the HAI-DEF terms before downloading weights.
- Keep query and document prefixes consistent; mismatch hurts recall.
- Match truncation dimensions between queries and the index.
- Monitor memory: ~880 MB active for text + vision in bfloat16 on a single GPU.
- Start with the official notebooks on GitHub for retrieval, zero-shot classification, linear probing, and fine-tuning recipes.
- For on-device work, use the LiteRT Community checkpoints and the LiteRT-LM CLI.

## Watch the architecture explainer

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

EmbeddingGemma 2 supplies the base multimodal architecture. The biomedicine variant adapts the vision encoder and training data while preserving the same interface.

## Conclusion

EmbeddingGemma for Biomedicine gives health AI developers a compact, open model that unifies imaging, text, and single-cell data in one private embedding space. Load it with Sentence Transformers, encode queries and documents with the right prefixes, index the vectors locally, and pair with MedGemma 2 for grounded RAG. The 440M active footprint fits hospital workstations, and Matryoshka truncation keeps storage practical.

For related on-device judgment patterns, see [How to Use Gemini Decision 2 for Fast Judgments](/blog/how-to-use-gemini-decision-2-for-fast-judgments/).

## Sources

- Google DeepMind launch blog: Introducing EmbeddingGemma for Biomedicine (17 Dec 2026)
- Health AI Developer Foundations documentation and model card
- Hugging Face model page: google/embeddinggemma-biomed
- Google-Health/embeddinggemma-biomed GitHub repository (notebooks and examples)
- LiteRT-LM on-device guides
