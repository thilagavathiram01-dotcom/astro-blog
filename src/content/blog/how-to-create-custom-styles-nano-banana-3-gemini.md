---
title: "How to Create Custom Styles with Nano Banana 3 in Gemini"
description: "Step-by-step guide to building reusable custom styles in Nano Banana 3 using reference images, colors, fonts, and @mentions in the Gemini app."
pubDate: 2026-12-09T10:00:00
heroImage: "https://images.unsplash.com/photo-1716471330463-f475b00f0506?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. The update pairs the new image model with a redesigned experience in the Gemini app that includes a gallery and custom styles.<grok type="render_inline_citation" citation_id="141" />

Custom styles let you save a look once and apply it later without rewriting the same description every time. You upload reference images or store preferred colors and fonts, then call the style with an @mention such as @mybrand or @stylename. The feature works for new generations and edits across invites, social posts, flyers, and slide decks. You can also share styles with others or use ones co-created with artists including Don Toliver, Shawna X, Katharine T Jacobs, Studio Brasch, and Bruna Bismara.<grok type="render_inline_citation" citation_id="141" />

This guide shows how to create and reuse a custom style. All Gemini users aged 18 and older have access, though generation limits depend on your plan. Outputs carry a SynthID watermark and C2PA Content Credentials.<grok type="render_inline_citation" citation_id="141" />

## Why Custom Styles Matter

Previous Nano Banana versions already improved consistency, but users still retyped aesthetic details for every image. Custom styles fix that by storing the look as a reusable tag. The same style can keep brand colors, typefaces, and overall mood consistent across a set of assets.

For earlier context on Nano Banana tools in Gemini, see our guide to [Nano Banana 2.1 in the Gemini app](/blog/how-to-use-nano-banana-2-1-gemini-app/).

![Designer desk with color samples and keyboard](https://images.unsplash.com/photo-1716471330463-f475b00f0506?auto=format&fit=crop&w=800&q=80)

## How to Create a Custom Style

Open the Gemini app or gemini.google.com and go to the image tools. The redesigned gallery and style options appear when you start a new image or edit an existing one.

1. Start a new image creation or open the style builder. Google provides a direct path at gemini.google.com/library/styles/create for building a style.
2. Upload a few reference images that show the look you want. These can be past brand assets, mood boards, or example outputs. A small set of clear references works better than many conflicting ones.
3. Add preferred colors (HEX codes work well for exact matches) and fonts. Nano Banana 3 supports naming a font or supplying a hex value for recoloring objects and text.
4. Name the style something short and memorable, such as mybrand, springcampaign, or studioflat. Avoid spaces so the @mention stays clean.
5. Save the style. Gemini stores it for later use in your account.

Once saved, the style appears in your library. You can also browse pre-populated styles and artist-created options in the gallery without building your own.<grok type="render_inline_citation" citation_id="141" />

## Apply the Style with an @mention

After the style exists, you call it inside a prompt.

- Type a normal description of the image or edit you want.
- Add the tag at the end or where it fits, for example: “Create a social post announcing the new product launch @mybrand” or “Edit this flyer to use the spring palette @springcampaign”.
- Gemini applies the stored references, colors, and fonts across the result.

You can generate up to four images at once from one prompt (up to ten for Google AI Pro and Ultra subscribers) so you can compare variations side by side. The style stays consistent across those variants.<grok type="render_inline_citation" citation_id="141" />

The same @mention works on edits. Select an object in the new immersive editor, then prompt a change while referencing the style. The rest of the scene stays intact while the selected element updates to match the saved look.

## Brand and Team Use Cases

Small businesses and creators use the feature for repeatable content. A café can store its menu colors and logo treatment as @cafebrand, then generate weekly specials, Instagram stories, and table cards that stay on-brand. A freelancer can share a client style so both parties generate matching assets without emailing style guides each time.

Artist-co-created styles offer ready-made starting points. You can try one from the gallery, then build your own variation by uploading additional references on top of it. Sharing works for collaborators: send the style so teammates or clients can apply it in their own Gemini sessions.

Transparent backgrounds and object-level edits pair well with custom styles. Generate a sticker or icon on a clear background, then apply the style for consistent color and type. Or isolate a product in a photo and recolor it to an exact hex while the background and other elements stay fixed.<grok type="render_inline_citation" citation_id="146" />

![Person drawing a logo on a tablet](https://images.unsplash.com/photo-1748326650737-33500fdfda30?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Start with three to five strong reference images that share the same lighting, composition style, and color balance. Mixed references can dilute the look.
- Name styles clearly and keep a short list. Too many similar tags become hard to remember.
- Test the style on both new generations and edits. Multi-turn consistency is stronger in Nano Banana 3, so iterative refinements hold up better than in earlier versions.
- Combine with the gallery templates when you need a layout starting point, then layer your custom style on top.
- For exact brand colors, supply the HEX code in the style or in the prompt. The model handles named fonts and hex recoloring more reliably than pure text descriptions.
- Check limits if you generate many variants. Free accounts have tighter caps; Pro and Ultra raise the simultaneous generation count to ten.

The new editor also lets you select, resize, restyle, or erase individual objects. Use that after applying a style if one element needs a final tweak while the overall aesthetic stays locked.<grok type="render_inline_citation" citation_id="141" />

## Availability and Next Steps

Nano Banana 3 and the custom style tools are rolling out globally in the Gemini app starting December 8, 2026. The same model appears in Google Search, Gemini Notebook, and for subscribers in Google Pics, Docs, Slides, and Drive. Business users get access through the Gemini API and Google Flow with additional layer and SVG controls.<grok type="render_inline_citation" citation_id="151" />

Open Gemini, create one style from a few reference images and your brand colors, then generate a set of assets with the @mention. Compare the results side by side and refine the style if needed. The process replaces repeated prompting with a single reusable tag.

## Sources

- [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) — Google, December 8, 2026
- [Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — Google, December 8, 2026
- [Announcing Nano Banana 3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) — Google Cloud, December 8, 2026

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
