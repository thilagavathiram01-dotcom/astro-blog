---
title: "How to Use Nano Banana 3 for Precise Image Edits in AI Studio"
description: "Step-by-step guide to precise object edits, layers, hex colors, and transparent PNGs with Nano Banana 3 in Google AI Studio."
pubDate: 2026-12-29T11:00:00
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "developer"]
noindex: false
heroImage: "https://images.unsplash.com/photo-1746021535489-00edc5efb203?auto=format&fit=crop&w=1200&h=630&q=80"
---

Google released Nano Banana 3 on 8 December 2026 as its most precise image model. It isolates single objects for editing while the rest of the scene stays fixed, splits images into layers, supports exact hex colors and fonts, and outputs transparent PNGs or layered SVGs.

For everyday use in the Gemini app, see our earlier guide on [how to use Nano Banana 3 in the Gemini app](/blog/how-to-use-nano-banana-3-gemini-app/). This article focuses on Google AI Studio, where builders test prompts, inspect outputs, and generate starter code for the Gemini API.

## Why AI Studio for Precise Edits

AI Studio gives direct access to model settings that consumer surfaces hide. You select gemini-nano-banana-3, upload reference images, set aspect ratio and resolution (1K native, up to 8K), choose thinking level, and request transparent backgrounds or SVG layering in one request.

Access requires a paid Gemini API key or a Google AI Pro or Ultra subscription. Free Gemini accounts stay in the app. Once signed in, open aistudio.google.com and pick the model from the dropdown.

## Generate a Base Image

Start with a clean prompt that names the subject, materials, lighting, and what must stay empty for later text.

1. Select gemini-nano-banana-3.
2. Set image size to 1K while testing layout.
3. Enter a prompt such as: “A product photo of a matte sage-green ceramic mug on a pale oak desk. Soft morning window light from the left. Thick rounded rim and large curved handle on the right. Leave clean space at the top. Photorealistic.”
4. Generate and download the result.

Request multiple candidates if the interface allows, then pick the composition that holds the most free space for later object edits.

![Laptop open on a wooden desk with design tools nearby](https://images.unsplash.com/photo-1751257983922-a627088d4c21?auto=format&fit=crop&w=800&q=80)

## Isolate and Edit a Single Object

Nano Banana 3 uses spatial understanding to isolate pixel boundaries from a prompt description or uploaded mask. In AI Studio you describe the target and state what must remain unchanged.

1. Upload the base image as a reference or continue in the same conversation.
2. Prompt: “Edit only the ceramic mug. Recolor it to exact hex #1A365D. Keep the desk, lighting, rim shape, handle, and all other elements identical. Do not change the background.”
3. Generate and zoom to check edges.
4. If the color bled, add “restrict the change strictly to the mug surface” and retry.

For developers, the same pattern works in the API by supplying the image plus a binary mask that marks the editable region. Everything outside the mask stays untouched.

## Apply Hex Colors and Named Fonts

Exact brand colors and font names travel through the prompt. Place the hex code in the instruction and name the font if text is involved.

Example for text: “Change only the headline text to ‘CLEAR DAY’ in Helvetica Bold. Keep the position, size, and all other pixels fixed. Use hex #FFFFFF for the letters.”

The model renders crisp text and can restyle existing copy without regenerating the full scene. Multi-turn consistency is stronger than earlier Nano Banana versions, so chain one change per message rather than packing every request into a single prompt.

## Create Transparent PNGs and Layers

Request a transparent background explicitly. The model returns a PNG with an alpha channel suitable for stickers, icons, or design assets.

Prompt example: “Generate a simple icon of the same sage-green mug on a fully transparent background. No shadow, no desk, no floor. Export as PNG with alpha.”

In the API, set background to transparent in the image config. Layer decomposition splits a flat image into three to six full-canvas layers (background, objects, text). The model fills the areas that were hidden behind each piece so you can edit one layer without disturbing the others. SVG layering returns a file with live editable text groups plus a flattened preview.

![Clean desktop computer setup on a white desk](https://images.unsplash.com/photo-1692355122414-a6b2a16f15e3?auto=format&fit=crop&w=800&q=80)

## Multi-Turn Consistency and References

Keep characters or products recognizable across edits by supplying two or three reference images and ending the prompt with “keep facial features, clothing colors, and proportions identical to the references.” Brand style packs work the same way: upload logo and color references once, then @mention or describe the style in later turns.

Start at 1K. Upscale only after the layout, text, and object boundaries are correct. Native 1K and 2K outputs carry richer lighting and finer textures; 4K and 8K upscaling preserves composition.

## Practical Tips

- Isolate first, then edit. Object-level selection reduces spill into the rest of the scene.
- Put required text in quotation marks and state its location.
- Use thinking level “high” for multi-layer or mask work; “minimal” for quick tests.
- Review edges and lighting match after every edit. Small follow-ups fix residual mismatches better than one long prompt.
- All outputs include SynthID watermarks and C2PA Content Credentials.

Limits still appear on dense overlapping text or extreme lighting. Always inspect results before public use. Free-tier image counts do not apply in AI Studio; billing follows the same rates as Nano Banana 2.1.

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Next Steps

Test a product recolor or transparent sticker today in AI Studio. Note which details the model holds fixed and where a second turn is still needed. That short loop produces cleaner assets than a single complex prompt. For Gemini app workflows, return to the linked guide above. Developers can export the conversation as starter code and move to the Gemini API for production volume.

## Sources

- Google DeepMind announcement, 8 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Gemini Nano Banana 3 model page: https://aistudio.google.com/docs/models/gemini-nano-banana-3
- Official model overview: https://deepmind.google/models/nano-banana/nano-banana-3/
- Developer guide: https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3
- Tutorial video: https://www.youtube.com/watch?v=RUnmuAvYsqM
