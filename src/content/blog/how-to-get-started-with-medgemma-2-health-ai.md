---
title: "How to Get Started with MedGemma 2 for Health AI Apps"
description: "Step-by-step guide to accessing MedGemma 2, Google's open health AI model with tool calling, for building clinical workflows on servers or edge devices."
pubDate: 2026-12-05T18:00:00
heroImage: "https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "developer", "ai", "google"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. The open model, built on Gemma 4, helps health AI developers move past simple question answering into tool-enabled clinical workflows.

It supports multimodal input (text, images, audio) and text output. Two sizes cover hospital servers and edge devices. Developers can adapt it for apps that query records, calculate scores, and cite sources.

This guide shows how to access the model, pick the right size, and start building. All details come from Google’s official announcements and documentation.

## What MedGemma 2 Adds for Developers

MedGemma 2 builds on earlier MedGemma versions. It adds native medical tool calling. The model can identify when it needs more information, call an authorized tool, and incorporate the result.

It also improves grounding. Answers can cite supplied references such as hospital guidelines or biomedical literature so clinicians can verify them.

The model generates Python code for clinical scores and formulas. Developers run that code in an isolated sandbox and validate results before use.

Multimodal support covers 2D medical images from radiology, dermatology, ophthalmology, and pathology, plus clinical text (notes, FHIR records) and audio.

Previous MedGemma models have seen more than 10 million downloads and over 1,000 community derivatives. The research behind the family appeared in Nature Medicine.

![Doctor working on a laptop in a medical office](https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=800&q=80)

## Choose the Right Model Size

MedGemma 2 ships in two instruction-tuned checkpoints.

**MedGemma 2 26B MoE** targets on-premises hospital servers, private cloud, or local hosting. It uses a mixture-of-experts design with roughly 26 billion parameters. Only about 4 billion activate per token. At 16-bit precision it needs an 80 GB+ GPU such as an NVIDIA H100, A100, or RTX PRO 6000. This size delivers stronger clinical reasoning and higher throughput than a dense 26B model.

**MedGemma 2 E4B** (effective ~4B parameters) fits workstations, laptops, tablets, and phones. Full-precision runs on a 24 GB GPU. A quantized LiteRT-LM build needs about 4–5 GB of inference memory. Google lists the Pixel 11 Pro and Samsung Galaxy S26 as capable devices. It supports offline use.

Both support a 128K context window (architecture allows up to 256K on the larger model). Choose the 26B for complex multi-step server workflows and the E4B for edge or privacy-sensitive offline apps.

## How to Access MedGemma 2

MedGemma 2 is available today on Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth, MLX, and other ecosystems. Google Cloud customers can deploy it through the Gemini platform / Model Garden.

Follow these steps to start:

1. Visit the official Health AI Developer Foundations page or the Hugging Face model card for MedGemma 2.
2. Download the weights for the size you need (26B MoE or E4B). The E4B also has a LiteRT-LM checkpoint for on-device use.
3. For local testing, load the model with Ollama, llama.cpp, or the Google Gen AI SDK. Confirm your hardware meets the memory requirements above.
4. In Google AI Studio or a local notebook, try a simple prompt that includes a clinical note or image description. Observe tool-calling behavior when the model requests additional data.
5. For production, integrate the model into your application stack. Use the open-source HAI-DEF Cookbook for starter recipes on evaluation, fine-tuning, and validation.

Always run code generation and tool calls inside your own secure environment. Validate outputs against source documents before any clinical use.

![Hospital medical equipment and monitors](https://images.unsplash.com/photo-1723513198534-c3cd2e033815?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Building with MedGemma 2

Start with the E4B if you want quick offline experiments on a capable laptop or phone. Move to the 26B MoE once you need deeper multi-step reasoning on larger record sets.

Provide clear tool definitions (FHIR queries, SQL, or sandboxed Python calculators). The model uses chain-of-thought reasoning plus structured function calling to decide when and how to call them.

Ground responses by supplying relevant guidelines or literature excerpts in the context. Request citations so reviewers can check the source.

Test on your own de-identified data. Google’s internal evaluations show gains on MedAgentBench, AgentEHR, and clinical calculation tasks versus the base Gemma 4 models, but you must confirm performance for your specific workflow.

Keep human oversight. MedGemma 2 is a developer tool, not a finished clinical product. Follow applicable healthcare regulations and institutional review processes.

If you already integrate other Gemini models, the same patterns for function calling and long context apply. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for related agentic setup ideas.

## Watch the Official Introduction

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 gives health AI developers an open starting point for tool-enabled clinical applications. The 26B MoE handles server-scale work while the E4B runs offline on edge hardware. Native tool calling, grounding, and code generation move the models beyond simple Q&A.

Download the weights, test a basic workflow with the HAI-DEF Cookbook, and validate every output in your own secure environment. Check Google’s official pages for the latest checkpoints, hardware guidance, and safety notes.

## Sources

- Google Blog: Introducing MedGemma 2 (December 3, 2026)
- Google Research technical blog on MedGemma 2
- Health AI Developer Foundations / MedGemma model card
- YouTube: Introducing MedGemma 2 (Google for Developers)
- HAI-DEF Cookbook (open-source starter recipes)
