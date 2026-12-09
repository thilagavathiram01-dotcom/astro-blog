---
title: "How to Use Nano Banana 3 Interactive Editor in Google Flow"
description: "Isolate objects, extract layers, and use Flow Tools with Nano Banana 3 in Google Flow for precise image edits."
pubDate: 2026-12-09T14:30:00
heroImage: "https://images.unsplash.com/photo-1531493657527-6d1af0c4c593?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026 and immediately brought it into Google Flow with a new interactive image editor. Creators can now tap, drag, or prompt to isolate single objects, extract clean layers, and apply precise color or text controls without regenerating the entire scene.<grok type="render_inline_citation" citation_id="174" />

This guide walks through the exact steps to open the editor, perform targeted edits, use the new Flow Tools, and export production-ready assets. Features and advanced tools are available to Google AI Pro and Ultra subscribers on the web; the base model rolls out more widely.<grok type="render_inline_citation" citation_id="174" />

If you already edit in the Gemini app, the Flow experience adds design-tool precision on top of the same model. See the companion guide on [precise edits with Nano Banana 3 in Gemini](/blog/how-to-use-nano-banana-3-gemini-precise-edits/) for the chat-based workflow.

![Designer working on a laptop and drawing tablet](https://images.unsplash.com/photo-1572044162444-ad60f128bdea?auto=format&fit=crop&w=800&q=80)

## Open Google Flow and the Nano Banana 3 Editor

Go to [flow.google.com](https://flow.google.com/) and sign in with your Google account. Create a new project or open an existing one. Select an image you generated or uploaded, then choose the image editor option that now uses Nano Banana 3.

The editor loads with the image on the canvas. Object selection becomes available immediately. You can tap an element, scribble over it, or type a short description such as “the red jacket” to isolate it. The rest of the scene stays untouched while you edit only the selected region.<grok type="render_inline_citation" citation_id="174" />

Generate natively at 1K or 2K resolution. Upscale later up to 8K if your plan supports it. Transparent PNG export is built in, so logos and stickers come out ready for use.

## Isolate and Edit Individual Objects

Click or tap any object in the image. Nano Banana 3 uses spatial understanding to detect pixel boundaries. Adjust the selection with a quick scribble if the automatic mask needs a small correction.

Once selected, apply changes:

- Recolor with an exact hex code (for example #E62429).
- Move or resize the object; lighting and shadows update automatically.
- Replace the object with a new description while the background and other elements stay fixed.
- Extract the object onto its own layer or transparent background.

These edits hold across multiple turns. You can refine the same object several times without the surrounding composition drifting.<grok type="render_inline_citation" citation_id="171" />

Batch mode lets you apply the same isolation and edit to up to five images at once, useful for product variants or consistent character sheets.

## Extract Layers and Use Flow Tools

Layer extraction splits a flat image into separate editable pieces: subject, background, and text. The model fills in the areas that were previously hidden so each layer is clean and usable.<grok type="render_inline_citation" citation_id="174" />

Google also released eight new Flow Tools that work with Nano Banana 3. They cover:

- Layer decomposition into flexible stacks.
- Clean vector SVG extraction with live editable text.
- Complex text manipulations and typography controls.
- Style Packs for repeatable art direction.

Open the Flow Tools panel inside the editor, select the tool, and run it on the current image or selection. Results appear as new layers or downloadable assets. Pro and Ultra subscribers get the full set; basic access still includes core isolation and transparency.

![Person drawing diagrams on a tablet at a desk](https://images.unsplash.com/photo-1753715613388-7e03410b1dce?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

Start with a clear base image. High-contrast subjects separate more accurately. Use up to 14 reference images when you need consistent characters or products across multiple shots.

Name fonts and hex codes directly in prompts when the Style Packs do not match your brand. The model respects these instructions more reliably than earlier versions.

For multi-turn work, keep each prompt focused on one change. “Change only the jacket color to #6C2530 and leave everything else” produces cleaner results than long combined instructions.

Download transparent PNGs or layered SVGs when you need assets for other design tools. The outputs include SynthID watermarks and C2PA credentials for provenance.

## Conclusion

The Nano Banana 3 interactive editor in Google Flow turns image generation into a controllable design step. Isolate any object with a tap or prompt, extract clean layers, apply exact colors and text, and finish with Flow Tools for advanced workflows. The combination of spatial understanding and multi-turn consistency removes the need to regenerate entire scenes for small changes.

Open [flow.google.com](https://flow.google.com/), load an image, and try isolating one element. The rest of the canvas stays intact while you refine only what you need.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Np09kWcQXzU"
    title="Nano Banana 3: Built for creative work"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Bringing Nano Banana 3 to Google Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) — Google, 8 December 2026
- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, 8 December 2026
- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3/)
- Google Flow: [flow.google.com](https://flow.google.com/)
