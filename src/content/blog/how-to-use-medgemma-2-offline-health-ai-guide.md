---
title: "How to Use MedGemma 2 for Offline Health AI Apps"
description: "Step-by-step guide to MedGemma 2, Google's open model for building offline clinical tools with tool calling, grounding, and on-device support."
pubDate: 2026-12-04T11:30:00
heroImage: "https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "gemini"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. The open model helps developers build clinical tools that run offline on phones or servers while supporting tool calling and source citations.<grok type="render_inline_citation" citation_id="127" />

Clinicians need systems that pull patient history, calculate scores, and cite guidelines without sending data to the cloud. MedGemma 2 addresses that need through two sizes built on Gemma 4.

![Doctor reviewing medical records on a tablet](https://images.unsplash.com/photo-1758691461973-553db5285280?auto=format&fit=crop&w=800&q=80)

## What MedGemma 2 Offers

MedGemma 2 moves beyond basic question answering. It supports native medical tool calling, grounding with citations, and code generation for clinical calculations. The model accepts multimodal input including medical images, clinical text, and audio, then outputs text.<grok type="render_inline_citation" citation_id="128" />

Two versions exist:

- MedGemma 2 26B MoE activates only 4 billion parameters per token. It suits hospital servers and local hosting with strong reasoning for multi-step workflows.
- MedGemma 2 E4B targets phones, tablets, and laptops. The smaller footprint lets apps run entirely offline at the point of care.

Google reports that previous MedGemma downloads exceeded 10 million. Organizations already use derivatives for tasks such as outpatient triage and dermatology screening.<grok type="render_inline_citation" citation_id="127" />

## Choose Your Deployment Path

Select the size that matches your hardware and privacy requirements. The 26B MoE needs roughly 58 GB inference memory and runs well on a single 80 GB GPU. The E4B needs about 18 GB in full precision or 4–5 GB when quantized for LiteRT-LM.<grok type="render_inline_citation" citation_id="129" />

Download weights from Hugging Face. Google Cloud users can deploy through the Gemini platform in Model Garden. For on-device work, use the LiteRT-LM checkpoints.

## Run MedGemma 2 Locally

Start with a local experiment before production deployment.

1. Install the Hugging Face Transformers library or vLLM on a machine that meets the memory requirements.
2. Download the chosen checkpoint (26B MoE or E4B) from the official Hugging Face collection.
3. Load the model and run a simple prompt that includes clinical text or a medical image description.
4. Test tool calling by providing a function definition for a FHIR query or a clinical score calculator.
5. Verify that the response includes citations when you supply reference documents.

For the E4B on-device path, download the quantized LiteRT-LM version. It supports mixed-precision INT4/INT8 and fits in about 4–5 GB active RAM. You can then integrate it into an Android or iOS app using the LiteRT-LM runtime.<grok type="render_inline_citation" citation_id="131" />

![Medical professional using a computer in a clinical setting](https://images.unsplash.com/photo-1758691461990-03b49d969495?auto=format&fit=crop&w=800&q=80)

## Build a Simple Clinical Workflow

Create a prototype that grounds answers in local guidelines.

- Index a set of institutional PDF guidelines with EmbeddingGemma 2.
- Pass the relevant passages to MedGemma 2 E4B along with a patient note.
- Ask the model to answer a clinical question and cite the source passages.
- For calculations, let the model generate Python code, run it in a sandbox, and return the validated result.

Always keep a clinician in the loop. Google designs MedGemma 2 for supervised use, not autonomous decision-making.

## Tips for Production Use

Validate every workflow against your local clinical standards before deployment. Test on representative patient data that stays inside your infrastructure. Monitor latency and memory on the target devices, especially when running the E4B offline. Combine MedGemma 2 with existing Android tools such as ML Kit GenAI APIs if you also need on-device speech or embedding features. See our guide on [adding on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/) for related integration patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MedGemma 2 gives developers an open foundation for clinical tools that respect privacy and run where the data lives. Start with a local download on Hugging Face, test tool calling and grounding, then move to on-device LiteRT-LM or server deployment as needed. Pair the model with proper clinical validation and oversight.

## Sources

- Google Blog: Introducing MedGemma 2 (https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- Google Research Blog companion post
- Health AI Developer Foundations documentation (https://developers.google.com/health-ai-developer-foundations/medgemma)
- Getting started guide (https://developers.google.com/health-ai-developer-foundations/medgemma/get-started)
