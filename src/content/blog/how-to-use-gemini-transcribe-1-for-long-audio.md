---
title: "How to Use Gemini Transcribe 1 for Long Audio"
description: "Step-by-step guide to transcribe up to 8-hour audio files accurately with Gemini Transcribe 1 in Google AI Studio and the API."
pubDate: 2026-12-11T11:00:00
heroImage: "https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Transcribe 1 on December 10, 2026. The model handles pre-recorded audio up to eight hours long in one request. It adds word-level timestamps, supports 93 languages, and separates up to eight speakers on clips under 15 minutes.

This guide shows how to use it in Google AI Studio and via the Gemini API. You can improve accuracy on domain terms with custom vocabulary of up to 1,000 entries. The model also powers better automatic captions on YouTube.

![Studio microphone in front of a laptop screen](https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Improves

Earlier models struggled with long recordings, background noise, and specialized terms. Gemini Transcribe 1 cuts the non-streaming word error rate to 2.2 percent on Artificial Analysis, down from 2.6 percent for Gemini 3.5 Transcribe. It processes audio about 30 percent faster.

The live counterpart, Gemini Transcribe Live 1, targets real-time voice agents and 8 kHz phone audio. Both models automatically detect language and accept custom terms so names, drug names, or product codes stay correct.

Developers access both models today through the Gemini API and Google AI Studio. Enterprises get them in Gemini for business. Consumers see the benefits in the Gemini app and on YouTube captions.

## Transcribe Audio in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with your Google account.
2. Select the model dropdown and choose Gemini Transcribe 1.
3. Upload an audio file (MP3, WAV, or similar) or record directly in the browser. Files can run up to eight hours.
4. In the settings panel, enable word-level timestamps if you need synced captions. Turn on speaker labels for multi-person recordings under 15 minutes.
5. Optionally add a custom vocabulary list of domain terms (up to 1,000). Paste them as a simple list.
6. Run the transcription. The output appears as plain text with optional timestamps and speaker tags.

Smart transcription mode cleans filler words and formats the result while preserving meaning. You can switch between verbatim and cleaned modes.

![Two people recording a podcast with microphones](https://images.unsplash.com/photo-1715785891719-7eaaa70a2996?auto=format&fit=crop&w=800&q=80)

## Call the Model from the Gemini API

Install the official SDK and set your API key from AI Studio.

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

To add custom vocabulary or timestamps, pass a transcription config in the request. The model returns structured text you can parse into SRT files or database records.

For live streaming, switch to the model ID `gemini-transcribe-live-1` and use the Live API with PCM audio at 8 kHz or 16 kHz. The stream returns interim and final transcripts.

## Practical Tips for Better Results

- Split very long files only if they exceed eight hours; otherwise send the full recording.
- Supply custom terms for any proper nouns, codes, or jargon that appear in the audio.
- Use speaker diarization on short multi-person clips to label turns cleanly.
- Request word-level timestamps when you need to sync captions or jump to specific moments.
- Test noisy samples first. The model holds accuracy better than prior versions under background chatter.

On YouTube, the same models now generate automatic captions for all videos, including Shorts. Viewers should notice fewer errors on accented speech and mixed-language clips.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PWPsZssgfDo"
    title="How to build with Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related Reading

If you are already building with Gemini models, check our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). The same patterns for API keys, file uploads, and structured outputs apply to the new transcription models.

## Sources

- Official announcement: [Gemini Transcribe 1 blog post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- Gemini API transcription docs: [aistudio.google.com/docs/transcribe](https://aistudio.google.com/docs/transcribe)
