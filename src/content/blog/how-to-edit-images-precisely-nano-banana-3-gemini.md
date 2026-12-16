---
title: "How to Edit Images Precisely with Nano Banana 3 in Gemini"
description: "Step-by-step guide to Google's Nano Banana 3 in Gemini: object-level edits, transparent PNGs, layers, and consistent characters for free."
pubDate: 2026-12-16T16:30:00
heroImage: "https://images.unsplash.com/photo-1753715613388-7e03410b1dce?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. You can select one object in a photo or generated image and change only that part. The rest of the scene stays intact. Transparent backgrounds, better character consistency, and multi-turn edits are also new.

This guide shows how to access it in the Gemini app, generate images, edit specific objects, create transparent PNGs, and keep characters consistent across turns. The model powers the Images experience in Gemini for users 18 and older. Free accounts can generate up to four images at once. Google AI Pro and Ultra subscribers get higher limits.

![Person drawing on a digital tablet at a desk](https://images.unsplash.com/photo-1748609379330-db65f1354c6e?auto=format&fit=crop&w=800&q=80)

## Open the Images experience in Gemini

Sign in to gemini.google.com or open the Gemini app on Android or iOS with a personal Google account. You must be 18 or older to use Nano Banana 3 and the new editing tools.

On the web, click the menu icon in the top left and select Images. On mobile, open the side menu and choose Images. A gallery of templates and styles appears. You can also start from any chat by describing an image or uploading a photo.

Google redesigned the image gallery alongside the model launch. Templates cover design, restyle, visualize, and more. Pick one to start, or type your own prompt in the box at the bottom.

## Generate your first image

Describe the subject, setting, style, and any text you want. Example: “A yellow ceramic mug on a wooden café table, soft morning light, photorealistic, with the words Open Late in bold white letters.”

Free accounts can ask for up to four variations in one prompt. Pro and Ultra accounts can generate up to ten. Review the results in the gallery. Hover or tap an image and choose Download to save the full-size version.

All outputs include an imperceptible SynthID watermark and C2PA Content Credentials so you can verify how the image was made.

![Tablet showing photo editing tools next to camera lenses](https://images.unsplash.com/photo-1742837610745-6aff0cdac3cd?auto=format&fit=crop&w=800&q=80)

## Edit one object without changing the rest

Open any generated or uploaded image and select Edit. The new editor includes tools such as Select, Describe, Restyle, Resize, and Erase.

Use Select to click or hold on an object, person, or region. Gemini identifies the boundaries. Then type a short instruction: “Change the mug color to matte black” or “Make the person’s jacket red.” Only the selected element updates. Lighting and surrounding details stay the same.

You can also sketch or annotate an area for more control. Multi-turn edits hold up better than earlier versions. Ask for small changes one at a time instead of long lists.

For developers, the Gemini API supports masks, segmentation maps, and exact hex colors or fonts.

## Create transparent backgrounds and stickers

Add “on a transparent background” to your prompt. Nano Banana 3 outputs a PNG with a clean alpha channel. This works for logos, icons, stickers, and design assets you can drop into slides or documents.

In Google Pics (available to Pro and Ultra subscribers), you also get layer decomposition. The model splits a flat image into background, object, and text layers with automatic fill-in for hidden areas.

## Keep characters and products consistent

Nano Banana 3 improves subject consistency across scenes. Upload reference images of a character or product. In later turns, ask to place the same character in a new setting or change clothing while keeping facial features and proportions stable.

You can also build reusable custom styles. Save a combination of reference images, color codes, and fonts, then apply the style to new generations.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

- Start with a clear, specific prompt that names the subject, action, setting, and style.
- Edit one element at a time. Small steps produce cleaner edges.
- Use reference images when you need the same character or product in multiple scenes.
- Check edges after an object edit. Zoom in and request a cleanup if needed.
- For business use, the model is available via the Gemini for business API at the same price as the previous version.

Availability rolls out globally. Features and daily limits vary by account type and region. Google AI Pro, Ultra, and AI Pro for Education subscribers also get access inside Google Pics, Docs, Slides, and Drive.

## Conclusion

Nano Banana 3 turns Gemini into a more precise creative tool. You can generate images, then refine individual objects, text, and colors without starting over. Transparent outputs and better consistency make it practical for design work, stickers, and product visuals.

Open the Images section in Gemini today and try selecting one object to change. For related agent features that can hand off research while you create, see our guide to the [new Gemini Agent and Live upgrade](/blog/how-to-use-new-gemini-agent-live-upgrade/).

**Sources**

- Google blog: [Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- Google blog: [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- Official YouTube: Introducing Nano Banana 3 and a fresh new image experience in Gemini
