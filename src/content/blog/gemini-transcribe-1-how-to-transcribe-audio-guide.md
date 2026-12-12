---
title: "Gemini Transcribe 1: Transcribe Long Audio Files"
description: "Learn how to use Gemini Transcribe 1 to turn up to 8-hour recordings into accurate text with timestamps and speaker labels."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1764664035154-379971f0e936?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Transcribe 1 on December 10, 2026. The model handles pre-recorded audio up to eight hours long across 93 languages. It adds word-level timestamps and can separate up to eight speakers on clips under 15 minutes.

This guide shows how to use it in Google AI Studio and via the Gemini API. You can turn meetings, podcasts, or interviews into clean text without manual typing.

![Podcast recording setup with microphones and laptop](https://images.unsplash.com/photo-1764664035154-379971f0e936?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Does

Gemini Transcribe 1 is a dedicated speech-to-text model in the Gemini Audio family. It processes continuous audio in one request and runs about 30% faster than Gemini 3.5 Transcribe.

Key capabilities from Google’s announcement:

- Up to 8 hours of audio per request
- Automatic language detection across 93 languages, including code-switching
- Word-level timestamps on the full length
- Speaker diarization for up to 8 speakers on recordings shorter than 15 minutes
- Custom vocabulary biasing with up to 1,000 terms
- Smart transcription modes

A companion model, Gemini Transcribe Live 1, handles real-time streaming for voice agents and phone calls in 88 languages. This article focuses on the batch model for existing files.

YouTube now uses these models for automatic captions on all videos, including Shorts. The Gemini app also benefits from improved voice input.

## Try It in Google AI Studio

Google AI Studio offers the fastest way to test the model without writing code.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in with a Google account.
2. Select the model **Gemini Transcribe 1** (ID: `gemini-transcribe-1`) from the model picker.
3. Upload an audio or video file, or record directly in the browser. Supported formats include MP3, WAV, M4A, FLAC, and more.
4. Adjust settings for language, timestamps, speaker labels, or custom vocabulary if available in the UI.
5. Run the request and copy the transcript.

The free tier covers testing. Paid usage costs roughly $0.19 per hour of audio based on Google’s pricing (about $1.25 per million audio input tokens).

For long files, the model keeps context across the full duration so you avoid splitting recordings manually.

![Men recording a podcast in a studio](https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=800&q=80)

## Use the Gemini API

Developers can call the model through the Interactions API after uploading the file with the Files API.

First, create an API key in Google AI Studio. Install the SDK:

```bash
pip install -U google-genai
```

Set the key as an environment variable. A minimal Python example looks like this:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

audio_file = client.files.upload(file="meeting.mp3")
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[
        {
            "type": "audio",
            "uri": audio_file.uri,
            "mime_type": audio_file.mime_type,
        }
    ],
)
print(response.output_text)
```

Enable verbatim mode for timestamps and diarization. Add a custom vocabulary list in the request config when you need better recognition of product names, acronyms, or proper nouns.

Official docs live at [aistudio.google.com/docs/transcribe](https://aistudio.google.com/docs/transcribe). The same model is available in Gemini for business via the console and API.

If you already work with other Gemini models, the upload-and-call pattern is familiar. Check our [Gemini 4 developer tips](/blog/5-developer-tips-for-working-with-gemini-4/) for related workflow ideas.

## Practical Tips

- For multi-speaker interviews under 15 minutes, turn on diarization so labels appear automatically.
- Supply a custom vocabulary of up to 1,000 terms for technical content or names that models often miss.
- Long recordings (podcasts, all-day meetings) stay in one request—no need to chunk files yourself.
- Word-level timestamps help generate accurate subtitles or jump to specific moments later.
- Test noisy or accented audio; Google notes improved handling of real-world conditions compared with earlier models.
- Monitor token usage on the free tier before moving high-volume work to paid plans.

Speaker separation is limited to shorter clips. For longer multi-speaker files you may still need post-processing or the Live model for streaming scenarios.

## Watch a Related Tutorial

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XpkZW_MZc70"
    title="How to Transcribe Audio with Google Gemini API (2026 Audio Pipeline)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe 1 removes the old length barrier for speech-to-text work. Upload an eight-hour recording, get a timestamped transcript with optional speaker labels, and spend your time on the content instead of typing.

Start in Google AI Studio if you want results in minutes. Move to the API when you need automation. Both routes use the same underlying model that already powers improved YouTube captions.

For the latest details, always check Google’s official blog and documentation, as availability and pricing can change.

## Sources

- Google Blog: [Gemini Transcribe 1: Higher-accuracy AI speech-to-text](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- Google AI Studio Docs: [Audio transcription](https://aistudio.google.com/docs/transcribe)
- DeepMind Model Card: [Gemini Transcribe 1](https://deepmind.google/models/model-cards/gemini-transcribe-1/)
