---
title: "How to Use EmbeddingGemma for Biomedicine: Local Private Search Guide"
description: "Step-by-step guide to EmbeddingGemma for Biomedicine for private local medical image and text search without sending data outside your network."
pubDate: 2026-12-18T19:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google", "developer"]
noindex: false
---

Google released EmbeddingGemma for Biomedicine on December 17, 2026. The open model maps medical images, clinical text, and single-cell gene expression into one shared embedding space. Health developers can run private search, classification, and retrieval on local hardware. Patient data stays inside the hospital network or on a personal workstation.

This guide shows how to download the model, run a basic text or image embedding, and set up a simple private search workflow. All steps use official Google sources and the public model weights.

## Why private local embeddings matter

Healthcare data is sensitive. General embedding models trained on web text miss clinical terminology and imaging details. Cloud APIs require sending records outside the organization. EmbeddingGemma for Biomedicine addresses both problems. It is compact enough for a laptop or on-device use and specialized for biomedical data.

The model projects everything into a 768-dimensional space. You can truncate the vectors to 512 or 256 dimensions with Matryoshka Representation Learning. Smaller indexes save storage with only small quality loss. Text-only mode uses about 550 MB of memory. Text-plus-vision uses about 880 MB.

It outperforms baselines on 32 of 33 primary biomedical benchmarks. On imaging and clinical text tasks it beats MedSigLIP on 26 of 27. Pair it with MedGemma 2 for local retrieval-augmented generation that cites source documents.

For related clinical AI work, see our guide on the [AMIE Lancet primary care study](/blog/amie-lancet-primary-care-study-guide/).

![Laptop and medical imaging setup in a clean room](https://images.unsplash.com/photo-1760872703636-f8d643a2b510?auto=format&fit=crop&w=800&q=80)

## Choose your configuration

The model ships as a single unified checkpoint. You load only the encoders you need:

- 270 million active parameters for text only (clinical notes, guidelines, literature, FHIR summaries).
- 440 million for text and vision (radiology, mammography, dermatology, pathology images).
- Full 740 million checkpoint if you want the retained audio encoder for tooling compatibility. Biomedical audio and video remain out of scope for this version.

Context length reaches 8,192 tokens. That covers a full radiology report, a multi-resource patient summary, or a four-view mammogram in one pass.

Download locations:
- Hugging Face: google/embeddinggemma-biomed
- Kaggle
- Google Cloud Model Garden

On-device quantized builds under 200 MB are available through LiteRT Community on Hugging Face. Accept the Health AI Developer Foundations terms of use before downloading.

## Run a quick local embedding

You need Python, a recent PyTorch install, and either Hugging Face Transformers or Sentence Transformers. The recommended path for experimentation is Sentence Transformers on a workstation.

Install the packages:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers torch
```

Load the model and encode a clinical query:

```python
from sentence_transformers import SentenceTransformer
import torch

model = SentenceTransformer(
    "google/embeddinggemma-biomed",
    model_kwargs={"dtype": torch.bfloat16 if torch.cuda.is_bf16_supported() else torch.float32},
    config_kwargs={"audio_config": None}  # drop audio encoder
)

query = "task: search result | query: bilateral pulmonary effusion on chest radiograph"
embedding = model.encode(query, prompt_name="SearchQuery")
print(embedding.shape)  # (768,)
```

For an image, pass a dictionary:

```python
image_embedding = model.encode({"image": "chest_xray.png"})
```

Similarity between a text query and an image is a simple cosine comparison. The shared space lets you search images with text or retrieve similar cases across modalities.

Official notebooks on the Google-Health GitHub repository cover quick starts, retrieval, linear probing, and fine-tuning. Start with the Hugging Face quick-start notebook.

## Set up private search

1. Accept the HAI-DEF terms on the model page.
2. Download the weights to a machine inside your network.
3. Encode your local collection of notes, guidelines, or de-identified images once and store the vectors in a local vector database (FAISS, Chroma, or a simple NumPy index).
4. At query time, embed the new query or image and retrieve the nearest neighbors. No external call is required.
5. Optionally feed the top retrieved passages to a local MedGemma 2 instance for grounded answers.

On-device options use LiteRT-LM. The CLI can serve an OpenAI-compatible embeddings endpoint on localhost. Quantized 440M text-vision builds run on Android, iOS, desktop, and WebGPU. Pixel Tensor TPU support is available on supported devices. Default context is 1,024 tokens; you can raise it to 8,192 on CPU or GPU.

![Chest X-ray example for local embedding](https://images.unsplash.com/photo-1778612506355-b35daed59ea9?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Use the recommended task prefixes. The model expects formats such as "task: search result | query: ..." for retrieval.
- Truncate to 256 dimensions when index size matters more than the last few points of accuracy.
- Fine-tune on your institutional data with the provided Hugging Face notebooks if terminology or imaging protocols differ from public sets.
- Keep full-precision weights for highest quality; switch to LiteRT quantized builds only when memory or offline constraints dominate.
- Review the model card for exact benchmark protocols and known limitations. The model is not a clinical-grade medical device.

Interactive demos on Hugging Face Spaces let you try chest X-ray classification, similar-case search, clinical guideline retrieval, and pathology outlier detection without installing anything.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

EmbeddingGemma for Biomedicine gives health developers a practical open model for private multimodal search. Download the weights, run a local embedding in a few lines of code, and keep sensitive records inside your environment. Start with the text-only or text-vision configuration that matches your data, then expand to retrieval-augmented workflows with MedGemma 2.

Official resources:
- Blog announcement: blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/
- Developer docs: developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed
- Model weights: huggingface.co/google/embeddinggemma-biomed
- Notebooks: github.com/Google-Health/embeddinggemma-biomed
