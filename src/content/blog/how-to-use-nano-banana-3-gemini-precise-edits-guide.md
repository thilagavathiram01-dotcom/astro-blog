---
title: "How to Use Nano Banana 3 in Gemini for Precise Image Edits"
description: "Step-by-step guide to Nano Banana 3 in the Gemini app: create images, edit specific objects, use transparent backgrounds, and save custom styles."
pubDate: 2026-12-27T10:30:00
heroImage: "https://images.unsplash.com/photo-1762769210108-379db88854ef?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Nano Banana 3 arrived in the Gemini app on 8 December 2026 and changed how people edit images. You can now select one object, change only that part, and leave the rest of the scene untouched. The same model also generates transparent backgrounds and lets you save reusable styles.

This guide shows the exact steps to create and edit images with Nano Banana 3 in Gemini on web or mobile. All features come from Google’s official announcement and the redesigned image experience in the app.

![Person holding a modern smartphone with multiple cameras](https://images.unsplash.com/photo-1762769210108-379db88854ef?auto=format&fit=crop&w=800&q=80)

## What Nano Banana 3 Adds to Gemini

Nano Banana 3 is Google’s image model that understands individual objects inside a picture. You can tap, doodle, or describe an object and edit only that region. The model also supports transparent backgrounds, better multi-turn consistency, improved text rendering, and character consistency across multiple generations.

Free Gemini users aged 18 and older can generate up to four images per prompt. Google AI Pro and Ultra subscribers can generate up to ten. All outputs include SynthID watermarks and C2PA Content Credentials.

Developers who want to call the same model from Android apps can follow the [Firebase AI Logic integration guide](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Open the Image Experience

1. Go to gemini.google.com or open the Gemini app and sign in with a Google account.
2. Open the left sidebar (or the menu on mobile).
3. Tap **Images**.

You land in a gallery that shows templates and styles. You can start from a template or type your own prompt in the box at the bottom. On mobile, update the Gemini app first so the latest editor appears.

## Generate Images from a Prompt

Type a clear description. Include the subject, setting, style, and any text you want rendered. Example: “A ceramic coffee mug on a wooden table, soft natural light, 16:9, product photography.”

You can ask for multiple versions in one go. Free users receive up to four images; Pro and Ultra users receive up to ten. Gemini places them side by side so you can compare layouts and angles immediately.

Select an image to open the editor. From there you can continue with precise edits instead of regenerating the whole picture.

![Hands holding a smartphone taking a landscape photo](https://images.unsplash.com/photo-1731321096310-7deedea00191?auto=format&fit=crop&w=800&q=80)

## Edit Specific Objects with Select

The Select tool is the main upgrade. Open any generated or uploaded image and choose **Select**. Gemini scans the image and highlights individual objects.

Tap the object you want to change. Then type a short instruction in the describe box or use the toolbar. Examples that keep the rest of the scene intact:

- Change the mug color to matte black.
- Recolor the shirt with hex code #E62429.
- Replace the background plant with a different species.

The model isolates the pixel boundaries so only the selected region changes. You can also doodle or describe the object in text if a tap is not precise enough.

## Use Erase, Resize, and Transparent Backgrounds

**Erase** lets you brush over an unwanted element. Gemini removes it and fills the area so the rest of the image stays consistent.

**Resize** changes the aspect ratio. Switch a 16:9 result to 9:16 for Stories or to a square without regenerating from scratch.

For transparent backgrounds, add the phrase “with a transparent background” to your prompt or request it in the editor. The download arrives as a PNG suitable for stickers, icons, or design assets. Free users can create these; higher plans unlock additional resolution options.

## Build and Apply Custom Styles

Open the Library section and choose Styles. Upload reference images or set preferred colors and fonts, then name the style.

In any later prompt type `@stylename` or `@mybrand`. Gemini applies the saved look to new generations or edits. You can share styles with others or use the pre-populated styles in the gallery.

This removes the need to retype the same aesthetic instructions every time.

## Practical Tips

Keep instructions short and specific when you edit one object. Long prompts can still work, but the Select tool responds best to clear, single-change requests.

Check faces and text after multi-turn edits. Nano Banana 3 improves consistency, yet complex scenes benefit from a quick visual review.

Update the Gemini app on Android or iOS if the Images tab or editor tools are missing. The rollout continues, so some accounts see the full set of tools a day or two later.

All images carry an invisible SynthID watermark. You can verify origin in the Gemini app, Google Search, or the SynthID Detector site.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RUnmuAvYsqM"
    title="How to Use Nano Banana 3 in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Nano Banana 3 turns the Gemini app into a practical image editor. You generate options, select individual objects, apply precise changes, export transparent PNGs, and reuse custom styles—all without leaving the conversation.

Open the Images tab, start with a template or a clear prompt, and use Select for the first targeted edit. The same workflow works on the web and in the mobile apps once the update reaches your account.

## Sources

- Google Blog: Introducing Nano Banana 3 — https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Google Blog: Nano Banana 3 and the new image experience in Gemini — https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/
- Gemini app image generation overview — https://gemini.google/overview/image-generation/
- SynthID — https://deepmind.google/models/synthid/
