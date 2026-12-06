---
title: "How to Run MedGemma 2 Locally for Health AI Development"
description: "Step-by-step guide to download and run Google's MedGemma 2 open health models on Ollama or Hugging Face. Covers tool calling, offline use, and sizing options."
pubDate: 2026-12-06T12:00:00
heroImage: "https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "ai", "google"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. It is an open model built on Gemma 4 for health AI developers. Unlike earlier versions focused mainly on answering questions, MedGemma 2 supports native tool calling, grounding with citations, and code generation for clinical calculations. You can run it entirely offline on suitable hardware.

This guide shows how to get started with the two available sizes. It covers practical steps verified from official Google sources.

![Doctor working on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1758691462848-ba1e929da259?auto=format&fit=crop&w=800&q=80)

## What MedGemma 2 Adds

MedGemma 2 accepts multimodal input (clinical text, medical images across radiology, dermatology, ophthalmology, and pathology, and audio on the smaller size) and produces text output. It comes in two main variants:

- **26B Mixture-of-Experts (MoE)**: Activates about 4B parameters per token. It suits hospital servers, private cloud, or local hosting with strong reasoning, summarization, imaging, and tool use. At 16-bit precision it needs roughly 58 GB inference memory and runs on a single 80 GB+ GPU such as an NVIDIA H100, A100, or RTX PRO 6000.
- **E4B (effective 4B)**: Compact option for phones, tablets, and laptops. It supports fully offline use at the point of care. A 16-bit version needs about 18 GB; a mixed-precision LiteRT-LM build needs 4–5 GB.

Native capabilities let applications recognize when more information is required, call the right tool, and process results. Developers can build systems that query electronic health records via FHIR or SQL, generate Python code for guideline-based clinical scores (run in a secure sandbox), and cite passages from PubMed or local hospital protocols.

Google notes that MedGemma models have been downloaded more than 10 million times since the 2025 launch, with over 1,000 specialized derivatives created by the community. The foundational research appeared in *Nature Medicine*. MedGemma 2 is not a medical device. Applications require clinician oversight and local validation.

## Step-by-Step: Run with Ollama

Ollama offers the simplest local start. The library is available as `medgemma2` (E4B default) and `medgemma2:26b`.

1. Install Ollama if needed. On Linux or macOS run:
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```
   On Windows use the official installer or `winget install Ollama.Ollama`.

2. Pull and run the model:
   ```bash
   ollama run medgemma2
   ```
   For the larger size use `ollama run medgemma2:26b`. The first run downloads the weights.

3. Test a simple prompt in the terminal. For clinical-style queries, supply context if you want grounded answers. The model can generate structured outputs for tool use when you design the surrounding application.

Hardware note: E4B runs comfortably on systems with 16–24 GB unified memory or a mid-range GPU. The 26B MoE needs substantially more VRAM for full precision.

## Step-by-Step: Hugging Face Transformers

For production-style integration or custom pipelines, use Hugging Face.

1. Create a free Hugging Face account and accept the Health AI Developer Foundations (HAI-DEF) terms on the model pages: `google/medgemma-2-e4b-it` or `google/medgemma-2-26b-a4b-it`.

2. Install dependencies:
   ```bash
   pip install -U "transformers>=5.15.0" accelerate
   ```
   Version 5.15.0 or later supports thinking mode and tool calling well.

3. Load and generate. Place images before text in the message content. Enable thinking via the chat template when needed. Quantization (for example 4-bit) reduces memory for the E4B on smaller GPUs.

Google also provides LiteRT-LM checkpoints for on-device E4B and lists support for vLLM, llama.cpp, Unsloth, and MLX. Google Cloud customers can deploy via Model Garden on the Gemini platform inside their VPC.

![Hands typing on a keyboard with a stethoscope on the desk](https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Developers

- Start with E4B for rapid local experiments and offline demos. Move to the 26B MoE when you need stronger multi-step reasoning or higher throughput.
- Always validate tool-calling outputs. FHIR queries, SQL, and generated clinical-score code must run in controlled environments you control.
- Grounding and citations improve verifiability. Supply your own guideline documents or literature snippets so the model can cite them.
- For Android or edge work, check LiteRT-LM. The E4B quantized build targets phones such as recent Pixel and Galaxy devices.
- MedGemma 2 is open under the HAI-DEF license. Review the terms before distributing applications.

If you are already integrating Gemini models into Android apps, the patterns in our guide on [adding Gemini 4 Hydrogen with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) offer useful context for multimodal and tool-enabled workflows.

## Official Introduction Video

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 gives health AI developers an open starting point for agentic clinical tools that can query records, calculate scores, and cite sources while running where patient data already lives. The two sizes cover hospital servers and offline point-of-care devices.

Follow the Ollama path for the fastest local test or the Hugging Face path for deeper integration. Always apply clinician oversight and local validation before any real-world use.

## Sources

- Google, “Introducing MedGemma 2: our most advanced open model for healthcare,” blog.google, 3 December 2026
- Google Research, “Introducing MedGemma 2: Our most capable open model for health AI developers,” 3 December 2026
- Google for Developers, MedGemma documentation and Get Started guide
- Ollama library page for medgemma2
- Google for Developers YouTube: “Introducing MedGemma 2”
