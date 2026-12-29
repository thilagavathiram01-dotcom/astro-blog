---
title: "How to Edit Images Precisely with Nano Banana 3 in Gemini"
description: "Step-by-step guide to isolate objects, apply hex colors, create transparent backgrounds, and split layers with Nano Banana 3 in the Gemini app."
pubDate: 2026-12-29T09:15:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. The model focuses on precise control. You can isolate one object, change only that part, and leave the rest of the image untouched. This replaces the old habit of regenerating the full picture for every small fix.

The tool is available in the Gemini app for users 18 and older. Google AI Pro and Ultra subscribers get higher limits and access in additional apps such as Google Pics, Docs, Slides, and Drive. Outputs include a SynthID watermark and C2PA Content Credentials so you can verify origin later.

This guide shows how to use the main features inside the Gemini app. You will isolate objects, recolor with exact hex codes, create transparent backgrounds, and split an image into layers.

## Open the image tools in Gemini

Open the Gemini app on web or mobile and sign in. On the left menu, select Images. You land in a gallery that shows templates and styles. You can start from a prompt or upload an existing photo.

The editor uses Nano Banana 3 by default for these flows. Free accounts can generate and edit. Paid plans raise the number of simultaneous images (up to 10) and unlock higher resolutions.

Upload a photo or describe a new image. Once the result appears, the editor tools become available.

![Person working at a laptop in a creative workspace](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Isolate and edit a single object

Nano Banana 3 understands spatial boundaries. Tap or click an object, or describe it in a prompt. The model identifies the pixel edges and limits the change to that region.

Example: You have a product photo of a blue mug on a table. Select the mug and prompt “change the mug to matte red, keep lighting and shadows the same.” The table, background, and reflections stay identical.

You can also draw a rough selection or use a text description such as “the left speaker only.” Multi-turn edits keep previous changes intact. The model follows the new instruction while preserving the rest of the composition.

This works for text too. Select a headline on a poster and rewrite the words. The layout and surrounding design remain stable.

## Apply exact colors and fonts

Recolor an object by naming a hex code. Prompt “recolor the jacket to #E62429” or “change the button to #6C2530.” The model applies the color while adjusting lighting and material response so the result looks natural.

For text, name a font and place the exact wording in quotes. Example: “change the title to ‘Summer Sale’ in a bold sans-serif font.” Text rendering improved, so characters stay legible across more styles.

These controls help brand work. Keep product colors consistent across a series of shots without regenerating each one from scratch.

## Create transparent backgrounds and stickers

Ask for a transparent background when you generate or edit. Prompt “remove the background and output a transparent PNG” or “make the logo on a clear background.” The model produces a clean cutout suitable for stickers, icons, or overlays.

You can also extract a subject from an existing photo. Select the person or object and request a transparent version. Edges stay cleaner than earlier models, which reduces manual cleanup.

Download the result as PNG. Free accounts receive standard resolution; paid plans can upscale further.

![Laptop and notebook on a desk ready for design work](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Split images into layers

Prompt the model to split a flat image into layers. It separates background, individual objects, and text. It fills the areas that were hidden behind each piece so each layer is usable on its own.

Once split, you can edit one layer, move it, or export it separately. This is useful for packaging mockups or campaign visuals where you need to swap one element later.

In Google Flow (available with additional tools for Pro and Ultra), you can also request layered SVG output with live editable text. Shadows and reflections update when you change the background.

## Tips for better results

Start with one clear change per turn. “Change only the shirt color to #2E5BFF and leave everything else the same” produces more reliable output than a long list of requests.

Use reference images when you need consistent style across a set. Upload brand examples and ask the model to follow them.

Check higher resolutions on paid plans. Native outputs go to 1K and 2K, with upscaling to 4K and 8K available.

Verify important text by selecting it and regenerating only that region if needed. The model handles localization, so you can also translate text inside an image while keeping the design.

All images carry SynthID and C2PA credentials. You can check origin in the Gemini app, Google Search, or the SynthID Detector.

## Watch a walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 shifts image work from full regenerations to targeted edits. Isolate an object, apply a hex color, extract a transparent asset, or split layers without rebuilding the scene. The features are available in the Gemini app today for eligible users.

For related setup on Android with Firebase AI Logic, see our guide at [/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

Official details: [Google DeepMind announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) and [Gemini app update](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/).

Sources:
- Google blog, “Nano Banana 3 brings precise creative control to your images,” 8 December 2026
- Google blog, “Introducing Nano Banana 3 and a fresh new image experience in Gemini,” 8 December 2026
- YouTube tutorial by Kevin Stratvert, “How to Use Nano Banana 3,” December 2026
