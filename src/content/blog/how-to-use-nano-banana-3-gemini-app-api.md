---
title: "How to Use Nano Banana 3 in Gemini for Precise Edits"
description: "Step-by-step guide to Nano Banana 3 in the Gemini app, AI Studio and API for object isolation, layers, transparent backgrounds and hex color control."
pubDate: 2027-01-01T11:00:00
heroImage: "https://images.unsplash.com/photo-1741879080190-bad94442162d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. The model focuses on precise control. You can isolate one object, edit it, and leave the rest of the scene untouched. It also splits images into layers, generates transparent backgrounds, and applies exact hex colors or named fonts.

This guide shows how to use it in the Gemini app, Google AI Studio, and the Gemini API. All steps come from official Google documentation and product announcements.

## What Nano Banana 3 adds

Nano Banana 3 improves spatial understanding. It identifies pixel boundaries of objects from a tap, a doodle, or a text prompt. You target one element while the model keeps lighting, composition, and other objects stable.

Key additions include:

- Object isolation via tap, doodle, or prompt.
- Layer decomposition into background, objects, and text. The model fills in hidden areas.
- Native transparent backgrounds for stickers and assets.
- Hex color codes and font name controls.
- Native 1K and 2K generation with upscaling to 4K or 8K.
- Stronger multi-turn consistency and subject consistency.
- SVG output with editable text in the API and Google Flow.

Every image carries an imperceptible SynthID watermark and C2PA Content Credentials. You can verify origin in the Gemini app, Google Search, or the SynthID Detector.

Availability starts with signed-in users aged 18 and older in the Gemini app, Google Search, and Gemini Notebook. Google AI Pro and Ultra subscribers also get access in Google Pics, Docs, Slides, and Drive. Developers use the paid Gemini API tier or Google AI Studio.

![Abstract colorful layered background representing image layers](https://images.unsplash.com/photo-1747654804425-493614b5c3e3?auto=format&fit=crop&w=800&q=80)

## Use Nano Banana 3 in the Gemini app

Open the Gemini app or go to gemini.google.com/images. The image experience includes a gallery of templates and styles. Free users can generate up to four images per prompt. Google AI Pro and Ultra users can generate up to ten.

### Generate a new image

1. Select a style or template from the gallery, or start with a plain prompt.
2. Describe the scene. Include specific details such as lighting, angle, or text.
3. Submit the prompt. Compare the side-by-side results and pick the closest match.
4. Continue the conversation to refine details.

### Edit an existing image with object isolation

Upload an image or start from a generated one. The editor identifies individual objects.

1. Tap an object, draw a doodle around it, or type a prompt that names it.
2. Ask for a change: recolor the jacket to #E62429, resize the product, or erase the background element.
3. The model adjusts only the selected region and reconstructs any newly revealed areas.
4. Download the result or continue with more turns.

You can also build a custom style. Upload reference images, save colors and fonts, then mention the style with an @tag. This keeps brand consistency across posts, invites, or slides.

Transparent backgrounds work directly. Request a sticker or icon and download the PNG with alpha.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Work in Google AI Studio

Google AI Studio lets you test prompts before you write code. Select the model gemini-nano-banana-3. Paid access or a Google AI Pro/Ultra subscription is required for full features.

Start with a text prompt for generation. Add an image for editing. Experiment with prompts that request specific hex colors, named fonts, or layer splits. Check the output resolution options (1K or 2K native, with upscale choices).

Use the multi-turn chat to refine. Each follow-up keeps prior context so characters and layout stay consistent.

## Call Nano Banana 3 from the Gemini API

The model ID is gemini-nano-banana-3. It supports the Interactions API and the generateContent endpoint. All requests go to the global endpoint. Free tier is not supported for this model.

Pricing matches Nano Banana 2.1: approximately $0.034 per 1K image on the standard tier (batch is half). Input is $1.50 per million tokens; image output tokens are billed at the image rate.

### Basic text-to-image

```python
from google import genai
import base64

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A product photo of a red portable speaker on a white surface, soft studio lighting",
    response_format={
        "type": "image",
        "image_size": "2K",
        "aspect_ratio": "1:1"
    }
)

with open("speaker.png", "wb") as f:
    f.write(base64.b64decode(interaction.output_image.data))
```

### Transparent background

Set background to transparent. This returns an RGBA PNG.

```python
client = genai.Client(http_options={"api_version": "v1beta"})

interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A clean icon of a green speaker with no shadow or outline",
    response_format={
        "type": "image",
        "background": "transparent",
        "mime_type": "image/png",
        "image_size": "2K"
    }
)
```

### Object isolation and hex color

Upload a base image and describe the change. Name the object and give the hex code.

```python
with open("product.png", "rb") as f:
    image_b64 = base64.b64encode(f.read()).decode("utf-8")

interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input=[
        {"type": "image", "mime_type": "image/png", "data": image_b64},
        {"type": "text", "text": "Change only the speaker body to #E62429. Keep the background and all other details identical."}
    ],
    response_format={"type": "image", "image_size": "2K"}
)
```

For layers, prompt the model to split the image into background, subject, and text layers. It returns multiple full-canvas PNGs with transparent regions filled in.

For SVG, set the appropriate task or request layered SVG output. The result includes editable text elements and a PNG preview.

You can also pass a binary mask for hard-edge edits or request direct upscaling to 4K or 8K.

![Developer workspace with multiple monitors for coding image generation scripts](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Tips for better results

Be specific with object names. “The left speaker” works better than “the thing on the left.”

Use multi-turn conversation instead of one long prompt. Each turn keeps consistency.

When you need exact colors, include the hex code in the prompt.

For transparent assets, request “clean edges, no shadow, no outline” and set the background parameter.

Test aspect ratios. The model supports a wide range including extreme ratios. Omitting the ratio lets the model choose based on the prompt.

Limits apply. Free Gemini app users have lower generation counts. API users need a paid key. Always check current rate limits in Google AI Studio or the documentation.

If you build Android apps, see our guide on [adding Nano Banana 3 with Firebase AI Logic](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Limits and verification

Native resolution is 1K or 2K. Upscaling reaches 4K and 8K on supported surfaces. The model handles up to 14 reference images. Input token limit is 131,072; output is 65,536.

All outputs include SynthID and C2PA credentials. Verify them before commercial use. Do not use the model to generate content that violates Google’s prohibited use policies.

## Conclusion

Nano Banana 3 turns image generation into an editing workflow. Isolate an object with a tap or prompt, split a flat image into layers, apply exact colors, and export transparent assets. Start in the Gemini app for quick experiments, then move to AI Studio and the API when you need automation or higher volume.

The model is available now in the Gemini app, Search, AI Studio, and the paid Gemini API. Features vary slightly by product, but the core controls—object isolation, layers, transparency, and precise color—are consistent across surfaces.

## Sources

- Google blog: Introducing Nano Banana 3 (December 8, 2026)
- Google blog: Nano Banana 3 in the Gemini app (December 8, 2026)
- Google Cloud: Developer’s guide to Nano Banana 3
- Google AI Studio documentation: Nano Banana image generation
- DeepMind model page for Nano Banana 3
