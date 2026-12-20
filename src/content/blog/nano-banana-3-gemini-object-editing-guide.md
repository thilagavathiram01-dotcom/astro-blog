---
title: "How to Edit Objects with Nano Banana 3 in Gemini"
description: "Step-by-step guide to Nano Banana 3 in the Gemini app: select and edit single objects, create transparent PNGs, and use custom styles."
pubDate: 2026-12-21T10:00:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Nano Banana 3 lets you change one object in an image while the rest of the scene stays intact. Google released the model on 8 December 2026 and rolled it into the Gemini app with a redesigned image gallery and editor. You can isolate items by tapping or describing them, request transparent backgrounds for stickers, and keep characters or styles consistent across multiple turns.

This guide shows how to access the features on the web or mobile, generate images, perform precise object edits, and export transparent PNGs. Developers who want the same model inside Android apps can follow the separate [Firebase AI Logic integration guide](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Access Nano Banana 3 in Gemini

All signed-in users aged 18 and older can try Nano Banana 3. Limits differ by plan. Free accounts typically generate up to four images per prompt at 1K resolution. Google AI Pro and Ultra subscribers can request more images and higher-resolution downloads.

Open the Gemini app or go to gemini.google.com. Look for the Images entry in the sidebar or menu. You may also see a banner inviting you to try the new image experience. Update the mobile app if the Images section does not appear (recent Android and iOS builds include it).

![Person working at a computer while editing photos](https://images.unsplash.com/photo-1531493657527-6d1af0c4c593?auto=format&fit=crop&w=800&q=80)

## Generate images and try templates

Once inside the image experience you can start from a blank prompt or pick a template from the gallery. Templates cover common layouts such as social posts, product shots, or invitations. You can also upload your own photo and ask Gemini to restyle it.

Example starting prompt:

“A ceramic coffee mug on a light wooden table, soft window light, photorealistic, 1:1 aspect ratio.”

Ask for several versions in one message if your plan allows it. Hover over a result and choose Download to save the full-size file. Generated images include an imperceptible SynthID watermark and C2PA Content Credentials so you can verify their origin.

## Edit a single object without touching the rest

The main advance in Nano Banana 3 is object-level control. Click or tap any generated or uploaded image and open the editor. The left toolbar (or equivalent mobile controls) offers several tools:

- **Select** — Tap and hold, or click, on an object. Gemini identifies pixel boundaries and lists detected items. You can also name the object in text (“the mug”).
- **Describe** — Type a change that applies to the whole image or the selected region.
- **Restyle** — Apply a different overall visual style.
- **Resize** — Change aspect ratio (for example, from square to 9:16).
- **Erase** — Brush over areas you want removed.

With an object selected, give a short instruction: “Change the selected mug to matte black. Keep lighting, shadows, and the table exactly the same.” Only the chosen region updates. Undo and Redo are available at every step.

You can also reference colors with hex codes (“recolor the jacket to #1A237E”) or request specific fonts for text inside the image. Multi-turn edits stay more consistent than earlier Nano Banana versions, so you can refine the same image across several messages.

![Person reviewing and editing photos on a large monitor](https://images.unsplash.com/photo-1487537708572-3c850b5e856e?auto=format&fit=crop&w=800&q=80)

## Create transparent PNGs and stickers

Prompt for a transparent background when you need a sticker, icon, or cutout. Add the phrase “on a transparent background” or “extract the subject onto a transparent PNG.” The downloaded file is a PNG with an alpha channel, so the area outside the subject is empty when you place it on another design.

Example:

“Turn this product photo into a clean illustrated sticker of the coffee mug on a transparent background. Keep the handle and the ceramic texture.”

The same approach works on uploaded photos. Describe what to keep and what to remove, then download the result. Google Flow (available to Pro and Ultra subscribers) adds further tools such as layer extraction and SVG export, but the Gemini app already handles everyday transparent assets.

## Use custom styles and practical tips

You can save favorite colors, fonts, or reference images as a custom style. Mention the style with an @tag in later prompts so new images match the same look. Multiple reference images also help keep a character or product consistent across a set.

Tips that improve results:

- Be specific about what must stay unchanged (“preserve the background, lighting, and all other objects”).
- Start with a clear subject description, then refine with Select rather than regenerating the whole scene.
- Check edges after an object edit; zoom in before you accept the result.
- Download the full-size file rather than a preview when you need the highest quality.
- Availability and exact limits can vary by account, region, and subscription. Some advanced Flow tools remain web-only.

Outputs carry SynthID and Content Credentials. Review them before publishing or sharing.

## Watch the official introduction

Google Gemini published a short video that shows the redesigned image experience and the object-editing workflow.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 moves image work in Gemini from whole-scene regeneration to precise, targeted edits. Open the Images section, generate or upload a picture, select one object, and change only that part. Add a transparent-background request when you need a sticker or cutout. The same model powers higher-resolution and layer tools in Google Flow and the Gemini API for developers.

Try a simple object recolor or sticker extraction today. Check the official posts below for the latest plan limits and rollout notes.

## Sources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, 8 December 2026
- [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google, 8 December 2026
- [Gemini Nano Banana 3 model documentation](https://aistudio.google.com/docs/models/gemini-nano-banana-3) — Google AI Studio
- [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://www.youtube.com/watch?v=Yi4oCQBBYg4) — Google Gemini, YouTube
