---
title: "How to Use Nano Banana 3 for Precise Image Editing"
description: "Step-by-step guide to Nano Banana 3: isolate objects, split layers, create transparent PNGs, and edit images in the Gemini app or API with gemini-nano-banana-3."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1748785825994-ee65803084d4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. The model lets you isolate single objects, split flat images into layers, generate transparent backgrounds, and keep characters consistent across multiple edits.<grok type="render_inline_citation" citation_id="188" />

Creators and developers can use it in the Gemini app, Google AI Studio, the Gemini API (model ID `gemini-nano-banana-3`), Google Flow, and other products. Limits and exact features vary by plan and surface.<grok type="render_inline_citation" citation_id="196" />

## What Nano Banana 3 Adds

Earlier image models often forced a full regenerate when you wanted to change one detail. Nano Banana 3 understands individual objects and boundaries. You can target one element while the rest of the scene stays intact.<grok type="render_inline_citation" citation_id="188" />

Key capabilities include:

- Isolate any object with a tap, doodle, or text prompt. Spatial understanding finds pixel boundaries so only the selected part changes.
- Split a flat image into separate layers (background, objects, text). The model fills in hidden areas behind each layer.
- Recolor with exact hex codes or restyle text by naming a font.
- Generate or extract subjects on transparent backgrounds for stickers, icons, and cutouts.
- Request layered SVG outputs in the API or Google Flow for live editable text and scene-aware effects (shadows and reflections update dynamically).
- Maintain multi-turn consistency and subject identity across iterative edits.
- Produce native 1K and 2K images, with upscaling options up to 4K and 8K on supported surfaces.
- Render crisp text and support localization inside visuals.
- Carry SynthID watermarks and C2PA Content Credentials on every generated or edited image.<grok type="render_inline_citation" citation_id="188" />

These features address common feedback about precision, transparency, and iterative control.

![Person editing photographs on a laptop](https://images.unsplash.com/photo-1748785825994-ee65803084d4?auto=format&fit=crop&w=800&q=80)

## Use Nano Banana 3 in the Gemini App

The Gemini app is the simplest starting point for most users. Access is available to people 18 and older, with higher limits on paid plans.<grok type="render_inline_citation" citation_id="195" />

1. Open gemini.google.com and go to the Images section, or visit gemini.google.com/images directly.
2. Choose a template or style from the gallery, or enter your own prompt.
3. Generate images. Free users receive up to four variants per prompt. Google AI Pro and Ultra subscribers can receive up to ten.
4. Open any result and select Chat (or the edit tools) to refine it. Describe the change you want, such as “change only the jacket color to #E62429” or “remove the background.”
5. Use the editor tools: Describe, Restyle, Select (to isolate), Resize, or Erase.
6. Download the result. Transparent PNG exports are supported out of the box for assets and stickers.<grok type="render_inline_citation" citation_id="195" />

You can also upload an existing photo and ask the model to isolate a subject or split it into layers. Multi-turn edits keep the overall composition stable while you adjust details step by step.

## Generate and Edit via the API

Developers use the model ID `gemini-nano-banana-3` through the Gemini API or Google AI Studio. It works with both the Interactions API and the generateContent endpoint. Paid tier access is required for most API usage.<grok type="render_inline_citation" citation_id="197" />

A basic Python example with the Gen AI SDK looks like this:

```python
from google import genai
from google.genai import interactions

client = genai.Client(http_options={"api_version": "v1beta"})

response = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A product photo of a red ceramic mug on a wooden table, transparent background",
    response_format=interactions.ImageResponseFormat(
        image_size="2K",
        aspect_ratio="1:1",
        background="transparent"
    )
)

# Save or process the returned image
print(response.output_image)
```

For layered output or object isolation, include the appropriate task or mask parameters supported by the model. The documentation lists options for binary mask editing, layer decomposition (typically 3–6 full-canvas raster layers), and SVG generation. Upsampling to higher resolutions is available in the same request flow on supported plans.<grok type="render_inline_citation" citation_id="199" />

Enterprise users can access the model through Gemini for business. Integration partners already include Adobe Firefly, Figma Weave, Comfy, and others.<grok type="render_inline_citation" citation_id="188" />

![Close-up of a professional microphone in a studio setting](https://images.unsplash.com/photo-1650513737281-882e597ee5e5?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Be specific about what should stay the same. Phrases like “change only the logo color to #6C2530 while keeping the layout and lighting identical” reduce unwanted changes.
- For transparent cutouts, explicitly request “transparent background” or “alpha channel.” The model supports native RGBA PNG output.
- When splitting layers, describe the elements you want separated (for example, “separate the text, the product, and the background into distinct layers”).
- Use multiple reference images to lock a brand style or character appearance across a set of generations.
- Start at 1K or 2K for faster iteration, then upscale the final version if higher resolution is needed.
- Check SynthID and C2PA credentials in the Gemini app or SynthID Detector if you need to verify origin and edit history.<grok type="render_inline_citation" citation_id="188" />

These practices help the model’s spatial and multi-turn strengths produce reliable production assets.

## Watch the Official Introduction

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related Reading

For broader Gemini development practices, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Sources

- Google blog: Introducing Nano Banana 3 (December 8, 2026)
- Google Gemini app announcement for Nano Banana 3
- Gemini API and Cloud documentation for `gemini-nano-banana-3`
- Partner statements and DeepMind model page

Nano Banana 3 turns image generation into an editing workflow. Isolate, layer, recolor, and refine without starting over. Test it in the Gemini app today or call `gemini-nano-banana-3` from your own code.
