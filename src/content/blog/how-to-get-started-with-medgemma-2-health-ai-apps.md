---
title: "How to Get Started with MedGemma 2 for Health AI"
description: "Step-by-step guide to accessing and running MedGemma 2, Google’s open model for health AI developers with tool calling and offline support."
pubDate: 2026-12-04T22:00:00
heroImage: "https://images.unsplash.com/photo-1758691461888-b74515208d7a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "developer", "ai", "google", "tutorials"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. The open model, built on Gemma 4, moves past simple medical question-answering to support tool-enabled clinical workflows. Developers can use it to query electronic health records, generate code for clinical calculations, and ground answers in guidelines while keeping patient data on-device where needed.

This guide shows how to choose a model size, access the weights, run MedGemma 2 locally or on-device, and deploy it for production. All details come from Google’s official announcements and developer documentation.

## What MedGemma 2 Offers

MedGemma 2 accepts multimodal input (text, 2D medical images across radiology, dermatology, ophthalmology, and pathology, and clinical audio on the smaller variant) and returns text. It adds native medical tool calling, grounding with citations, and code generation for clinical scores.

Applications built with it can identify when more information is required, call the appropriate tool (such as a FHIR query or SQL against an EHR), and reason over the results. Responses can cite source passages from supplied references like hospital protocols or PubMed abstracts so clinicians can verify them.

Google notes that MedGemma models have been downloaded more than 10 million times since the 2025 launch, with over 1,000 specialized derivatives created by the community. The foundational research appeared in Nature Medicine.


![Doctor working on a computer in a clinic office](https://images.unsplash.com/photo-1758691461888-b74515208d7a?auto=format&fit=crop&w=800&q=80)


## Choose the Right Model Size

MedGemma 2 ships in two base sizes plus a quantized on-device build:

- **MedGemma 2 26B MoE**: Activates about 4B parameters per token. Targets hospital servers, private cloud, or local hosting. Runs at 16-bit on a single 80 GB+ GPU such as an NVIDIA H100, A100, or RTX PRO 6000. Inference memory is roughly 58 GB. Supports context up to 256K tokens (validated to 128K).
- **MedGemma 2 E4B**: Compact multimodal model (about 4.5B effective parameters). Suitable for workstations and full-precision fine-tuning. Runs at 16-bit on a single 24 GB GPU (NVIDIA L4 or RTX 4090) or a 24 GB+ MacBook Pro. Inference memory around 18 GB. Context up to 128K.
- **MedGemma 2 E4B LiteRT-LM**: Mixed-precision 4/8-bit build for on-device use. Needs about 4–5 GB and targets 12 GB+ phones, tablets, and desktops (Pixel 11 Pro, Samsung Galaxy S26, and similar). Supports CPU, GPU, and Pixel TPU.

Pick the 26B MoE for multi-step tool use and high-throughput serving. Use E4B when you need full-precision quality or plan to fine-tune. Choose the LiteRT-LM version for offline mobile or desktop apps where connectivity is limited or patient data must stay on the device.

## Access the Weights on Hugging Face

Weights are available on Hugging Face under the Health AI Developer Foundations (HAI-DEF) terms of use. You must accept the terms and authenticate before downloading.

1. Go to the MedGemma 2 collection: https://huggingface.co/collections/google/medgemma-2
2. Select the model: google/medgemma-2-26b-a4b-it or google/medgemma-2-e4b-it
3. Accept the HAI-DEF terms on the model page.
4. Log in with the Hugging Face CLI or token if downloading programmatically.

The same models appear in Google Cloud Model Garden for evaluation and deployment inside a VPC.

## Run MedGemma 2 Locally

For experimentation, download the weights and run them with Hugging Face Transformers or vLLM. Google provides a quick-start notebook in the google-health/medgemma repository.

Basic steps:

1. Install the latest transformers and related libraries.
2. Authenticate to Hugging Face.
3. Load the model and tokenizer with the appropriate precision.
4. Pass text, images, or audio and generate a response.

You can also use Ollama, Unsloth, llama.cpp, or MLX for simpler local deployment and fine-tuning workflows. The 26B MoE needs substantial GPU memory; the E4B is more practical for most workstations.


![Close-up of a stethoscope and laptop on a desk](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)


## Run On-Device with LiteRT-LM

The mixed-precision E4B checkpoint enables fully offline apps. After accepting terms on the LiteRT Community Hugging Face page (litert-community/medgemma-2-e4b-it-litert-lm):

1. Install the LiteRT-LM CLI.
2. Run the pre-converted .litertlm file with a prompt, choosing a backend such as GPU.
3. For application integration, use the Android (Kotlin), iOS (Swift), Python, or C++ APIs.
4. To serve an OpenAI-compatible local endpoint, use the litert-lm serve command.

Fine-tuning notebooks in the google-health/medgemma repo show how to adapt E4B on your data and export a new .litertlm bundle. This keeps patient data on the device, which matters for clinics with limited connectivity.

## Deploy for Production on Google Cloud

For scalable online services, deploy MedGemma 2 through Model Garden on the Gemini platform. You can evaluate, fine-tune, and host endpoints inside your VPC as production-grade online predictions or batch jobs.

This path suits multi-user applications that need low latency and high availability. Check Google Cloud pricing and SLA details for online versus batch workloads before committing.

## Tips for Safe and Effective Use

- Validate thoroughly. MedGemma 2 is a starting point, not a clinical-grade medical device. Test on your own data and workflows before any patient-facing use.
- Ground and cite. Supply institutional guidelines or literature as context so the model can cite sources. Always require clinician review of outputs.
- Use the HAI-DEF Cookbook. It contains Apache 2.0 recipes for local guideline retrieval with citations, deterministic tool calling, and structured extraction into FHIR.
- Start small. Experiment with the E4B or LiteRT-LM version first, then scale to the 26B MoE if needed.
- Check licensing. Weights follow HAI-DEF terms (not the Apache 2.0 of base Gemma 4). Inference and fine-tuning code is under Apache 2.0.

If you are already integrating Gemini models into Android apps, the patterns in our guide on [adding Gemini 4 Hydrogen with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) offer useful parallels for mobile deployment.

## Watch the Official Introduction

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 gives health AI developers an open foundation for agentic clinical tools that can query records, calculate scores, and cite sources while supporting both server and fully offline deployments. Start by selecting the size that matches your hardware, accept the HAI-DEF terms on Hugging Face, and follow the official get-started notebooks. Validate every adapted model before production use.

## Sources

- Google Blog: Introducing MedGemma 2 — https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- Google Research Blog: Introducing MedGemma 2 — https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
- Google for Developers: Get started with MedGemma 2 — https://developers.google.com/health-ai-developer-foundations/medgemma/get-started
- Hugging Face MedGemma 2 collection — https://huggingface.co/collections/google/medgemma-2
- YouTube: Introducing MedGemma 2 — https://www.youtube.com/watch?v=aZBP6Ay8YX4
