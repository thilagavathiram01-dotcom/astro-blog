---
title: "How to Use Nano Banana 3 for Precise Image Edits"
description: "Step-by-step guide to Nano Banana 3 for object-level editing, layers, and transparent backgrounds in Gemini."
pubDate: 2026-12-30T18:00:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company's most precise image model yet. You can isolate any object, edit it alone, split images into layers, and export with transparent backgrounds. The rest of the scene stays intact.<grok type="render_inline_citation" citation_id="1017" />

This guide shows how to access it and put the new controls to work in the Gemini app and beyond.

![Artist creating digital art on a desk](https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=800&q=80)

## What Nano Banana 3 Changes

Earlier image models often rewrote the whole picture when you asked for one change. Nano Banana 3 understands individual objects, subjects, and details. It can separate them so you edit one piece at a time.<grok type="render_inline_citation" citation_id="1016" />

Key additions include:

- Isolate objects with a tap, doodle, or text prompt while the rest of the scene remains untouched.
- Split a flat image into layers for background, objects, and text. The model fills in hidden areas.
- Recolor with exact hex codes or restyle text by naming a font.
- Generate or extract on transparent backgrounds for stickers and icons.
- Request SVG outputs in the API or Google Flow for live editable text and scene-aware effects.

Improvements cover multi-turn consistency, subject consistency across scenes, crisper text, native 1K and 2K output with upscaling to 4K and 8K, and better real-world knowledge grounded in Gemini.<grok type="render_inline_citation" citation_id="1017" />

Every image carries an imperceptible SynthID watermark and C2PA Content Credentials so you can verify origin.<grok type="render_inline_citation" citation_id="1016" />

## Access Nano Banana 3

Nano Banana 3 is rolling out globally. All Gemini users 18 and older can try it, with limits that vary by plan.<grok type="render_inline_citation" citation_id="1018" />

1. Open the Gemini app or go to gemini.google.com/images.
2. Start a new image creation or upload an existing photo.
3. The redesigned gallery and editor appear. Choose a template or style if you want a starting point.
4. Type a precise prompt. For example: "Change only the jacket color to #FF5733 and keep everything else the same."
5. For object isolation, tap or describe the target. The model segments it and applies the edit.

Google AI Pro, Ultra, and AI Pro for Education subscribers also get it in Google Pics, Docs, Slides, and Drive. Creatives can use it in Google Flow with extra tools. Developers access it via the Gemini API in Google AI Studio (paid tier or Pro/Ultra) and Google Antigravity.<grok type="render_inline_citation" citation_id="1017" />

For business use on Google Cloud, the price matches Nano Banana 2.1 at about $0.034 per 1K image.<grok type="render_inline_citation" citation_id="988" />

![Artist workspace with brushes and laptop](https://images.unsplash.com/photo-1788465172415-aec922552360?auto=format&fit=crop&w=800&q=80)

## Practical Editing Workflows

Start simple in the Gemini app. Upload a product photo and prompt: "Isolate the product, change the background to pure white, and output with transparent background." Download the PNG.

For layers, ask: "Split this image into separate layers for the background, the main subject, and any text. Fill in the hidden parts." Export the layers and edit them independently in your design tool.

Multi-turn consistency helps when refining. Generate a scene, then follow up with "Move the chair two feet left and adjust the lighting to match" without regenerating the whole image.

Character consistency lets you keep a person or product recognizable across multiple shots. Supply reference images or continue in the same conversation.

If you work with video or code, related Gemini models handle other tasks. See our guide on [high-volume coding with Gemini Helium](/blog/gemini-helium-high-volume-coding-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/U-h2B8L5haQ"
    title="Introducing Nano Banana 3: What’s new in image generation"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Be specific with isolation prompts. Name the object clearly or use a tap/doodle when the UI supports it. Vague requests still risk broader changes.

Test transparent backgrounds early if you need assets. They work well for stickers, logos, and overlays.

Use hex codes for brand colors. The model follows them more reliably than color names alone.

For multi-image consistency, provide reference shots in the same session. Subject recognition improves with context.

Check outputs with SynthID Detector or the built-in verification in Gemini and Search. The watermark is invisible but detectable.

Limits apply on free tiers. Pro and Ultra unlock higher generation counts (up to 10 images at once in some surfaces) and extra Flow tools.<grok type="render_inline_citation" citation_id="1018" />

## Conclusion

Nano Banana 3 shifts image work from full regenerations to targeted edits. Object isolation, layer splitting, transparent outputs, and stronger consistency address the main complaints from earlier models. Access it today in the Gemini app for free users or through the API and enterprise tools for production volume. Start with a single-object edit and expand from there.

## Sources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google Blog, December 8, 2026
- [Nano Banana 3 in the Gemini app](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google Blog, December 8, 2026
- [Announcing Nano Banana 3 on Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) — Google Cloud Blog, December 8, 2026
- [Nano Banana 3 in Google Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) — Google Blog, December 8, 2026
