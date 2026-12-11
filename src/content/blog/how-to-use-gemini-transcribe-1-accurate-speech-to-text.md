---
title: "How to Use Gemini Transcribe 1 for Accurate Speech-to-Text"
description: "Step-by-step guide to transcribe long audio with Gemini Transcribe 1 via the Gemini API, including custom terms and speaker diarization."
pubDate: 2026-12-11T16:00:00
heroImage: "https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Transcribe 1 and Gemini Transcribe Live 1 on December 10, 2026. These models improve speech-to-text accuracy for real-world audio. Transcribe 1 handles pre-recorded files up to eight hours. It adds word-level timestamps and supports custom vocabulary of up to 1,000 terms.

This guide shows how to use Gemini Transcribe 1 through the Gemini API. You need a Google AI Studio API key and the google-genai Python package. The process works for meetings, podcasts, or call recordings.

![Studio microphone ready for audio capture](https://images.unsplash.com/photo-1516280440614-37939bbacd81?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Offers

Gemini Transcribe 1 (`gemini-transcribe-1`) transcribes audio up to eight hours in one request. It supports 93 languages with automatic detection. Word-level timestamps work across the full length. Speaker diarization labels up to eight speakers on clips under 15 minutes.

Custom vocabulary biases the model toward specific terms. This helps with drug names, product codes, or legal phrases. Smart mode removes filler words and improves readability. Verbatim mode keeps every word, required for timestamps or diarization.

Benchmarks show gains over Gemini 3.5 Transcribe. Artificial Analysis lists a non-streaming word error rate of 2.2 percent. The model processes audio about 30 percent faster than its predecessor.

For developers building voice agents or media tools, these features reduce post-processing work. Enterprises access the models through Gemini for business as well.

## Prerequisites

Create a free API key in Google AI Studio. Install the SDK:

```bash
pip install -U google-genai
```

Set the key as an environment variable:

```bash
export GEMINI_API_KEY="your-key-here"
```

Supported audio formats include MP3, WAV, FLAC, M4A, and Opus. Files can come from local storage or a URI after upload.

## Step-by-Step: Transcribe a File

Upload the audio with the Files API, then send it to the model.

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

The response contains the full transcript. Add configuration for advanced options in the interactions call.

For speaker labels on a short recording:

```python
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[...],  # same audio input
    config={
        "transcription": {
            "mode": "verbatim",
            "diarization": True,
        }
    },
)
```

Diarization only applies to files under 15 minutes. Longer files still receive word-level timestamps when requested.

## Add Custom Vocabulary

Pass up to 1,000 terms to improve recognition of domain-specific words.

```python
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[...],
    config={
        "transcription": {
            "custom_vocabulary": ["ibuprofen", "acetaminophen", "NDC code"],
        }
    },
)
```

The model favors these terms when spoken and avoids inserting them when absent. This reduces errors in medical, financial, or technical recordings.

## Tips for Better Results

Use smart mode for clean reading copies. Switch to verbatim when you need exact wording or timestamps. Split long multi-speaker sessions if you require diarization labels.

Test with background noise and accents. Official results show strong performance on noisy phone audio for the Live model and consistent scores across languages for Transcribe 1.

Monitor token usage. Pricing sits around $0.0032 per minute of audio on paid tiers. Free tier exists with product improvement usage.

Combine transcripts with other Gemini models for summarization or extraction. For example, feed the output into Gemini for meeting notes.

If you work with Android or Firebase, check related Gemini integration patterns in our [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) guide.

![Headphones and audio equipment for review](https://images.unsplash.com/photo-1478737270239-2f02b77fc618?auto=format&fit=crop&w=800&q=80)

## Live Transcription Option

Gemini Transcribe Live 1 handles real-time streams. It supports 88 languages and performs well on 8 kHz telephony. Use the Live API for voice agents or live captions.

The models power automatic captions on YouTube, including Shorts, and appear in the Gemini app. Chrome and other surfaces will follow.

## Conclusion

Gemini Transcribe 1 makes long-form and accurate transcription practical for developers and teams. Upload audio, call the Interactions API, and receive timestamps, optional speaker labels, and custom term support in one request.

Start with a short test file in Google AI Studio or the code above. Adjust mode and vocabulary for your domain. The models are available now through the Gemini API.

## Sources

- Google Blog: Accurate, robust transcription for real-world audio (December 10, 2026)
- Gemini API Audio transcription guide
- Gemini Transcribe 1 model documentation

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PWPsZssgfDo"
    title="How to build with Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
