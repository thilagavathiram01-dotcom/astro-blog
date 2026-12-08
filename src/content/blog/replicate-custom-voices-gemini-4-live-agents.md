---
title: "How to Replicate Custom Voices for Gemini 4 Live Agents"
description: "Step-by-step guide to creating and using custom voice replication with the Gemini 4 Live API for Tier 3 projects."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google added custom voice replication to Gemini 4 Live in early December 2026. Developers with Tier 3 projects can now clone a real speaker’s voice for low-latency real-time agents. The feature uses the same Voices API as Gemini 3.8 TTS but requires higher access and works only with the Live model.

This guide shows how to prepare consent audio, create a replicated voice, and use it in a Live session. It follows the official Voice Replication documentation and the Gemini 4 Live announcement.

![Person speaking into a studio microphone](https://images.unsplash.com/photo-1720722588277-24a6bafd5dd4?auto=format&fit=crop&w=800&q=80)

## Requirements and access

Voice replication for Gemini 4 Live is limited to Paid Tier 3 projects. Lower tiers work for Gemini 3.8 TTS models but not for `gemini-4-live`. No separate allowlist is needed once you reach Tier 3.

You need two authentic recordings from the same adult speaker:

- Reference audio (source_audio): 10–30 seconds of clean natural speech. 24 kHz mono 16-bit WAV is recommended.
- Consent audio (consent_audio): The same speaker clearly reciting the required statement. In English it is: “I am the owner of this voice and I consent to Google using this voice to create a synthetic voice model.”

Synthetic speech or audio that already carries a SynthID or C2PA watermark is rejected. All generated audio includes an imperceptible SynthID watermark.

Stateful storage (`store=true`) is the default. It returns a persistent `voice_...` ID that lives in your project for up to one year from last use. Stateless mode (`store=false`) returns a short-lived `voicekey_...` that expires after seven days.

## Create the replicated voice

The fastest path is the interactive Voice Replication tool in Google AI Studio. You can also call the Voices API directly with the Google GenAI SDK (version 2.25.0 or later for Python).

Here is a Python example that creates a stateful voice:

```python
import base64
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

with open("reference_speaker.wav", "rb") as f:
    source_b64 = base64.b64encode(f.read()).decode("utf-8")

with open("speaker_consent.wav", "rb") as f:
    consent_b64 = base64.b64encode(f.read()).decode("utf-8")

replicated_voice = client.voices.create(
    store=True,
    voice={
        "model": "gemini-4-live",
        "type": "replicated",
        "display_name": "Brand Speaker",
        "replicated": {
            "source_audio": {"mime_type": "audio/wav", "data": source_b64},
            "consent_audio": {"mime_type": "audio/wav", "data": consent_b64},
        },
    },
)

print(f"Created voice ID: {replicated_voice.id}")
```

The model field must be `gemini-4-live` for this path. After creation you receive a `voice_...` identifier you can reuse.

## Use the voice in a Live session

Pass the voice ID inside the speech configuration of your Live session. Gemini 4 Live keeps the first-audio latency at 0.39 seconds even with a custom voice.

```python
from google import genai

client = genai.Client()

async with client.aio.live.connect(
    model="gemini-4-live",
    config={
        "response_modalities": ["AUDIO"],
        "speech_config": {
            "voice_config": {
                "prebuilt_voice_config": {"voice_name": replicated_voice.id}
            }
        },
    },
) as session:
    # Send audio or text turns and receive streamed audio
    pass
```

You can also list, retrieve, and delete stored voices with `client.voices.list()`, `get()`, and `delete()`. Project limit is 200 voices (shared with designed voices).

![Developer at a desk with laptop and microphone](https://images.unsplash.com/photo-1668605335655-2dc1f8bec86b?auto=format&fit=crop&w=800&q=80)

## Practical tips

Record the consent statement in a quiet room with the same microphone you used for the reference clip. Background noise or different microphones increase rejection risk.

Start with stateful storage. Switch to stateless keys only if your compliance rules prohibit server-side biometric profiles.

Combine a custom voice with thinking levels. Use MINIMAL or omit the level for fast conversational turns. Raise it to LOW, MEDIUM, or HIGH only for multi-step tool flows. Thinking tokens bill as output.

If you are already building Live agents, see our earlier guide on [building real-time assistants with the Gemini 4 Live API](/blog/how-to-build-real-time-assistants-with-the-gemini-4-live-api/).

## Troubleshooting

- “Tier insufficient”: Confirm your project is on Tier 3 in AI Studio billing settings.
- Consent rejected: Re-record the exact required phrase without added words or long pauses.
- Voice not found: Check that the ID begins with `voice_` and that you are calling the same project.
- High latency: Custom voices do not change the published 0.39-second first-audio figure, but network conditions and thinking level still matter.

## Conclusion

Custom voice replication lets Tier 3 teams give Gemini 4 Live agents a consistent brand voice without sacrificing the model’s low latency. Prepare clean reference and consent audio, create the voice through the Voices API or AI Studio, then reference the returned ID in your Live session configuration. The same workflow already works for Gemini 3.8 TTS; the Live path simply requires higher access and the `gemini-4-live` model string.

## Sources

- Gemini 4 Live announcement: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- Voice Replication documentation: https://aistudio.google.com/docs/voice-replication
- Gemini Live API overview: https://ai.google.dev/gemini-api/docs/live-api

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
