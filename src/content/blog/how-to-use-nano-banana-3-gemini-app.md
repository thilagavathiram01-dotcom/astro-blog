---
title: "How to Use Nano Banana 3 in the Gemini App"
description: "Step-by-step guide to precise object editing, layers, and transparent backgrounds with Nano Banana 3 in Gemini. Practical tips included."
pubDate: 2026-12-09T21:30:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. The model focuses on precision: isolate one object, edit it, and leave the rest of the scene untouched. It also adds transparent backgrounds, layer splitting, exact color and font control, and stronger multi-turn consistency.

If you used Nano Banana 2.1, this update turns image generation into a more reliable editing workflow. For the previous version, see our guide on [how to use Nano Banana 2.1 in the Gemini app](/blog/how-to-use-nano-banana-2-1-gemini-app/).

## What Nano Banana 3 Adds

Nano Banana 3 improves spatial understanding so the model recognizes individual objects, subjects, and details inside an image.

Key capabilities from Google’s announcement:

- Isolate any object with a tap, doodle, or text prompt and edit only that region.
- Split a flat image into separate layers (background, objects, text). The model fills in hidden areas behind each piece.
- Recolor with exact hex codes or restyle text by naming a font.
- Generate images with transparent backgrounds for stickers, icons, and cutouts.
- Request layered SVG outputs (via API or Google Flow) with live editable text and scene-aware effects.
- Stronger multi-turn consistency, subject consistency for characters and products, improved text rendering, and upscaling options up to 4K and 8K.
- Custom styles: save reference images or brand colors/fonts and @mention them later.

Native outputs are 1K and 2K, with upscaling available. Pricing for the API remains the same as Nano Banana 2.1 ($0.034 per 1K image).

![Artist creating digital art on a desk with tablet and monitor](https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=800&q=80)

## Access Nano Banana 3 in the Gemini App

Open the Gemini app on Android or iOS, or visit gemini.google.com. Sign in with your Google account. You must be 18 or older.

Go to the image creation area (gemini.google.com/images or the Create images option). Nano Banana 3 is rolling out as the default image model. A redesigned gallery offers templates and styles. You can generate up to four images at once (up to 10 for Google AI Pro and Ultra subscribers) to compare options.

Google AI Pro, Ultra, and AI Pro for Education subscribers also get access inside Google Pics, Docs, Slides, and Drive. Creatives can use it in Google Flow with extra tools.

Free users have access within normal limits. Exact daily caps are not published.

## Generate an Image with the New Gallery and Styles

Start from a template or build a custom style.

1. Open the image workspace in Gemini.
2. Browse the Inspiration Gallery and pick a template or style, or upload reference images to create a custom style.
3. Type a prompt that includes subject, setting, lighting, and any required text. Example: “Product photo of a matte black wireless speaker on a light oak desk. Soft side lighting. Clean white space on the left for a headline.”
4. Generate. Review the set of variations if multiple images appear.
5. Save a strong result as a custom style if you want to reuse the look. Later, @mention the style name in new prompts.

## Edit One Object While Keeping Everything Else Fixed

This is the main upgrade. Select an object and change only that part.

1. Upload an image or open a previously generated one in the editor.
2. Tap, doodle around, or describe the object you want to change. Example: “Change only the speaker grille to a bright yellow mesh. Keep the body, desk, lighting, and background exactly the same.”
3. Apply the edit.
4. Check edges and lighting match. If the change spilled outside the target, tighten the description and retry.
5. Chain further single changes on the new result.

You can also ask for a transparent background on a new generation or pull a subject out of an existing photo.

![Tablet showing photo editing tools next to a camera and color chart](https://images.unsplash.com/photo-1742837610745-6aff0cdac3cd?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

- Name one change at a time on edits. Explicitly list what must stay fixed.
- Put required text in quotation marks and state its location.
- For character or product consistency across images, supply reference shots and end the prompt with a keep instruction.
- Use custom styles for brand work instead of re-describing colors and fonts every time.
- Start at native 1K or 2K. Upscale only after the composition is correct.
- Every output carries a SynthID watermark and C2PA Content Credentials. Verify origin in Gemini or the SynthID Detector if needed.

## Watch a Short Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limits and Where Else to Use It

Complex overlapping objects, dense small text, or extreme lighting can still produce small errors. Review every image before public use. The model draws on Gemini’s real-world knowledge and web search for more accurate subjects, but it does not replace fact-checking.

Developers can call it through the Gemini API (paid tier) or Google AI Studio. The same prompt patterns apply, with added controls for resolution, aspect ratio, and layered SVG output. It is also rolling out to Google Flow, Adobe, Comfy, Figma Weave, and Unreal Engine.

Try a simple product cutout or a single-object recolor today. Note what stays fixed and where a follow-up is still needed. That loop produces cleaner results than one long prompt.

## Sources

- Google blog: Introducing Nano Banana 3, 8 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Gemini app announcement: Introducing Nano Banana 3 and a fresh new image experience in Gemini, 8 December 2026: https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/
- Google Cloud blog: Announcing Nano Banana 3, 8 December 2026: https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
- Official DeepMind video: Nano Banana 3: Built for creative work, 8 December 2026: https://www.youtube.com/watch?v=Np09kWcQXzU
