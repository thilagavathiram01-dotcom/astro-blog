---
title: "How to Use Nano Banana 3 for Precise Image Editing"
description: "Step-by-step guide to Nano Banana 3 in the Gemini app and AI Studio. Isolate objects, edit layers, use transparent backgrounds, and control colors."
pubDate: 2026-12-17T18:00:00
heroImage: "https://images.unsplash.com/photo-1753162657563-fe0889dc12c6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. This image model lets you select and edit individual objects while the rest of the scene stays intact. It also supports transparent backgrounds, consistent characters across turns, and precise color and font control.

You can try it today in the Gemini app (gemini.google.com), Google AI Studio, the Gemini API (model ID gemini-nano-banana-3), Google Flow, and other products. Free accounts generate up to four images per prompt. Google AI Pro and Ultra subscribers get up to ten. All outputs include SynthID watermarking and C2PA credentials.

## What Nano Banana 3 Adds

Earlier models required regenerating the full image for small changes. Nano Banana 3 understands spatial boundaries. Tap or describe an object and edit only that region. Prompt a flat image into separate layers for background, objects, and text. The model fills in hidden areas so each layer remains usable.

It handles hex color codes for exact recoloring, named fonts for text, and native transparency for stickers or logos. Multi-turn edits stay consistent. Characters and products remain recognizable from one prompt to the next. Outputs reach native 1K and 2K, with upscaling to 4K and 8K available in supported products.

![Person working on a laptop in a creative studio](https://images.unsplash.com/photo-1753162657563-fe0889dc12c6?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Generate and Edit in the Gemini App

1. Open gemini.google.com or the Gemini app and sign in with a Google account. You must be 18 or older.
2. Click Images in the left sidebar (or use the Images tool in the chat composer).
3. Browse templates or styles if you want a starting point, or type a direct prompt. Describe the scene, subjects, and any text.
4. Choose an aspect ratio before generating. Options include standard ratios plus extremes such as 4:1 or 1:8.
5. Submit the prompt. Free users receive up to four images; paid plans receive more.
6. Click any result to open the editor. Select individual objects by tapping or using the Select tool. Change color with a hex code, restyle text, erase an object, or resize.
7. Download the result. For transparency, request a transparent background in the prompt or use the dedicated option in the editor.

Test a simple change first: generate a product photo, then recolor one item while leaving lighting and background unchanged.

## Build with Nano Banana 3 in Google AI Studio

Developers access the model as gemini-nano-banana-3 in Google AI Studio and the Gemini API. Open AI Studio, select the model from the dropdown, and attach reference images or set parameters for resolution and transparency.

A basic prompt for a transparent sticker looks like this:

```
Create a sticker of a red apple on a transparent background, isolated subject, clean edges.
```

For multi-turn editing, continue in the same conversation. The model maintains consistency better than prior versions. API pricing starts around $0.034 per image at 1K resolution on the paid tier. Check current rates in the official documentation.

![Developer typing on a laptop with code visible](https://images.unsplash.com/photo-1763568258239-d3b5c95019af?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Specify exact hex codes when recoloring, such as "recolor the jacket to #1a73e8".
- For layers, prompt explicitly: "Split this image into separate layers for the person, the background, and the text."
- Use multiple reference images to lock a style or character across a set.
- Request SVG output in Google Flow or the API when you need live editable text.
- Verify origins with SynthID Detector or the built-in checks in Gemini and Search.

These controls reduce the need for external editing tools on many tasks. For complex pipelines, partners have integrated Nano Banana 3 into Adobe Firefly, Figma Weave, Comfy, and Unreal Engine.

## Limitations and Safety

Availability varies by product and region. Some advanced features, such as full layer extraction or 8K, require paid plans or Google Flow. Always review outputs for accuracy, especially with real-world subjects. The model does not replace human judgment on sensitive content.

If you work with other Gemini tools, see our guide on [using Gemini Live for real-time conversations](/blog/how-to-try-gemini-live-1-and-duplex-1/).

## Conclusion

Nano Banana 3 turns image generation into an editing workflow. Isolate objects, control colors and text precisely, and export transparent assets without regenerating the full scene. Start in the Gemini app for quick tests, then move to AI Studio for API access when you need scale.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, December 8, 2026
- [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google, December 8, 2026
- [How to Use Nano Banana 3](https://www.youtube.com/watch?v=RUnmuAvYsqM) — YouTube
