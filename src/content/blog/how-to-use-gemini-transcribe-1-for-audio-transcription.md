---
title: "How to Use Gemini Transcribe 1 for Long Audio"
description: "Step-by-step guide to transcribe audio up to 8 hours with Gemini Transcribe 1 in Google AI Studio. Get timestamps, speaker labels, and custom vocabulary."
pubDate: 2026-12-13T14:00:00
heroImage: "https://images.unsplash.com/photo-1478737270239-2f02b77fc618?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google"]
noindex: false
---

Google released Gemini Transcribe 1 and Gemini Transcribe Live 1 on December 10, 2026. These models turn speech into text with higher accuracy than earlier versions. Gemini Transcribe 1 handles pre-recorded audio up to 8 hours long. It adds word-level timestamps and can separate up to 8 speakers on recordings under 15 minutes.

You can try it free in Google AI Studio or through the Gemini API. It supports 93 languages with automatic detection. Custom vocabulary lets you bias up to 1,000 terms for better recognition of names, jargon, or product codes. Processing runs about 30% faster than Gemini 3.5 Transcribe.

This guide shows how to transcribe files in AI Studio without writing code. It covers timestamps, speaker labels, Smart mode, and vocabulary. Developers get a short API example. The models also power YouTube automatic captions and the Gemini app.

![Studio microphone ready for recording](https://images.unsplash.com/photo-1561446289-4112a4f79116?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Offers

Gemini Transcribe 1 targets batch work on existing recordings. It processes continuous audio up to 8 hours in one request. Word-level timestamps help build captions or jump to sections. Speaker diarization labels up to 8 voices on clips shorter than 15 minutes.

Gemini Transcribe Live 1 streams text in real time. It suits voice agents and phone calls, including noisy 8 kHz telephony audio. It supports 88 languages and ranks high on streaming benchmarks.

Both models accept custom vocabulary of up to 1,000 terms. They detect language automatically and handle mixed-language speech. On Artificial Analysis, Transcribe 1 reaches a 2.2% non-streaming word error rate, down from 2.6% on the prior model. Live 1 hits 2.6% on streaming.

Pricing on the paid tier is roughly $0.19 per hour for Transcribe 1 and $0.38 for Live 1. Free tier access exists in AI Studio with daily request limits.

## How to Transcribe Audio in Google AI Studio

Google AI Studio is the fastest way to test the model. Sign in with a Google account at aistudio.google.com. No credit card is required for the free tier.

1. Start a new prompt or open the transcription playground.
2. Select the model. Search for "transcribe" or choose Gemini Transcribe 1 from the list.
3. Upload your audio file. Supported formats include MP3, WAV, M4A, FLAC, and others. Files can be large; the model handles up to 8 hours.
4. Configure options. Enable word timestamps (often on by default). Turn on speaker labels if the recording is under 15 minutes and has multiple people. Add custom vocabulary terms for names or domain words.
5. Choose the mode. Verbatim returns exact speech including filler words. Smart mode cleans fillers, adds punctuation, and formats lists or numbers.
6. Run the transcription. The output appears as text you can copy. Review it for any missed names or numbers.

For Live 1, switch to the Live API view, allow microphone access, and speak or stream audio to see text appear in real time.

YouTube already uses these models for automatic captions on all videos and Shorts. Open any video, turn on captions, and the text comes from the new models.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5TMnQIAfLsM"
    title="How to Transcribe Audio Free with Gemini Transcribe 1 (Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Add custom vocabulary for technical terms, product names, or proper nouns. The model spells them correctly when spoken and omits them when not present. List up to 1,000 items.

Speaker labels work best on shorter recordings. For meetings longer than 15 minutes, split the file or rely on timestamps to track speakers manually.

Smart mode helps create readable notes. It removes "ums" and formats output. Use Verbatim when you need an exact record, such as legal or compliance work.

Language detection is automatic. You can pass language codes if you know the primary language to improve accuracy further.

Test with your own audio. Background noise, accents, and alphanumerics (account numbers, codes) are areas where the models show gains over previous versions.

![Person working with audio on a computer](https://images.unsplash.com/photo-1759984782076-2909625b0aa8?auto=format&fit=crop&w=800&q=80)

## Developer Quickstart with the Gemini API

Developers call the model via the Gemini API using the Interactions endpoint or generateContent. Upload the file first with the Files API for long audio.

A basic Python example looks like this:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

audio_file = client.files.upload(file="meeting.mp3")
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[{
        "type": "audio",
        "uri": audio_file.uri,
        "mime_type": audio_file.mime_type,
    }],
)
print(response.output_text)
```

Add generation_config for custom_vocabulary, language_codes, or transcription mode. Check the official docs for full options on timestamps and diarization.

The same models are available in Gemini for business for enterprise use.

## Limits and Next Steps

Speaker diarization is limited to recordings under 15 minutes. Longer files still get timestamps but no automatic speaker separation beyond that.

Free tier has rate limits (around 300 requests per day in some reports). Paid usage follows token pricing.

The models roll out in the Gemini app, YouTube, and soon Chrome and Google Antigravity. For related Gemini features, see our guide on [Search Live visual responses](/blog/search-live-visual-responses-gemini-4/).

Start with a short clip in AI Studio to confirm accuracy on your audio. Then scale to longer meetings or podcasts. Word-level timestamps and custom vocabulary make the output ready for captions, notes, or further processing with other Gemini models.

## Sources

- [Google Blog: Accurate, robust transcription for real-world audio](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [Gemini API Audio transcription docs](https://aistudio.google.com/docs/transcribe)
- [DeepMind Gemini Audio transcription page](https://deepmind.google/models/gemini-audio/ai-transcription/)
