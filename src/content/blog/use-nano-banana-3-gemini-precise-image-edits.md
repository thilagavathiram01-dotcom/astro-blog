---
title: "How to Use Nano Banana 3 in Gemini for Precise Image Edits"
description: "Step-by-step guide to Nano Banana 3 in Gemini. Create images, edit single objects, make transparent PNGs, and build custom styles."
pubDate: 2026-12-10T16:30:00
heroImage: "https://images.unsplash.com/photo-1566393028639-d108a42c46a7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "how-to", "tutorials", "ai", "google"]
noindex: false
---

Google released Nano Banana 3 on 8 December 2026. It is the company’s most precise image model yet. You can isolate any object, change only that part, and leave the rest of the scene untouched. Transparent backgrounds, better character consistency, and multi-turn edits all come standard.

This guide shows exactly how to start in the Gemini app, generate images, edit objects, create stickers, and save reusable styles. All steps use official features that are rolling out now for users 18 and older.

## What Nano Banana 3 Adds

Earlier models often altered more of an image than you asked. Nano Banana 3 understands individual objects and their boundaries. A tap, a doodle, or a short description isolates one element. The rest of the composition stays fixed.

Key improvements include:

- Object-level isolation and editing
- Native transparent PNG output
- Exact hex colour and font control
- Stronger multi-turn and character consistency
- Higher visual quality with options to upscale to 4K and 8K

Every image carries an invisible SynthID watermark and C2PA credentials so you can verify its origin later in Gemini or Google Search.

![Yellow bananas on a white background](https://images.unsplash.com/photo-1566393028639-d108a42c46a7?auto=format&fit=crop&w=800&q=80)

## Start in the Gemini App

Open gemini.google.com or the Gemini mobile app and sign in with a Google account. You must be 18 or older. Look for the new Images section in the sidebar or the “Nano Banana 3 is here” banner.

Free accounts can generate up to four images per prompt. Google AI Pro and Ultra subscribers can generate up to ten. Limits vary by region and account, but the model is the default for image work once the rollout reaches you.

Click Images or use the plus button in the prompt box and choose Create image. You can also upload an existing photo to edit it.

## Generate Your First Image

Type a clear prompt. Include the subject, setting, style, and any text you want rendered. Put exact wording in quotation marks for cleaner results.

Example prompt:

“Create a poster for a weekend coffee shop. Bright yellow text that says ‘Fresh Daily’ on a wooden counter with a steaming cup. Photorealistic lighting.”

Press enter. Gemini returns one or more versions. Hover over a result and download the full size if you like it. You can immediately ask for changes in the same chat: “Make the cup larger and shift the text to the left.”

The model keeps the overall composition stable across turns while applying your new instructions.

## Edit One Object Only

This is the biggest practical upgrade. After an image appears, click it to open the editor. The left toolbar shows tools such as Select, Describe, Restyle, Resize, and Erase.

1. Click Select.
2. Tap or click and hold on the object you want to change (a product, a person, a background element).
3. Gemini highlights the boundaries.
4. Type what you want: “Change the jacket to navy blue #0A2540” or “Remove the plant in the corner.”

Only the selected area updates. Lighting and surrounding details adjust automatically so the edit looks natural. You can also drag objects to new positions; the model fills the space they leave.

For colour accuracy, name the exact hex code. For text, name a font if you have a preference. Results are more reliable than earlier models.

![Colorful laptop screen on a desk](https://images.unsplash.com/photo-1603302576837-37561b2e2302?auto=format&fit=crop&w=800&q=80)

## Create Transparent Images and Stickers

Add “on a transparent background” to any prompt, or ask after an image is generated. Nano Banana 3 outputs a PNG with a real alpha channel. Soft edges such as hair, glass, or smoke stay partially transparent instead of getting a hard cut-out.

This works for logos, icons, product cut-outs, and stickers. Download the PNG and drop it straight into slides, documents, or design tools. No external background remover is required.

## Build and Reuse Custom Styles

If you have a consistent brand look, save it once. In the image workspace, upload a few reference images, pick colours and fonts, then save the style. Give it a short name.

Later, type @yourstylename in any new prompt. Gemini applies the look to fresh generations or edits. You can share styles with teammates. Pre-built gallery templates and styles co-created with artists are also available.

This removes the need to retype long aesthetic descriptions every time.

## Practical Tips for Better Results

Keep each instruction focused. One clear change per turn usually beats a long list. Upload a reference photo when you need to edit an existing image rather than describing it from scratch.

For product shots or characters that must stay consistent, generate a base image first, then edit it across several turns. The model holds identity better than previous versions.

If text looks off, put the exact words in quotation marks and name a font. Check the result and ask for a small adjustment if needed.

Upscaling to higher resolutions is available depending on your plan and the surface (Gemini, Google Pics, Flow, or the API). Start at 1K or 2K for speed, then upscale the version you keep.

Watch this short walkthrough that demonstrates the new editor and style features in action:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3 in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Where Else You Can Use It

The same model is rolling out in Google Search, Gemini Notebook, Google Pics (for Pro and Ultra subscribers), Google Docs, Slides, and Drive. Creatives can use it inside Google Flow with extra tools. Developers access it via the Gemini API in Google AI Studio under the model name gemini-nano-banana-3. Pricing for the API remains the same as the previous Nano Banana version.

Integrations are also appearing in Adobe, Figma Weave, Comfy, and other creative tools.

If you already work with Gemini models on Android, the same principles apply. See our earlier guide on [adding Gemini 4 models to Android apps with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for related setup steps.

## Conclusion

Nano Banana 3 removes the most common frustration with AI image tools: accidental changes to parts of the picture you wanted to keep. Precise object selection, transparent output, and reusable styles make it practical for everyday posts, product visuals, stickers, and design drafts.

Open Gemini today, try the Images section, and run a short test. Generate one image, isolate one object, and make a single targeted change. The difference is immediate.

Sources:

- [Google DeepMind: Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [Gemini app: Nano Banana 3 image experience](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- [Google Cloud: Developer guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)
