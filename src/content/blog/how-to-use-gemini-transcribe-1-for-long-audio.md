---
title: "How to Use Gemini Transcribe 1 for Long Audio Files"
description: "Step-by-step guide to transcribe up to 8 hours of audio with Gemini Transcribe 1 in Google AI Studio or via the Gemini API, including custom vocabulary and timestamps."
pubDate: 2026-12-11T09:30:00
heroImage: "https://images.unsplash.com/photo-1478737270239-2f02b77fc618?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai"]
noindex: false
---

Google released Gemini Transcribe 1 on December 10, 2026. The model handles pre-recorded audio up to 8 hours long in a single request. It adds word-level timestamps, supports 93 languages, and accepts up to 1,000 custom terms for better accuracy on specialized vocabulary.

This guide shows how to use it in Google AI Studio for quick results and via the Gemini API for automated workflows. It builds on the previous Gemini 3.5 Transcribe model with higher accuracy and longer context.

## What Gemini Transcribe 1 can do

Gemini Transcribe 1 focuses on batch transcription of recorded files. It processes continuous audio without needing to split long recordings. The model detects languages automatically and handles code-switching between them.

Key capabilities include:

- Word-level timestamps across the full 8-hour length
- Speaker diarization for up to 8 speakers on files under 15 minutes
- Custom vocabulary biasing for domain terms
- Smart transcription mode that removes filler words and applies formatting
- Voice editing in Smart mode for dictated corrections

A companion model, Gemini Transcribe Live 1, handles real-time streaming for voice agents and phone calls. Use the batch model when you have a finished recording.

![Professional studio microphone with pop filter](https://images.unsplash.com/photo-1779905980727-9ed38a0daeea?auto=format&fit=crop&w=800&q=80)

## Transcribe audio in Google AI Studio

Google AI Studio provides a no-code way to test the model.

1. Open [aistudio.google.com](https://aistudio.google.com/) and sign in with your Google account.
2. Select the Gemini Transcribe 1 model from the model list.
3. Upload an audio file. Supported formats include MP3, WAV, M4A, and FLAC.
4. Add any custom terms in the vocabulary field if your recording contains product names, medical terms, or acronyms.
5. Choose verbatim mode for exact text with timestamps or Smart mode for cleaned, formatted output.
6. Run the request and download the transcript.

For files longer than 15 minutes, disable speaker diarization or split the audio. The Studio interface streams results for shorter files and returns full output for longer ones.

This method works well for one-off meetings, interviews, or podcast episodes. Check the usage limits in your account before uploading very large files.

## Use the Gemini API for automated transcription

Developers can call the model through the Interactions API. Install the Google GenAI SDK first:

```bash
pip install -U "google-genai>=2.0.0"
```

Set your API key from Google AI Studio as an environment variable. The basic request uploads the file and creates an interaction:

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

To add custom vocabulary, include it in the generation config:

```python
generation_config={
    "transcription_config": {
        "custom_vocabulary": ["Gemini", "Kubernetes", "BigQuery"]
    }
}
```

Enable word timestamps and speaker labels in verbatim mode:

```python
generation_config={
    "transcription_config": {
        "mode": {
            "type": "verbatim",
            "diarization_mode": "speaker",
            "timestamp_granularities": ["word"],
        }
    }
}
```

Smart mode cleans the output but cannot combine with timestamps or diarization. Choose based on whether you need exact timing for captions or readable text for notes.

The API supports recordings up to 8 hours. Processing is roughly 30 percent faster than the previous 3.5 Transcribe model according to Google.

![Close-up of a studio microphone on a blue background](https://images.unsplash.com/photo-1718664485599-eca091b42a69?auto=format&fit=crop&w=800&q=80)

## Tips for better results

Prepare your audio before uploading. Remove long silences if possible and ensure the file is mono or stereo at standard sample rates. The model handles background noise better than earlier versions, but clean input still improves accuracy.

List domain-specific terms in custom vocabulary. Include names of people, products, drug names, or internal jargon. The limit is 1,000 terms per request. This reduces misspellings on rare words without affecting common speech.

For multi-speaker meetings under 15 minutes, enable diarization. Label speakers consistently in post-processing if the model assigns generic labels such as spk:0.

After receiving the transcript, pass it to a Gemini reasoning model for summaries, action items, or chapter markers. Word timestamps make it easy to jump to specific moments in the original audio.

If you work with Gemini 4 models for coding or agent workflows, see the practical tips in [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Where the models appear

Gemini Transcribe 1 and the Live variant are available today in the Gemini API and Google AI Studio. Enterprises can access them through Gemini for business. The models also power improved automatic captions on YouTube, including Shorts.

Consumer features in the Gemini app and upcoming Chrome support use the same underlying technology. Developers building voice agents can integrate the Live model for real-time transcription.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ScH6Y-OoYhA"
    title="How to Use Google Gemini to Automatically Transcribe Audio or Video to Text Transcripts for Free"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe 1 removes the need to split long recordings and improves accuracy on real-world audio. Start with Google AI Studio for quick tests, then move to the API for production pipelines. Add custom vocabulary for specialized domains and use word timestamps when you need precise alignment.

Check the official Gemini API transcription docs for the latest parameters and language list. The models continue to roll out across Google products for captions, voice input, and accessibility features.

**Sources**

- Google Blog: Gemini Transcribe 1: Higher-accuracy AI speech-to-text (December 10, 2026)
- Gemini API documentation: Audio transcription
- Google AI Studio: Transcribe models
