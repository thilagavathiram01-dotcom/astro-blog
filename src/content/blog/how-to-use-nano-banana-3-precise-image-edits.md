---
title: "How to Use Nano Banana 3 for Precise Image Edits"
description: "Step-by-step guide to generating and editing images with Google’s Nano Banana 3 in Gemini, including object selection, transparent backgrounds, and multi-turn control."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Nano Banana 3 on December 8, 2026. It is the company’s most precise image model yet. The model isolates individual objects in a scene so you can edit one element while the rest stays intact. It also supports transparent backgrounds, consistent characters across turns, and higher-resolution outputs up to 8K in supported products.

All Gemini users aged 18 and older can access it. Free accounts generate up to four images per prompt. Google AI Pro and Ultra subscribers can request up to ten. Outputs carry an imperceptible SynthID watermark plus C2PA Content Credentials so you can verify provenance.

This guide shows how to create and edit images with Nano Banana 3 in the Gemini app and on the web.

## Open the image experience in Gemini

Go to [gemini.google.com](https://gemini.google.com) or open the Gemini app on Android or iOS. Sign in with a personal Google account. You must be 18 or older to use Nano Banana 3; younger accounts fall back to earlier models.

On the web, click the menu icon in the top left and choose Images. On mobile, look for the Images tab or the image creation option in the composer. You may see a gallery of templates and styles. Select one or start with a blank prompt.

![Artist creating digital art on a desk](https://images.unsplash.com/photo-1744686909443-eb72a54de998?auto=format&fit=crop&w=800&q=80)

## Generate images from a prompt

Describe the subject, action, setting, and style in a clear sentence. You can request multiple versions in one go. Free users receive up to four images; Pro and Ultra users receive up to ten. Compare layouts, angles, and directions side by side before you pick one.

Example prompt: “A modern kitchen poster with a yellow banana on a wooden counter, the words Open Late in bold white type, soft morning light, photorealistic.”

After the results appear, hover or tap an image and choose Download. Higher-resolution downloads may require a paid plan depending on the product.

## Edit a single object without touching the rest

Click or tap Edit on any generated image. Nano Banana 3 scans the scene and identifies objects. Select one by clicking it or describing it in the prompt box. Then give a short instruction that applies only to that object.

Useful edits include:

- Recolor an object to a specific hex code.
- Change text while keeping the font and layout.
- Remove an object and let the model fill the background.
- Adjust only one product in a multi-item scene.

Because the model understands object boundaries, the surrounding elements stay consistent. You can continue multi-turn edits in the same chat. Character faces and product details remain stable across revisions.

![Bunch of yellow bananas on a light background](https://images.unsplash.com/photo-1567789352758-9e3dc54b3ae3?auto=format&fit=crop&w=800&q=80)

## Create transparent backgrounds and stickers

Add the phrase “on a transparent background” to your prompt. Nano Banana 3 outputs a PNG with a clear background. This works for stickers, icons, logos, and design assets you want to place over other content.

In supported products you can also split a flat image into layers for the background, individual objects, and text. Export each layer on a transparent background for further editing in design tools.

## Use the model in other Google products

Nano Banana 3 is available in the Gemini app, Google Search, and Gemini Notebook for everyone 18+. Google AI Pro, Ultra, and AI Pro for Education subscribers can also use it in Google Pics and inside Google Docs, Slides, and Drive. Creatives can access additional tools in Google Flow.

Developers can call the model through the Gemini API with the ID `gemini-nano-banana-3`. It supports the same transparent-background and object-level controls in API workflows. Enterprise users access it through Gemini for business on Google Cloud at the same price as the previous Nano Banana model.

For faster coding and agent work that pairs with image generation, see our guide on [using Gemini Helium for high-volume tasks](/blog/gemini-helium-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Yi4oCQBBYg4"
    title="Introducing Nano Banana 3 and a fresh new image experience in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

Write prompts that name the subject first, then the action, location, and style. Put any text you want rendered inside quotation marks so the model treats it as exact copy.

Select one object at a time when editing. Short, specific instructions outperform long lists of changes. Iterate in the same conversation so the model keeps context about prior edits.

Check the age and plan limits for your account. Image generation and editing features require users to be 18 or older. Free-tier limits on the number of images per prompt apply across the Gemini app.

## Conclusion

Nano Banana 3 gives precise object-level control and transparent backgrounds inside the familiar Gemini interface. Open the Images section, generate a few versions, select one object, and edit only that part. The model keeps the rest of the scene stable across turns.

Start with a simple prompt today on gemini.google.com. Download the result, test a transparent background, and iterate until the image matches what you need.

**Sources**

- Blog.google: Introducing Nano Banana 3 and a fresh new image experience in Gemini (December 8, 2026)
- Blog.google: Nano Banana 3 brings precise creative control to your images (December 8, 2026)
- Google DeepMind: Nano Banana 3 model page
- Official Google Gemini YouTube channel: Introducing Nano Banana 3 video
