---
title: "How to Use Gemini Transcribe Live 1 for Voice Agents"
description: "Step-by-step guide to stream real-time transcription with Gemini Transcribe Live 1, add custom vocabulary, and build voice agents in AI Studio and the API."
pubDate: 2026-12-13T10:00:00
heroImage: "https://images.unsplash.com/photo-1718664485599-eca091b42a69?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer", "how-to"]
noindex: false
---

Google released Gemini Transcribe Live 1 on December 10, 2026. The model handles real-time streaming transcription for voice agents and live phone calls across 88 languages.

It improves recognition of short noisy replies, alphanumeric codes, and background chatter. Developers can access it today through Google AI Studio and the Gemini API.

This guide shows how to try it in the studio, stream audio with the Live API, and bias recognition with custom vocabulary.

## What Gemini Transcribe Live 1 does

Gemini Transcribe Live 1 targets cascaded voice agents and 8 kHz telephony audio. It ranks first for streaming word error rate and entity accuracy on Voice Arena.

On Artificial Analysis it posts a 2.6 percent streaming word error rate. Sessions last up to 10 minutes, with session resumption available for longer streams.

The model accepts raw 16-bit PCM audio at 8 kHz or 16 kHz. It returns interim transcripts while someone speaks and final transcripts when they finish.

![Person speaking into a studio microphone](https://images.unsplash.com/photo-1774393925096-353cbf489ba4?auto=format&fit=crop&w=800&q=80)

## Try it in Google AI Studio

Open Google AI Studio and select the Live API page. Choose the gemini-transcribe-live-1 model.

Allow microphone access. Speak or play audio. Interim text appears as you talk. Final text arrives when voice activity ends.

Add custom terms in the settings panel. The model supports up to 1,000 terms for domain-specific words such as product names or codes.

This zero-code path confirms accuracy on your accent and vocabulary before you write any integration code.

## Stream audio with the Gemini API

Install the Google Gen AI SDK. Set your API key as an environment variable.

Create a LiveConnectConfig that sets response modalities to TEXT and configures input audio transcription. Connect to the model over the Live API.

Send audio in small chunks of raw PCM. Official guidance recommends roughly 100-millisecond chunks. End the stream with an audio stream end signal.

Receive messages that contain interim_input_transcription for live updates and input_transcription for finalized turns.

Here is a minimal Python sketch based on the official pattern:

```python
import asyncio
from google import genai
from google.genai import types

client = genai.Client(http_options={"api_version": "v1beta"})
model = "gemini-transcribe-live-1"

config = types.LiveConnectConfig(
    response_modalities=["TEXT"],
    input_audio_transcription=types.AudioTranscriptionConfig(
        language_codes=[],  # automatic detection
        custom_vocabulary=["Gemini", "account number"],
    ),
)

async def main():
    async with client.aio.live.connect(model=model, config=config) as session:
        # Send PCM chunks here, then process responses
        async for response in session.receive():
            sc = response.server_content
            if sc and sc.input_transcription:
                print(sc.input_transcription.text)

asyncio.run(main())
```

Replace the placeholder send logic with your audio source. Platforms such as LiveKit, Pipecat, and Agora already integrate the model for production voice agents.

![Woman holding a microphone in a recording studio](https://images.unsplash.com/photo-1720722588277-24a6bafd5dd4?auto=format&fit=crop&w=800&q=80)

## Add custom vocabulary

Pass a list of up to 1,000 terms in the AudioTranscriptionConfig. The model biases toward those terms when they are spoken and avoids inserting them when they are not.

This helps with medication names, ticker symbols, booking codes, and technical jargon. Test the list on real audio before deploying.

SMART mode produces cleaner, formatted transcripts and supports multi-turn voice editing. VERBATIM mode stays closer to the spoken words. Choose the mode that matches your use case.

## Pricing and limits

Paid API rates are $2.50 per million audio input tokens and $15.00 per million text output tokens. Google estimates a blended cost of about $0.38 per hour of audio.

A free tier exists in Google AI Studio. Live sessions are limited to 10 minutes each, though you can resume them. The model supports automatic language detection across 88 languages.

For batch transcription of files up to eight hours, use Gemini Transcribe 1 instead. It adds word-level timestamps and speaker labels on shorter recordings.

## Tips for production voice agents

Send audio at a steady real-time pace. Monitor interim transcripts for live captions and use final transcripts for agent logic.

Tune endpointing if the model cuts speakers off early or waits too long. Test on 8 kHz telephone audio if that is your channel.

Combine the transcription output with a separate Gemini model for reasoning and tool calls. This cascaded approach keeps latency low while adding intelligence.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TMW8wot2sd4"
    title="A Developer’s Guide to Gemini 3.5 Transcribe"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe Live 1 gives developers a higher-accuracy streaming speech-to-text model tuned for noisy calls and voice agents. Start in Google AI Studio, then move to the Live API with custom vocabulary for your domain.

For related Gemini developer practices, see [5 Developer Tips for Working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

**Sources**

- Google blog: Accurate, robust transcription for real-world audio (December 10, 2026)
- Google AI Studio and Gemini API documentation for Gemini Transcribe Live 1
- Artificial Analysis and Voice Arena benchmark references cited by Google
