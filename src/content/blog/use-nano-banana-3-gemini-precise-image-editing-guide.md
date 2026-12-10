---
title: "Use Nano Banana 3 in Gemini for Precise Image Edits"
description: "Step-by-step guide to Nano Banana 3 in Gemini: generate images, isolate objects for precise edits, create transparent PNGs, and control colors and text."
pubDate: 2026-12-10T14:00:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company's most precise image model yet. You can isolate any object with a tap or prompt, change only that part, and leave the rest of the scene untouched. Transparent backgrounds, consistent characters, and multi-turn edits that hold up are now standard.

This guide shows how to access Nano Banana 3 in Gemini, generate a new image, perform a targeted object edit, and export a clean transparent PNG. The steps work on the web and in the Gemini app.

## Access Nano Banana 3 in Gemini

Nano Banana 3 is rolling out globally in the Gemini app, Google Search, and Gemini Notebook. It is the default image model for signed-in users.

Open gemini.google.com or the Gemini app and sign in with your Google Account. Look for the Images section in the sidebar or tap the image creation option in the prompt box. No special selection is needed once the rollout reaches your account.

Availability of higher resolutions and some advanced features depends on your plan. Free accounts can generate and download images. Google AI Pro and Ultra subscribers get higher limits and access in additional tools such as Google Pics, Docs, Slides, and Drive.

![Laptop screen showing photo editing software](https://images.unsplash.com/photo-1744948961024-66baaafbb5dc?auto=format&fit=crop&w=800&q=80)

## Generate your first image

Start with a clear, descriptive prompt. Name the subject, the setting, the lighting, and the style.

1. Open the Images area in Gemini.
2. Type a prompt such as: "A ceramic mug of coffee on a wooden table, morning light from the left, photorealistic style."
3. Press enter or tap generate.
4. Wait for the result. Generation usually finishes in under a minute at standard resolution.

You can ask for multiple variations in one prompt by saying "generate four separate images." Free accounts typically support up to four images per prompt.

Review the output. If it is close but not perfect, continue in the same conversation. Multi-turn consistency is stronger in Nano Banana 3 than in earlier models.

## Isolate and edit a single object

This is the main improvement. You no longer need to regenerate the whole image to change one detail.

1. Click or tap the generated image to open the editor.
2. Use the Select tool. Tap or click and hold on the object you want to change. Detected objects are often marked for easy selection.
3. Describe the change in plain language. Example: "Change the mug to matte navy blue, hex code #1F3A5F. Keep the table, lighting, and all other objects exactly the same."
4. Confirm the edit. The rest of the scene should stay consistent, including shadows and reflections.

You can also use a prompt without selecting first: "Change only the coffee mug to navy blue and leave everything else untouched." Spatial understanding helps the model lock the boundaries of the object.

Repeat the process for additional changes. Each turn builds on the previous result rather than starting over.

## Create transparent backgrounds and stickers

Nano Banana 3 can generate or extract assets with real alpha transparency. This is useful for logos, icons, and stickers.

1. Start a new generation or open an existing image.
2. Add the phrase "on a transparent background" to your prompt, or select the transparent option if the interface offers it.
3. For an existing photo, select the subject and ask to extract it onto a transparent background.
4. Download the result. It should come as a PNG with a clean alpha channel so soft edges and shadows are preserved.

This removes the need for separate background-removal tools for many common assets.

![Woman working on a laptop while editing photos](https://images.unsplash.com/photo-1531493657527-6d1af0c4c593?auto=format&fit=crop&w=800&q=80)

## Control colors, text, and layers

You can recolor objects with exact hex codes and restyle text by naming a font. Ask for specific changes such as "recolor the poster headline to #FF6B00 and change the font to a bold sans-serif."

For more advanced work, Nano Banana 3 can split a flat image into layers (background, objects, and text). The model fills in the areas that were hidden behind each element. This feature is available in Google Flow and through the API for eligible users. In Gemini, focus on the object-level edits first.

Text rendering is crisper than earlier versions. Put any required words in quotation marks so they appear exactly as typed.

## Tips for better results

- End edit prompts with a keep clause: "Keep the lighting, camera angle, and all other elements unchanged."
- Work in small steps. Change one object or attribute per turn.
- Use reference images when you need consistent characters or brand styles across multiple generations.
- Check higher-resolution options if you have a Pro or Ultra plan. Native output supports 1K and 2K, with upscaling to 4K and 8K available in supported products.
- Every generated or edited image includes a SynthID watermark and C2PA Content Credentials so origin can be verified later.

For developers building with the model, see the guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). The same alignment and verification habits apply when you use Nano Banana 3 via the Gemini API.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Where else you can use it

Beyond Gemini, Nano Banana 3 is available in Google AI Studio (with a paid API key or eligible plan), Google Flow, Google Search, Gemini Notebook, and for businesses through Gemini for business. Creative tools from Adobe, Figma Weave, Comfy, and others are also integrating the model.

Features, resolution limits, and access vary by product and subscription. The core object-isolation and transparent-background capabilities are the ones most people will use first in Gemini.

## Conclusion

Nano Banana 3 turns image generation into an editing workflow. You generate a base image, then isolate and refine individual objects without regenerating the entire scene. Transparent exports and stronger multi-turn consistency reduce the usual back-and-forth.

Start in the Gemini Images section with a simple prompt, then try a targeted object edit. The steps above cover the most useful everyday tasks. Check the official Google blog for the full list of partner integrations and API details as the rollout continues.

**Sources**

- Google blog: Introducing Nano Banana 3 (December 8, 2026)
- Google DeepMind: Nano Banana 3 model page
- Google DeepMind YouTube: Nano Banana 3: Built for creative work
