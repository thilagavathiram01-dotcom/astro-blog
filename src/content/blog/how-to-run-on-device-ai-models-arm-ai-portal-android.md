---
title: "How to Run On-Device AI Models from the Arm AI Portal on Android"
description: "Step-by-step guide to running pre-optimized on-device AI models from the Arm AI Portal on Android phones for offline speech translation and vision tasks."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1756877564709-51eeda47a093?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Arm showed live speech translation running entirely on Android phones and Raspberry Pi boards with no internet connection. The demos at Arm Create in Shenzhen on November 30, 2026 used models from the Arm AI Portal. Developers can now download pre-optimized packages and run them locally through LiteRT, ExecuTorch, or llama.cpp.

This guide walks through the four-model live translation pipeline and shows how to import a vision-language model on an Arm-based Android phone. All inference stays on the device.

## Why on-device models matter for Android apps

Cloud AI fails when the network drops. On-device models keep speech recognition, translation, and vision features available on planes, trains, or areas with weak signal. Arm CPUs with SME2 acceleration deliver real-time latency on current smartphones.

The live translation demo chains four specialized models. Silero VAD detects speech start and stop so later stages skip silence. Parakeet TDT 0.6B converts speech to text in 25 European languages and detects the spoken language automatically. Hy-MT2 1.8B from Tencent translates the text across 33 languages while preserving context. It fits in about 600 MB after 2-bit quantization. Qwen3-TTS 0.6B or Phonon-31M turns the result back into natural speech.

On a Samsung Galaxy S26 the Qwen3-TTS Custom Voice model produces expressive output in roughly 240 ms on a single Arm CPU core with SME2. On a Raspberry Pi 5 the smaller Phonon-31M reaches about 128 ms and runs 2.5 times faster than real time.

![Android phones on a wooden surface ready for local AI testing](https://images.unsplash.com/photo-1689804847622-7c7c4bbd5cd3?auto=format&fit=crop&w=800&q=80)

## Access models from the Arm AI Portal

The Arm AI Portal and the Arm Hugging Face space host hundreds of models already tuned for Arm CPUs. Formats include LiteRT, ExecuTorch, ONNX, and GGUF. You can filter by task, device class, runtime, and memory size.

Start at the [Arm AI Portal models page](https://developer.arm.com/ai/models) or the [Arm Hugging Face organization](https://huggingface.co/Arm). Search for speech, vision, or language tasks. Each model card lists latency, memory, and the target hardware. Download the optimized package directly or through the Hugging Face CLI.

For Android, Arm provides Learning Paths that include example applications. One path runs Qwen3-VL 2B Instruct as a vision-language model. Another runs image-classification models such as MobileNetV3 Small through LiteRT or ExecuTorch.

## Run a vision-language model on an Arm Android phone

The Vision Chat example uses the Qwen3-VL 2B Instruct package optimized with llama.cpp. The model describes images, reads visible text, or answers questions about a photo. Inference stays on the CPU. No image or prompt leaves the phone.

You need an Arm-based Android phone running Android 9 or later with the asimddp and i8mm CPU features and at least 4 GB free storage. A development machine with Android command-line tools, JDK 17 or later, and Python 3 is required. A Hugging Face account lets you download the model package.

Install the Android SDK command-line tools and accept the licenses. Connect the phone with a USB cable and enable USB debugging. Build the Vision Chat application from the Learning Path repository. The build pulls llama.cpp and links the Arm-optimized kernels.

Download the model package:

```bash
# Example using Hugging Face CLI
huggingface-cli download Arm/Qwen3-VL-2B-Instruct_llamacpp_optimized --local-dir ./models
```

The ZIP contains the Q4_K_M language model GGUF and the Q8_0 vision projector. Keep the original filename so the app can validate the package. Copy both the ZIP and a sample image to the phone:

```bash
adb push models/Qwen__Qwen3-VL-2B-Instruct_llamacpp_optimized.zip /sdcard/Download/
adb push sample_input.jpg /sdcard/Download/
```

Launch Vision Chat on the phone. Select the ZIP from the Downloads folder. The app extracts and checks the files against the embedded manifest. Load a sample image, type a prompt such as “What objects are on the table?”, and run inference. The UI reports model-load time, prompt processing, and token generation speed.

All steps use the Arm CPU. The same Learning Path documents how the app selects SME2 or NEON kernels depending on the SoC.

![Developer testing an Android phone with local AI models](https://images.unsplash.com/photo-1556742111-a301076d9d18?auto=format&fit=crop&w=800&q=80)

## Build a simple speech pipeline with Arm models

You can assemble the live-translation stages yourself. Download the four models from the Arm Hugging Face space:

- Silero VAD (ONNX)
- Parakeet TDT 0.6B (LiteRT)
- Hy-MT2 1.8B 2-bit (GGUF)
- Qwen3-TTS 0.6B or Phonon-31M

Use LiteRT for the speech models and llama.cpp for the translation and TTS stages. On Android, wrap each model in a service that accepts audio buffers or text. Chain the outputs: VAD segments, STT text, translation text, then TTS audio.

Measure latency on your target device. Single-core SME2 acceleration keeps the TTS stage under 250 ms on recent flagship phones. Quantization reduces memory so the full pipeline fits in a few gigabytes of RAM.

The same models can power an offline e-book reader. Load text, run TTS for narration, and offer on-the-fly translation of selected paragraphs. No network call is required.

## Tips for production Android apps

Test on physical Arm devices rather than emulators. Emulators lack the SME2 and NEON features that the optimized packages expect. Measure peak memory and thermal behavior because continuous speech pipelines can warm the SoC.

Cache the downloaded model files after the first install so subsequent launches skip the network. Provide a progress indicator during the initial download. Fall back to a smaller model if the device reports low free storage.

Combine Arm Portal models with Google’s on-device APIs when useful. For example, you can use ML Kit GenAI speech recognition for simple transcription and switch to the Arm pipeline when you need multilingual translation and expressive TTS. See our earlier guide on [adding on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/).

Check the model card for the exact runtime and quantization. A LiteRT model will not load in an ExecuTorch runtime without conversion. Arm’s Learning Paths include the exact file names and validation steps.

## Conclusion

The Arm AI Portal removes the search and optimization step for on-device AI. Pre-tuned packages for speech, vision, and language run on current Android phones with real-time latency and no cloud dependency. Start with the Vision Chat Learning Path to import a vision-language model, then expand to the four-stage translation pipeline using the models published on the Arm Hugging Face space.

Offline intelligence is now practical on the phones developers already ship. The same models also run on Raspberry Pi boards, so one set of packages covers both mobile and edge deployments.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TMVSjZ29C-Q"
    title="Less time searching. More time building. This is the Arm AI Portal!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Edge AI in wonderland (Hugging Face blog)](https://huggingface.co/blog/Arm/edge-ai-in-wonderland)
- [Arm AI Portal announcement](https://newsroom.arm.com/news/arm-unveils-arm-ai-portal)
- [Run an Arm AI Portal vision-language model on Android](https://learn.arm.com/learning-paths/mobile-graphics-and-gaming/ai-portal-mobile-vision-language/)
- [Arm Hugging Face organization](https://huggingface.co/Arm)
- [Arm AI Portal models](https://developer.arm.com/ai/models)
