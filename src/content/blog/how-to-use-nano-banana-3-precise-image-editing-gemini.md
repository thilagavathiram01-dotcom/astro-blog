---
title: "How to Use Nano Banana 3 for Precise Image Editing"
description: "Step-by-step guide to Nano Banana 3 in Gemini: isolate objects, recolor with hex codes, create transparent PNGs, and split layers for better control."
pubDate: 2026-12-19T14:00:00
heroImage: "https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the new image model inside Gemini that lets you edit one part of a picture while the rest stays the same. You can isolate objects with a tap or prompt, recolor them with exact hex codes, generate transparent backgrounds, and split images into layers.

This guide shows how to access it and use the main editing tools. It works in the Gemini app, on the web at gemini.google.com/images, and through the Gemini API.

![Creative workspace with tablet and design tools](https://images.unsplash.com/photo-1573408301185-9146fe634ad0?auto=format&fit=crop&w=800&q=80)

## Access Nano Banana 3

Open the Gemini app or go to gemini.google.com. Sign in with a personal Google account (users must be 18 or older). Tap the Images option in the sidebar or menu. You will see the redesigned image experience with templates, styles, and the ability to generate up to four images at once (up to 10 for Google AI Pro and Ultra subscribers).

All Gemini users can access Nano Banana 3, though daily limits depend on your plan. Pro and Ultra subscribers get higher limits and access in Google Pics, Docs, Slides, and Drive.

If you do not see it yet, the rollout is gradual. Check again later or try on the web.

## Generate an Image and Open the Editor

Type a prompt or pick a template from the gallery. Nano Banana 3 supports native 1K and 2K outputs, with upscaling to 4K and 8K. It handles text better and keeps characters more consistent across turns.

Once the image appears, click Edit. The new editor opens. Detected objects show selectable points or outlines. You get tools for Describe, Restyle, Select, Resize, and Erase, plus Undo and Redo.

You can also upload your own photo to edit it.

## Isolate and Edit a Single Object

Nano Banana 3 understands individual objects in the scene. Tap an object, doodle on it, or describe it in the prompt box (for example, “the blue mug on the left”).

Then type the change you want. Examples:

- Recolor the mug to #1A73E8
- Change the text on the poster to “Summer Sale” in a bold sans-serif font
- Make the product larger while keeping the background and lighting the same

The rest of the image stays untouched. This is useful for product shots, posters, or social graphics where you only need to tweak one element.

Refine over multiple turns. The model keeps the composition consistent better than earlier versions.

## Create Transparent PNG Backgrounds

You can generate images with real transparent backgrounds for stickers, icons, or assets.

In the prompt, ask for a transparent background and describe only the subject. Example prompt:

“Create a photorealistic wireless mouse on a fully transparent background. Soft studio lighting, no table or other objects. Output as PNG with alpha channel.”

Or select an existing object and ask Gemini to extract it onto a transparent background.

Download the full-size image. It comes as a PNG. Test it by placing the file over different colored backgrounds to confirm the transparency is real (the preview in Gemini may show a solid color).

This removes the need for a separate background-removal tool in many cases.

## Split Images into Layers

Nano Banana 3 can separate a flat image into layers for the background, individual objects, and text. It fills in the areas that were hidden behind each piece.

Use this in Google Flow or by prompting in Gemini. Move or remove one layer without affecting the others. Export pieces on transparent backgrounds for further work in design tools.

This is helpful for campaign assets, fashion shots, or any scene where you want to rearrange elements.

![Colorful abstract design elements and shapes](https://images.unsplash.com/photo-1453928582365-b6ad33cbcf64?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Be specific with object references: “the red jacket on the person on the left” works better than “the jacket.”
- For color changes, include the exact hex code.
- When requesting transparency, avoid words like “white background” or “checkerboard” in the prompt.
- Generate at 2K or higher if the image contains small text.
- Use reference images (up to 14 in the API) to keep a character or product consistent.
- Check SynthID watermarks and C2PA credentials. Every Nano Banana 3 image includes them so you can verify origin in Gemini, Search, or the SynthID Detector.

If an edit drifts outside the target area, try selecting the object first or using a mask where available in the API.

## Where Else You Can Use It

Nano Banana 3 is available in:

- Gemini app and Google Search
- Gemini Notebook
- Google Flow (extra tools for Pro/Ultra)
- Google AI Studio and the Gemini API
- Partner tools including Adobe Firefly, Figma Weave, Comfy, and Unreal Engine

Developers can call it via the Gemini API with model support for transparent backgrounds and masks. Pricing stays the same as the previous Nano Banana version for business use.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns image generation into a more precise editing workflow. You no longer need to regenerate the whole image to fix one detail. Isolate objects, adjust colors and text exactly, export transparent assets, and work with layers.

Start in the Gemini Images section, generate or upload a picture, open the editor, and try isolating one object. For more on Google’s recent models, see our guide to [using Gemini Helium for faster coding](/blog/how-to-use-gemini-helium-for-faster-coding-and-tasks/).

## Sources

- Introducing Nano Banana 3, Google Blog, December 8, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Nano Banana 3 in the Gemini app, Google Blog: https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/
- Nano Banana 3 — Google DeepMind: https://deepmind.google/models/nano-banana/nano-banana-3/
- Google Cloud announcement: https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
