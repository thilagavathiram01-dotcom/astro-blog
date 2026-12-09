---
title: "Generate Transparent PNGs & Layered SVGs with Nano Banana 3"
description: "Step-by-step guide to creating transparent PNGs, decomposing images into layers, and generating editable layered SVGs with the Nano Banana 3 API."
pubDate: 2026-12-09T14:00:00
heroImage: "https://images.unsplash.com/photo-1738003667850-a2fb736e31b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "developer", "gemini", "tutorials", "how-to", "google"]
noindex: false
---

Nano Banana 3 arrived on December 8, 2026, as Google’s most precise image model. It adds native transparent backgrounds, prompt-driven layer decomposition, and editable layered SVG output through the Gemini API and Interactions API. Developers can now produce production-ready stickers, cutouts, and vector files without post-processing.

This guide shows how to generate transparent PNGs, split images into layers, and request layered SVGs using official sample patterns from the Google Cloud developer guide.

## Set up the Gemini API client

Install the latest Google Gen AI SDK and point it at the Nano Banana 3 model.

```bash
pip install --upgrade google-genai
```

```python
import base64
from google import genai
from google.genai import interactions

MODEL_ID = "gemini-nano-banana-3"
PROJECT_ID = "[your-project-id]"

client = genai.Client(enterprise=True, project=PROJECT_ID, location="global")
```

Use a paid Gemini API tier or Gemini for business. The model also works with standard `generateContent` calls if you prefer that surface. All outputs include SynthID watermarks and C2PA Content Credentials.

![Abstract blue and pink geometric cubes representing layered AI visuals](https://images.unsplash.com/photo-1655635643486-a17bc48771ff?auto=format&fit=crop&w=800&q=80)

## Generate a transparent PNG

Set `background="transparent"` and `mime_type="image/png"` in the image response format. This forces a true RGBA PNG with an alpha channel.

```python
prompt = "A die-cut sticker of a rocket launching"

interaction = client.interactions.create(
    model=MODEL_ID,
    input=prompt,
    response_format=[
        interactions.TextResponseFormat(),
        interactions.ImageResponseFormat(
            background="transparent",
            aspect_ratio="1:1",
            image_size="1K",
            mime_type="image/png",
        ),
    ],
)

if interaction.output_image:
    output = base64.b64decode(interaction.output_image.data)
    with open("sticker.png", "wb") as f:
        f.write(output)
```

When `background` is left on "auto", the model decides based on the prompt. Explicitly set "transparent" when you need guaranteed alpha. Soft edges such as hair, smoke, or glass stay partially transparent instead of receiving a hard outline.

You can also cut objects out of an existing photo. Pass the source image and instruct the model to isolate a subject on a transparent background.

## Decompose an image into layers

Layer decomposition is prompt-driven. No extra parameter is required. Ask the model to separate the scene into a background layer and transparent foreground object layers. It fills in previously hidden background areas.

```python
with open("apartment-room.png", "rb") as f:
    image_data = base64.b64encode(f.read()).decode("utf-8")

prompt = "Decompose this image into a background layer and separate transparent foreground object layers."

interaction = client.interactions.create(
    model=MODEL_ID,
    input=[
        interactions.ImageContent(data=image_data, mime_type="image/png"),
        interactions.TextContent(text=prompt),
    ],
    response_format=interactions.ImageResponseFormat(
        mime_type="image/png",
    ),
)

# Iterate over model_output steps to save each layer
layer_index = 0
for step in interaction.steps:
    if hasattr(step, "model_output") and step.model_output:
        for block in step.model_output:
            if block.type == "image":
                layer_data = base64.b64decode(block.data)
                with open(f"layer_{layer_index}.png", "wb") as f:
                    f.write(layer_data)
                layer_index += 1
```

Typical results return three to six full-canvas layers. You can then reposition, recolor, or animate individual pieces in design tools or further API calls.

![Abstract overlapping colorful shapes suggesting layered compositions](https://images.unsplash.com/photo-1747654804425-493614b5c3e3?auto=format&fit=crop&w=800&q=80)

## Generate an editable layered SVG

Request SVG output by setting `task="svg_layering"` in the image config. The response includes a self-contained SVG with live editable text, named layers, and embedded raster elements, plus a flattened PNG preview.

```python
interaction = client.interactions.create(
    model=MODEL_ID,
    input="Create a promotional graphic for a new product with the headline 'Launch Day' in bold editable text.",
    response_format=interactions.ImageResponseFormat(
        image_size="1K",
        task="svg_layering",
    ),
)

# Save the SVG and preview PNG from the response
# (parse interaction steps for image/svg+xml and image/png blocks)
```

Inside the SVG you can rewrite text, restyle fonts, or adjust layouts directly. Shadows, reflections, and curved labels update with the scene. This removes the need for a second model call when localizing copy or swapping product shots.

For non-API editing, the same capabilities appear in Google Pics and the Gemini app. See our companion guide on [Nano Banana 3 layer editing in Google Pics](/blog/nano-banana-3-google-pics-layer-editing-guide/).

## Practical tips

- Start with clear subjects and simple backgrounds for cleaner layer splits.
- Supply hex codes in prompts for brand-accurate recoloring.
- Use multi-turn editing to refine one layer at a time while preserving the rest of the scene.
- Check resolution options: native 1K and 2K, with upscaling available up to 8K on supported surfaces.
- Verify eligibility—Nano Banana 3 is available on the paid Gemini API tier and in Gemini for business.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/QWk0XB17wJk"
    title="Google Nano Banana 3: Why AI Images Now Split Into Live Editable Layers"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns the Gemini API into a practical production pipeline for transparent assets, independent layers, and editable vectors. Generate a sticker, decompose a product photo, or export a layered SVG in a single request. Start with the transparent PNG sample above, then experiment with layer prompts on your own reference images.

## Sources

- [Developer's guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)
- [Announcing Nano Banana 3 on Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)
- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
