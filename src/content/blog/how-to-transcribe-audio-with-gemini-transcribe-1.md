---
title: "How to Transcribe Long Audio with Gemini Transcribe 1"
description: "Learn how to use Gemini Transcribe 1 in Google AI Studio to turn long recordings into accurate text with timestamps and speaker labels."
pubDate: 2026-12-14T19:00:00
heroImage: "https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "productivity"]
noindex: false
---

**How to Transcribe Long Audio with Gemini Transcribe 1**

Gemini Transcribe 1 turns long recordings into accurate text with word-level timestamps and speaker labels. Released December 10, 2026, it handles continuous audio up to eight hours, supports 93 languages, and improves on the prior Gemini 3.5 Transcribe model with roughly 30 percent faster processing and a 2.2 percent non-streaming word error rate on Artificial Analysis.

You give it an objective such as a meeting file or podcast episode. It returns structured text you can copy into notes, captions, or compliance tools. Access is open today in the Gemini app, YouTube automatic captions, Google AI Studio, and the Gemini API.

![Professional podcast recording setup with microphone and camera](https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Does

Gemini Transcribe 1 is the batch model for pre-recorded audio. Gemini Transcribe Live 1 is the streaming counterpart for real-time voice agents and 8 kHz phone calls. This guide focuses on the batch model.

Key capabilities from the official launch:
- Continuous audio up to 8 hours in one request.
- Word-level timestamps.
- Speaker separation for up to 8 speakers on recordings shorter than 15 minutes.
- Custom vocabulary of up to 1,000 domain terms (drug names, ticker symbols, product codes).
- Support for 93 languages with automatic language detection.
- Verbatim or experimental Smart transcription modes (Smart cleans fillers and formats output; it cannot run with timestamps or speaker labels at the same time).

On Voice Arena it ranks highly for entity accuracy. On FLEURS it keeps low error rates across 25 major languages, with 19 under 5 percent WER/CER.

## Step-by-Step: Transcribe a Recording in Google AI Studio

Google AI Studio is the fastest free way to test the model. You need a Google account. No code is required.

1. Open [aistudio.google.com](https://aistudio.google.com/) and sign in.
2. In the model selector, search for “Transcribe” and choose **Gemini Transcribe 1**.
3. Upload your audio file (MP3, WAV, M4A, FLAC, and similar formats). Files can be large; the model is built for multi-hour content.
4. Optional settings:
   - Enable speaker labels (limited to recordings under 15 minutes for the full 8-speaker capability).
   - Keep word-level timestamps on.
   - Add a custom vocabulary list of names, acronyms, or product terms (up to 1,000).
   - Choose Verbatim for exact speech or Smart for cleaned, readable text.
5. Write a short prompt if needed, for example: “Transcribe this recording word for word. Label speakers and include timestamps. Mark unclear sections as [inaudible].”
6. Run the request. The transcript appears in the output. Copy it or export as needed.

For very long files the free tier allows limited daily requests (reported around 300 per day). Paid API use is available for higher volume.

![Woman in a recording studio holding a microphone](https://images.unsplash.com/photo-1720722588277-24a6bafd5dd4?auto=format&fit=crop&w=800&q=80)

## Using the Gemini App for Shorter Clips

For voice memos or clips under a few minutes the Gemini app is quicker.

1. Open the Gemini app or gemini.google.com.
2. Upload the audio or use the voice input.
3. Ask for a full transcript with speakers and timestamps.
4. Review and edit. The same underlying model powers improved captions on YouTube, including Shorts.

## Tips for Better Results

- Add custom vocabulary for names, drug names, legal citations, or product codes. The model only inserts the terms when they are spoken.
- Split recordings longer than 15 minutes if you need full multi-speaker labeling; process segments separately and stitch the text.
- Proofread proper nouns even with custom vocabulary. Background noise and fast speech can still cause occasional slips.
- Prefer Verbatim mode when you need exact quotes or compliance records. Use Smart when you want readable meeting notes.
- Check YouTube videos that already have automatic captions; the new model is rolling out there for higher accuracy.

If you also work with images, the same Google AI Studio workflow supports models such as Nano Banana 3. See our related guide on [precise image editing with Nano Banana 3 in Gemini](/blog/how-to-edit-images-precisely-with-nano-banana-3-in-gemini/).

## API and Enterprise Options

Developers can call `gemini-transcribe-1` through the Gemini API (Interactions API for batch). Upload the file via the Files API, then request transcription with optional speaker diarization, timestamps, and vocabulary. Enterprise customers get the same model in Gemini for business via API and the console.

Pricing on the paid tier is lower than the prior model. Independent reports place it near $0.19 per hour of audio for batch transcription, subject to official rate changes.

## Conclusion

Gemini Transcribe 1 removes the old length and accuracy limits that forced people to chop long meetings or podcasts into pieces. Start with a free test in Google AI Studio, add domain terms for your field, and move to the API once volume grows. The combination of eight-hour support, word timestamps, and multi-speaker labeling makes it practical for meetings, interviews, and content production.

## Sources

- Google Blog: Accurate, robust transcription for real-world audio (December 10, 2026) — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
- Google AI Studio — https://aistudio.google.com/
- Gemini API audio documentation — https://ai.google.dev/gemini-api/docs/audio

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5TMnQIAfLsM"
    title="Gemini Transcribe 1: How to Transcribe Audio Free (Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
