---
title: "How to Use Gemini Transcribe 1 for Accurate Speech-to-Text"
description: "Step-by-step guide to Gemini Transcribe 1 and Live 1: batch long-form audio, real-time streaming, custom vocabulary, timestamps, and multi-speaker diarization."
pubDate: 2026-12-10T12:00:00
heroImage: "https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Transcribe 1 and Gemini Transcribe Live 1 on December 10, 2026. These specialized speech-to-text models raise accuracy on noisy audio, long recordings, and domain terms. They replace the earlier Gemini 3.5 Transcribe models for most production workflows.

Gemini Transcribe 1 handles pre-recorded files up to eight hours. Gemini Transcribe Live 1 streams audio in real time for voice agents and phone calls. Both accept up to 1,000 custom vocabulary terms and detect languages automatically.

If you previously followed our [How to Transcribe Audio with Gemini 3.5 Transcribe](/blog/gemini-3-5-transcribe/) guide, the migration path is straightforward. Swap the model ID and keep most of your configuration.

## What the New Models Offer

Gemini Transcribe 1 (model ID `gemini-transcribe-1`) targets batch jobs. It returns word-level timestamps on the full recording and separates up to eight speakers on clips shorter than 15 minutes. Processing runs roughly 30 percent faster than the 3.5 version on long files.

Gemini Transcribe Live 1 (model ID `gemini-transcribe-live-1`) targets streaming. It ranks first on Voice Arena for streaming word error rate and entity accuracy. It handles 8 kHz telephony audio, background chatter, short replies, and alphanumeric codes without cutting speakers off early. It supports 88 languages; the batch model supports 93.

Both models identify the spoken language and return language tags so downstream systems can route or format output automatically. They also offer a Smart transcription mode that removes filler words and applies punctuation and number formatting.

![Professional podcast recording setup with microphones and laptops](https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=800&q=80)

## Set Up Batch Transcription with Gemini Transcribe 1

Install the Google Gen AI SDK and set your API key. Upload the audio file through the Files API, then call the Interactions API with the new model.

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

The same pattern works in JavaScript and Go. For files longer than a few minutes, the single-request limit of eight hours removes the need to split recordings.

### Add Custom Vocabulary and Timestamps

Pass domain terms in the transcription configuration. Word-level timestamps are available on the full eight-hour recording.

```python
response = client.interactions.create(
    model="gemini-transcribe-1",
    input=[{"type": "audio", "uri": audio_file.uri, "mime_type": audio_file.mime_type}],
    generation_config={
        "transcription_config": {
            "custom_vocabulary": ["Atorvastatin", "Metformin", "BNP", "LVEF"],
            "mode": {"type": "verbatim", "word_timestamps": True},
        }
    },
)
```

Custom vocabulary now works together with timestamps and diarization. This was a limitation in earlier versions. Use it for medical notes, legal citations, product names, or account codes.

For multi-speaker separation, keep the audio under 15 minutes and request speaker labels. The model returns clean turn attribution with timestamps.

## Stream Live Audio with Gemini Transcribe Live 1

Open a bidirectional WebSocket session through the Live API. Stream raw 16-bit PCM at 16 kHz or 8 kHz. The model returns interim hypotheses while the speaker talks and a finalized transcript at the end of each turn.

```python
import asyncio
from google import genai
from google.genai import types

client = genai.Client(http_options={"api_version": "v1beta"})
model = "gemini-transcribe-live-1"

async def main():
    config = types.LiveConnectConfig(
        response_modalities=["TEXT"],
        input_audio_transcription=types.AudioTranscriptionConfig(),
    )
    async with client.aio.live.connect(model=model, config=config) as session:
        # Send PCM chunks and receive interim + final transcripts
        pass

asyncio.run(main())
```

Partners including Pipecat, LiveKit, Agora, and Stream already integrate the model. Early reports cite lower latency and higher accuracy on noisy phone lines compared with the previous live model.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TMW8wot2sd4"
    title="A Developer’s Guide to Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

The video above covers the foundational patterns for both batch and live transcription that still apply after the model upgrade.

## Practical Tips for Production Use

- Prefer the batch model for meetings, podcasts, and compliance archives. Prefer the live model for voice agents and contact-center streaming.
- Supply language codes when you know them. Automatic detection works well, but explicit hints improve accuracy on accents and code-switching.
- Test custom vocabulary on real domain audio. The model only inserts a term when it is spoken; it does not force it into the transcript.
- For voice editing, switch to Smart mode and speak corrections. The model rewrites or formats the existing transcript according to your spoken instructions.
- Monitor token usage. Batch pricing is lower than the prior model on paid tiers, and a free tier remains available for development.

![Close-up of a studio microphone ready for recording](https://images.unsplash.com/photo-1590602847861-f357a9332bbc?auto=format&fit=crop&w=800&q=80)

## Conclusion

Gemini Transcribe 1 and Gemini Transcribe Live 1 deliver measurable gains in accuracy, length, and speed for real-world speech. Update your model ID, add the custom terms you need, and keep the rest of your pipeline. Developers can start today in Google AI Studio and the Gemini API. Enterprises have the same models in Gemini for business.

The models also power improved automatic captions on YouTube and voice input in the Gemini app. For most transcription workloads, they are the new default.

## Sources

- [Gemini Transcribe 1 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) — Google
- [Audio transcription docs](https://ai.google.dev/gemini-api/docs/transcribe) — Google AI for Developers
- [Live transcription docs](https://ai.google.dev/gemini-api/docs/live-api/live-transcribe) — Google AI for Developers
- [Gemini Audio overview](https://deepmind.google/models/gemini-audio/ai-transcription/) — Google DeepMind
