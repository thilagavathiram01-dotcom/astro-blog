---
title: "How to Use Gemini Transcribe 1 for Audio Transcription"
description: "Step-by-step guide to Gemini Transcribe 1 and Live 1 for batch and real-time speech-to-text via Gemini API, with custom vocabulary and diarization."
pubDate: 2026-12-11T10:00:00
heroImage: "https://images.unsplash.com/photo-1783910684702-0936b0b88b52?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Transcribe 1 and Gemini Transcribe Live 1 on 10 December 2026. These specialized speech-to-text models handle long recordings and live audio streams with higher accuracy than earlier Gemini transcription models.

You can use them for meetings, podcasts, call centers, or voice agents. This guide shows how to access both models through the Gemini API and Google AI Studio.

## What Gemini Transcribe 1 Offers

Gemini Transcribe 1 processes pre-recorded audio up to 8 hours in one request. It returns word-level timestamps and supports speaker diarization for up to 8 speakers on recordings shorter than 15 minutes. The model covers 93 languages and accepts a custom vocabulary of up to 1,000 terms for better recognition of domain-specific words.

Gemini Transcribe Live 1 focuses on real-time streaming. It works well with 8 kHz telephony audio, short noisy replies, and alphanumeric sequences. It supports 88 languages and delivers low-latency transcripts suitable for voice agents.

Both models automatically detect the spoken language and return language tags. On Artificial Analysis, Transcribe 1 reaches a 2.2% non-streaming word error rate, down from 2.6% for the prior model. Live 1 reaches 2.6% on streaming benchmarks.

![Studio microphone ready for audio recording](https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=800&q=80)

## Pricing and Access

On the paid Gemini API tier, Transcribe 1 costs $1.25 per million audio input tokens and $7.50 per million text output tokens. Google estimates this at about $0.19 per hour of audio. Live 1 costs $2.50 and $15.00 per million tokens, or about $0.38 per hour.

These rates are lower than the previous Gemini 3.5 Transcribe models. The free tier is available, but Google may use free-tier data to improve its products. Paid tier data is not used for training.

You can try both models today in Google AI Studio and via the Gemini API. They also power features in the Gemini app and automatic captions on YouTube, including Shorts.

## Set Up the Gemini API

Create a Google AI Studio account and generate an API key. Install the official Google Generative AI SDK for your language, or call the REST endpoints directly.

For Python, use:

```python
pip install google-generativeai
```

Set your API key as an environment variable. The model IDs are `gemini-transcribe-1` for batch and `gemini-transcribe-live-1` for streaming.

## Batch Transcription with Transcribe 1

Upload an audio file (MP3, WAV, or other supported formats) and request a transcript with timestamps.

Here is a basic Python example:

```python
import google.generativeai as genai
import os

genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-transcribe-1")

with open("meeting.mp3", "rb") as f:
    audio_data = f.read()

response = model.generate_content([
    "Transcribe this audio with word-level timestamps and speaker labels if possible.",
    {"mime_type": "audio/mpeg", "data": audio_data}
])
print(response.text)
```

For longer files, the model processes the full recording in one call. Add custom vocabulary by including a list of terms in your prompt or via the configuration object when the API supports it.

Word-level timestamps let you generate SRT subtitles or jump to specific moments in the original audio.

![Microphone and laptop setup for transcription workflow](https://images.unsplash.com/photo-1688039763592-19d77744322e?auto=format&fit=crop&w=800&q=80)

## Real-Time Streaming with Transcribe Live 1

Use the Live API for continuous audio streams. This suits contact centers, live captioning, or cascaded voice agents.

Stream PCM audio (8 kHz or 16 kHz) over WebSocket. The model returns interim and final transcripts as speech arrives.

Configure Smart transcription mode if available to remove filler words and produce cleaner output. Test with noisy phone audio to verify alphanumeric accuracy for account numbers or confirmation codes.

Partners such as LiveKit, Agora, and Pipecat already integrate Live 1 for production voice agents.

## Tips for Better Results

- Supply a custom vocabulary of product names, drug names, or internal jargon (up to 1,000 terms) so the model spells them correctly.
- For multi-speaker meetings under 15 minutes, enable diarization to label who said what.
- Use VERBATIM mode when you need an exact word-for-word record, or Smart mode for polished notes.
- Check language detection on mixed-language audio so your app can route content correctly.
- Process long recordings in one request rather than splitting them, since the model maintains context across the full file.
- Monitor token usage on the paid tier; the $0.19/hour estimate assumes typical speech density.

If you already work with other Gemini models, review our [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for prompt and workflow patterns that also apply here.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/r2xhPB-wWIQ"
    title="Turn Audio into Action with Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe 1 and Live 1 give developers reliable speech-to-text for both archived recordings and live streams. The longer context, lower error rates, custom vocabulary, and competitive pricing make them practical for production use.

Start in Google AI Studio to test with your own audio, then move to the API for integration. Official documentation is available on the Gemini API site and DeepMind model pages.

## Sources

- Google Blog: Gemini Transcribe 1 announcement (10 December 2026)
- Google DeepMind: Gemini Audio model pages and model card
- Gemini API pricing page (accessed 11 December 2026)
