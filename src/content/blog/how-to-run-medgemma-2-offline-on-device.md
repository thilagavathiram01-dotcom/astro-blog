---
title: "How to Run MedGemma 2 Offline for Clinical AI"
description: "Step-by-step guide to deploy Google's MedGemma 2 open health model on phones and laptops for offline clinical tools."
pubDate: 2026-12-09T14:00:00
heroImage: "https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Clinics without reliable internet still need clinical decision support. MedGemma 2 from Google Research gives developers an open model that runs entirely on-device so patient data never leaves the phone or laptop.

Released on 3 December 2026, the model builds on Gemma 4 and moves beyond simple question-answering. It supports multimodal input, native tool calling, and grounding in local documents. Two sizes cover hospital servers and edge devices.


![Doctor using a phone and laptop in a medical office](https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=800&q=80)


## What MedGemma 2 offers

MedGemma 2 comes in two instruction-tuned checkpoints.

- **MedGemma 2 26B MoE**: Activates about 4B parameters. Designed for hospital on-premises servers and private cloud. Supports up to 256K context.
- **MedGemma 2 E4B**: Compact multimodal model (effective ~4B parameters) for phones, tablets, and laptops. Context window up to 128K. The mixed-precision 4/8-bit LiteRT-LM build uses roughly 4–5 GB active RAM.

Both accept text and images. They can call tools, generate code for clinical score calculations, and cite local guidelines. Google notes the models are not clinical-grade medical devices. Developers must adapt, evaluate, and validate them for their setting.

Since 2025 the MedGemma family has seen more than 10 million downloads and over 1,000 community derivatives.

## Get the model and checkpoints

MedGemma 2 is available on Hugging Face, LiteRT-LM, Ollama, llama.cpp, Unsloth, MLX, and the Gemini platform on Google Cloud.

For on-device work, start with the pre-converted LiteRT-LM checkpoints.

1. Accept the Health AI Developer Foundations (HAI-DEF) terms.
2. Download the MedGemma 2 E4B `.litertlm` bundle from the Hugging Face LiteRT Community or the official HAI-DEF collection.
3. For the larger model, use the 26B MoE weights and run them on suitable GPU hardware (80 GB+ recommended for full BF16).

The `.litertlm` file packages quantized weights, vision encoder, tokenizer, and chat templates in one artifact.

## Run MedGemma 2 on a phone or tablet

Google AI Edge Gallery lets you try the model immediately.

1. Install the Google AI Edge Gallery app on Android or iOS.
2. Open the Biosafety Docs Demo showcase. It runs 100 % offline.
3. The demo indexes local reference documents with EmbeddingGemma 2 and grounds answers with line-level citations.

For your own app, use LiteRT-LM. The same `.litertlm` artifact works across Android (Kotlin), iOS (Swift), desktop (Python/C++), and web (WASM). Hardware acceleration uses CPU, GPU, or Pixel TPU where available.

Target devices need 12 GB+ total system RAM so the OS and app have headroom. A Pixel 11 Pro or recent Galaxy S-series phone meets the requirement.

## Run on a laptop or workstation

For local development and offline clinic workstations:

1. Install Ollama or llama.cpp.
2. Pull or convert the MedGemma 2 E4B checkpoint.
3. Start the server and query it with a local client. Patient notes and images stay on the machine.

The 4-bit quantized version keeps memory use low enough for most modern laptops. Full BF16 needs more RAM (around 18 GB inference memory).

You can also fine-tune the model with Unsloth or MLX before converting to LiteRT-LM.


![Medical professional reviewing imaging scans on computer monitors](https://images.unsplash.com/photo-1666214273506-c2984f1d3301?auto=format&fit=crop&w=800&q=80)


## Build a simple offline clinical workflow

A practical starting point is a tool that answers questions against a hospital’s own protocols.

1. Load the local document set (PDF or text guidelines).
2. Embed them on-device with EmbeddingGemma 2.
3. Send the clinician’s question plus retrieved passages to MedGemma 2 E4B.
4. Display the answer with citations so the clinician can verify every claim.

Native tool calling lets the model request a clinical score calculation or a structured extraction from a note. Because everything runs offline, the workflow works in rural clinics with intermittent connectivity.

For Android integration details, see our guide on [adding Firebase and AI Logic to Android apps](/blog/add-firebase-to-android-apps-google-ai-studio/). The same patterns apply when you later add cloud fallback.

## Tips for reliable results

- Always ground answers in your own documents. Do not rely on the model’s parametric knowledge alone.
- Test on the exact devices you will deploy. Quantization affects latency and accuracy differently on CPU versus GPU.
- Keep a human in the loop. Present citations and confidence indicators so clinicians can reject or edit the output.
- Start with the Biosafety Docs Demo to understand citation quality before writing production code.
- Monitor memory. Close other apps on phones so the 4–5 GB active RAM stays available.

## Limitations to remember

MedGemma 2 is an open starting point, not a finished medical device. Performance varies by specialty and language. Google recommends further adaptation and local validation.

The smaller E4B model trades some reasoning depth for portability. Use the 26B MoE when you have server capacity and need stronger multi-step clinical reasoning.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 brings open, multimodal health AI to the edge. The E4B size runs offline on phones and laptops with a few gigabytes of RAM. The 26B MoE handles heavier workloads on local servers. Both support tool calling and document grounding so developers can build clinician-facing tools that keep data on-device.

Download the LiteRT-LM checkpoint, try the Edge Gallery demo, then integrate the model into your own offline workflow. Validate carefully, keep clinicians in control, and expand from there.

## Sources

- [Introducing MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) — Google Blog, 3 December 2026
- [Bringing Health AI to the Edge with MedGemma 2](https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/) — Google Developers Blog, 8 December 2026
- [MedGemma documentation](https://developers.google.com/health-ai-developer-foundations/medgemma) — Google for Developers
- Official Google video: Introducing MedGemma 2
