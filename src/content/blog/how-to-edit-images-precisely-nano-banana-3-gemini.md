---
title: "How to Edit Images Precisely with Nano Banana 3 in Gemini"
description: "Step-by-step guide to Nano Banana 3 object-level editing in Gemini. Isolate, recolor, layer, and refine images with precise control."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. Instead of regenerating an entire picture when one detail is wrong, you can now isolate a single object, recolor it, move it, or split the scene into layers while the rest stays intact.

This guide shows exactly how to use those controls in the Gemini app. You will learn the core workflow, practical prompts, and tips that keep results consistent.

## What Nano Banana 3 Changes

Nano Banana 3 understands individual objects, subjects, and text inside an image. You can target one element with a tap, doodle, or short prompt and leave everything else untouched. The model also supports transparent backgrounds, hex-code color control, font restyling, and multi-turn edits that stay coherent.

It rolls out in the Gemini app, Google Search, Gemini Notebook, and for subscribers in Google Pics, Docs, Slides, and Drive. Features vary by plan and region. Image generation and editing require users to be 18 or older.

## Open the Image Editor in Gemini

Start at gemini.google.com or open the Gemini mobile app and sign in with your Google account.

1. Click the sidebar menu on the left.
2. Select Images.
3. Choose a template or type your own prompt to generate a new image, or upload an existing photo.
4. Once the image appears, click it to open the editor.

The left rail shows tools: Describe, Restyle, Select, Resize, and Erase. Undo and redo sit at the top right.

![Gemini image editor interface with editing tools visible](https://images.unsplash.com/photo-1558655146-364adaf1fcc9?auto=format&fit=crop&w=800&q=80)

## Isolate and Edit a Single Object

The Select tool is the fastest way to change one element.

1. Open the image in the editor.
2. Click Select (dotted circle icon).
3. Gemini scans the image and marks detectable objects with dots or a list on the left.
4. Click the object you want, or click-and-hold on the image to target an area.
5. Type the change you want, or use the color picker for a quick recolor.

Example prompt after selecting a sofa: “Change the sofa to olive green using the hex color #808000. Preserve the original lighting, shadows, background, and surrounding objects.”

The rest of the scene stays the same. You can repeat the process on other objects without starting over.

## Split an Image into Layers

Nano Banana 3 can turn a flat image into separate layers for the background, individual objects, and text. It fills in the area behind each piece so you can export or rearrange them independently.

In the editor, use a prompt such as: “Split this image into layers: background, the main subject, and any text. Export the subject on a transparent background.”

You can then move, remove, or recolor one layer while the others remain fixed. This is useful for product mockups, social assets, and presentations.

## Control Color, Text, and Transparency

Recolor objects with exact hex codes. Restyle text by naming a font. Make backgrounds transparent for stickers and icons.

Try these prompts:

- “Recolor the jacket to #C0392B and keep the fabric texture and lighting the same.”
- “Change the sign text to ‘Fresh Bread Daily’ in a clean sans-serif font. Keep the layout and surrounding scene identical.”
- “Remove the background and place the product on a transparent PNG.”

Transparent exports work well for overlays in Docs, Slides, or design tools. Paid plans unlock higher resolutions (up to 8K on select surfaces).

## Multi-Turn Refinement

Nano Banana 3 handles successive edits better than earlier models. Make one change, review the result, then ask for the next adjustment. The model keeps prior elements consistent.

Example sequence:

1. Generate a product photo of a ceramic mug on a wooden table.
2. Select the mug and change its color to matte black.
3. Ask to move the mug slightly left and add a soft shadow that matches the new position.
4. Request a transparent background version for later use.

Each step builds on the last. State clearly what should stay the same to avoid unwanted changes.

## Practical Tips for Better Results

- Be specific about what must not change: lighting, pose, background, surrounding objects.
- Use hex codes for brand colors instead of vague descriptions like “dark blue.”
- Start with a clean source image. Cluttered scenes make object isolation harder.
- Work in short turns. One major change per prompt produces cleaner results.
- Check SynthID watermarks. All Nano Banana 3 images include Google’s invisible watermark for AI detection.

If an object is not listed after Select, click it directly on the image and describe the change. The model still targets the area you indicate.

## Where Else You Can Use It

Beyond the Gemini app, Nano Banana 3 appears in Google Flow for additional creative tools, the Gemini API for developers, and partner platforms such as Adobe Firefly and Figma. Enterprise users access it through Gemini for business on Google Cloud at the same price as the previous version.

For everyday tasks, the free Gemini app covers generation and basic object-level edits. Higher resolutions, advanced layering, and SVG output require a Google AI Pro or Ultra plan.

## Conclusion

Nano Banana 3 turns image generation into an editing workflow. You select one object, adjust it, and keep the rest of the scene intact. Combined with layer splitting, exact color control, and transparent backgrounds, it reduces the need to regenerate from scratch.

Open the Gemini app, generate or upload an image, and try the Select tool on a single element. Small, precise edits compound quickly into polished results.

For more Gemini techniques, see our [70 Google AI tips and prompts guide](/blog/70-google-ai-tips-prompts-2026-practical-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google DeepMind: Nano Banana 3 model page, December 2026
- Google Blog: Nano Banana 3 brings precise creative control, December 8, 2026
- Google Cloud Blog: Announcing Nano Banana 3, December 8, 2026
