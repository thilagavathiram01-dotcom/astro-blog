---
title: "How to Use Nano Banana 3 API for Precise Image Edits"
description: "Generate transparent PNGs, apply binary masks, and extract layers with gemini-nano-banana-3 using the Interactions API."
pubDate: 2026-12-09T14:00:00
heroImage: "https://images.unsplash.com/photo-1717501219463-5f9013b4eb14?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "developer", "ai"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. The model ID is `gemini-nano-banana-3`. It is the current flagship image model for precise object-level edits, transparent backgrounds, layer decomposition, and editable layered SVGs. It runs through the Interactions API and supports output up to 8K.

If you already call Nano Banana 2.1, this is the upgrade for production assets that need isolation, masks, or multi-layer output. The earlier [Gemini Nano Banana 2.1 Image API setup](/blog/gemini-nano-banana-2-1-image-api/) still works for simpler jobs. Point new precise-edit workflows at Nano Banana 3.

## What Nano Banana 3 adds

Nano Banana 3 understands individual objects, surfaces, and details inside an image. You can isolate one element, edit it, and leave the rest unchanged. Key capabilities from the official model card and Cloud docs include:

- Native transparent PNG output and object cutouts.
- Binary mask editing so changes stay inside a marked region.
- Layer decomposition that splits a flat image into registered full-canvas layers.
- Editable layered SVGs with live text.
- Native 1K and 2K generation plus direct upsampling to 4K and 8K.
- Multi-turn consistency for characters and products.
- Google Search grounding when the prompt needs current facts.

Every output carries a SynthID watermark and C2PA Content Credentials. The model is available in the Gemini app, Google AI Studio, the Gemini API, and Gemini for business.

![Close-up of green bananas hanging in a cluster](https://images.unsplash.com/photo-1571133674161-a8c39cb69fff?auto=format&fit=crop&w=800&q=80)

## Set up the Interactions API client

Create a Gemini API key in Google AI Studio or enable the API on a Google Cloud project for enterprise use. Install the latest SDK:

```bash
pip install --upgrade google-genai
```

Initialize the client and set the model ID. For the newest fields (transparent backgrounds, masks, SVG layering, 8K), use the v1beta endpoint:

```python
from google import genai
from google.genai import interactions
import base64

MODEL_ID = "gemini-nano-banana-3"
client = genai.Client(http_options={"api_version": "v1beta"})
```

For Gemini for business / enterprise:

```python
client = genai.Client(enterprise=True, project="YOUR_PROJECT_ID", location="global")
```

Existing `generateContent` calls continue to work with `gemini-nano-banana-3`, but new precision features are exposed through `client.interactions.create`.

## Generate a transparent PNG

Set `background="transparent"` and `mime_type="image/png"` to guarantee an alpha channel. This is useful for stickers, icons, and design assets.

```python
prompt = "A die-cut sticker of a rocket launching, crisp silhouette edges, no outer glow or drop shadow"

interaction = client.interactions.create(
    model=MODEL_ID,
    input=prompt,
    response_format=[
        interactions.TextResponseFormat(),
        interactions.ImageResponseFormat(
            background="transparent",
            mime_type="image/png",
            aspect_ratio="1:1",
            image_size="2K",
        ),
    ],
)

if interaction.output_image:
    with open("sticker.png", "wb") as f:
        f.write(base64.b64decode(interaction.output_image.data))
```

Supported sizes include 1K (default), 2K, 4K, and 8K. Aspect ratios run from extreme panoramas to squares. Custom WIDTH x HEIGHT dimensions are also documented.

## Apply a binary mask for precise edits

Upload a base image and a matching binary mask. The model edits only the masked region and leaves everything else intact. This replaces the old pattern of regenerating an entire scene for a small change.

```python
with open("product.png", "rb") as f:
    base_b64 = base64.b64encode(f.read()).decode("utf-8")
with open("mask.png", "rb") as f:
    mask_b64 = base64.b64encode(f.read()).decode("utf-8")

interaction = client.interactions.create(
    model=MODEL_ID,
    input=[
        {"type": "text", "text": "Change the product color to matte black. Keep all other details identical."},
        {"type": "image", "data": base_b64, "mime_type": "image/png"},
        {"type": "image", "data": mask_b64, "mime_type": "image/png", "reference_type": "mask"},
    ],
    response_format=interactions.ImageResponseFormat(
        mime_type="image/png",
        image_size="2K",
    ),
)
```

You can also pass sketches, annotations, or coordinates instead of a formal mask. Multi-turn edits reuse the previous interaction ID so the model keeps context without re-uploading the base.

## Decompose an image into layers

Ask the model to split a flat image into registered layers (background, objects, text). The layers share the same canvas so you can reassemble or edit them independently.

```python
with open("poster.png", "rb") as f:
    poster_b64 = base64.b64encode(f.read()).decode("utf-8")

interaction = client.interactions.create(
    model=MODEL_ID,
    input=[
        {"type": "image", "data": poster_b64, "mime_type": "image/png"},
        {
            "type": "text",
            "text": "Decompose this image into 4 separate full-canvas registered layers: background, main subject, secondary objects, and text. Do not crop or re-center any element.",
        },
    ],
    response_format=interactions.ImageResponseFormat(
        mime_type="image/png",
        image_size="2K",
        aspect_ratio="3:4",
    ),
    generation_config=interactions.GenerationConfig(thinking_level="high"),
)
```

The response contains multiple image blocks. Save each layer separately. Layered SVG output is also available for live-editable text and scene-aware shadows.

![Banana tree leaves and fruit in natural light](https://images.unsplash.com/photo-1552839932-ebe445d30f0f?auto=format&fit=crop&w=800&q=80)

## Practical tips

1. Name every layer and state “full-canvas registered” when you request decomposition. High thinking level improves alignment.
2. For transparent assets, always set `background="transparent"` and PNG. Auto mode can still produce an opaque background.
3. Keep reference images under the documented size limits and use clear, high-resolution sources.
4. Explicitly say what must stay fixed: “Keep the product shape, lighting, and logo.”
5. Use Google Search tools when the prompt depends on current facts or real-world landmarks.
6. Log the prompt, interaction ID, and output. SynthID is embedded, but your own record helps with later review.

Pricing follows the same image-token rates as earlier Nano Banana models. Check the current Gemini API pricing page for exact figures before budgeting production volume. Batch mode remains available for lower cost on bulk jobs.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

The official Google DeepMind clip above shows object isolation and interactive editing in action. The same precision is available through the API examples above.

## When to use Nano Banana 3

Use it when you need production assets that survive multi-turn edits, require transparent cutouts, or must be split into layers for design tools. Stick with Nano Banana 2.1 or 2 Lite for simple one-shot drafts where speed and lower resolution are enough.

Confirm your key is on a billed project, set the model to `gemini-nano-banana-3`, and request the specific response format you need. Test a mask edit and a transparent sticker before you commit a larger workflow.

## Sources

- Introducing Nano Banana 3 (Google Blog): https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Developer's guide to Nano Banana 3 (Google Cloud Blog): https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3
- Nano Banana 3 model documentation: https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3
- Nano Banana 3 model card (Google DeepMind): https://deepmind.google/models/model-cards/nano-banana-3/
- Nano Banana 3: Built for creative work (Google DeepMind YouTube): https://www.youtube.com/watch?v=Np09kWcQXzU
- Gemini Nano Banana 2.1 Image API setup: /blog/gemini-nano-banana-2-1-image-api/
