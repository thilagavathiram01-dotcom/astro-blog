---
title: "How to Use Nano Banana 3 in Google Gemini"
description: "Complete beginner guide to Nano Banana 3 in Gemini. Learn object editing, transparent backgrounds, layers, and practical tips for better images."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1716471330463-f475b00f0506?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "ai"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. It is the most precise image model yet for the Gemini app. You can isolate any object, edit only that part, create transparent backgrounds, and split images into layers.

All signed-in users aged 18 or older can use it for free. Free accounts get up to four images per prompt at 1K resolution. Paid Google AI plans increase the count and download quality. For earlier versions, see our guide on [how to use Nano Banana 2.1 in the Gemini app](/blog/how-to-use-nano-banana-2-1-gemini-app/).

## What Makes Nano Banana 3 Different

Previous models often changed the whole image when you asked for one edit. Nano Banana 3 understands spatial boundaries. It isolates objects from a tap, a doodle, or a text description and leaves everything else untouched.

Key features include:

- Object isolation so you edit one element while the scene stays fixed.
- Layer decomposition that splits a flat image into background, objects, and text with filled-in hidden areas.
- Transparent PNG backgrounds for stickers, logos, and icons.
- Exact hex colour control and named font restyling.
- Stronger consistency across multi-turn edits.

Every output includes SynthID watermarks and C2PA credentials.

![Designer workspace with laptop, blueprints, and tools](https://images.unsplash.com/photo-1764740109279-c7a8abd78821?auto=format&fit=crop&w=800&q=80)

## Open Nano Banana 3 in Gemini

1. Go to gemini.google.com or open the Gemini app on Android or iOS.
2. Sign in with your Google account.
3. Open the sidebar and select Images.
4. The gallery loads with templates. Nano Banana 3 is the default model.

If the Images section is missing, update the app. The rollout started on 8 December 2026.

## Generate Your First Image

Write a clear prompt that names the subject, action, setting, and style.

1. In the Images workspace, type: “A matte ceramic coffee mug on a light wood desk, soft side light, photorealistic, space at top for text.”
2. Add “on a transparent background” if you want a clean PNG sticker.
3. Ask for multiple versions: “Generate four separate images.”
4. Review the results and download the one you prefer.

Start simple. You can refine in follow-up messages.

## Isolate and Edit One Object

This is the main advantage of Nano Banana 3.

1. Upload an image or select a generated result.
2. In the editor, use the Select tool. Click and hold on the object you want to change.
3. Type a targeted prompt: “Change only the mug colour to deep navy #001F3F. Keep the desk, lighting, and shape exactly the same.”
4. Generate the edit.
5. Check the edges. If the change spilled, select a smaller area and retry.

You can also describe the object in text if tapping is difficult. The model finds the pixel boundaries.

![Colour samples and design tools on a desk](https://images.unsplash.com/photo-1677064731616-d8c3dbddabcf?auto=format&fit=crop&w=800&q=80)

## Create Transparent Backgrounds

Transparent backgrounds make assets ready for slides, websites, or other designs.

1. Generate or upload an image of the subject.
2. Prompt: “Remove the background and output a transparent PNG. Keep the product edges clean.”
3. Download the result. It should have a true alpha channel.
4. Drop it into PowerPoint, Google Slides, or design software. The background stays see-through.

This works for logos, stickers, and product cutouts. Explicitly request “transparent PNG” or “alpha channel.”

## Split Images into Layers

Layer support appears more fully in Google Flow and Google Pics for paid users. In the Gemini app you can still request related edits.

1. Upload a flat image.
2. Prompt: “Split this image into separate layers for the background, the main objects, and the text. Fill in what was hidden.”
3. For advanced work, open the same image in Google Flow and use the Image Extract tool. It can produce three to six PNG layers.

Each layer can then be moved, recolored, or replaced without affecting the others.

## Practical Tips for Cleaner Results

- Name one change at a time in follow-up messages. Multi-turn consistency is stronger than earlier models.
- Put required text in quotation marks and state its position.
- Supply two or three reference images for characters or products and say “match the references exactly.”
- Test composition at 1K, then request higher resolution once the layout is correct.
- Save a custom style with preferred colours and fonts, then mention it with @ in later prompts.
- Always review edges and lighting after an edit. Complex overlapping objects can still need a second pass.

Free accounts are limited to four images per prompt and 1K downloads. Pro and Ultra plans raise those limits and unlock more layer tools.

## Watch a Step-by-Step Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Next Steps

Start with a simple product photo or a transparent sticker. Isolate one object, recolor it with a hex code, and download the result. Note which details stay fixed and which need a follow-up. That workflow produces cleaner images than one long prompt.

Developers can use the model ID gemini-nano-banana-3 through the Gemini API for the same controls plus higher resolutions up to 8K and layered SVG output.

Try it today in the Gemini app. The precision on object-level edits is the biggest practical improvement over previous versions.

## Sources

- Google DeepMind: Introducing Nano Banana 3 (8 December 2026): https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Google Cloud: Announcing Nano Banana 3: https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
- Kevin Stratvert: How to Use Nano Banana 3 (YouTube): https://www.youtube.com/watch?v=RUnmuAvYsqM
- Related: [How to Use Nano Banana 2.1 in the Gemini App](/blog/how-to-use-nano-banana-2-1-gemini-app/)
