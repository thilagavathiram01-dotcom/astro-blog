---
title: "How to Use Nano Banana 3 in Gemini for Precise Object Editing"
description: "Step-by-step guide to Nano Banana 3 in Gemini: isolate objects, recolor with hex codes, create transparent backgrounds, and refine images across turns."
pubDate: 2026-12-27T18:00:00
heroImage: "https://images.unsplash.com/photo-1572044162444-ad60f128bdea?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. The model focuses on precise control. You can select one object in an image, change only that object, and leave the rest of the scene untouched. It also supports transparent backgrounds, consistent characters across multiple images, and edits that stay stable over many conversation turns.

This guide shows how to access Nano Banana 3 in the Gemini app, generate an image, isolate an object, apply targeted changes, and finish with a transparent background. All steps come from Google’s official announcement and product behavior.

## Access Nano Banana 3 in Gemini

Open gemini.google.com or the Gemini app and sign in with a personal Google account. You must be 18 or older. Free accounts receive up to four images per prompt. Google AI Pro and Ultra subscribers receive up to ten.

On the web, click Images in the left sidebar. On mobile, look for the image creation entry point or start a prompt that requests an image. Nano Banana 3 is the default image model for new generations in supported regions.

You can also reach it through Google AI Studio, the Gemini API (model identifier gemini-nano-banana-3), Google Flow, and selected Workspace surfaces if you hold the right subscription.

![Person working with digital design tools on a desk](https://images.unsplash.com/photo-1572044162444-ad60f128bdea?auto=format&fit=crop&w=800&q=80)

## Generate a starting image

Type a clear prompt. Include the subject, setting, lighting, and any required text. Example: “A ceramic mug and a small notebook on a wooden table, soft morning light from the left, photorealistic.”

Submit the prompt. Gemini returns one or more images. Choose the one closest to your intent. You can continue in the same chat for follow-up edits.

## Isolate and edit a single object

Open the result and select Edit. Gemini scans the image and marks detectable objects. Tap or click the object you want to change. You can also describe the object in text if selection is not precise enough.

Once selected, give a specific instruction. Examples include:

- Recolor the mug to navy blue using hex #1F3A5F.
- Change the notebook cover to matte black.
- Remove the plant from the background.

The model updates only the selected region. Lighting, shadows, and other objects remain consistent. This spatial isolation is the main improvement over earlier Nano Banana versions.

## Recolor with exact hex codes and restyle text

Nano Banana 3 accepts hex codes for recoloring. After selecting an object, include the code in your instruction: “Recolor the mug to #1F3A5F.” The rest of the scene stays the same.

For text already in the image, you can request a font change or a rewrite. In Google Flow or through the API you can also request SVG output that keeps text editable. In the standard Gemini chat the model renders crisp text and supports localization.

## Create transparent backgrounds

Select the subject and ask for a transparent background. The model extracts the subject and fills the rest with transparency. This works for stickers, product cutouts, and icons. You can download the result as a PNG with an alpha channel.

Google states that every generated or edited image carries a SynthID watermark and C2PA Content Credentials. You can verify origin in the Gemini app, Google Search, or the SynthID Detector.

![Photo editing interface shown on a laptop screen](https://images.unsplash.com/photo-1744948961024-66baaafbb5dc?auto=format&fit=crop&w=800&q=80)

## Refine across multiple turns

Continue in the same conversation. Ask for further changes: move the mug slightly left, adjust the lighting, or add a second object. Nano Banana 3 is designed to keep earlier edits stable. Subject consistency also improves when you provide reference images of the same character or product.

Native outputs support 1K and 2K. Upscaling to 4K and 8K is available depending on your plan and surface. Free users are generally limited to lower resolutions.

## Practical tips for better results

Be specific about the object and the change. “Make the red cup blue” is clearer than “change the color.” Include the hex code when brand accuracy matters.

Upload a reference image when you need consistent style or character appearance across several generations.

Work in short steps. One change per turn reduces unintended alterations.

Check the final image for text accuracy and object boundaries before downloading.

For developers building with the model, see the Gemini API documentation in Google AI Studio. The same isolation and transparency controls are available through the API.

## Where else you can use it

Nano Banana 3 is rolling out in the Gemini app, Google Search, Gemini Notebook, Google Pics (for eligible subscribers), Google Docs, Slides, and Drive. Creative tools such as Adobe Firefly, Figma Weave, and ComfyUI have announced integrations. Availability varies by account and region.

## Conclusion

Nano Banana 3 turns image generation into an editing workflow. You select an object, apply a precise change, and keep the rest of the image intact. Transparent backgrounds and multi-turn consistency reduce the need to start over. Start with a clear prompt in Gemini, isolate the object you care about, and iterate.

For more on working with Gemini models, see [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Sources

- Google blog: Introducing Nano Banana 3 (8 December 2026)
- Google AI Studio and Gemini app product documentation

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3 in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
