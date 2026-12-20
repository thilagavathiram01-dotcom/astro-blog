---
title: "How to Create and Edit Images with Nano Banana 3 in Gemini"
description: "Step-by-step guide to generating, selecting objects, recoloring, adding transparency, and refining images with Nano Banana 3 in the Gemini app."
pubDate: 2026-12-20T12:00:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. The model brings object-level editing, transparent backgrounds, exact color and font control, and better multi-turn consistency to the Gemini app. You no longer need to regenerate an entire image when one detail is wrong.

This guide shows how to create and edit images with Nano Banana 3 in the Gemini web experience and mobile app. All steps use official features that rolled out globally for users 18 and older. Limits vary by subscription tier.

Developers who want to integrate the model into Android apps can follow our guide to [adding Gemini Nano Banana 3 with Firebase AI Logic](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Open the image tools in Gemini

Go to [gemini.google.com](https://gemini.google.com) or open the Gemini app on Android or iOS. Sign in with your Google account.

On the web, click Images in the left sidebar. On mobile, look for the image creation entry point or start a prompt that requests an image. Gemini automatically uses Nano Banana 3 for image generation and editing.

You can browse templates and styles in the new gallery, or jump straight to a prompt. Free users can generate up to four images at once. Google AI Pro and Ultra subscribers can generate up to ten.

![Creative workspace with computer and artwork on the wall](https://images.unsplash.com/photo-1765758014805-a7a6cc272982?auto=format&fit=crop&w=800&q=80)

## Generate an image from a prompt

Type a clear description. Specify subject, style, lighting, and aspect ratio if needed. Examples:

- "A product photo of a ceramic coffee mug on a wooden table, soft natural light, 1:1 aspect ratio."
- "Minimalist poster for a weekend market, bold sans-serif text, warm colors, 16:9."

Press enter. Gemini returns one or more results. Click any image to open the editor.

## Select and edit a single object

The new editor lets you isolate objects without touching the rest of the scene. Click Edit on a generated or uploaded image.

1. Choose Select.
2. Tap or click the object you want to change. Gemini identifies the pixel boundaries.
3. Describe the edit: recolor it, replace it, or adjust its position.

For exact colors, include a hex code. Example: "Change the mug to #E63946." The surrounding table and lighting stay intact.

You can also edit text. Select the text element and ask to rewrite the wording or switch the font. Nano Banana 3 handles crisp text rendering and can localize copy inside an existing visual.

## Remove objects and create transparent backgrounds

To delete something, select it and choose Erase, or prompt "remove the plant in the background." The model fills in the area behind the removed object.

For stickers, icons, or design assets, request a transparent background. Prompt "generate this on a transparent background" or use the dedicated option in the editor. Download the result as a PNG. The file includes an alpha channel so you can drop it into slides, documents, or design tools.

Google Pics, Docs, Slides, and Drive offer additional access for Google AI Pro, Ultra, and AI Pro for Education subscribers.

![Laptop on a wooden easel in a creative space](https://images.unsplash.com/photo-1640622299541-8c8ab8a098f3?auto=format&fit=crop&w=800&q=80)

## Save and reuse a custom style

Upload reference images or set preferred colors and fonts, then save them as a custom style in the Library. Later, type @ followed by the style name in any prompt. Gemini applies the look consistently across new generations or edits.

This works for brand kits, social posts, or series of product shots. Character and product consistency also improved, so the same subject stays recognizable across multiple turns.

## Tips for better results

- Start with a specific prompt, then refine one object at a time instead of regenerating everything.
- Use hex codes for brand colors and name fonts when you need exact matches.
- Generate multiple variations side by side to compare compositions quickly.
- Check the activity or editor history if you want to step back.
- All images include an imperceptible SynthID watermark and C2PA Content Credentials. Verify origin in the Gemini app or with the SynthID Detector.

Availability can differ by region and account type. Some advanced features appear first for paid subscribers. Outputs follow Google’s usage policies.

## Watch a practical walkthrough

Kevin Stratvert published a clear demo that walks through prompting, selecting objects, recoloring, editing text, erasing, and exporting a transparent image.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns the Gemini app into a practical image editor. You can isolate any object, change only that part, export transparent assets, and keep styles consistent across sessions. The tools are available now for everyday users in the Gemini app, Google Search, and Gemini Notebook.

Open Gemini, create a simple product shot or poster, and try selecting one element to recolor. The rest of the image stays exactly as you left it.

## Sources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, 8 December 2026
- [Nano Banana 3 brings new image tools to Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google, 8 December 2026
- [Announcing Nano Banana 3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) — Google Cloud
- [How to Use Nano Banana 3](https://www.youtube.com/watch?v=RUnmuAvYsqM) — Kevin Stratvert, YouTube
