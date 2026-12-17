---
title: "How to Use Nano Banana 3 for Precise Image Edits"
description: "Step-by-step guide to Nano Banana 3 in Gemini: isolate objects, split layers, create transparent PNGs, and control colors and fonts."
pubDate: 2026-12-17T14:00:00
heroImage: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. You can isolate any object, split a flat image into layers, generate transparent backgrounds, and recolor elements with exact hex codes while the rest of the scene stays intact.

This guide shows how to use these controls in the Gemini app. All steps work for users 18 and older. Limits vary by subscription.

## What Nano Banana 3 Changes

Earlier image models often rewrote the whole picture when you asked for one change. Nano Banana 3 understands individual objects and their boundaries. A tap, a doodle, or a short description selects one element. The model keeps lighting, composition, and surrounding details stable across edits.

Key capabilities from Google’s announcement:

- Isolate objects with a tap, doodle, or prompt.
- Split images into background, object, and text layers (the model fills hidden areas).
- Generate transparent backgrounds for stickers and icons.
- Recolor with specific hex codes or restyle text with named fonts.
- Keep characters and products consistent across multi-turn edits.
- Upscale native 1K and 2K outputs to 4K or 8K.

Every image carries an imperceptible SynthID watermark and C2PA Content Credentials so you can verify origin in Gemini, Search, or the SynthID Detector.

![Person working on creative design with a tablet](https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=80)

## How to Access Nano Banana 3 in Gemini

1. Open the Gemini app or go to gemini.google.com/images.
2. Start a new image creation or open an existing photo.
3. The redesigned gallery and editor appear. Choose a template or style if you want a starting point, or upload your own image.
4. Free users can generate up to four images at once. Google AI Pro and Ultra subscribers can generate up to ten.

The model is also available in Google Search, Gemini Notebook, Google Flow, Google AI Studio, and the Gemini API. Paid subscribers get it in Google Pics, Docs, Slides, and Drive.

## Step-by-Step: Isolate and Edit One Object

1. Generate or upload an image in the Gemini image editor.
2. Tap or click the object you want to change. You can also describe it (“the red mug on the table”).
3. Type a short edit instruction: “Change the mug color to #FF5733” or “Replace the hat with a blue baseball cap.”
4. Review the result. The rest of the scene should stay the same.
5. Continue with follow-up prompts. Multi-turn consistency keeps earlier changes stable.

This works for products, clothing, text elements, and background details.

## Split Images into Layers

Prompt the model to separate a flat image into layers. Nano Banana 3 identifies the background, individual objects, and text, then fills in areas that were hidden behind other elements.

Practical uses:

- Move one product without regenerating the whole scene.
- Export clean cutouts for design tools.
- Adjust only the text layer while preserving the photo.

In Google Flow or via the API you can request SVG output with live editable text. Shadows and reflections update with the scene.

![Laptop and design tools on a desk](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Create Transparent Backgrounds

Ask for a transparent background when you generate or edit. The output is a PNG with clean edges. This is useful for stickers, icons, logos, and assets you drop into other designs.

You can also extract a subject from an existing photo and receive it on a transparent background.

## Color, Font, and Style Controls

- Recolor any object by giving a hex code.
- Restyle text by naming a font.
- Save a custom style from reference images or preferred colors and fonts, then mention it with @stylename in later prompts.

These controls help brand work stay consistent without starting over.

## Tips for Better Results

- Be specific about what should stay the same (“keep the lighting and background unchanged”).
- Use multi-turn edits for complex changes instead of one long prompt.
- Check SynthID or C2PA metadata if you need to confirm an image was made with Nano Banana 3.
- For high-volume or production work, use the Gemini API or Google Flow. Pricing for image output stays the same as the previous Nano Banana model.
- Pro and Ultra plans unlock higher batch generation and additional tools in Flow and Pics.

## Watch the Official Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 gives practical control that earlier generative image models lacked. Isolate one object, split layers, export transparent assets, and keep characters consistent across edits. Start in the Gemini app today and refine one element at a time.

If you also use Gemini for research or study, see our guide on [adding free textbooks to Gemini Notebook](/blog/add-free-textbooks-gemini-notebook/).

## Sources

- Google: [Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- Google: [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- Google DeepMind: [Nano Banana 3 model page](https://deepmind.google/models/nano-banana/nano-banana-3/)
