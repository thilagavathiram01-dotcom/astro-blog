---
title: "How to Check C2PA Credentials in SynthID Detector"
description: "Step-by-step guide to using the updated SynthID Detector for C2PA Content Credentials and SynthID watermarks on images, video, and audio."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1586769852836-bc069f19e1b6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

On December 10, 2026, Google updated SynthID Detector so one upload checks both imperceptible SynthID watermarks and C2PA Content Credentials. The tool now covers images, video, and audio from Google and partners including OpenAI, NVIDIA, Kakao, Apple, and the new partner HeyGen.

This gives more context in a single place. A watermark lives inside the media signal. Content Credentials are signed metadata that record origin, tools used, and edit history. Google Cloud also made the Verify AI API generally available for images, combining both signals for developers.

You can try the public detector at synthid.com right now. Here is how to use the update, read the results, and know the limits.

## What the December 10 update adds

SynthID Detector previously looked only for the watermark Google DeepMind embeds in AI-generated media. That watermark is designed to survive common edits such as compression and resizing. Partners that adopt it include OpenAI, NVIDIA, Kakao, Apple, and now HeyGen.

The new check reads C2PA Content Credentials at the same time. C2PA is the open standard maintained by the Coalition for Content Provenance and Authenticity. It attaches a cryptographically signed record that can list the signer, the system used, whether generative AI created or altered the file, and the timestamp of those actions.

One upload now returns both signals. Google also noted that the Verify AI API on Google Cloud is generally available for images. The API returns a statistical detection score plus verified C2PA details in a single response.

![Person examining a photo with a magnifying glass](https://images.unsplash.com/photo-1743751454815-d559b6b43190?auto=format&fit=crop&w=800&q=80)

## How to check a file in SynthID Detector

Use the highest-quality original file you can obtain. Screenshots, heavy recompression, or re-encoding often strip C2PA metadata and can weaken the watermark signal.

1. Open synthid.com in a browser. Sign in with a Google, Apple, or OpenAI account if prompted.
2. Drag and drop your file or click Select file. Supported types include common image formats (JPG, PNG, WEBP, HEIC, TIFF), video (MP4, MOV, WEBM), and audio (MP3, WAV, M4A, and similar).
3. Wait for the analysis. The interface shows whether a SynthID watermark was detected and, for video or audio, which segments contain it.
4. Look for the Content Credentials section. If present, it lists details such as the company, system, whether GenAI created or altered the media, and the date and time of that action.

The detector highlights areas of an image where the watermark signal is strongest and shows timelines for video and audio. Results appear in seconds for most files.

## How to read the results

A detected SynthID watermark means the media was likely made or edited with a participating model. The interface names the partner (Google, OpenAI, NVIDIA, Kakao, Apple, or HeyGen) when the signal matches. It does not identify the individual user or prove the depicted scene is factually true.

Content Credentials, when valid, show signed claims: the organization that signed the manifest, the claim generator software or device, creation type (for example fully generative AI or real-life capture), recorded actions such as cropping or color adjustments, and the sign time. These are assertions by the signer, not independent proof of the scene itself.

Absence of either signal does not prove the file is real. Many AI tools do not embed SynthID. Metadata is easy to strip by taking a screenshot, re-uploading to a platform, or converting formats. Heavy edits can also degrade the watermark.

Use both signals together. A watermark plus matching credentials strengthens the case that the file came from a known AI pipeline. Credentials alone can appear on camera originals or non-AI edits. A clean result on both still requires other checks such as reverse image search or source context.

![Laptop screen showing data analysis interface](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Verify AI API for developers

Google Cloud’s Verify AI API is now generally available for images (allowlist access via form). It returns two independent results in one call:

- A calibrated likelihood level (VERY_LOW, LOW, MEDIUM, HIGH, VERY_HIGH) based on pixel patterns and generative signatures.
- Verified C2PA Content Credentials when a valid manifest is present, including signer organization, claim generator, creation types, actions, and sign time.

Supported formats are JPEG, PNG, and WebP, with a 20 MiB decoded size limit and a default quota of 600 requests per minute per project. Media is processed in memory and not retained or used for training. The global endpoint only is supported.

Documentation is at the Google Cloud Gemini platform docs for Verify AI. Developers can integrate it into moderation or trust-and-safety workflows that need both statistical detection and provenance metadata.

## Tips and limitations

Always start with the earliest, highest-quality copy. Social platforms frequently strip metadata. A photo of a screen or a compressed share link loses the C2PA record and may weaken the watermark.

The detector is not a general AI detector. It only recognizes SynthID from the listed partners and C2PA manifests that survive. Non-partner models, pre-adoption content, or stripped files return no signal even if generative AI was used.

False positives on unmarked content are described as very rare. Still, treat any single result as one piece of evidence. Combine it with reverse search, original source checks, and context.

For video and audio the tool shows segment-level results. That helps locate which portions carry the watermark after edits.

Google has watermarked more than 180 billion images and videos plus 240,000 years of audio with SynthID since 2023. Coverage expands as more partners adopt the standard and as C2PA support grows across cameras, editors, and generators.

## What this means for everyday use

Newsrooms, marketplaces, and platforms that receive user uploads gain a free public portal plus an API option for automated checks. Individuals can quickly test a suspicious image, clip, or audio file before sharing it.

The combination is stronger than either signal alone. The watermark is hard to remove without degrading the media. The credentials supply readable history when they remain intact. Neither replaces human judgment or multi-source verification.

If you work with AI-generated media or need to moderate uploads, the updated SynthID Detector is the fastest place to start. Developers with Google Cloud access can embed the same checks via the Verify AI API.

For more on related Google AI tools, see our guide to [accessing AlphaFold Kinome models](/blog/alphafold-kinome-access-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/r7cUc7AyBn0"
    title="How to Check If Content Was Made by AI Using SynthID Detector"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google blog: New updates to SynthID Detector (December 10, 2026)
- SynthID Detector: synthid.com
- Google Cloud documentation: Detect AI-generated content with Verify AI
- C2PA technical standard: c2pa.org
