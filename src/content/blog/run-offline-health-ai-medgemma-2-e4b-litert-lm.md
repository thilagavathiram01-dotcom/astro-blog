---
title: "Run Offline Health AI with MedGemma 2 E4B"
description: "Step-by-step guide to deploy MedGemma 2 E4B on-device with LiteRT-LM for offline multimodal health AI on phones and laptops."
pubDate: 2026-12-10T12:00:00
heroImage: "https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google released MedGemma 2 in early December 2026 as its most advanced open model for health AI developers. Built on Gemma 4, it supports multimodal input and native tool calling. The E4B size is built for edge devices.

With mixed-precision quantization, MedGemma 2 E4B runs in about 4–5 GB of active RAM. That fits phones and laptops with 12 GB or more of total system RAM. You can build fully offline clinical tools that stay private and work without a network.

This guide shows how to try the model on a phone today, run it from the command line, and start a custom project. It is a starting point. Developers must validate and adapt the model for any real medical use.

## Why On-Device Health AI Matters

Clinics in areas with weak connectivity need tools that work locally. Patient data stays on the device. Responses can cite local guidelines instead of relying only on model weights.

MedGemma 2 E4B accepts medical text, images (radiology, dermatology, pathology, ophthalmology), and audio. It outputs text and can call tools. A single .litertlm file packages the weights, encoders, tokenizer, and templates for Android, iOS, desktop, and web.

Previous MedGemma models were downloaded more than 10 million times. The new version adds stronger reasoning and tool use while keeping the edge size practical.

![Doctor reviewing information on a smartphone in a clinical setting](https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=800&q=80)

## Try the Biosafety Docs Demo on Your Phone

The fastest way to see MedGemma 2 E4B in action is the Google AI Edge Gallery app. Google added a Biosafety Docs Demo that runs 100 percent offline.

The demo indexes a public-domain CDC/NIH biosafety manual on the device with EmbeddingGemma 2. It answers fixed example prompts and returns source citations you can check.

Steps:

1. Install Google AI Edge Gallery from the Play Store or App Store.
2. Accept the Health AI Developer Foundations (HAI-DEF) terms when prompted.
3. Download the MedGemma 2 E4B model (about 4.7 GB).
4. Open the Biosafety Docs Demo and try the sample prompts.

The app shows how retrieval-augmented generation works on-device. Updating documents later only requires re-indexing. You do not retrain the model.

This is a technical demonstration only. It does not provide clinical advice.

## Run MedGemma 2 E4B from the Command Line

For developers who want to prototype quickly, Google published a pre-converted .litertlm checkpoint on Hugging Face.

Install the LiteRT-LM CLI:

```bash
pip install litert-lm
```

Accept the HAI-DEF terms on the model page, then authenticate with Hugging Face. Run a prompt:

```bash
litert-lm run \\
  --from-huggingface-repo=litert-community/medgemma-2-e4b-it-litert-lm \\
  medgemma-2-e4b-it.litertlm \\
  --backend=gpu \\
  --prompt="Summarize the key points of this clinical note."
```

You can also start an OpenAI-compatible local server with `litert-lm serve`. That lets existing tools call the model without code changes.

Hardware notes from official docs: Pixel 11 Pro (TPU), Galaxy S26 Ultra (GPU), and recent MacBooks all run it. Prefill speeds exceed 1,000 tokens per second on flagship phones. Decode stays in the high teens to low twenties of tokens per second on mobile.

If you already work with on-device LLMs, the same LiteRT-LM patterns apply. See our earlier guide on [running on-device LLMs with LiteRT-LM](/blog/build-on-device-llm-android-litert-lm-skill/) for general setup tips.

## Integrate into an App

LiteRT-LM provides APIs for Kotlin (Android), Swift (iOS), Python, and C++. A single .litertlm bundle works across platforms with CPU or GPU acceleration. On Pixel 11 devices you can also use the Google Tensor TPU.

Basic flow:

1. Load the .litertlm file.
2. Create a conversation session.
3. Send text, image, or audio inputs.
4. Handle tool calls if your app defines functions.
5. Stream or collect the text response.

The official LiteRT-LM MedGemma 2 guide includes platform-specific quickstarts and examples for multimodal prompts and tool calling.

![Healthcare professional using a smartphone at a desk with medical equipment](https://images.unsplash.com/photo-1666886573531-48d2e3c2b684?auto=format&fit=crop&w=800&q=80)

## Fine-Tune and Convert Your Own Model

Base MedGemma 2 is a foundation model. Most production uses need fine-tuning on local data. Google released four Apache 2.0 Colab notebooks that cover the full path:

- Multimodal supervised fine-tuning (example uses the SCIN dermatology dataset).
- Reinforcement learning (GRPO) to keep reasoning concise for edge latency budgets.
- Quantization (mixed-precision PTQ) and conversion to .litertlm.
- Testing and serving the result via CLI, local API, or browser WASM.

You can adapt these notebooks to your own datasets. After conversion, the custom model runs offline the same way as the base checkpoint.

HAI-DEF terms and the prohibited use policy still apply to any fine-tuned weights.

## Performance and Practical Tips

Active memory stays around 4–5 GB with the mixed 4/8-bit quantization. Keep accuracy-sensitive layers at higher precision. Leave headroom for the operating system and your app, so target devices with at least 12 GB total RAM.

Tips:

- Start with the AI Edge Gallery demo to confirm hardware compatibility.
- Use the CLI for rapid prompt testing before writing app code.
- Ground answers in local documents with on-device embeddings when citations matter.
- Profile on the exact devices you will ship to. TPU on Pixel 11 is especially efficient.
- Always validate outputs independently. The model is not clinical-grade out of the box.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 E4B with LiteRT-LM gives developers a practical path to offline multimodal health AI. You can prototype in minutes on a phone or laptop, then fine-tune and package a custom model for your environment.

The open weights, pre-converted checkpoints, Colab notebooks, and gallery demo lower the barrier. Privacy stays high because nothing leaves the device.

Start with the AI Edge Gallery app or the Hugging Face .litertlm checkpoint. Review the HAI-DEF terms and the official model card before any real-world deployment.

**Sources**

- Google Developers Blog: Bringing Health AI to the Edge with MedGemma 2 (8 Dec 2026)
- Google Research / blog.google: Introducing MedGemma 2 (3 Dec 2026)
- Health AI Developer Foundations docs: Get started with MedGemma 2
- LiteRT-LM MedGemma 2 model guide
- Hugging Face: litert-community/medgemma-2-e4b-it-litert-lm

Disclaimer: MedGemma models are research and development tools. They are not intended for direct clinical diagnosis or treatment decisions. All outputs require independent verification.
