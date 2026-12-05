---
title: "How to Get Started with MedGemma 2 Offline Health AI"
description: "Step-by-step guide to download and run Google's MedGemma 2 open model for building private, offline clinical AI tools on servers or devices."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google", "developer"]
noindex: false
---

Healthcare AI often raises privacy concerns because patient data rarely leaves secure hospital systems. MedGemma 2 changes that. Google released this open model on December 3, 2026, so developers can build clinical tools that run entirely on local hardware or offline devices.

Built on Gemma 4, MedGemma 2 moves beyond basic question answering. It supports native tool calling for querying electronic health records, calculating clinical scores, and citing hospital guidelines. Developers retain full control over adaptation and validation.

This guide shows how to access the model, choose the right size, and run it locally.

![Doctor working on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)

## What MedGemma 2 Adds for Clinical Workflows

MedGemma 2 comes in two sizes. The 26B Mixture-of-Experts version activates only 4 billion parameters during inference. It suits hospital servers and local hosting with strong reasoning, summarization, imaging, and tool use. The E4B version targets phones, tablets, and laptops for offline point-of-care apps.

Google notes that earlier MedGemma versions have been downloaded more than 10 million times since 2025, with over 1,000 specialized derivatives created. The foundational research appeared in Nature Medicine.

Applications built with MedGemma 2 can help clinicians flag missing information, pull from authorized medical records via FHIR, evaluate scores from guidelines, and answer questions while citing sources. All of this happens under clinician oversight. The model is not a substitute for professional judgment.

If you work with other Google AI tools, see our guide on [adding Gemini 4 Hydrogen with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for related Android integration patterns.

## Choose Your Deployment Size

Pick based on your hardware and privacy needs.

The 26B MoE model at 16-bit precision requires a single GPU with at least 80 GB of memory, such as an NVIDIA RTX PRO 6000, H100, or A100. It delivers advanced capabilities while remaining faster than a dense equivalent.

The E4B model runs at full precision on a 24 GB GPU. A quantized LiteRT-LM build needs roughly 4 to 5 GB of inference memory and targets devices like the Pixel 11 Pro or Samsung Galaxy S26. This makes offline mobile use practical in clinics without constant internet.

Both accept multimodal inputs including 2D medical images from radiology, dermatology, ophthalmology, and pathology, plus clinical text and, on the E4B, native audio support.

## Download the Weights from Hugging Face

MedGemma 2 is available on Hugging Face under the Health AI Developer Foundations terms. You must accept the usage conditions before downloading.

1. Create a free Hugging Face account if you do not have one.
2. Visit the model collection at huggingface.co/collections/google/medgemma-2 and accept the terms on the specific model page (google/medgemma-2-e4b-it or google/medgemma-2-26b-a4b-it).
3. Generate a read access token in your Hugging Face settings.
4. Authenticate locally with the Hugging Face CLI or in a notebook.

The models also appear in Google Cloud Model Garden for Gemini platform deployments inside a VPC. For local experimentation, Hugging Face remains the simplest starting point.

## Run MedGemma 2 Locally with Ollama or Transformers

Ollama offers the fastest path for many developers.

Install Ollama, then run:

```
ollama run medgemma2
```

This pulls the model and starts a chat session. You can also call it through the Ollama API or Python library for integration into applications.

For more control with Hugging Face Transformers, install recent packages:

```
pip install --upgrade transformers accelerate
```

Use AutoModelForMultimodalLM and AutoProcessor. Place images before text in the message content. Enable thinking mode via apply_chat_template when you need deeper reasoning. The official quick-start notebook on the Google Health GitHub repository walks through a Colab-friendly example.

Unsloth, llama.cpp, and MLX provide additional quantization and fine-tuning options. Unsloth recommends the UD-Q4_K_XL quant for efficient local runs.

![Medical professional reviewing information on a laptop during a consultation](https://images.unsplash.com/photo-1758691463620-188ca7c1a04f?auto=format&fit=crop&w=800&q=80)

## Deploy the E4B Version On-Device with LiteRT-LM

For offline mobile or edge use, Google provides LiteRT-LM checkpoints.

1. Accept terms on the litert-community/medgemma-2-e4b-it-litert-lm repository.
2. Install the CLI: `pip install --upgrade litert-lm`
3. Authenticate with your Hugging Face token.
4. Run a prompt:

```
litert-lm run --from-huggingface-repo=litert-community/medgemma-2-e4b-it-litert-lm medgemma-2-e4b-it.litertlm --backend=gpu --prompt="Summarize this clinical note"
```

You can enable thinking and tool calling flags. The runtime supports text, images, and audio on compatible devices. This setup keeps patient data on the device, which matters for rural clinics or privacy-sensitive environments.

Google lists support across Android and iOS via the LiteRT-LM SDKs, plus desktop platforms.

## Tips for Building Safe Clinical Tools

Always validate adapted models on your own data before any production use. MedGemma 2 improves on agentic benchmarks relative to the base Gemma 4, but real-world performance depends on your fine-tuning and evaluation.

Ground responses by supplying clinical guidelines or literature as context so the model can cite sources. Use tool calling to query authorized FHIR endpoints or run calculation code in a sandboxed environment.

Start with the E4B version for prototypes on consumer hardware, then move to the 26B model for higher-volume hospital servers. Monitor for hallucinations by requiring human review on any output that influences care.

The official getting-started page and research blog post list exact hardware tables and benchmark details. Follow the Health AI Developer Foundations prohibited-use policy.

## Conclusion

MedGemma 2 gives developers an open foundation for private healthcare AI that can run where the data already lives. Whether you need a server-side assistant that cites guidelines or an offline mobile tool for point-of-care notes, the two sizes cover most settings.

Download the weights, experiment with Ollama or LiteRT-LM, and adapt carefully under clinical oversight. The model is available now on Hugging Face and related ecosystems.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Blog: Introducing MedGemma 2
- Google Research Blog companion post
- Health AI Developer Foundations getting-started documentation
- Hugging Face model collection and LiteRT-LM checkpoints
- YouTube: Introducing MedGemma 2 (Google for Developers)