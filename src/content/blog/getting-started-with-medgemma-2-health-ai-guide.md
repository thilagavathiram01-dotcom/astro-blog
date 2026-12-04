---
title: "How to Get Started with MedGemma 2 for Health AI"
description: "Step-by-step guide to using Google's MedGemma 2 open model for building clinical tools with tool calling, grounding, and offline support."
pubDate: 2026-12-04T12:30:00
heroImage: "https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. The open model, built on Gemma 4, moves past simple question-answering. Developers can now create tools that flag missing information, query patient records, compute clinical scores, and cite sources. The release comes in two sizes for servers and edge devices.

This guide shows how to access the model, understand its core features, and start a basic workflow. All details come from Google's official announcements and developer documentation.

![Doctor working on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)

## What MedGemma 2 Adds

MedGemma 2 supports multimodal input and text output. It handles 2D medical images from radiology, dermatology, ophthalmology, and pathology. It also processes clinical text such as notes and FHIR records. Clinical audio works natively on the smaller model or with MedASR.

Native tool calling combines chain-of-thought reasoning with structured function calls. The model detects when more data is needed, invokes the right tool, and continues across turns. Grounding anchors answers in supplied references like hospital guidelines or PubMed passages, then cites the source. The model can generate Python code for clinical scores that developers run in their own sandbox.

Two base sizes exist in bfloat16 precision:

- MedGemma 2 26B MoE activates about 4B parameters per token. It suits hospital servers, private cloud, or local hosting and runs on a single 80 GB+ GPU such as an H100 or A100.
- MedGemma 2 E4B targets phones, tablets, and laptops. It runs fully offline at the point of care with a low memory footprint.

Google notes that earlier MedGemma versions remain available. Developers have downloaded previous MedGemma models more than 10 million times since the 2025 launch.

## Access the Model

MedGemma 2 is available on Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth, MLX, and other ecosystems. Google Cloud customers can deploy it through Model Garden on the Gemini platform. For on-device experiments, use the LiteRT-LM checkpoints.

Visit the official Getting Started page on Google for Developers for direct links. Download the weights that match your hardware. The 26B MoE needs substantial GPU memory. The E4B version fits smaller systems and supports offline use.

Always review the Health AI Developer Foundations terms of use and prohibited use policy before building applications. The model is not clinical-grade out of the box. Developers must validate performance for their specific setting.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Build a Basic Tool-Enabled Workflow

Start by loading the model in your preferred runtime. For local testing with the E4B size, Ollama or llama.cpp provides a quick path. For production-scale work, deploy the 26B MoE on a server with an 80 GB GPU.

Define tools the model can call. Common examples include:

1. A FHIR query function that retrieves authorized patient history.
2. A code-execution sandbox that runs generated Python for clinical scores.
3. A search function that looks up institutional guidelines or PubMed passages and returns citations.

Pass the tool definitions in the initial prompt or system message. When the model decides it needs more information, it emits a function call. Your application executes the tool, returns the result, and continues the conversation. The model then reasons over the fresh data and produces a grounded response.

For grounding, supply reference documents in the context. Instruct the model to cite specific passages. This lets clinicians verify answers against the original source.

Test with sample clinical notes or de-identified images first. Measure latency and accuracy on your hardware. Fine-tune or adapt the model if baseline performance needs improvement for your local guidelines or languages.

![Developer coding on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Tips for Production Use

Keep clinician oversight in the loop. Applications should surface missing information and pause for confirmation before critical steps. Run generated code only inside isolated sandboxes you control.

For offline clinics, prefer the E4B model with LiteRT-LM. Patient data stays on the device. This matches use cases already seen with earlier MedGemma versions in rural settings.

Monitor token usage and latency. The MoE architecture keeps active parameters low while offering stronger reasoning than a dense 4B model. Cache prompts where possible to reduce cost on repeated clinical workflows.

Adapt for local languages and care protocols. Google highlighted projects such as Jacaranda Health in Tanzania fine-tuning for local languages and AIIMS in New Delhi evaluating triage tools. Start with the open weights and validate against your own guidelines.

If you already work with other Google AI tools, see our guide to [adding Gemini 4 models on Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Conclusion

MedGemma 2 gives health AI developers an open starting point for tool-enabled clinical workflows. The two sizes cover hospital servers and offline point-of-care devices. Native tool calling, grounding with citations, and code generation for scores address real constraints around data access, privacy, and local guidelines.

Download the model from Hugging Face or the other listed platforms. Review the model card and terms of use. Build a small prototype that queries sample data and cites a supplied guideline. Validate results with clinical partners before any production deployment.

## Sources

- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) — Google Blog, December 3, 2026
- [Introducing MedGemma 2: Our most capable open model for health AI developers](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers) — Google Research Blog
- [MedGemma | Health AI Developer Foundations](https://developers.google.com/health-ai-developer-foundations/medgemma) — Google for Developers
- [Introducing MedGemma 2](https://www.youtube.com/watch?v=aZBP6Ay8YX4) — Google for Developers YouTube
