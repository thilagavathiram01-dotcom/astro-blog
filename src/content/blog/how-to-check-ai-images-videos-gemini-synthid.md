---
title: "How to Check AI Images and Videos with Gemini SynthID"
description: "Practical guide to verify if an image or video was created or edited by Google AI using SynthID watermark detection in the Gemini app."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1609813744174-a0df83d477fe?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "security"]
noindex: false
---

AI-generated images and short videos now appear everywhere. Google built SynthID as an invisible watermark that marks content created or edited by its AI tools. You can check for that mark directly inside the Gemini app.

This guide shows the exact steps, what the results mean, and the limits you need to know.

## What SynthID does

SynthID embeds a digital watermark into the pixels of images, the frames of video, and the waveform of audio at the moment of generation. The mark is designed to survive common changes such as cropping, compression, and color adjustments.

Google has applied it to more than 180 billion images and videos plus hundreds of thousands of years of audio. The Gemini app can scan for this mark on files you upload.

A positive result means Google AI created or edited all or part of the file. A negative result only means no Google SynthID mark was found. Content from other AI systems can still be present.

![Person holding a magnifying glass at night](https://images.unsplash.com/photo-1609813744174-a0df83d477fe?auto=format&fit=crop&w=800&q=80)

## How to check an image or video in Gemini

You need a personal Google account or an eligible Workspace account. Use the latest version of the Gemini app or go to gemini.google.com on a computer.

1. Open Gemini and sign in.
2. Tap or click the add-files button (the plus icon).
3. Upload one file from your device, Google Photos, or Google Drive. Drive uploads require Keep Activity turned on and Google Workspace connected to Gemini Apps.
4. Type a clear question such as:
   - "Was this image created or edited by Google AI?"
   - "Is this AI-generated?"
   - You can also type `@synthid` to start the check.
5. Send the message and wait for the reply.

Check only one file at a time. Keep images under 100 MB. Videos must be shorter than 90 seconds. Audio files must be shorter than one hour.

For the best accuracy on screenshots, crop tightly around the media and avoid collages of multiple images.

## What the results mean

Gemini returns one of three outcomes:

- **SynthID detected**: All or part of the image or video was created or edited by Google AI models. For video, Gemini often notes which segments contain the mark in the visuals or the audio track.
- **SynthID not detected**: The file was not created or edited by Google AI. It may still come from another AI system.
- **Unclear**: The check could not decide. Common reasons include very simple content, very small edits, or heavy compression that degraded the watermark.

Gemini can also surface Content Credentials (C2PA) when present. These act like a digital passport that records origin and edit history for both AI and non-AI content. Content Credentials verification currently works on the web and in the Android Gemini app.

A detected mark is evidence about how the file was made. It does not prove whether the event shown actually happened or who created the content.

![Laptop with magnifying glass on the keyboard](https://images.unsplash.com/photo-1642413598020-7cbd6c54b4b9?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/hzkG07u8ITU"
    title="Verify Google AI-generated videos in the Gemini app"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Daily limits and practical tips

Google applies rolling 24-hour quotas in the Gemini app:

- About 10 image checks
- About 10 video checks (up to 5 minutes of video total)
- About 10 audio checks (up to 3 hours of audio total)

If you hit the limit, Gemini notifies you. Plan checks for the most important files.

Always work from the original file when possible. Screenshots and re-saves can weaken the watermark. For long videos, trim the segment you care about before uploading.

You can also use the standalone SynthID Detector at synthid.com. That portal checks content from Google and partners including OpenAI, NVIDIA, Kakao, and Apple. Gemini itself currently recognizes only Google AI marks.

If you build Android apps that call Gemini models, see our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Other verification methods

Combine SynthID checks with additional signals:

- Reverse image search in Google Images or Lens to find earlier copies.
- Look for visual artifacts such as garbled text, inconsistent hands, or mismatched lighting.
- Check metadata or Content Credentials on the original file.
- Use Circle to Search or Gemini in Chrome on supported devices for quick in-context checks.

No single method is perfect. A missing SynthID mark never proves a file is authentic.

## Conclusion

Checking an image or short video for a Google SynthID watermark takes less than a minute in the Gemini app. Upload the file, ask whether Google AI created or edited it, and read the result carefully.

Remember the limits: roughly ten checks per day for each media type, one file at a time, and a negative result only rules out Google AI. Pair the check with source tracing and other signals when the stakes are high.

The feature is available to signed-in users today on the web and in the Gemini mobile apps.

**Sources**

- Google Support: Verify AI-generated images, videos, and audio (Gemini Apps Help)
- Blog.google: The Gemini app gets new image verification features (November 20, 2025)
- Blog.google: Google expands SynthID Detector for AI content (October 7, 2026)
- Google DeepMind: SynthID technology page
