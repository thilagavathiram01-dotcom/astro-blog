---
title: "How to Get Started with MedGemma 2 Health AI Models"
description: "Practical steps to download, run, and build clinical tools with MedGemma 2, Google's open health model with tool calling and offline options."
pubDate: 2026-12-04T18:00:00
heroImage: "https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "developer", "ai", "tutorials"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. It is an open model built on Gemma 4 for health AI developers. Unlike earlier versions that mainly answered questions about medical images, MedGemma 2 adds native tool calling. It can query patient records, generate code for clinical calculations, and cite guidelines so clinicians can check the sources.

This guide shows how to access the models, run them locally or on-device, and start building. All details come from Google's official blog and developer documentation.

## What MedGemma 2 Offers

MedGemma 2 comes in two sizes. The 26B mixture-of-experts (MoE) model activates only about 4 billion parameters at inference time. It suits hospital servers or private cloud setups that need stronger reasoning and imaging support. The smaller E4B model targets phones, tablets, and laptops. It runs offline with a low memory footprint.

Both handle text and medical images. The E4B version also accepts audio input. Developers control the tools the model can call, so patient data stays in your environment. Google notes that applications require clinician oversight and validation before clinical use. The model is a foundation, not a finished diagnostic tool.

Previous MedGemma models have been downloaded more than 10 million times. Organizations have adapted them for maternal health in Tanzania and triage tools at AIIMS in India. MedGemma 2 continues that open approach so teams can fine-tune for local languages, guidelines, and hardware.



![Doctor reviewing medical records on a laptop](https://images.unsplash.com/photo-1559757175-0eb30cd8c063?auto=format&fit=crop&w=800&q=80)



## Step 1: Access the Models

Models live on Hugging Face under the google organization. Search for medgemma-2-E4B-it or medgemma-2-26B-A4B-it. You must log in, accept the Health AI Developer Foundations terms, and agree to share basic account details before downloading.

Google also lists them on LiteRT-LM, llama.cpp, Ollama, Unsloth, and MLX. For Google Cloud users, they appear in Model Garden on the Gemini platform. Start with the Hugging Face collection if you want the full checkpoints.

If you prefer a managed path, deploy through Vertex AI or the Gemini platform for production endpoints. For experimentation, local runs are faster to set up.

## Step 2: Run Locally with Transformers or Ollama

For the E4B model, a single GPU with 24 GB of memory works at full precision. The 26B MoE needs roughly 80 GB, such as an H100 or A100. Quantized versions reduce the footprint further.

Install recent Transformers:

```bash
pip install -U "transformers>=5.15.0" accelerate
```

Load the model and processor, then pass an image or text prompt. Official notebooks on GitHub and Colab demonstrate chest X-ray questions and multimodal inputs. Set temperature to 1.0, top-p to 0.95, and top-k to 64 as recommended in the model cards.

For quicker tests, Ollama supports MedGemma 2. After installing Ollama, run:

```bash
ollama run medgemma2
```

This pulls a quantized version and starts a chat. It also works with tool-calling examples for FHIR queries or Python calculations. Unsloth provides GGUF quantizations around 5 GB for the E4B and 17 GB for the 26B that run on consumer hardware.

Always review outputs. The model generates code or queries; you execute them in a sandboxed environment under your control.

## Step 3: Try On-Device with LiteRT-LM

The E4B model has LiteRT-LM checkpoints for offline mobile and edge use. Google provides a pre-converted .litertlm file on the LiteRT Community Hugging Face repo.

Install the CLI:

```bash
pip install litert-lm
```

Then run:

```bash
litert-lm run --from-huggingface-repo=litert-community/medgemma-2-e4b-it-litert-lm medgemma-2-e4b-it.litertlm --backend=gpu --prompt="Your prompt here"
```

Enable thinking mode and pass tool presets if you want multi-step reasoning. This setup keeps data on the device, which matters for clinics without reliable internet. Test on a Pixel or compatible Android device that meets the memory needs (quantized E4B fits in about 4-5 GB).

## Building a Simple Tool-Calling Workflow

MedGemma 2 recognizes when it needs external data. Developers supply tools for FHIR record queries, literature search, or sandboxed Python for scores such as kidney function.

A typical flow:

1. Prompt the model with a clinical question and available tools.
2. The model decides to call a tool (for example, retrieve recent labs).
3. Your code executes the tool securely and returns the result.
4. The model incorporates the data and cites the source guideline.

Google's research post and model card include code samples for this pattern. Start with one tool, validate the outputs against known cases, then expand. Relative gains over base Gemma 4 appear on MedAgentBench, AgentEHR, and MedCalc-Bench in Google's reports.

Pair this with your existing Gemini or open-model workflows. See our guide on [Gemini Intelligence features for Android](/blog/gemini-intelligence-android/) for related agentic ideas on mobile.



![Medical professional analyzing data on a computer](https://images.unsplash.com/photo-1581594693702-fbdc51b2763b?auto=format&fit=crop&w=800&q=80)



## Tips for Responsible Use

- Validate every adapted model on your local data and guidelines before deployment.
- Keep clinician review in the loop for any patient-facing output.
- Prefer on-device or private-cloud runs when privacy rules require data to stay local.
- Check the prohibited-use policy on the Health AI Developer Foundations site.
- Monitor for updates; earlier MedGemma versions remain available for existing apps.

Hardware limits and licensing acceptance are the main setup hurdles. Once past those, experimentation is straightforward with the provided notebooks and CLI tools.

## Watch the Official Introduction

Google researchers explain the tool-calling capabilities, model sizes, and real-world adaptations in this short overview.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 gives developers an open, adaptable base for clinical tools that can query records, calculate scores, and cite sources while running where the data lives. Start with the E4B model on Hugging Face or Ollama for quick tests, then move to the 26B for heavier reasoning or LiteRT-LM for offline mobile. Validate thoroughly and keep human oversight.

Official resources will continue to expand with more examples and fine-tuning guides.

## Sources

- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) — Google Blog, December 3, 2026
- [Get started with MedGemma 2](https://developers.google.com/health-ai-developer-foundations/medgemma/get-started) — Google for Developers
- [MedGemma 2 model card and how-to](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) — Google for Developers
- [Hugging Face MedGemma 2 collection](https://huggingface.co/collections/google/medgemma-2)
- [LiteRT-LM MedGemma 2](https://developers.google.com/edge/litert-lm/models/medgemma-2) — Google for Developers
