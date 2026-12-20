---
title: "Add Gemini Nano Banana 3 Image Gen to Android Apps"
description: "Step-by-step Kotlin guide to generate and edit images with Gemini Nano Banana 3 using Firebase AI Logic on Android."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "firebase", "android", "tutorials", "how-to", "ai"]
noindex: false
---

Android developers can now generate and edit high-quality images directly in apps with Gemini Nano Banana 3. Google released the model on 8 December 2026 and added support in Firebase AI Logic shortly after. The model produces sharper outputs, better text rendering, and multi-turn consistency than earlier Nano Banana versions.

This guide shows how to initialize the model, generate an image from a text prompt, and edit an existing image in a Kotlin Android app. All steps use official Firebase AI Logic SDK patterns.

![Android phone showing code on screen](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## What Nano Banana 3 Offers for Apps

Gemini Nano Banana 3 (model ID `gemini-nano-banana-3`) is the flagship image generation model available through Firebase AI Logic. It accepts text-only prompts or text plus one or more images. You configure the response modality to IMAGE so the model returns a bitmap.

Key improvements include higher visual fidelity at 1K and 2K resolutions (with upscaling options), precise object isolation for targeted edits, transparent background support, and stronger character consistency across multi-turn conversations. Outputs default to JPEG. Earlier Nano Banana models defaulted to PNG.

The model requires billing. Firebase App Check is enforced automatically for production requests. For local testing you register a debug token.

If you are new to Firebase AI Logic on Android, start with the [setup guide for Firebase and Google AI Studio](/blog/add-firebase-to-android-apps-google-ai-studio/).

## Prerequisites and Dependencies

Create a Firebase project and enable the Gemini Developer API. Add your Android app in the Firebase console and download the `google-services.json` file. Place it in the app module.

In your module-level `build.gradle.kts` add the Firebase BoM and the AI Logic library:

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:35.3.0"))
    implementation("com.google.firebase:firebase-ai")
    implementation("com.google.firebase:firebase-appcheck-debug")
}
```

For debug builds install the App Check debug provider so local requests succeed while App Check remains enforced in production:

```kotlin
Firebase.appCheck.installAppCheckProviderFactory(
    DebugAppCheckProviderFactory.getInstance()
)
```

Run the app once and copy the debug token from logcat. Register it under App Check > Manage debug tokens in the Firebase console.

## Initialize the Generative Model

Create a `GenerativeModel` that points to `gemini-nano-banana-3` and sets the response modality to IMAGE. This tells the model to return image data instead of (or in addition to) text.

```kotlin
val model = Firebase.ai(backend = GenerativeBackend.googleAI())
    .generativeModel(
        modelName = "gemini-nano-banana-3",
        generationConfig = generationConfig {
            responseModalities = listOf(ResponseModality.IMAGE)
        }
    )
```

You can also include TEXT if you want interleaved text and image output in the same response. For pure image generation omit TEXT.

## Generate an Image from Text

Call `generateContent` with a plain text prompt. The response contains an `ImagePart` whose `image` property is an Android `Bitmap`.

```kotlin
suspend fun generateImage(prompt: String): Bitmap? {
    val response = model.generateContent(prompt)
    return response.candidates.firstOrNull()
        ?.content
        ?.parts
        ?.filterIsInstance<ImagePart>()
        ?.firstOrNull()
        ?.image
}

// Usage
val bitmap = generateImage(
    "A clean product photo of a ceramic coffee mug on a wooden table, soft natural light, 16:9"
)
```

The default resolution is 1K. Aspect ratio defaults to 16:9 or follows the prompt. Display the bitmap in an `Image` composable or `ImageView` as usual.

![Abstract visualization of AI neural network](https://images.unsplash.com/photo-1664448007527-2c49742dbb24?auto=format&fit=crop&w=800&q=80)

## Edit an Existing Image

Pass both a Bitmap and a text instruction. The model applies the edit while preserving the rest of the scene when possible.

```kotlin
suspend fun editImage(source: Bitmap, instruction: String): Bitmap? {
    val response = model.generateContent(
        content {
            image(source)
            text(instruction)
        }
    )
    return response.candidates.firstOrNull()
        ?.content
        ?.parts
        ?.filterIsInstance<ImagePart>()
        ?.firstOrNull()
        ?.image
}

// Usage
val edited = editImage(
    originalBitmap,
    "Change the mug color to matte black and add a subtle shadow"
)
```

Multi-turn editing works by starting a chat session and sending follow-up instructions that reference previous images. The model maintains consistency better than earlier versions.

## Practical Tips

Keep prompts specific. Include style, lighting, composition, and any text you want rendered. Nano Banana 3 improves text rendering, but very long strings still benefit from clear wording.

Test with App Check debug tokens during development. Production builds must use a real attestation provider (Play Integrity or DeviceCheck).

Monitor usage. Image generation is billed. Firebase spend caps help prevent unexpected costs.

Handle null or blocked responses. The model may refuse certain prompts. Check `response.promptFeedback` or candidate finish reasons.

For hybrid on-device and cloud inference, explore the experimental hybrid APIs if your use case allows falling back to Gemini Nano when available.

## Conclusion

Gemini Nano Banana 3 brings production-ready image generation and precise editing into Android apps through Firebase AI Logic. The initialization and call pattern matches other Gemini models; the main differences are the model name and the IMAGE response modality.

Add the dependency, initialize the model, and start generating or editing bitmaps from user prompts. Test thoroughly with debug tokens, then ship with App Check enabled.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/U-h2B8L5haQ"
    title="Introducing Nano Banana 3: What’s new in image generation"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Firebase AI Logic: Generate & edit images using Gemini Nano Banana — https://firebase.google.com/docs/ai-logic/generate-images-gemini
- Android Developers: Gemini Developer API — https://developer.android.com/ai/gemini/developer-api
- Google Blog: Introducing Nano Banana 3 — https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- Firebase models documentation — https://firebase.google.com/docs/ai-logic/models
