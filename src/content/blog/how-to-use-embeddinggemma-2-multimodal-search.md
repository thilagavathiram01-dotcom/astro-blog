---
title: "How to Use EmbeddingGemma 2 for Multimodal Search"
description: "Step-by-step guide to EmbeddingGemma 2: install the model, embed text images audio and video into one space, and build local semantic search."
pubDate: 2026-11-30T19:45:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "ai", "google"]
noindex: false
---

EmbeddingGemma 2 maps text, code, images, video and audio into one 768-dimensional space. The open model from Google DeepMind weighs 740 million parameters and runs on a laptop. Developers use it for local search, RAG pipelines and on-device retrieval without sending data to the cloud.

This guide shows how to install the model, generate embeddings for every modality, and compare them. All steps follow the official model card and developer documentation.

## What EmbeddingGemma 2 does

The model combines a 270 million parameter text backbone with optional vision (170M) and audio (300M) encoders. You can load only the parts you need. Text-only uses about 270M parameters. Full multimodal reaches 740M. Context length is 8,192 tokens shared across inputs. Outputs are 768-dimensional vectors that you can truncate to 512, 256 or 128 dimensions with Matryoshka representation learning.

It was initialized from Gemma 4 and distilled from Gemini Embedding 2. The license is Apache 2.0. Weights live on Hugging Face as google/embeddinggemma-2.

![Laptop screen showing code and data charts](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Install and load the model

Install sentence-transformers version 6.1.0 or later together with transformers:

```bash
pip install -U sentence-transformers transformers
```

For images, audio or video also install the extras:

```bash
pip install -U "sentence-transformers[image,audio,video]" pillow soundfile torchcodec
```

Load the full model:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("google/embeddinggemma-2")
```

To save memory load only text:

```python
model = SentenceTransformer(
    "google/embeddinggemma-2",
    config_kwargs={"vision_config": None, "audio_config": None},
)
```

Text plus images uses about 440M parameters. Text plus audio uses about 570M. Use bfloat16 on supported GPUs and float32 elsewhere. Float16 produces NaN or degraded vectors because activations exceed its range.

## Embed text and code

EmbeddingGemma 2 expects short task prefixes on text. The library adds them when you pass prompt_name.

```python
query = "What causes the northern lights?"
document = "The northern lights are caused by charged particles from the sun."

query_emb = model.encode(query, prompt_name="SearchQuery")
doc_emb = model.encode(document, prompt_name="Document")

print(model.similarity(query_emb, doc_emb))
```

For titled documents format the string yourself as title: {title} | text: {content}. Prefixes apply only to text. Media inputs need none.

You can truncate dimensions after encoding:

```python
emb = model.encode(
    query,
    prompt_name="SearchQuery",
    truncate_dim=256,
    normalize_embeddings=True,
)
```

Always set normalize_embeddings=True after truncation. Queries and documents must use the same dimension.

## Embed images, video and audio

Pass media as a dictionary. No prompt is required.

```python
from PIL import Image

image_emb = model.encode({"image": Image.open("photo.jpg")})

audio_emb = model.encode({"audio": "clip.wav"})

video_emb = model.encode({"video": "demo.mp4"})
```

Interleave text and media with special tokens:

```python
emb = model.encode({
    "text": "Waterproof running shoes. <|image|> Breathable mesh. <|video|>",
    "image": ["shoe.jpg"],
    "video": "demo.mp4",
})
```

All embeddings live in the same space. A text description of a sunset can match a photo of a sunset. An audio clip of rain can match a written weather report.

![Abstract network of glowing nodes representing data connections](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Build a simple local search

Collect documents and media, embed them once, then query.

```python
docs = [
    "Aurora occurs when solar particles hit the atmosphere.",
    "A clear night sky over mountains.",
]

doc_embs = model.encode(docs, prompt_name="Document")

query = "northern lights"
q_emb = model.encode(query, prompt_name="SearchQuery")

scores = model.similarity(q_emb, doc_embs)
# Rank by highest score
```

For larger collections store the vectors in a vector database or simple numpy array and use cosine similarity. Because the model is small, the entire pipeline can run offline.

## Practical tips

- Test the model on your own data before switching a production index. Quality depends on the domain.
- Load only the encoders you need. Text-only fits comfortably on a phone after quantization.
- Keep vectors normalized. Skipping normalization after truncation lowers ranking quality.
- The model has no post-training safety alignment. Filter outputs yourself for production use.
- For Android or on-device apps look at the Google AI Edge and LiteRT guides that accompany the model.

If you already work with Gemini models, see our earlier guide on [how to use Gemini 4 Neon](/blog/how-to-use-gemini-4-neon/) for related API patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Developers Blog: EmbeddingGemma 2 technical report and model overview (17 November 2026)
- Hugging Face model card: google/embeddinggemma-2
- Google AI for Developers: EmbeddingGemma 2 model card and multimodal guide
- YouTube: EmbeddingGemma 2: How natively multimodal embeddings work (Google for Developers)
