---
title: "How to Create and Edit Images with Nano Banana 3 in Gemini"
description: "Step-by-step guide to generate, select objects, recolor, and export transparent images with Nano Banana 3 in the Gemini app."
pubDate: 2026-12-20T18:30:00
heroImage: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026 as its most precise image model yet. It powers a redesigned image experience in the Gemini app, letting you generate multiple options at once, tap individual objects to edit only those, recolor with exact hex codes, and export transparent backgrounds.

This guide walks through everyday use in the Gemini app on web or mobile. All Gemini users 18 and older have access, with higher limits on Google AI Pro and Ultra plans. Free accounts can generate up to four images per prompt; paid plans support up to ten.

Developers building Android apps can follow our [Firebase AI Logic integration guide](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/) for the same model.

## Open the image tools in Gemini

Sign in at gemini.google.com or open the Gemini app with a personal Google account. Look for the Images entry in the left sidebar (or the plus menu on mobile). You may also see a banner highlighting Nano Banana 3.

The new gallery includes templates and style presets. Select one to start, or type your own prompt in the box. The model is the default for image work, so you do not need to switch models manually.

![Person working on a laptop with creative tools nearby](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Generate images from a prompt

Write a clear description that covers subject, setting, style, and lighting. For multiple results, ask for four (or ten on paid plans) separate images with different compositions.

Example prompt: “A ceramic coffee mug on a wooden table, soft natural light, three-quarter view, clean product photography style.”

Submit and wait. Results appear in a grid so you can compare angles and layouts quickly. Select the one closest to your goal, then move to editing.

You can also upload reference images so the model keeps a consistent style or character across generations. Google notes stronger character consistency and better multi-turn edits than earlier Nano Banana versions.

## Edit individual objects

Open any generated image and choose Edit. Nano Banana 3 identifies objects and marks them so you can tap one. Describe the change only for that object. The rest of the scene stays intact.

Try these common edits:

1. Select a product and say “recolor this to matte black.”
2. Tap text and request a different font or wording.
3. Choose an object and ask to remove it or move it slightly.
4. Switch the background to transparent for stickers or design assets.

The model also supports splitting a flat image into layers (background, objects, text). This fills in hidden areas so each layer can be adjusted independently.

![Close-up of hands using a tablet for design work](https://images.unsplash.com/photo-1516321497487-e288fb19713f?auto=format&fit=crop&w=800&q=80)

## Control color, text, and transparency

Specify exact colors with hex codes when recoloring. Name a font style when changing text. The model follows these instructions more reliably than previous versions.

For transparent output, ask for a transparent background or use the dedicated option in the editor. Download the result as PNG. This works well for logos, icons, and overlays.

Resolution starts at native 1K or 2K. Upscaling to 4K or 8K is available, with higher tiers limited to Ultra subscribers in some surfaces.

All outputs include an imperceptible SynthID watermark and C2PA Content Credentials so you can verify how the image was made.

## Tips for better results

- Write full sentences that order subject, action, location, composition, and style.
- Put any text you want rendered inside quotation marks.
- Use reference images when brand consistency matters.
- Edit one object at a time instead of regenerating the whole scene.
- Check the activity or gallery after multi-turn edits to keep track of versions.

Limits vary by plan and region. Some advanced features appear first on web. Google’s product posts list availability across Gemini, Search, Flow, Pics, and Notebook.

## Watch a practical walkthrough

Kevin Stratvert demonstrates generating a poster, selecting objects to recolor, editing text, removing elements, and exporting a transparent image—all inside Gemini with Nano Banana 3.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns image creation and editing into a precise, object-level workflow inside the Gemini app. Generate options quickly, tap what you want to change, keep the rest of the scene stable, and export clean assets with transparent backgrounds.

Open Gemini, select Images, and try a product photo or social graphic today. Refine one object at a time until the result matches your goal. Check the official Google posts below for the latest plan limits and rollout notes.

## Sources

- [Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, 8 December 2026
- [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google, 8 December 2026
- [How to Use Nano Banana 3](https://www.youtube.com/watch?v=RUnmuAvYsqM) — Kevin Stratvert, YouTube
- [Nano Banana 3 model page](https://deepmind.google/models/nano-banana/nano-banana-3/) — Google DeepMind
