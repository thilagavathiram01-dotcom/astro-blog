---
title: "How to Build Custom Styles with Nano Banana 3 in Gemini"
description: "Step-by-step guide to create, save, and apply custom styles with Nano Banana 3 in the Gemini app for consistent image generation and editing."
pubDate: 2026-12-13T15:00:00
heroImage: "https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "ai"]
noindex: false
---

Nano Banana 3 arrived on December 8, 2026, with precise object isolation, transparent backgrounds, and stronger multi-turn consistency. One practical addition for everyday creators is the ability to build and reuse custom styles inside the Gemini app. You upload reference images or save colors and fonts once, then call the style with an @mention in later prompts. The result stays closer to your brand or preferred look without rewriting the same aesthetic description every time.<grok type="render_inline_citation" citation_id="169" />

This guide walks through the exact workflow in the Gemini app. It covers opening the redesigned image experience, creating a style, applying it, and combining it with the new editor tools. Limits and availability depend on your Google account and plan; free users can access the core features while Google AI Pro and Ultra subscribers receive higher generation limits.

![Person working on a laptop with design tools open](https://images.unsplash.com/photo-1558655146-d09347e92766?auto=format&fit=crop&w=800&q=80)

## Open the image experience in Gemini

Sign in at gemini.google.com or open the Gemini app on Android or iOS. Navigate to the Images section from the sidebar or the dedicated gallery entry. Nano Banana 3 is the default image model for users 18 and older. The gallery offers templates and styles you can apply immediately if you prefer not to start from a blank prompt.<grok type="render_inline_citation" citation_id="169" />

You can generate up to four images at once on the free tier (up to ten for Google AI Pro and Ultra). This side-by-side comparison helps you pick the strongest direction before you invest time in editing.

## Create a custom style

A custom style locks in colors, fonts, reference imagery, or an overall aesthetic so later prompts inherit those traits. Google’s documentation describes the process as uploading a few reference images or saving favorite colors and fonts, then naming the style for later @mention use.<grok type="render_inline_citation" citation_id="169" />

1. In the Gemini image interface, locate the styles or library area (often under Images or a dedicated Styles entry).
2. Choose the option to create a new style.
3. Upload two to several reference images that show the look you want (product photos, brand mockups, color swatches, or typography examples).
4. Optionally note specific hex colors or font names you want preserved.
5. Give the style a short, memorable name such as @mybrand or @eventlook.
6. Save the style. Gemini stores it for reuse across sessions.

Once saved, you can share the style with others if the interface offers that option. Pre-populated styles and artist-collaborated examples also appear in the gallery for quick testing.<grok type="render_inline_citation" citation_id="169" />

## Apply the style to new or existing images

Open a new prompt or load an image you want to edit. In the prompt field type your request and include the style tag, for example: “Create a social post announcing the product launch @mybrand” or “Restyle this photo of the event stage @eventlook.” Gemini applies the saved aesthetic while still following the rest of your instructions.

The model’s improved spatial understanding keeps surrounding elements intact when you later isolate and edit a single object. After generation, open the immersive editor to select objects by tap, doodle, or description. You can recolor with an exact hex code, change text, or export a transparent background without regenerating the full scene.<grok type="render_inline_citation" citation_id="180" />

![Abstract colorful design elements on a screen](https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=800&q=80)

## Combine styles with precise editing tools

Nano Banana 3 identifies pixel boundaries of objects so edits stay local. After applying a custom style:

- Tap or describe an object to isolate it, then request a color change, size adjustment, or removal.
- Ask for a transparent background when you need stickers or assets for slides.
- Request layered output (available in supported flows) so text and objects separate cleanly.
- Iterate in the same conversation; multi-turn consistency holds character and style details better than earlier models.<grok type="render_inline_citation" citation_id="180" />

For developers or higher-volume work, the same model is available via the Gemini API and Google AI Studio, where you can attach reference images programmatically and request transparent or layered outputs. The Gemini app path is the fastest for most users who want visual feedback and gallery inspiration.

## Practical tips for better results

- Start with three to five strong reference images that share lighting, color temperature, and composition rules rather than mixing unrelated looks.
- Name styles clearly and test them with short prompts first so you can refine the saved version before large batches.
- Use the side-by-side generation option to compare style application across slight prompt variations.
- Check SynthID watermarks and C2PA credentials on outputs if you need to verify origin later; every image generated or edited in Gemini carries these markers.<grok type="render_inline_citation" citation_id="180" />
- Watch your plan limits. Free accounts receive a usable daily allocation; Pro and Ultra increase concurrent generations and higher-resolution options.
- If a style drifts on complex scenes, add one more reference image that shows the failing element and re-save.

Availability rolls out globally. Exact interface labels and generation caps can vary by region and account age. Confirm you are signed in with an eligible Google account before expecting the full gallery and style tools.

## Conclusion

Custom styles turn Nano Banana 3 from a one-off generator into a reusable creative system inside Gemini. You define the look once with references or saved colors and fonts, then apply it with a simple @mention while still using the model’s object-level editing and transparent exports. The workflow fits social posts, product visuals, event graphics, and iterative brand work without constant re-prompting.

Start by creating one style from existing brand assets, generate a small set of variations, and open the editor for final adjustments. For a broader walkthrough of object isolation and basic generation, see the earlier guide on [using Nano Banana 3 in the Gemini app](/blog/how-to-use-nano-banana-3-gemini-app/). Official details remain on the Google blog posts linked below.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Introducing Nano Banana 3 and a fresh new image experience in Gemini (blog.google, December 8, 2026)
- Nano Banana 3 brings precise creative control to your images (blog.google, December 8, 2026)
- How to Use Nano Banana 3 (Kevin Stratvert, YouTube)
- Gemini app image generation overview (gemini.google)
