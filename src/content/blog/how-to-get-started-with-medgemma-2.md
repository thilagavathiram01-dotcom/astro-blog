---
title: "How to Get Started with MedGemma 2 for Health AI"
description: "Learn how to set up and use Google's MedGemma 2 open model for building clinician-oversight health tools with FHIR queries and offline deployment."
pubDate: 2026-12-03T18:00:00
heroImage: "https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "ai"]
noindex: false
---

Google released MedGemma 2 on December 1, 2026. It is the company’s most advanced open model for health AI developers. Built on Gemma 4, it moves past simple question-answering. Developers can build tools that query patient records, generate code for clinical scores, and cite hospital guidelines. All of this runs with clinician oversight and can work fully offline.

Healthcare systems differ by language, guidelines, hardware, and privacy rules. MedGemma 2 gives developers an open starting point they can adapt. Since the first MedGemma launched in 2025, teams have downloaded the models more than 10 million times and created over 1,000 specialized derivatives.

![Doctor working on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=800&q=80)

## Choose the right MedGemma 2 variant

MedGemma 2 ships in two sizes.

**MedGemma 2 26B (MoE)** activates only 4B parameters during inference. It suits server or local hosting. It handles advanced reasoning, summarization, imaging, and tool use. Memory needs are higher (roughly 58 GB at 16-bit). Recommended hardware is 80 GB+ GPUs such as A100 or H100.

**MedGemma 2 E4B** targets phones, tablets, and laptops. The low memory footprint (about 18 GB at 16-bit, or 4–5 GB for the 4-bit LiteRT-LM build) lets it run completely offline at the point of care. A 24 GB GPU or a recent high-end phone works well.

Both models are multimodal. E4B handles text, images, and audio. The 26B MoE focuses on text and images. Google stresses that applications must include clinician oversight. The models are not medical devices.

## Download and run MedGemma 2

Models live on Hugging Face behind a gated Health AI Developer Foundations license. Accept the terms, then download:

- 26B MoE: `google/medgemma-2-26B-A4B-it`
- E4B: `google/medgemma-2-E4B-it`
- LiteRT-LM 4-bit E4B: `litert-community/medgemma-2-e4b-it-litert-lm`

You can also pull them through Ollama, llama.cpp, Unsloth, MLX, or Google Cloud Model Garden.

### Quick start with Ollama

```bash
ollama run medgemma2
```

For the smaller model:

```bash
ollama run medgemma2:e4b
```

### Local Transformers example

```python
from transformers import pipeline

pipe = pipeline(
    "image-text-to-text",
    model="google/medgemma-2-e4b-it",
    torch_dtype="bfloat16",
    device_map="auto",
)

messages = [
    {
        "role": "user",
        "content": [
            {"type": "text", "text": "Describe the key findings in this chest X-ray."},
            {"type": "image", "url": "path/to/xray.jpg"},
        ],
    }
]

output = pipe(text=messages)
print(output[0]["generated_text"])
```

Google provides a notebook in the official medgemma GitHub repo for quick experiments.

![Close-up of a clinician typing on a laptop with medical tools](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)

## Build tool-use workflows

MedGemma 2 includes native tool-calling. Developers can create apps that:

- Query authorized electronic health records via FHIR.
- Generate code that runs in a secure environment to compute clinical scores from guidelines.
- Search PubMed or a hospital’s own protocols and cite the exact passages so clinicians can verify the answer.

A typical prompt for score calculation looks like this:

```text
You are assisting a clinician. Generate Python code that calculates the CHA2DS2-VASc score from the provided patient data. Cite the source guideline. Do not give a final medical recommendation.
```

The model returns code the developer runs inside their own sandbox. The clinician reviews both the code and the cited source before any decision.

For on-device work, use the LiteRT-LM checkpoint:

```bash
pip install litert-lm
litert-lm run \
  --from-huggingface-repo=litert-community/medgemma-2-e4b-it-litert-lm \
  medgemma-2-e4b-it.litertlm \
  --backend=gpu \
  --prompt="Summarize the key points from this guideline excerpt."
```

This keeps patient data on the device. No internet is required after the model is loaded.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/GfpTS4cVRgY"
    title="MedGemma: Google's open models for Health AI development"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Fine-tune and deploy safely

Sample notebooks on GitHub show how to fine-tune MedGemma 2 on your own data and export an E4B model to `.litertlm` for on-device use. For production serving, deploy through Google Cloud Model Garden / Gemini platform inside your VPC.

Always keep a human clinician in the loop. Log every tool call. Display the cited source passages. Run generated code only in a sandboxed environment. The Health AI Developer Foundations license requires this approach.

If you already build on-device models, the same patterns used in [ML Kit GenAI speech recognition](/blog/add-on-device-speech-recognition-ml-kit-genai/) apply here: keep inference local, minimize data movement, and validate outputs.

![Senior clinician in a medical office](https://images.unsplash.com/photo-1758691461916-dc7894eb8f94?auto=format&fit=crop&w=800&q=80)

## Next steps

1. Accept the terms on the Hugging Face collection.
2. Pick E4B for offline prototyping or 26B MoE for server workloads.
3. Run the official quick-start notebook.
4. Add FHIR or guideline retrieval tools.
5. Validate every output with a clinician before any real use.

MedGemma 2 is available today on Hugging Face, Ollama, llama.cpp, LiteRT-LM, Unsloth, MLX, and the Gemini platform. Official getting-started docs and the research blog post contain the full technical details.

**Sources**

- Google Blog: Introducing MedGemma 2 (1 Dec 2026) — https://blog.google/innovation-and-ai/technology/health/medgemma-2/
- Health AI Developer Foundations: Get started with MedGemma 2 — https://developers.google.com/health-ai-developer-foundations/medgemma/get-started
- Hugging Face MedGemma 2 collection — https://huggingface.co/collections/google/medgemma-2
- Google Research companion post and model cards (linked from the main announcement)
