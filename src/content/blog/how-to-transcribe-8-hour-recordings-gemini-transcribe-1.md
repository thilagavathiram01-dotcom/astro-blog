---
title: "How to Transcribe 8-Hour Recordings with Gemini Transcribe 1"
description: "Step-by-step guide to batch transcribe long audio up to 8 hours using Gemini Transcribe 1 with word timestamps, speaker tips, and custom vocabulary."
pubDate: 2026-12-12T23:15:00
heroImage: "https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "developer"]
noindex: false
---

Long meetings, podcasts, and lecture series often run for hours. Manual transcription takes days. Gemini Transcribe 1, launched on December 10, 2026, handles pre-recorded audio up to 8 hours in a single request and returns word-level timestamps.

The model supports 93 languages, custom vocabulary of up to 1,000 terms, and speaker diarization for up to 8 speakers on files under 15 minutes. Paid pricing sits around $0.19 per hour of audio.

## What Gemini Transcribe 1 offers for long audio

Gemini Transcribe 1 is the batch model (`gemini-transcribe-1`). It processes continuous recordings without requiring you to split files first. Word-level timestamps work across the full length. Processing is roughly 30 percent faster than the previous Gemini 3.5 Transcribe model.

Speaker diarization works only on recordings shorter than 15 minutes. For longer files, run diarization on segments or skip it and add speaker notes later. Smart mode cleans filler words and formats output; Verbatim mode keeps every word and is required for timestamps and diarization.

![Podcast recording setup with microphones](https://images.unsplash.com/photo-1764664035154-379971f0e936?auto=format&fit=crop&w=800&q=80)

## Set up access in Google AI Studio or the API

Start in Google AI Studio for a no-code test. Sign in, open the model selector, and choose Gemini Transcribe 1. Upload an audio file (WAV, MP3, M4A, FLAC, OGG, and others are supported). Enable word timestamps and any custom vocabulary before you run the request.

For production work, use the Gemini API with the Interactions API or GenerateContent. Install the client library and set your API key. The free tier exists for testing but may use data for product improvement. Use the paid tier for private meetings.

## Transcribe a long recording with code

Upload the file first, then call the model. Here is a minimal Python example using the Interactions API:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

audio_file = client.files.upload(file="long-meeting.mp3")

response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[{
        "type": "audio",
        "uri": audio_file.uri,
        "mime_type": audio_file.mime_type
    }],
    generation_config={
        "transcription_config": {
            "mode": {"type": "verbatim", "word_timestamps": True},
            "custom_vocabulary": ["Q3 earnings", "Acme Corp", "Series B"]
        }
    }
)

print(response.output_text)
```

Replace the file path and vocabulary list with your own. For files longer than a few minutes, consider the background option if the API supports it for your client version. Check the response for the full transcript and any timestamp annotations.

## Handle speaker diarization on shorter segments

If you need speaker labels, split the audio into chunks of 15 minutes or less. Process each chunk with diarization enabled:

```python
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[...],
    generation_config={
        "transcription_config": {
            "mode": {
                "type": "verbatim",
                "diarization_mode": "speaker",
                "word_timestamps": True
            }
        }
    }
)
```

The model returns labels such as spk:0 and spk:1. Merge the segments in your own code and keep speaker IDs consistent across chunks if the same people appear throughout.

![Person working in a recording studio](https://images.unsplash.com/photo-1760926421866-4ce684285fa6?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/5TMnQIAfLsM"
    title="How to Transcribe Audio Free with Gemini Transcribe 1 (Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for better long-form results

- Use clear audio. Reduce background noise and overlapping speech before upload when possible.
- Add custom vocabulary for names, product codes, and technical terms. The model biases toward those phrases.
- Choose Verbatim when you need exact wording and timestamps. Use Smart mode for cleaned notes that remove fillers.
- For files approaching 8 hours, test a shorter sample first to confirm language detection and quality.
- Review the output. The model is strong on accents and noise but can still miss rare terms or quiet speakers.
- Pair the transcript with other tools. Word timestamps make it easier to jump to sections or generate captions.

If you work with related Gemini features, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Pricing and limits to know

On the paid tier, Gemini Transcribe 1 costs $1.25 per million audio input tokens and $7.50 per million text output tokens. Google estimates a blended rate of about $0.19 per hour based on typical token counts. The free tier has no charge but carries data-use terms.

Supported formats include common audio types. Language detection is automatic across 93 languages, including code-switching. Diarization remains limited to shorter clips.

## Conclusion

Gemini Transcribe 1 removes the need to manually split multi-hour recordings for basic transcription. Upload the file, set timestamps and any custom terms, and receive structured text you can use for notes, captions, or further processing.

Start with a short test file in Google AI Studio, then move to the API for production workflows. Confirm current limits and pricing on the official Gemini API pages before large jobs.

## Sources

- Google Blog: [Accurate, robust transcription for real-world audio](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) (December 10, 2026)
- Google AI Studio documentation: Audio transcription with Gemini Transcribe 1
- Gemini API model page for gemini-transcribe-1
