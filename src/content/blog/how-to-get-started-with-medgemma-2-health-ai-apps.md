---
title: "How to Get Started with MedGemma 2 for Health AI Apps"
description: "Step-by-step guide to using Google's open MedGemma 2 model for building clinical tools with tool calling, grounding, and on-device options."
pubDate: 2026-12-06T21:00:00
heroImage: "https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026. This open model family helps developers build clinical tools that query records, calculate scores, and cite guidelines while running offline when needed.

Unlike earlier versions focused on question answering, MedGemma 2 adds native tool calling and grounding. Developers can create apps that assist clinicians under supervision, without replacing medical judgment.

## What MedGemma 2 Offers

MedGemma 2 is built on the Gemma 4 architecture. It comes in two main sizes:

- **26B Mixture-of-Experts**: Activates only about 4B parameters during inference. Suited for hospital servers or private cloud on a single 80 GB+ GPU such as an H100 or A100.
- **E4B**: Compact model for phones, tablets, and laptops. Full precision needs around 18 GB; a mixed-precision LiteRT-LM build fits in 4–5 GB for offline use on devices like Pixel phones.

It handles multimodal input (text, 2D medical images from radiology, dermatology, ophthalmology, pathology, and audio) and outputs text. Key features include generating FHIR or SQL queries for patient records, writing Python code for clinical scores, and citing sources from guidelines or literature.

![Doctor working on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)

Previous MedGemma models were downloaded over 10 million times. The research appeared in Nature Medicine. MedGemma 2 continues that open approach so teams can adapt it to local languages, hardware, and privacy rules.

## How to Access MedGemma 2

Start with these official options:

1. **Hugging Face**: Download weights from the [MedGemma 2 collection](https://huggingface.co/collections/google/medgemma-2). Models are available for local use.
2. **Google AI Studio and Colab**: Experiment quickly without setup.
3. **Ollama, llama.cpp, Unsloth, MLX**: Run via popular inference tools.
4. **LiteRT-LM**: Use pre-quantized checkpoints for on-device apps on Hugging Face.
5. **Google Cloud Model Garden**: Deploy for production on Gemini platform if you are a Cloud customer.

Check the [Health AI Developer Foundations](https://developers.google.com/health-ai-developer-foundations/medgemma) page for getting-started tutorials and the model card.

## Step-by-Step: Run a Basic Inference

For local testing with the E4B size on a machine with sufficient VRAM:

1. Install the Hugging Face Transformers library and PyTorch.
2. Load the model:
   ```python
   from transformers import AutoModelForCausalLM, AutoTokenizer
   model_id = "google/medgemma-2-e4b-it"  # Confirm exact ID on HF
   tokenizer = AutoTokenizer.from_pretrained(model_id)
   model = AutoModelForCausalLM.from_pretrained(model_id, device_map="auto", torch_dtype="bfloat16")
   ```
3. Prepare a prompt that includes clinical context, such as a patient note or image description, plus any tool schemas if testing function calling.
4. Generate a response and inspect for tool calls or citations.
5. Validate outputs in a sandbox before any clinical use. Google emphasizes that models require adaptation and validation; they are not for direct diagnosis or treatment decisions.

For the 26B MoE, use similar loading on larger hardware. Official inference docs provide exact prompts and examples for tool use.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Developers

- **Privacy first**: Run models locally or in your VPC so patient data stays controlled.
- **Validate thoroughly**: Test on your own datasets for the specific clinical task. Benchmarks show gains over base Gemma 4 on agentic and EHR tasks, but real-world performance varies.
- **Start small**: Use the E4B for prototypes on a laptop, then scale to 26B for higher throughput.
- **Combine with tools**: Pair with existing EHR systems via FHIR for record queries. Generate code for calculators like risk scores and execute it safely.
- **Ground answers**: Supply institutional guidelines in the context so the model cites them.

Organizations in places like India and Tanzania have already adapted earlier MedGemma versions for local needs. The same pattern applies here.

![Clinician consulting via laptop](https://images.unsplash.com/photo-1758691463606-1493d79cc577?auto=format&fit=crop&w=800&q=80)

## Limitations and Next Steps

MedGemma 2 is a starting point, not a finished clinical product. Outputs can be inaccurate. Developers must add validation, human oversight, and domain adaptation. It is intended for research and building applications under clinician supervision.

If you are exploring related Google models, see our guide on [using Gemini 4 Live on Android](/blog/how-to-use-gemini-4-live-on-android-for-faster-chats/) for real-time features that complement health apps.

Download the weights, review the model card, and test a simple workflow today. Open models like this put practical tools in more hands while keeping control local.

## Sources

- [Introducing MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- [Google Research companion post](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers)
- [Health AI Developer Foundations](https://developers.google.com/health-ai-developer-foundations/medgemma)
- [Official YouTube introduction](https://www.youtube.com/watch?v=aZBP6Ay8YX4)
- [Hugging Face collection](https://huggingface.co/collections/google/medgemma-2)
