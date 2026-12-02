---
title: "How to Use Mistral Clipstral for Image Video Search"
description: "Step-by-step guide to run Mistral Clipstral locally for multimodal image, video and text search, zero-shot classification and RAG."
pubDate: 2026-12-02T16:00:00
heroImage: "https://images.unsplash.com/photo-1655635643617-72e0b62b9278?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "developer"]
noindex: false
---

Mistral released Clipstral on 30 November 2026. Officially named Mistral Multimodal Embed, this 1.24B-parameter open-weight model maps images, short video clips and multilingual text into one shared 1,024-dimensional space. Matching items land close together, so a sentence finds a photo or a clip, and a photo finds similar media.

Unlike chat models, Clipstral does not generate text or images. It produces L2-normalised vectors you compare with a simple dot product. Weights and inference code sit on Hugging Face under Apache 2.0. It runs on a single NVIDIA H100 or H200, or on CPU in float32.

This guide shows how to load it, run the official Gradio demo, embed your own media and use the vectors for search or classification.

![Person coding on a laptop at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## What Clipstral does

The model is a dual encoder. A 409M vision transformer processes images at native resolution and aspect ratio. A lightweight 50M spatio-temporal encoder attends across 16 frames for video. The 783M text tower handles long multilingual text with no fixed context limit.

Mistral reports it leads open models up to 4B parameters on image retrieval (80.2 mean R@1) and video retrieval (64.0). It ranks second on classification behind larger models. Scores come from Mistral’s own evaluation protocol covering 37 benchmarks. Independent verification is still limited.

Use cases include text-to-image or text-to-video search, reverse search with an image or clip as the query, zero-shot classification with free-text labels, and dataset curation such as deduplication.

## Install and run the Gradio demo

The fastest way to try Clipstral is the official GitHub repository. It includes a Gradio app that searches example images and videos with text, plus a zero-shot city classifier.

You need Python 3.13 (or close) and the `uv` package manager. On Linux it selects a CUDA PyTorch build; on macOS and Windows it selects CPU.

```bash
git clone https://github.com/mistralai/mistral-multimodal-embed.git
cd mistral-multimodal-embed
uv sync
uv run python app.py
```

Open http://localhost:7860. The first search indexes the example media and caches embeddings. Later searches are fast. VRAM use stays low for the demo gallery.

The model requires `trust_remote_code=True` because custom modelling code ships with the weights. Review the code before production use.

## Load the model in Python

You can also load it directly with Transformers or Sentence Transformers. Here is a minimal Transformers example that embeds text and an image, then computes similarity.

```python
import torch
from PIL import Image
from transformers import AutoImageProcessor, AutoModel, AutoTokenizer

repo_id = "mistralai/Mistral-Multimodal-Embed-1B"
device = "cuda" if torch.cuda.is_available() else "cpu"
dtype = torch.bfloat16 if device == "cuda" else torch.float32

model = AutoModel.from_pretrained(repo_id, trust_remote_code=True, torch_dtype=dtype).eval().to(device)
tokenizer = AutoTokenizer.from_pretrained(repo_id, trust_remote_code=True)
processor = AutoImageProcessor.from_pretrained(repo_id, trust_remote_code=True)

# Embed text
texts = ["a red lighthouse at night", "a cat sitting on a sofa"]
text_inputs = tokenizer(texts, return_tensors="pt", padding=True).to(device)
with torch.inference_mode():
    text_emb = model.get_text_features(**text_inputs)

# Embed an image (replace with your file)
image = Image.open("example.jpg").convert("RGB")
pixels = processor(images=[image], return_tensors="pt")["pixel_values"].to(device=device, dtype=dtype)
with torch.inference_mode():
    image_emb = model.get_image_features(pixels)

# Cosine similarity (embeddings are L2-normalised)
sim = (image_emb @ text_emb.T).cpu()
print(sim)
```

Sentence Transformers support is also available:

```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("mistralai/Mistral-Multimodal-Embed-1B", trust_remote_code=True)
```

Default image preprocessing resizes the longer side to 448 px while keeping aspect ratio. Videos use 16 frames.

![Abstract neural network visualisation](https://images.unsplash.com/photo-1655635643568-f30d5abc618a?auto=format&fit=crop&w=800&q=80)

## Search your own media and build simple RAG

Index a folder of images once, store the 1,024-d vectors, then query with text. For larger collections use a vector database such as Qdrant or FAISS.

A simple late-fusion approach averages embeddings when you combine modalities. For video, sample 16 frames, embed the clip, and search against text queries. Zero-shot classification works by embedding candidate labels and taking the highest similarity.

Because the text tower has no hard length limit and supports many languages, non-English queries perform well on Mistral’s XM3600 tests. This makes the model useful for European and multilingual photo libraries.

Clipstral is not designed for dense OCR documents or source code. Stick to natural photos and short natural video clips.

For agent interfaces that display search results, see our earlier guide on [A2UI 1.0 generative UI](/blog/a2ui-1-0-generative-ui-quickstart-guide/). The same vectors can feed a retrieval step before an agent renders results.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/GZlam5us-Xs"
    title="Mistral Clipstral Tutorial: Search Any Video by Describing It (Free & Open Source)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips

Start with the Gradio demo to confirm the model loads on your hardware. Cache embeddings to disk so you do not re-encode the same media. On an H100 or H200 indexing is fast; on CPU expect minutes per minute of video.

Pin the transformers version you tested (Mistral lists 4.57 through 5.23). Quantized community versions already exist on the Hub if VRAM is tight. For domain-specific collections contact Mistral about fine-tuning via Mistral Forge.

Always review the remote code before enabling `trust_remote_code`. The Apache 2.0 licence allows commercial use of the weights.

## Conclusion

Clipstral gives developers a compact, open multimodal embedder that unifies images, short video and multilingual text. Load it with Transformers, run the Gradio demo, or index your own library. The shared 1,024-dimensional space turns search, classification and curation into nearest-neighbour lookups.

Verify quality on your own data before production. The model is strong on natural media retrieval among open weights up to 4B parameters, and it runs on-premise next to your files.

## Sources

- [Introducing Mistral Multimodal Embed](https://mistral.ai/news/mistral-multimodal-embed/) — Mistral AI
- [Mistral Multimodal Embed model card](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) — Hugging Face
- [Clipstral documentation](https://docs.mistral.ai/models/mistral-multimodal-embed) — Mistral
- [GitHub repository with Gradio demo](https://github.com/mistralai/mistral-multimodal-embed) — Mistral AI
- [Technical report on alphaXiv](https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b) — Mistral researchers
