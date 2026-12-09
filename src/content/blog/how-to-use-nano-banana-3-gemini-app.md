---
title: "How to Use Nano Banana 3 in the Gemini App"
description: "Step-by-step guide to generate, edit, and style images with Nano Banana 3 in Gemini. Covers object isolation, transparent backgrounds, and custom styles."
pubDate: 2026-12-09T22:00:00
heroImage: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "ai"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. The model brings precise object-level editing, transparent backgrounds, layer decomposition, and stronger multi-turn consistency to the Gemini app, Google Search, and Gemini Notebook.

All signed-in users aged 18 and older can access it. Free accounts generate up to four images per prompt at 1K resolution. Google AI Pro and Ultra subscribers get up to ten images and higher output quality. For earlier image work in the same app, see our guide on [how to use Nano Banana 2.1 in the Gemini app](/blog/how-to-use-nano-banana-2-1-gemini-app/).

## What Nano Banana 3 Adds

Nano Banana 3 improves spatial understanding so the model isolates individual objects and keeps the rest of a scene fixed. Key capabilities include:

- Isolate any object with a tap, doodle, or text prompt while the surrounding scene stays untouched.
- Split a flat image into separate layers (background, objects, text) with the hidden areas filled in.
- Generate images on transparent backgrounds for stickers, icons, and design assets.
- Apply exact hex colours and named fonts to objects or text.
- Maintain stronger character and product consistency across follow-up edits.
- Produce up to four images at once (ten for Pro/Ultra) for quick comparison.

The model also carries SynthID watermarks and C2PA Content Credentials on every output so origin and edit history remain verifiable.

![Person working with digital design tools on a desk](https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=800&q=80)

## Access Nano Banana 3 in Gemini

Open the Gemini app on Android or iOS, or go to gemini.google.com in a browser. Sign in with your Google account.

1. Click the sidebar menu and select Images (or look for the Create images option / banana chip).
2. The new gallery appears with templates and styles. Nano Banana 3 is the default image model, so no separate selector is required.
3. Choose a template for inspiration or type a prompt directly.
4. For custom looks, upload reference images or save colours and fonts as a style, then @mention it (for example @mybrand).

The redesigned image experience rolls out globally starting 8 December 2026. Update the Gemini app if the Images section does not appear immediately.

## Generate an Image from a Prompt

Start with a clear description that names the subject, action, setting, and style.

1. Open the Images workspace.
2. Type a prompt such as: “A product photo of a matte sage-green ceramic mug on a pale oak desk. Soft morning window light from the left. Thick rounded rim and large curved handle on the right. Leave clean space at the top for a short headline. Photorealistic.”
3. Add “on a transparent background” if you need a sticker or icon that downloads as a PNG.
4. Request multiple versions in one go (“generate four separate images of…”) to compare compositions.
5. Review the results and download the preferred size.

Follow-up messages refine the same image without starting over. Name one change at a time and state what must stay fixed.

## Edit an Existing Image with Object Control

Upload a photo or use a previously generated image, then isolate and change only the parts you want.

1. Click the plus (+) button and upload a file, or select an existing result.
2. In the editor, use the Select tool: click and hold on an object or person to isolate it.
3. Type the change for that selection only. Example: “Change only the mug colour to deep navy. Keep the desk, lighting, rim shape, and handle exactly as they are.”
4. Generate the edit.
5. Zoom in to check edges and lighting match. If the change spilled outside the selection, name a smaller region and retry.

You can also use Describe for whole-image instructions, Restyle, Resize, or Erase. Layer decomposition is available in supported products such as Google Pics and Flow for subscribers.

![Close-up of a smartphone screen showing creative content](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

- Isolate first, then edit. Object-level selection reduces unwanted changes to the rest of the scene.
- Put required text in quotation marks and state its location. Example: “The only visible text is ‘CLEAR DAY’ on the label.”
- For consistent characters or products, supply two or three reference images and end the prompt with “keep facial features, clothing colours, and proportions identical to the references.”
- Start at 1K while testing composition. Move to higher resolution only after the layout and text are correct.
- Build and save a custom style with reference images or preferred colours and fonts, then @mention it for repeated use across invites, posts, or slides.
- Request transparent backgrounds explicitly when you need assets that drop onto other designs without extra cleanup.

Multi-turn consistency is stronger than earlier models, so chain small edits rather than writing one long prompt.

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limits and Next Steps

Results can still show small errors in dense overlapping text, extreme lighting, or highly complex scenes. Always review generated images before public use. Free-tier limits apply to the number of images per prompt and download resolution. Layer editing and the highest resolutions appear in Google Pics, Flow, and other paid surfaces.

Developers can call the model via the Gemini API (gemini-nano-banana-3) in Google AI Studio. The same prompt patterns apply, with extra controls for resolution, aspect ratio, and layered outputs.

Try a simple product edit or a transparent sticker today. Note which details the model holds fixed and where a follow-up is still needed. That loop produces cleaner results than a single long prompt.

## Sources

- Google DeepMind announcement, 8 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Gemini app image experience update, 8 December 2026: https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/
- Official model page: https://deepmind.google/models/nano-banana/nano-banana-3/
- Google DeepMind overview video: https://www.youtube.com/watch?v=Np09kWcQXzU
