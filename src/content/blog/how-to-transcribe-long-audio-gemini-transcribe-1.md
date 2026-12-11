---
title: "How to Transcribe Long Audio with Gemini Transcribe 1"
description: "Step-by-step guide to transcribe audio files up to 8 hours with Gemini Transcribe 1 using the Gemini API and Google AI Studio."
pubDate: 2026-12-11T17:00:00
heroImage: "https://images.unsplash.com/photo-1764664035154-379971f0e936?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "developer", "ai", "productivity"]
noindex: false
---

Google released Gemini Transcribe 1 on December 10, 2026. It handles pre-recorded audio up to 8 hours in one request. The model improves on Gemini 3.5 Transcribe with higher accuracy, faster processing, and support for 93 languages.

You can use it today in Google AI Studio or through the Gemini API. It works for meetings, podcasts, call recordings, and long lectures. This guide shows the practical steps for developers and users who need reliable long-form transcription.

## What Gemini Transcribe 1 offers

Gemini Transcribe 1 targets batch transcription of recorded audio. It provides word-level timestamps so you can sync captions or jump to specific moments. On recordings under 15 minutes it can identify up to 8 speakers.

You can pass up to 1,000 custom terms for domain-specific vocabulary such as medical names, product codes, or legal terms. The model processes pre-recorded audio roughly 30 percent faster than its predecessor and reaches a 2.2 percent word error rate on Artificial Analysis benchmarks.

A companion model, Gemini Transcribe Live 1, handles real-time streaming for voice agents and phone calls. For long files use the batch model.

![Podcast recording setup with microphones and laptop](https://images.unsplash.com/photo-1764664035187-e89b27d54c7b?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Create a Google AI Studio account or a Google Cloud project with the Gemini API enabled. The model is available on the paid tier; check current pricing in the Gemini API documentation.

Supported audio formats follow the standard Gemini API limits. Upload files directly or reference them via URI. For Android or other client apps that already use Firebase AI Logic, the same API key and authentication patterns apply. See our guide on [adding Gemini 4 Carbon to Android with Firebase AI Logic](/blog/add-gemini-4-carbon-android-firebase-ai-logic/) for related setup.

## Transcribe a file in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Start a new prompt or open the transcription playground if available.
3. Select the model `gemini-transcribe-1`.
4. Upload your audio file (up to 8 hours).
5. Optionally add custom vocabulary terms in the request settings.
6. Run the request and download the transcript with timestamps.

AI Studio is the fastest way to test accuracy on a real recording before writing code.

## Call the model from the Gemini API

Use the Interactions API or the generateContent endpoint. The model ID is `gemini-transcribe-1`.

A minimal Python example with the official Google GenAI SDK looks like this:

```python
from google import genai

client = genai.Client()

audio_file = client.files.upload(file="meeting.mp3")

response = client.models.generate_content(
    model="gemini-transcribe-1",
    contents=[audio_file],
)

print(response.text)
```

For word-level timestamps, speaker diarization, or custom vocabulary, pass the corresponding configuration parameters documented in the Gemini API audio transcription guide. The request schema is compatible with the previous Gemini 3.5 Transcribe model, so most existing code needs only a model-name change.

![Woman working at a desk with a laptop and microphone](https://images.unsplash.com/photo-1668606144076-8478f318a346?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Split very long files only if you need intermediate checkpoints; the model accepts a full 8-hour file in one request.
- Supply custom vocabulary for any specialized terms that must be spelled correctly.
- Enable speaker diarization only on segments under 15 minutes if you need labeled speakers.
- Review the first few minutes of output and adjust vocabulary or mode (verbatim vs. smart) before processing the full file.
- Monitor token usage; long audio still incurs input costs proportional to duration.

## Where it is available

- Developers: Gemini API and Google AI Studio (model ID `gemini-transcribe-1`).
- Enterprises: Gemini for business via API and console.
- Consumers: Gemini app and YouTube automatic captions (including Shorts). Chrome and Google Antigravity receive it in a later rollout.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PWPsZssgfDo"
    title="How to build with Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe 1 removes the previous one-hour practical limit for high-accuracy batch transcription and adds better speaker handling, faster processing, and richer customization. Start with a short test file in Google AI Studio, then move the same model ID into your production code.

**Sources**

- Blog.google: Accurate, robust transcription for real-world audio (December 10, 2026)
- Google AI Studio: Gemini Transcribe 1 model documentation
- Gemini API audio transcription guide
- DeepMind Gemini Audio overview
