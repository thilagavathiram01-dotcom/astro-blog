---
title: "How to Generate and Edit Images with Nano Banana 3"
description: "Practical guide to using Gemini Nano Banana 3 via the API for precise image generation, object edits, layers, and transparent PNGs."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1763914460701-be539322236c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google", "developer", "ai"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026 as its most precise image generation and editing model yet. It lets you isolate objects, split images into layers, generate transparent backgrounds, and maintain consistency across multi-turn edits. Developers access it through the Gemini API with model ID `gemini-nano-banana-3`.

This guide walks through setup, text-to-image generation, editing existing images, transparent PNG output, and key limitations. All examples use the official Google GenAI Python SDK and the Interactions API.

![Creative home office desk with laptop and monitors](https://images.unsplash.com/photo-1787112831662-e545dd89d316?auto=format&fit=crop&w=800&q=80)

## Set Up the Gemini API Client

Install the latest Google GenAI SDK. It supports the Interactions API used by Nano Banana 3.

```bash
pip install -U "google-genai>=3.8.0"
```

Set your API key as an environment variable. Create a client. For some advanced features such as transparent backgrounds, specify the v1beta API version.

```python
import os
from google import genai

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"],
    http_options={"api_version": "v1beta"}
)
```

The model is available on the paid tier. Pricing matches earlier Nano Banana versions at roughly $0.034 per 1K image. All outputs include a SynthID watermark and C2PA Content Credentials.

## Generate an Image from Text

Send a prompt to `client.interactions.create`. The response includes the generated image as base64 data under `output_image`.

```python
import base64

interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A ceramic coffee mug on a walnut desk, soft morning light, photorealistic"
)

with open("mug.png", "wb") as f:
    f.write(base64.b64decode(interaction.output_image.data))
```

You can control aspect ratio and size. Supported aspect ratios include 1:1, 16:9, 9:16, 3:2, 4:3, and extreme ones such as 1:8 or 8:1. Native sizes are 1K and 2K, with upscaling to 4K and 8K.

```python
interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="Clean product shot of wireless headphones on a white background",
    response_format={
        "type": "image",
        "aspect_ratio": "1:1",
        "image_size": "2K"
    }
)
```

The model draws on Gemini’s real-world knowledge. Grounding with Google Search is available for accurate real-world subjects.

## Edit an Existing Image

Pass the source image as base64 along with an edit instruction. The model isolates the targeted area when possible and leaves the rest of the scene intact.

```python
with open("mug.png", "rb") as f:
    img_b64 = base64.b64encode(f.read()).decode("utf-8")

edit = client.interactions.create(
    model="gemini-nano-banana-3",
    input=[
        {"type": "image", "mime_type": "image/png", "data": img_b64},
        {"type": "text", "text": "Change the mug to matte black and add a subtle shadow"}
    ]
)

with open("mug_black.png", "wb") as f:
    f.write(base64.b64decode(edit.output_image.data))
```

For multi-turn editing, pass `previous_interaction_id` so the model keeps context without re-uploading the image each time. This improves consistency for characters and products.

## Generate Transparent PNG Assets

Nano Banana 3 supports native alpha transparency. Set `background` to `"transparent"` and request PNG. This produces clean cutouts suitable for stickers, icons, or product overlays.

```python
transparent = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A brass steampunk compass icon with crisp edges and no drop shadow",
    response_format={
        "type": "image",
        "background": "transparent",
        "mime_type": "image/png",
        "aspect_ratio": "1:1",
        "image_size": "2K"
    }
)

with open("compass.png", "wb") as f:
    f.write(base64.b64decode(transparent.output_image.data))
```

You can also extract a subject from an existing photo onto a transparent background or split a flat image into separate layers (background, objects, text). The model fills in hidden areas.

![Abstract colorful geometric background](https://images.unsplash.com/photo-1717503159960-bf398715c19e?auto=format&fit=crop&w=800&q=80)

## Additional Controls and Tips

Request layered SVG output for live editable text and scene-aware effects. Use hard masks or object selection (via prompt, tap, or doodle in supported interfaces) to constrain edits.

Specify hex colors for exact brand matching or name fonts for text restyling. Upscale existing images directly to 4K or 8K while preserving composition.

Keep prompts concrete. Mention lighting, style, composition, and any text you need rendered. Test multi-turn flows early because consistency improves but is not perfect on every character.

The model is available in the Gemini app, Google Flow, Google AI Studio, and the API. Android developers can also access it through Firebase AI Logic; see the [Android integration guide](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/) for Kotlin examples.

## Limitations to Know

Outputs carry an invisible SynthID watermark. Character consistency is stronger than prior versions but not guaranteed across long sequences. Very dense text or extreme aspect ratios can still show artifacts.

Generation is paid-tier only. Usage limits apply in consumer products and depend on your Google AI plan. Review the model card and prohibited use policy before production deployment.

## Conclusion

Nano Banana 3 shifts image work from one-shot generation to precise, iterative control. With object isolation, layer decomposition, transparent backgrounds, and multi-turn editing, you can refine assets step by step without starting over.

Start with a simple text-to-image call, then add editing and transparency. Check the official Gemini API image generation docs for the latest response formats and parameters.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Introducing Nano Banana 3 — https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Nano Banana image generation (Gemini API docs) — https://ai.google.dev/gemini-api/docs/image-generation
- Developer’s guide to Nano Banana 3 — https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3
- Nano Banana 3 model page — https://deepmind.google/models/nano-banana/nano-banana-3/
