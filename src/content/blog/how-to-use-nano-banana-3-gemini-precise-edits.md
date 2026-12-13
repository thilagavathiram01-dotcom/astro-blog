---
title: "How to Use Nano Banana 3 in Gemini for Precise Edits"
description: "Step-by-step guide to Nano Banana 3 in Gemini. Create images, edit single objects, remove backgrounds, and use layers with precise control."
pubDate: 2026-12-13T10:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "google"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. You can isolate any object in a picture, change only that part, and leave the rest of the scene untouched. The model also supports transparent backgrounds, consistent characters across multiple edits, and cleaner text rendering.

This guide shows how to use it inside the Gemini app. You do not need a paid plan for basic access. Limits vary by subscription, and all users must be 18 or older.

## What Nano Banana 3 adds

Previous Nano Banana models generated full images from prompts. Version 3 understands individual objects, subjects, and details inside an image. You can target one element with a tap, a doodle, or a text description.

Key capabilities include:

- Isolate and edit a single object while the rest of the scene stays intact.
- Split a flat image into layers for the background, objects, and text.
- Generate images with native transparent backgrounds for stickers and logos.
- Keep characters and products consistent across multi-turn edits.
- Recolor assets with exact hex codes and restyle text with better typography control.

Outputs include an imperceptible SynthID watermark and C2PA Content Credentials so you can verify how an image was made.

## Open the image tools in Gemini

1. Go to gemini.google.com or open the Gemini app on your phone and sign in with a Google account.
2. Click **Images** in the left sidebar (or look for the image creation option in the prompt area).
3. You may see a banner about Nano Banana 3. The model is the default for image work once the update reaches your account.

The redesigned image experience includes a gallery of templates and styles. You can also generate up to four images from one prompt (up to ten on Google AI Pro or Ultra plans) to compare layouts and angles side by side.

![Person working at a laptop with a smartphone nearby](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Generate an image from a text prompt

Type a clear description in the prompt box. Start with an action word such as “create,” “generate,” or “draw.” Name the subject, setting, style, and any required text.

Example prompt: “Create a photorealistic poster of a ceramic coffee mug on a wooden table in morning light, with the exact text ‘Fresh Brew’ in bold sans-serif at the top.”

Submit the prompt. Generation usually takes 30–90 seconds depending on complexity. You can request multiple variations in the same prompt if your plan allows it.

## Edit a single object without starting over

This is the main upgrade. Generate or upload an image, then open the editor.

1. Click the image to open the editing tools.
2. Use the **Select** option. Nano Banana 3 identifies objects automatically after a quick scan.
3. Tap the object you want to change, or draw a loop around it.
4. Type a precise instruction such as “Change this mug to matte black with a thin gold rim” or “Recolor the jacket to #C86D49.”

The rest of the scene stays consistent. You can repeat the process for other elements in the same session. Multi-turn edits hold up better than earlier versions.

## Remove backgrounds and create transparent assets

Ask for a transparent background when you generate or edit. In the editor, choose the option to remove the background or generate with transparency enabled.

This produces a PNG with a real alpha channel. You can download the result and drop it into slides, documents, or design tools without extra background-removal software.

## Split images into layers

In the editor, request a layer split. The model separates the background, individual objects, and text. You can then move, recolor, or export each piece independently. The model fills in the areas that were previously hidden.

This is useful for product shots, posters, or any layout where you need to rearrange elements after the first generation.

![Hands holding a smartphone for photo reference](https://images.unsplash.com/photo-1553174860-4d50ed11df03?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

- Be specific about what must stay the same. End edit prompts with a keep clause such as “Keep the lighting, background, and camera angle unchanged.”
- Target one element at a time. Point to it by position (“the pendant lamp on the left”) or by selecting it directly.
- Use reference images when you need consistent characters or products. You can upload multiple references.
- Save custom styles in the Gemini image workspace. You can later apply them with an @mention instead of rewriting the full prompt.
- Check the gallery for templates if you want a starting point before writing your own prompt.

For developers who want to build with the model, Nano Banana 3 is available through the Gemini API (model ID `gemini-nano-banana-3`) and Google AI Studio. Consumer features in the Gemini app, Search, and Gemini Notebook cover most everyday needs.

## Availability and requirements

Nano Banana 3 is rolling out globally in the Gemini app, Google Search, and Gemini Notebook. Google AI Pro, Ultra, and AI Pro for Education subscribers also get it in Google Pics, Docs, Slides, and Drive. Creatives can use it in Google Flow, with extra tools on higher plans.

All image generation and editing requires a signed-in Google account and is limited to users 18 and older. Feature limits and exact options depend on your plan and region.

If you already use Gemini for other tasks, this image workflow fits the same account. Related Gemini tips appear in our earlier guide on [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Watch a walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google Blog, December 8, 2026
- [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google Blog, December 8, 2026
- [Nano Banana 3 model page](https://deepmind.google/models/nano-banana/nano-banana-3/) — Google DeepMind
- [How to Use Nano Banana 3](https://www.youtube.com/watch?v=RUnmuAvYsqM) — Kevin Stratvert, December 10, 2026

Try a simple generation first, then practice one object-level edit. The combination of spatial understanding and multi-turn consistency makes iterative design faster than regenerating from scratch each time.
