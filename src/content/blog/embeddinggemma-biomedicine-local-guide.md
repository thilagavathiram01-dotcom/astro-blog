---
title: "How to Run EmbeddingGemma for Biomedicine Locally"
description: "Step-by-step guide to deploy Google's EmbeddingGemma for Biomedicine for private local medical image and text search."
pubDate: 2026-12-27T18:00:00
heroImage: "https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google released EmbeddingGemma for Biomedicine on December 17, 2026. This open model maps medical images, clinical notes, and single-cell data into one shared embedding space. Health developers can run private search and retrieval on local hardware without sending patient data outside their network.

The model builds on EmbeddingGemma 2 and the Gemma 4 architecture. It supports modular loading so you activate only the encoders you need. Text-only runs at 270 million parameters. Text plus images uses 440 million active parameters inside a 740-million-parameter checkpoint. Both project into the same 768-dimensional space.

![Medical professional reviewing data on a laptop](https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=800&q=80)

## Why local biomedical embeddings matter

Hospitals and labs generate large volumes of multimodal data. General embedding models trained on web text and everyday photos miss clinical terminology and imaging details. Privacy rules often require data to stay inside the firewall. EmbeddingGemma for Biomedicine addresses both problems with a compact footprint of roughly 550 MB for text and 880 MB for text plus images in bfloat16.

It outperforms baselines on 32 of 33 primary biomedical benchmarks in the official model card. It leads MedSigLIP on 26 of 27 imaging and clinical text tasks. Pairing it with MedGemma 2 improves retrieval-augmented generation accuracy on synthetic longitudinal health records to 95 percent when retrieving the top five matches.

The 8,192-token context window fits a full radiology report, a multi-resource FHIR summary, or a four-view mammogram in one pass. Matryoshka Representation Learning lets you truncate embeddings to 512 or 256 dimensions and cut index storage by up to 3x with limited quality loss.

## Run it locally with Hugging Face

Start by accepting the Health AI Developer Foundations terms on the Hugging Face page for google/embeddinggemma-biomed. Authenticate with your Hugging Face token.

Install the required packages:

```bash
pip install -U "sentence-transformers[image]>=6.1.0" transformers
```

Load the model and generate embeddings for clinical text:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("google/embeddinggemma-biomed")
embeddings = model.encode(["task: search result | query: chest x-ray showing pneumonia"])
print(embeddings.shape)
```

For images, pass image paths or URLs alongside text. The same embedding space supports cross-modal search. Official notebooks on the Google-Health/embeddinggemma-biomed GitHub repository show retrieval, linear probing, and fine-tuning examples.

You can also load the model through Transformers, vLLM, or SGLang for production serving. Ollama and llama.cpp GGUF builds provide additional local options.

## Deploy on-device with LiteRT-LM

Compressed LiteRT-LM bundles start under 200 MB. The 270M text version is about 164 MB. The recommended 440M text-vision bundle is about 390 MB. These run on Android, iOS, desktop, and WebGPU without external API calls.

Install the CLI and import a bundle:

```bash
pip install --upgrade "litert-lm>=0.20.2"
litert-lm import --from-huggingface-repo=litert-community/embeddinggemma-biomed-text-vision-440m-litert-lm embeddinggemma-biomed-text-vision-440m.litertlm embeddinggemma-biomed-440m
litert-lm serve --host 127.0.0.1 --port 9379
```

Request an embedding:

```bash
curl -X POST http://127.0.0.1:9379/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{"model": "embeddinggemma-biomed-440m,gpu", "input": "task: search result | query: clinical guideline for hypertension"}'
```

Default input length is 1,024 tokens. Set max_input_length=8192 on CPU or GPU for longer documents. Pixel TPU bundles stay at 1,024. The model pairs well with on-device MedGemma 2 for local RAG.

![Laboratory microscope for biomedical analysis](https://images.unsplash.com/photo-1559757175-0eb30cd8c063?auto=format&fit=crop&w=800&q=80)

## Explore the interactive demos

Google published four browser demos on Hugging Face Spaces. They show practical use without local setup:

- CXR Classification matches chest X-rays to text prompts or trains a lightweight classifier on embeddings.
- Similar Case Search finds related cases across chest X-ray, mammography, and dermatology archives.
- Clinical Guideline Search retrieves passages from open-access guidelines.
- Digital Pathology detects outliers and trains patch classifiers on histopathology slides.

These demos are illustrative only. They do not represent approved medical devices.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aRIFzzr_Mi0"
    title="EmbeddingGemma 2: How natively multimodal embeddings work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production use

Choose the text-only slice for notes, EHRs, and literature. Use the text-vision slice for imaging and cross-modal search. Fine-tune on your institutional data with the provided Hugging Face notebooks for better domain performance.

Keep the model offline when handling protected health information. Verify outputs with clinician review. The model is a development tool, not a finished diagnostic product. Check the model card for full evaluation details and limitations.

For larger deployments, host the model on Google Cloud Model Garden inside your VPC. Batch prediction jobs handle high-volume indexing.

## Next steps

Download the weights from Hugging Face, Kaggle, or Model Garden. Follow the HAI-DEF quickstart notebooks to build your first retrieval index. Pair the embeddings with MedGemma 2 for grounded answers that stay on your infrastructure.

Local biomedical embeddings let teams search clinical data without external calls. EmbeddingGemma for Biomedicine makes that practical on workstations, servers, and phones.

For related on-device AI work, see our guide on [adding Gemini to Android apps with Firebase AI Logic](/blog/add-gemini-to-android-apps-google-ai-studio/).

## Sources

- [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- [Get started with EmbeddingGemma for Biomedicine](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/get-started)
- [Model card](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)
- [Hugging Face model page](https://huggingface.co/google/embeddinggemma-biomed)
- [Official GitHub notebooks](https://github.com/Google-Health/embeddinggemma-biomed)
