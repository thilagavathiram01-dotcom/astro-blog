---
title: "How to Use Nano Banana 3 in Gemini for Precise Edits"
description: "Step-by-step guide to Nano Banana 3 in Gemini: create images, edit single objects, transparent backgrounds, and custom styles."
pubDate: 2026-12-14T15:00:00
heroImage: "https://images.unsplash.com/photo-1464918877125-24db0dc393cf?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model so far. You can isolate any object in a picture and change only that part. The rest of the scene stays the same.

This guide shows how to access it in the Gemini app, generate new images, perform targeted edits, create transparent assets, and save reusable styles. All Gemini users aged 18 and older can try it. Limits depend on your plan.

## What Nano Banana 3 changes

Previous image models often rebuilt the entire picture when you asked for a small change. Nano Banana 3 understands individual objects, subjects, and details. It can separate them so you edit one piece at a time.

Key capabilities from Google’s announcement include:

- Isolate objects with a tap, doodle, or text prompt while leaving everything else untouched.
- Split images into layers (background, objects, text) and fill in hidden areas.
- Recolor with exact hex codes or restyle text with specific fonts.
- Generate transparent backgrounds for stickers, icons, and design assets.
- Maintain character and product consistency across multiple turns and scenes.
- Produce crisp text and support localization.
- Native 1K and 2K output with upscaling options up to 4K and 8K in some products.

Every image carries an imperceptible SynthID watermark and C2PA Content Credentials so you can verify origin.

You can try it in the Gemini app, Google Search, Gemini Notebook, Google Flow, Google Pics (for Pro/Ultra), and more. Feature availability varies by product and plan.

## Open the image tools in Gemini

1. Go to [gemini.google.com](https://gemini.google.com) or open the Gemini app on your phone. Sign in with a Google account. You must be 18 or older.
2. Open the sidebar (top left on web) and select **Images**. A new gallery appears with templates and styles.
3. If a banner invites you to try Nano Banana 3, click it. The model is the default for image work once the rollout reaches your account. Update the mobile app if the Images section is missing.

Free accounts can generate up to four images per prompt. Google AI Pro and Ultra subscribers can request up to ten. You can also upload your own photos to edit.

For developers, the model is available in Google AI Studio and via the Gemini API (paid tier or eligible Ultra plan). This article focuses on the consumer Gemini experience.

## Create images from a prompt or template

Start simple. Describe the subject, setting, lighting, and style.

Example prompt: “A modern home office inside a greenhouse, wooden desk, laptop, plants, natural daylight, photorealistic.”

- Choose a template from the gallery if you want a starting point, or type your own prompt.
- Ask for multiple versions in one go (“generate four separate images of a coffee cup on a rainy windowsill, different compositions”).
- Set aspect ratio if the interface offers it (1:1, 16:9, 9:16, etc.).

Results appear quickly. Hover or tap an image to download the full-size version. Free downloads are typically 1K; higher resolutions are available on paid plans.

![Person working at a laptop in a creative workspace](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Edit one object without changing the rest

This is the main upgrade. Click any generated or uploaded image to open the editor.

The toolbar typically includes:

- **Select**: Click and hold on an object or person. Gemini identifies it. Then describe the change (“make the mug red”, “change the text to Open Late”).
- **Describe**: Type a change that applies to the whole image.
- **Restyle**: Apply a new artistic look while keeping composition.
- **Resize**: Adjust dimensions or crop.
- **Erase**: Remove an object cleanly.

Name the single change and state what should stay the same for best results. Example: “Change only the bicycle frame to glossy cherry red. Keep the grass, lighting, and framing exactly the same.”

You can also upload a photo first (plus button), then edit. Multi-turn edits stay consistent because the model tracks what you already changed.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Transparent backgrounds, custom styles, and more

Add “on a transparent background” to your prompt. The download is a PNG with a real alpha channel. Useful for stickers, logos, and overlays.

Build a custom style once:

1. Go to Library → Styles (or the create style link).
2. Upload reference images or set colors and fonts.
3. Save it with a name.
4. In later prompts, type @stylename or @mybrand. Gemini applies that look.

You can share styles. Pre-made styles from artists are also available.

In Google Flow and Google Pics (Pro/Ultra), you get additional layer extraction, SVG output, and more advanced tools. Flow supports up to 14 reference images for consistency.

For brand work, recolor with a hex code or lock typography. Character consistency helps when you need the same person or product across a series of shots.

## Practical tips for better results

- Make one clear change per edit. Stack small steps instead of one long request.
- Explicitly say what must not change (“keep the background, lighting, and face the same”).
- Use the gallery templates when you are unsure how to start.
- Check SynthID or C2PA if you need to prove an image was AI-generated or edited.
- Update the Gemini app and clear cache if the Images section or editor tools do not appear.
- On free plans, expect standard limits. Upgrade only if you need higher volume, more images per prompt, or advanced Flow/Pics features.

Nano Banana 3 also improves real-world knowledge and instruction following, so specific subjects (a particular product, a known landmark) render more accurately when grounded with search where available.

If you work with Gemini for other tasks, the same account and models power both chat and images. See our earlier guide on [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for complementary workflows.

## Conclusion

Nano Banana 3 turns image generation into a practical editing workflow. You create a base image, then refine individual objects, text, colors, and backgrounds without starting over. Transparent PNGs and reusable styles make it useful for everyday design tasks and professional assets.

Start at gemini.google.com/images, generate a test image, and try selecting one object. The precision is the feature that separates it from earlier models.

## Sources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google Blog, December 8, 2026
- [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google Blog, December 8, 2026
- [Bringing Nano Banana 3 to Google Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) — Google Blog
- [Create and edit images in Search with Nano Banana 3](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/) — Google Blog
- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3/)
