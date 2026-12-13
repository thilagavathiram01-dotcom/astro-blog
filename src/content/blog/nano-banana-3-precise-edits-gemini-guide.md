---
title: "How to Use Nano Banana 3 for Precise Edits in Gemini"
description: "Step-by-step guide to Nano Banana 3 in Gemini. Isolate objects, edit layers, create transparent PNGs, and keep characters consistent."
pubDate: 2026-12-13T10:00:00
heroImage: "https://images.unsplash.com/photo-1531493657527-6d1af0c4c593?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "ai"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model so far. You can select any object in a scene and change only that part while the rest stays intact. The model also supports transparent backgrounds, better character consistency, and multi-turn edits that hold up.

This guide shows how to access and use the main features inside the Gemini app. The same capabilities are available in Google AI Studio, the Gemini API, Google Flow, and other products, with slight differences by surface.

## What changed in Nano Banana 3

Nano Banana 3 improves spatial understanding. It can identify individual objects, subjects, and details inside an image and treat them as separate pieces. That lets you edit one element at a time instead of regenerating the whole picture.

Key additions include:

- Isolate any object with a tap, doodle, or text description.
- Split a flat image into layers (background, objects, text) and fill in what was hidden.
- Recolor with exact hex codes or restyle text by naming a font.
- Export clean stickers, icons, and logos on transparent backgrounds.
- Request SVG outputs in the API or Google Flow for live editable text and scene-aware effects.
- Stronger multi-turn consistency and subject consistency across scenes.
- Native 1K and 2K outputs with upscaling options up to 4K and 8K.
- Brand and style control using multiple reference images.

Every image generated or edited with the model carries SynthID watermarking and C2PA Content Credentials so origin and edit history can be checked.

![Person working at a creative desk with camera, keyboard, and tablet](https://images.unsplash.com/photo-1746459001269-1dc33c7c5223?auto=format&fit=crop&w=800&q=80)

## Access Nano Banana 3 in Gemini

Open gemini.google.com or the Gemini app and sign in with a Google account. Nano Banana 3 is the default image model and is rolling out globally. Availability and exact limits vary by plan and region.

In the left sidebar, open **Images**. You can start from the new gallery of templates and styles or type a prompt directly. Free accounts can generate up to four images per prompt. Google AI Pro and Ultra subscribers can request up to ten.

You can also begin from Google Search or other surfaces where the model appears. For paid API work, use Google AI Studio or the Gemini API.

## Create an image from a prompt

Describe the subject, setting, style, and any required text. Be specific. Example:

“Create a birthday invitation for Maya’s 30th on Saturday 20 December at 7 pm. Navy background, gold balloons in the top corner, elegant serif font. Exact headline: You’re Invited.”

Ask for several versions in one prompt if you want to compare layouts. Hover or click a result and choose **Download full size** when you are ready.

For transparent output, add the phrase “on a transparent background” to the prompt. The result downloads as a PNG with an alpha channel, useful for stickers, icons, or logos.

## Edit one object without changing the rest

Click any generated or uploaded image to open the editor. The main tools are Select, Describe, Restyle, Resize, and Erase.

Use **Select**. Click and hold on an object or person. Gemini identifies the pixel boundaries. Then type a short instruction such as “make the jacket red,” “change the font to bold sans-serif,” or “remove this plant.” Only the selected region changes. Lighting and perspective on the rest of the scene stay consistent.

You can also describe the target in text if tapping is inconvenient. Multi-turn edits work better than earlier models; the composition holds while you refine step by step.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3 in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Layers, colors, fonts, and consistency

Prompt the model to split an image into layers. It separates background, objects, and text and reconstructs the areas that were hidden. Work on one layer without disturbing the others.

For brand work, supply exact hex codes for colors and name fonts. Supply multiple reference images to lock a style or character across a set of visuals. The model keeps characters and products recognizable from scene to scene more reliably than previous versions.

In the Gemini API and Google Flow you can request SVG output. Text becomes live and editable; shadows and labels adapt to curved surfaces or reflective backgrounds.

## Practical tips for better results

Make one clear change at a time. Short instructions produce cleaner edges than long lists.

Start with a strong reference photo or a well-specified prompt. The model follows evolving requests more closely, but the initial composition still matters.

Check faces, hands, small text, and edges after each edit. Zoom in before you accept the result.

Use the gallery templates when you want a fast starting point, then refine with object selection.

For developers building with the model, see the official Gemini API documentation and the related guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

![Hands holding a smartphone in front of a laptop](https://images.unsplash.com/photo-1733382077772-d7d0d86079e1?auto=format&fit=crop&w=800&q=80)

## Where else you can use it

- **Gemini app, Search, and Notebook**: Available to everyone. Higher limits and extra surfaces (Google Pics, Docs, Slides, Drive) for Pro, Ultra, and education subscribers.
- **Google Flow**: Additional creative tools for Pro and Ultra users.
- **Google AI Studio and Gemini API**: For builders. Paid tier.
- **Partner tools**: Rolling out in Adobe Firefly, Figma Weave, Comfy, Unreal Engine, and others.

Limits, resolution, and exact features differ by product and plan. Check the product surface you are using for current details.

## Conclusion

Nano Banana 3 moves image generation closer to precise editing. You can isolate an object, change its color or text, remove the background, or split the scene into layers while the rest of the image stays stable. Multi-turn consistency and character control make iterative work practical.

Open the Images section in Gemini, generate or upload a picture, and try the Select tool on a single element. Small, specific prompts produce the cleanest results.

**Sources**

- Google Blog: Introducing Nano Banana 3 (December 8, 2026)
- Google Blog: Nano Banana 3 brings new image tools to Gemini
- Official Gemini app and Google AI Studio product pages
- YouTube tutorial by Kevin Stratvert: How to Use Nano Banana 3
