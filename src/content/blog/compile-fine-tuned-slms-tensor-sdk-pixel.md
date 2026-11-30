---
title: "Compile Fine-Tuned Gemma SLMs for Pixel TPU with Tensor SDK"
description: "Step-by-step guide to compile fine-tuned Gemma 4 E2B SLMs for Pixel 10/11 Tensor G5/G6 TPU using Google Tensor SDK 2.2 and LiteRT."
pubDate: 2026-11-30T15:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "developer", "pixel"]
noindex: false
---

Google released Tensor SDK 2.2 on November 24, 2026. The update adds support for compiling fine-tuned Gemma 4 E2B checkpoints into LiteRT-LM bundles that run on the Tensor G5 (Pixel 10) and Tensor G6 (Pixel 11) TPUs.

This lets Android developers run custom small language models fully on-device. No cloud round-trips. Lower latency. Better privacy. The process uses LiteRT (the successor to TensorFlow Lite) and Ahead-of-Time (AOT) compilation.

If you already ship on-device AI features, this path gives more control than Gemini Nano via AICore. You can fine-tune a model for your domain, then compile it specifically for Pixel hardware.

![Developer coding on a laptop with code on screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Why compile fine-tuned SLMs for Pixel TPU

Pre-compiled bundles exist for Gemma4 E2B (W8A8 or W2A8), Gemma3 1B, FunctionGemma Mobile Actions, and EmbeddingGemma. They work out of the box on Tensor G5 and G6.

Custom compilation matters when you need domain-specific behavior. Fine-tune on your task data, then export the checkpoint. The Tensor SDK compiler turns that checkpoint into a TPU-optimized .litertlm file.

Tensor G6 (Pixel 11) currently has the most complete fine-tuned export path. G5 support focuses more on pre-compiled models, though release notes confirm compilation for both chipsets.

## Get access to the Tensor SDK Beta compiler

Sign up for the Google Tensor SDK Beta program. After approval, download the compiler package.

Extract it and set the environment variable:

```bash
export GOOGLE_TENSOR_SDK_BETA=/path/to/your/compiler_tar_gz
pip install ai-edge-litert-sdk-google-tensor-nightly
pip install litert-torch-nightly
```

You also need litert-lm-builder-nightly for packaging the final bundle.

## Choose a quantization recipe for Gemma4 E2B

Google provides four post-training quantization (PTQ) configurations. They trade off bundle size, decode speed, and accuracy.

- **High Accuracy (Config 1)**: ~4.20 GB. 8-bit transformer layers, 4-bit embeddings. Best quality.
- **Smallest Size (Config 2)**: ~2.84 GB. Full 4-bit across layers. Good for simple tasks.
- **Balanced (Config 3)**: ~3.06 GB. 8-bit attention (Q/K/V/O) and per-layer projections, 4-bit elsewhere.
- **Complex Reasoning (Config 4)**: ~3.47 GB. 8-bit on attention, per-layer, and common MLP layers. Recommended for harder tasks.

Select the recipe that fits your device memory budget and accuracy needs. The official docs include the exact JSON recipes for min_max_uniform_quantize.

## Export and compile the model

Use litert-torch to export a Hugging Face checkpoint (base or fine-tuned SafeTensors directory):

```bash
litert-torch export-hf \
  --model=google/gemma-4-E2B-it \
  --output_dir=/tmp/ \
  --split_cache \
  --externalize_embedder \
  --prefill_lengths=128, \
  --sliding_window_ring_buffer_size=512 \
  --cache_lengths=640,1024,1536,4096 \
  --quantization_recipe="<your_json_recipe>" \
  --jinja_chat_template_override=litert-community/gemma-4-E2B-it-litert-lm \
  --aot_backend=GOOGLE \
  --aot_soc_model=Tensor_G6 \
  --aot_compilation_config_dict='{"google_tensor_extra_options_path": "/path/to/compiler_options.pb"}'
```

Download the matching compiler options .pb file for your SoC and quantization level from the LiteRT community on Hugging Face.

The command produces a .litertlm bundle ready for the TPU.

## Inject NPU ExecutorMetadata

After export, unpack the bundle and add NPU executor metadata so the runtime uses hardware acceleration:

1. Unpack with litert-lm-builder.
2. Edit ExecutorMetadataProto.pbtext and add:

```
llm_npu_executor_metadata {
  enable_neon_for_npu_greedy_sampling: true
  use_hw_masking_for_npu: true
  use_hw_cache_update_for_npu: true
  use_hw_ple_for_npu: true
}
```

3. Register the section in model.toml if needed.
4. Repack and verify with litert-lm-peek.

This step ensures the model uses the Tensor TPU efficiently instead of falling back to CPU or GPU.

![Circuit board close-up representing hardware acceleration](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Package and deploy in your Android app

The new litert-google-tensor agent skill automates much of the remaining work. It can:

- AOT-compile .tflite or .litertlm models for Tensor G5/G6 (locally or via Colab).
- Benchmark NPU latency, peak memory, TPU tile time, and energy on a USB-connected Pixel.
- Package the model as a Google Play AI pack with the NPU runtime module and a Kotlin loader.

For manual integration, use LiteRT in Google Play services or the standalone LiteRT runtime. Pair the compiled model with the CompiledModel API. See also our guide on [adding Firebase to Android apps in Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/) for related on-device and hybrid AI patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kfgxMYKMcWU"
    title="Google Tensor SDK for Pixel via LiteRT"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for successful compilation

- Start with a pre-compiled Gemma4 E2B bundle to validate your app pipeline before custom compilation.
- Test on a physical Pixel 10 or Pixel 11. Emulators do not have the Tensor TPU.
- Monitor bundle size. Larger configs need more RAM; Pixel 11 devices handle the bigger ones more comfortably.
- Use the telemetry hooks in SDK 2.2 to measure TPU tile time and power draw during inference.
- Keep your LiteRT version aligned with the SDK release (ai-edge-litert 2.3.0 or the matching nightly).

## Conclusion

Tensor SDK 2.2 makes custom on-device SLMs practical on current Pixel phones. Fine-tune Gemma 4 E2B (or smaller models), apply a suitable quantization recipe, compile for Tensor G6, inject NPU metadata, and ship the .litertlm bundle. The result is a private, low-latency model tailored to your app.

Official docs and the agent skill reduce the manual steps. Developers who need domain-specific behavior now have a clear path from Hugging Face checkpoint to Pixel TPU.

## Sources

- Google AI Edge: Compile SLMs for Google Tensor (developers.google.com/edge/tensor-sdk/slm-compilation)
- Tensor SDK Beta release notes v2.2 (developers.google.com/edge/tensor-sdk/release-notes)
- Google for Developers YouTube: Google Tensor SDK for Pixel via LiteRT
- LiteRT Hugging Face community (huggingface.co/litert-community)
