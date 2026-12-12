---
title: "How to Transcribe Long Audio with Gemini Transcribe 1"
description: "Step-by-step guide to using Gemini Transcribe 1 for up to 8-hour audio files with timestamps and speaker labels in AI Studio and the API."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1764664035187-e89b27d54c7b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "ai"]
noindex: false
---

Long meetings, podcasts, and interviews produce hours of audio that once required expensive services or manual work to turn into usable text. Gemini Transcribe 1, released by Google on December 10, 2026, handles continuous recordings up to eight hours in a single request.

It supports 93 languages, adds word-level timestamps, and separates up to eight speakers on clips under 15 minutes. The model processes pre-recorded audio about 30 percent faster than its predecessor, Gemini 3.5 Transcribe.

This guide shows how to use it in Google AI Studio with no code, then via the Gemini API for automated workflows. It also covers custom vocabulary and practical limits.

## What Gemini Transcribe 1 offers

Gemini Transcribe 1 is a dedicated speech-to-text model for batch audio. It accepts files up to eight hours long and returns text with optional word-level timestamps.

Speaker diarization works for recordings under 15 minutes and labels up to eight speakers. You can supply up to 1,000 custom terms to bias recognition toward domain-specific names, acronyms, or product codes.

A companion model, Gemini Transcribe Live 1, handles real-time streaming for voice agents and phone calls. For long recorded files, use Transcribe 1.

On the paid tier the blended rate is about $0.19 per hour of audio. The free tier exists but Google may use that content to improve its products. YouTube automatic captions now run on these models for all videos, including Shorts.

![Studio microphone in front of a laptop screen](https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=800&q=80)

## Transcribe audio in Google AI Studio

Google AI Studio provides the fastest way to test the model without writing code.

1. Open aistudio.google.com and sign in with a Google account.
2. Start a new chat and select the model Gemini Transcribe 1 from the model picker.
3. Upload an audio or video file from your computer or Google Drive. Supported formats include common audio types such as MP3, WAV, and M4A, plus video that contains an audio track.
4. Type a clear instruction. Example: "Transcribe this audio with word-level timestamps and speaker labels."
5. Run the prompt. The model returns the transcript in the chat.

For files longer than a few minutes, processing may take a short time. The official documentation recommends background execution for multi-hour recordings when using the API.

You can also enable custom vocabulary by listing terms in the prompt or in the advanced settings if the interface exposes them. Test a short clip first to confirm accuracy on names or technical jargon before processing the full file.

## Use the Gemini API for longer or repeated jobs

For automation or files that approach the eight-hour limit, call the model through the Gemini API. Install the official Google GenAI SDK.

```bash
pip install -U google-genai
export GEMINI_API_KEY="your-key-here"
```

Upload the file with the Files API, then send it to the model. The example below uses the Interactions API and requests a verbatim transcript.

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

Add transcription configuration for timestamps or diarization. Word-level timestamps and speaker labels require verbatim mode. Diarization is limited to recordings of 15 minutes or less in a single request. Split longer multi-speaker files into segments if you need consistent labels across the whole recording.

Custom vocabulary accepts up to 1,000 terms. Pass them in the request so the model prefers those spellings when they appear in the audio.

![Two people recording a podcast with microphones](https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Start with a clean recording when possible. Background noise and overlapping speech still challenge even strong models, though Google reports improved performance on noisy phone audio for the Live variant.

Specify the language if automatic detection struggles with code-switching or heavy accents. The model auto-detects among 93 languages and returns language tags.

After you receive the transcript, paste it into a regular Gemini chat or another model for summarization, action items, or chapter markers. This two-step approach keeps the specialized transcription model focused on accuracy while a general model handles formatting.

Monitor token usage. Audio is billed at roughly 25 tokens per second of input. For an eight-hour file the cost stays modest on the paid tier, but large batches add up.

If you already integrate other Gemini models, the same API key and client library work here. See the developer tips for Gemini 4 for patterns on verification and long-running tasks that also apply to transcription pipelines.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ScH6Y-OoYhA"
    title="How to Use Google Gemini to Automatically Transcribe Audio or Video to Text Transcripts for Free"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limits and next steps

Speaker diarization stops at 15 minutes and eight speakers. For longer multi-speaker content, segment the file and merge labels yourself. Word-level timestamps are available for the full eight-hour duration in verbatim mode.

The free tier has daily request caps suitable for testing. Production volume moves to the paid tier, where content is not used for model improvement.

Gemini Transcribe 1 is already powering YouTube automatic captions. The same model is available in the Gemini app, so you can upload a file there and request a transcript without switching tools.

For Android or Firebase projects that need speech features, related guides cover on-device options and Gemini model integration. Start with a short test file in AI Studio, confirm the output matches your needs, then move the same parameters into an API script for batch processing.

## Conclusion

Gemini Transcribe 1 removes the previous one-hour ceiling and adds useful structure through timestamps and limited speaker labels. The combination of an easy AI Studio interface and a straightforward API makes it practical for both one-off jobs and automated pipelines.

Upload a sample recording today, request timestamps, and compare the result against your current tool. The lower price and longer file support make it worth evaluating for meetings, podcasts, and lecture archives.

**Sources**

- Google blog: Gemini Transcribe 1 announcement (December 10, 2026)
- Google AI Studio model documentation for Gemini Transcribe 1
- Gemini API audio transcription guide and pricing page
