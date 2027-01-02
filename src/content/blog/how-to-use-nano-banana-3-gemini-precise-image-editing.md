---
title: "How to Use Nano Banana 3 in Gemini for Precise Edits"
description: "Step-by-step how-to for Nano Banana 3 in Gemini. Select objects, recolor with HEX codes, erase elements, and export transparent PNGs using keep-clause prompts."
pubDate: 2027-01-02T09:00:00
heroImage: "https://images.unsplash.com/photo-1791197738079-d25b54cd42dc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai-tools", "ai"]
noindex: false
---

Nano Banana 3 arrived in the Gemini app on 8 December 2026 with a new image editor that isolates individual objects. You select a single element, describe the change, and the rest of the scene stays intact. This guide walks through the exact workflow in gemini.google.com so you can recolor, erase, and export transparent assets without regenerating the whole image.

The same model powers Google Flow and the Gemini API, but the steps below focus on the free Gemini web and mobile experience available to users 18 and older. Limits vary by subscription tier.

![Laptop displaying photo editing software on a wooden desk](https://images.unsplash.com/photo-1793996217085-997d8a4fb5c2?auto=format&fit=crop&w=800&q=80)

## Open the Images Experience

Go to [gemini.google.com](https://gemini.google.com) and sign in. Open the left sidebar and click **Images**. You may see a banner for Nano Banana 3; the gallery of templates and styles appears underneath.

If you prefer the mobile Gemini app, the Images section sits in the same sidebar once you are signed in. Templates give a starting prompt you can edit. For full control, type your own prompt in the box at the bottom.

You can generate up to four images at once on the free tier (up to ten for Google AI Pro and Ultra). Compare the results, then pick one to open in the editor.

## Generate a Base Image

Type a clear prompt. Example: “A product photo of a ceramic coffee mug on a light wood table, soft window light from the left, no text.” Submit it. Gemini returns the image with an **Edit** button.

Click **Edit**. The new editor opens with a left toolbar: Describe, Restyle, Select, Resize, and Erase. Undo and Redo sit at the top right.

Every image carries an invisible SynthID watermark and C2PA Content Credentials so you can verify origin later in Search or the Gemini app.

## Select and Edit a Single Object

Click the **Select** tool (dashed outline icon). Gemini analyzes the image and marks each object with a dot. Click a dot or the object itself. A side panel lists the detected elements.

With the mug selected, type a targeted instruction in the Describe box or the dedicated edit field: “Change only the mug to matte black. Keep the table, lighting, shadows, and framing identical.”

The keep clause is essential. Nano Banana 3 redraws anything you leave unspecified. Naming what must stay locks the rest of the scene. Apply the edit and review. Only the mug changes.

You can also drop a new dot on an unmarked area and describe what to add there. The model fills the spot while matching surrounding light.

![Person using a graphics tablet and laptop with color swatches](https://images.unsplash.com/photo-1572044162444-ad60f128bdea?auto=format&fit=crop&w=800&q=80)

## Recolor with Exact HEX Codes

Select the object, then choose the recolor option if it appears, or simply describe the color. Enter a hex value such as #1A1A1A for deep charcoal. The prompt pattern is: “Recolor only the mug to #1A1A1A. Keep texture, highlights, and all other elements unchanged.”

The model respects brand colors when you supply the exact code. This works for logos, packaging, clothing, or any solid surface. For complex materials (wood grain, fabric), describe the finish as well: “matte,” “glossy,” or “brushed metal.”

## Erase Objects and Create Transparent PNGs

Select the element you want to remove, or use the **Erase** tool. Prompt: “Remove only the coffee cup and fill the area with matching table surface. Keep lighting and perspective identical.”

For transparent backgrounds, prompt directly: “Extract the mug on a transparent background. Keep edges clean.” Or use the dedicated transparency option if visible in the editor. Download the result as PNG. The free tier supports 1K; higher resolutions and 4K/8K upscaling appear for Pro and Ultra subscribers.

Transparent PNGs work immediately as stickers or overlays in slides and design tools.

## Restyle, Resize, and Multi-Turn Edits

**Restyle** applies a style pack to the whole image. **Resize** adapts the aspect ratio while trying to preserve composition. Both tools sit in the same left toolbar.

Multi-turn editing works best when you stay in the same chat. After the first edit, send a follow-up: “Now change only the table surface to white marble. Keep the black mug and lighting the same.” The model maintains subject consistency across turns better than earlier Nano Banana versions.

If results drift, start a fresh generation from the original prompt and apply one change at a time.

## Prompt Patterns That Work

Use this structure every time:

1. Name the single change.
2. Add “only” and the target.
3. List what must stay identical (lighting, framing, surrounding objects, faces).
4. Specify material or hex if relevant.

Example: “Edit only the pendant lamp on the left. Change its shade to warm terracotta #C86D49. Keep the sofa, rug, windows, and camera angle unchanged. Match existing shadows.”

Avoid stacking multiple changes in one prompt. Chain them across turns instead. For text inside images, put the exact words in quotation marks and name the font if you have a preference.

Developers who want the same model inside Android apps can follow the [Firebase AI Logic integration guide](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Tips and Limits

Free accounts have daily generation caps. Pro and Ultra raise the limit and unlock higher resolution outputs. All users 18+ can access the editor.

If an object is not detected, drop a manual dot or describe it by position: “the lamp on the left side of the table.”

Check faces and fine text after every edit. Subject consistency is improved but not perfect on long multi-turn sessions. Download the final PNG or JPEG and verify the watermark if you need to prove origin.

Custom styles live in Library. Upload reference images or save colors and fonts, then @mention the style in any prompt to reuse the look.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns the Gemini app into a practical object-level editor. Open Images, generate or upload, select the target, and write a keep-clause prompt. Recolor with hex codes, erase cleanly, and export transparent PNGs without rebuilding the whole scene.

Start with one simple product or photo today. Apply a single change, then chain the next. The same workflow scales from quick social assets to consistent brand visuals.

## Sources

- Google Blog: Nano Banana 3 brings precise creative control to your images — https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Google Blog: Introducing Nano Banana 3 and a fresh new image experience in Gemini — https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/
- Google Cloud: The ultimate Nano Banana prompting guide — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
- Gemini Images — https://gemini.google.com/images
