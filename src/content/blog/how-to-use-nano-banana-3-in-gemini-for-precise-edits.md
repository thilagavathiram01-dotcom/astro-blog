---
title: "How to Use Nano Banana 3 in Gemini for Precise Edits"
description: "Step-by-step guide to object-level edits, layers, hex colors, and transparent PNGs with Nano Banana 3 in the Gemini app."
pubDate: 2026-12-09T12:00:00
heroImage: "https://images.unsplash.com/photo-1682589848125-dbff2da5dc8e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Nano Banana 3 arrived on December 8, 2026 as Google's most precise image model. It isolates single objects for editing while leaving the rest of the scene untouched. You can also split images into layers, request transparent backgrounds, and control colors with exact hex codes.

All Gemini users aged 18 and older can access it in the Gemini app and on gemini.google.com. Limits vary by subscription. Google AI Pro and Ultra users generate more images at once and access extra surfaces such as Google Pics, Docs, and Slides.

This guide walks through the practical steps for precise edits using the updated image experience in Gemini.

## Open the image tools in Gemini

Go to gemini.google.com or open the Gemini app on Android or iOS. Update the mobile app first. Google lists version 17.80 or later for Android and 1.2026.4770304 or later for iOS as the minimum for full features.

On the web, click Open Sidebar then Images. On mobile, tap the menu and choose Images. You can start from a blank prompt, pick a template from the new gallery, or upload an existing photo.

Upload works by tapping the plus button next to the prompt box and selecting a file from your device or camera roll. The image appears in the chat and becomes the base for edits.

![Abstract geometric shapes suitable for layered design work](https://images.unsplash.com/photo-1755018237843-2f47f470cf11?auto=format&fit=crop&w=800&q=80)

## Make a single precise object edit

Nano Banana 3 recognizes individual objects, subjects, and details inside an image. You target one piece instead of regenerating everything.

Open the image in the editor. Google lists tools that include Describe, Select, Restyle, Resize, and Erase. For object-level work, use Select or simply describe the target.

Tap or click and hold on an object to isolate it. Or write a clear prompt that names the object and the change. Always end with a keep clause that lists what must stay identical.

Example prompt for a furniture color swap: "Change only the sofa to olive green using the hex color #808000. Keep the original lighting, shadows, background, and surrounding objects exactly the same."

The model identifies pixel boundaries from the tap, doodle, or text description and applies the edit only inside that region. Lighting and shadows adjust naturally around the change.

Make one change per message. Review the result, then ask for the next adjustment in the same chat so the model retains context.

## Split images into layers and export transparent PNGs

Prompt the model to split a flat image into separate layers: background, objects, and text. It fills in hidden areas behind each piece so you can work on one layer without disturbing the others.

Ask for a transparent background when you need stickers, logos, or icons. The download becomes a transparent PNG ready for other tools.

Color and font controls work inside the same flow. Recolor an object by naming a hex code. Restyle text by naming a font. The scene adapts while the overall layout stays consistent.

These layer and transparency features appear in the Gemini app, Google Flow, and the API. Availability of every control can vary by surface.

![Colorful abstract layered shapes for creative editing](https://images.unsplash.com/photo-1747654804425-493614b5c3e3?auto=format&fit=crop&w=800&q=80)

## Use annotations, masks, and multi-turn consistency

For tighter control, add visual annotations. Circle an object, draw an arrow, or sketch a mark directly on the image, then explain what each mark means in the prompt. End with "Remove all drawn marks" and a keep clause.

Binary masks work when you need the strictest boundary. Supply a mask where white marks the edit area and black marks the area to keep. Keep base images at 2K or smaller for mask edits, then upscale afterward if needed.

Multi-turn consistency is stronger than earlier models. Refine step by step. Move an object, change its material, then adjust lighting. The rest of the composition stays stable across turns.

Google also notes better character and product consistency when you supply multiple reference images for a design system.

## Practical tips for better results

- Change one element at a time and name exactly what must stay the same.
- Use position words such as "the pendant lamp on the left" or colored marks when multiple similar objects exist.
- Start a new chat if results drift. Stay in the same chat for iterative work on one image.
- Generate up to four images at once on the free tier (up to ten for Pro and Ultra) to compare directions quickly.
- All outputs include an imperceptible SynthID watermark and C2PA Content Credentials.

If you also work with Gemini 4 models for coding or agent workflows, see the practical tips in our guide on [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Where Nano Banana 3 is available

It rolls out in the Gemini app, Google Search, Gemini Notebook, Google Flow, and Google Antigravity. Developers access it through the Gemini API in Google AI Studio. Enterprise users reach it via Gemini for Business and Google Pics, Docs, Slides, and Drive with a compatible plan.

Partner tools including Adobe, Figma, and Comfy are adding support. Features, limits, and exact controls differ by product and subscription.

## Conclusion

Nano Banana 3 turns Gemini image work from full regenerations into targeted, iterative edits. Isolate an object with a tap or prompt, keep the rest locked, split layers when needed, and download transparent PNGs for production use.

Open Gemini, upload a photo, and try one keep-clause prompt today. The official Google DeepMind video above shows the object isolation and multi-turn flow in action.

**Sources**

- Google Blog: Nano Banana 3 brings precise creative control to your images (December 8, 2026)
- Google Blog: Nano Banana 3 brings new image tools to Gemini (December 8, 2026)
- Google DeepMind: Nano Banana 3 model page
- Google Cloud Blog: Ultimate prompting guide for Nano Banana and Developers guide to Nano Banana 3
- Google DeepMind YouTube: Nano Banana 3: Built for creative work
