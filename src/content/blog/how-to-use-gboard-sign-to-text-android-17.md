---
title: "How to Use Gboard Sign-to-Text for ASL on Android 17"
description: "Enable and use Gboard sign-to-text to translate American Sign Language to English in real time on Android 17 phones with Gemini Intelligence."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1763810021881-49b45b0717d5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "how-to", "tutorials", "gemini"]
noindex: false
---

Google expanded Gboard’s sign-to-text feature in the December 2026 Android Drop. You can now sign in American Sign Language (ASL) in front of your phone’s camera and watch English text appear in any app that uses Gboard.

The feature first arrived on the Pixel 11 series earlier in 2026. It now reaches select Motorola, Samsung, and additional Pixel phones that run Android 17 with Gemini Intelligence. This guide walks through the exact requirements, setup steps, and everyday use.

## Check Device Requirements

Sign-to-text needs four things to work:

- An eligible Pixel, Samsung, or Motorola phone
- Android 17
- Gemini Intelligence enabled
- The latest version of the Gboard app

Google has not published a full model list. Pixel 11 series devices support it. Recent Samsung models with Gemini Intelligence (including the Galaxy S26 series and current foldables) and select Motorola phones such as the Signature 27 are expected to receive it. The most reliable check is simply to update Gboard and look for the Sign-to-text option in the toolbar.

You also need to set your Gboard keyboard language to English (United States) or English (Canada). Other languages are not supported for this feature yet.

![Hands interacting with a smartphone on a desk](https://images.unsplash.com/photo-1761311984562-6d00f287a195?auto=format&fit=crop&w=800&q=80)

## Set Up Sign-to-Text in Gboard

Follow these steps to enable the feature:

1. Open the Play Store and update Gboard to the latest version.
2. Confirm your phone is running Android 17 (Settings > System > System update).
3. Open any text field so Gboard appears.
4. Tap the three-dot menu or the toolbar and look for Sign-to-text. If it is missing, open the menu, choose Sign-to-text, then tap Edit and drag the icon onto the toolbar for faster access next time.
5. Tap Sign-to-text. Grant camera permission when the system asks.
6. Position the front camera so it can clearly see your hands, upper body, and face. Good lighting and a stable phone help the model track your movements.

Once the camera preview is active, begin signing. Words appear in the text field as you sign. Move your hands out of the camera view to finish a phrase. Tap Sign-to-text again to return to the normal keyboard.

The feature supports one-handed and two-handed ASL as well as fingerspelling. Facial expressions and body posture contribute to grammar and tone, which is why the camera needs a clear view of more than just the hands.

## How the Technology Works

Sign-to-text is powered by Google DeepMind’s SL2T (Sign Language to Text) model. An on-device model (MediaPipe Holistic) extracts pose landmarks—points on the hands, face, and upper body—from the camera feed. Only these geometric coordinates are sent to the server for translation. The original video is discarded immediately and is never stored or used for training.

This design keeps raw video on the device while still allowing real-time English text output. Google developed the feature in partnership with the Deaf and hard-of-hearing community. It currently supports ASL to English only. Additional sign languages are planned for future releases.

You can use the transcribed text in messaging apps, search fields, notes, email, or anywhere else Gboard accepts input. It also integrates with Live Transcribe for conversation scenarios.

## Practical Tips for Better Results

- Hold the phone at a comfortable distance so both hands and your face stay in frame.
- Use even indoor lighting; strong backlighting can reduce tracking accuracy.
- Sign at a natural pace. Extremely rapid or incomplete signs are harder to recognize.
- If the icon does not appear after updating, force-stop Gboard, clear its cache, and reopen a text field.
- Confirm Gemini Intelligence is active on your device. On some Samsung and Motorola phones this requires a recent system update or a specific software package.

The same December Android Drop that expanded sign-to-text also brought other accessibility and personalization tools. For details on custom colors, Auracast voice broadcast, and hearing-aid controls that arrived with the Android 17 December update, see our guide to the [Android 17 December Update features](/blog/android-17-december-update-color-auracast-guide/).

![Person holding a smartphone in front of a keyboard](https://images.unsplash.com/photo-1681826292838-c37fbd22263a?auto=format&fit=crop&w=800&q=80)

## Watch Sign-to-Text in Action

This short demonstration from Made by Google shows the feature translating ASL into text on a Pixel device. The same workflow now applies to other supported Android 17 phones.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XOr2FvdoFTY"
    title="Translate American Sign Language with Google Sign-to-Text | #MadeByGoogle2026"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gboard sign-to-text turns a supported Android 17 phone into a practical ASL-to-English input method. After you update Gboard, set the keyboard language, and grant camera access, you can sign directly into any text field. The privacy model extracts only pose landmarks, so raw video never leaves the device.

Check your phone’s eligibility by looking for the Sign-to-text icon after updating Gboard. If it appears, the feature is ready to use for messaging, searching, and everyday writing tasks.

## Sources

- [December Android Drop 2026 – Google Blog](https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/)
- [Putting sign language AI into users’ hands – Google DeepMind](https://deepmind.google/blog/putting-sign-language-ai-into-users-hands/)
- [Introducing Sign-to-Text on Gboard & Live Transcribe – Google Accessibility Community](https://support.google.com/accessibility/thread/462599507/introducing-sign-to-text-on-gboard-live-transcribe)
