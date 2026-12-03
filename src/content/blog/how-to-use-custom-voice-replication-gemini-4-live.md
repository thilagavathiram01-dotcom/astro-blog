---
title: "How to Use Custom Voice Replication in Gemini 4 Live"
description: "Step-by-step guide to custom voice replication in Gemini 4 Live for Tier 3 projects using the Voices API and Live API."
pubDate: 2026-12-03T22:30:00
heroImage: "https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Google added custom voice replication to Gemini 4 Live for developers. Teams with a signature brand voice can now clone it for real-time sessions instead of settling for one of the 2,000+ preset options.

This feature is limited to Tier 3 projects in the Gemini API. It requires verbal consent verification and follows the same safety guardrails used for voice replication on Gemini 3.8 TTS models. Once created, the replicated voice works in Live API sessions for Gemini 4 Live.

You need a paid Tier 3 project, the Google GenAI SDK (version 2.25.0 or later for Python), and two short WAV recordings: a clean reference of the target voice and a spoken consent statement from the same speaker.

## Prerequisites and limits

Confirm your project tier in Google AI Studio under rate limits. Tier 3 unlocks custom voice replication specifically for the `gemini-4-live` model. Lower tiers can still use the 2,000+ prebuilt voices and voice design for TTS models, but not replication on Live.

Prepare two audio files:

- Reference audio: 10–30 seconds of natural speech, mono, 16-bit PCM, ideally 24 kHz. No background music, heavy reverb, or existing SynthID watermarks.
- Consent audio: The speaker clearly states they consent to voice replication for your use case. Same technical format.

Stateful storage (`store=true`) is the default. Google keeps the voice profile in your project and returns a reusable `voice_...` ID. It expires after one year of inactivity. Projects can store up to 200 custom voices (shared with designed voices). Stateless mode (`store=false`) returns a client-managed `voicekey_...` that expires in seven days.

![Professional studio microphone with pop filter ready for voice recording](https://images.unsplash.com/photo-1779905980727-9ed38a0daeea?auto=format&fit=crop&w=800&q=80)

## Create the replicated voice

Install the SDK if you have not already:

```bash
pip install -U google-genai
```

Set your API key as an environment variable. Then run this Python script to create a stateful replicated voice:

```python
import base64
from google import genai

client = genai.Client()

with open("reference_speaker.wav", "rb") as f:
    source_b64 = base64.b64encode(f.read()).decode("utf-8")

with open("speaker_consent.wav", "rb") as f:
    consent_b64 = base64.b64encode(f.read()).decode("utf-8")

replicated_voice = client.voices.create(
    store=True,
    voice={
        "model": "gemini-3.8-flash-tts",  # Model used for creation; usable with Live
        "type": "replicated",
        "display_name": "Brand Voice - Customer Support",
        "replicated": {
            "source_audio": {
                "mime_type": "audio/wav",
                "data": source_b64,
            },
            "consent_audio": {
                "mime_type": "audio/wav",
                "data": consent_b64,
            },
        },
    },
)

print(f"Voice ID: {replicated_voice.id}")
print(f"Expires: {replicated_voice.expire_time}")
```

The API returns a `voice_...` ID. Store it securely. You can list, retrieve, or delete voices later with `client.voices.list()`, `get()`, and `delete()`.

Google AI Studio also offers an interactive Voice Replication page where you can record or upload the clips, preview the result, and copy the ID without writing code first.

## Use the voice in a Gemini 4 Live session

Pass the voice ID in the Live API session configuration. The official Live API capabilities guide confirms that Tier 3 projects can supply a replicated `voice_...` ID (or a stateless `voicekey_...`) in `speech_config`.

Example configuration for a WebSocket Live session:

```python
config = {
    "response_modalities": ["AUDIO"],
    "speech_config": {
        "voice_config": {
            "voice": "voice_abc123def456"  # Your replicated voice ID
        }
    },
    "system_instruction": "You are a helpful brand support agent. Speak clearly and professionally."
}

# Then connect with client.aio.live.connect(model="gemini-4-live", config=config)
```

You can also audition preset voices first in AI Studio at aistudio.google.com/live and switch to your custom ID only in production code. Combining the custom voice with adjustable thinking levels lets simple turns stay fast while complex requests still receive deeper reasoning.

If you are already using proactive video in the same session, the voice remains consistent across audio responses triggered by scene changes. See our guide to [using proactive video in Gemini 4 Live](/blog/how-to-use-proactive-video-gemini-4-live/) for the toggle and API flags.

![Woman in headphones reviewing a waveform in a recording studio](https://images.unsplash.com/photo-1720722294053-9b01e4bbf40f?auto=format&fit=crop&w=800&q=80)

## Safety, consent, and practical tips

Every audio output from Gemini 4 Live carries an imperceptible SynthID watermark. The model card for Gemini 4 Audio models documents the consent checks and safety evaluations applied to custom voices.

Practical tips:

- Record the reference and consent clips in a quiet room with the same microphone. Consistency improves similarity scores.
- Test the voice on short Live turns before long agent workflows. Latency stays at the documented 0.39-second time-to-first-audio for Gemini 4 Live regardless of voice type.
- Monitor the 200-voice project limit. Delete unused voices with the API or in AI Studio.
- For multi-language products, create one voice and rely on Gemini 4 Live’s native multilingual performance rather than separate clones.
- Keep consent records outside the API. The audio files themselves are not stored long-term by Google after processing.

Designed voices (created from text prompts) are not supported on Gemini 4 Live. Stick to prebuilt voices or replicated ones for Live sessions.

## Conclusion

Custom voice replication turns Gemini 4 Live into a production-ready brand agent. Create the voice once with the Voices API, store the ID, and pass it in Live session config. Tier 3 access plus clean consent audio are the only hard requirements.

Start in Google AI Studio to preview results, then move the ID into your Live API code. Pair it with thinking levels and proactive video for agents that both sound on-brand and respond at the right moment.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) — Google Blog, December 2, 2026
- [Voice replication](https://ai.google.dev/gemini-api/docs/voice-replication) — Gemini API documentation
- [Live API capabilities guide](https://aistudio.google.com/docs/live-api/capabilities) — Google AI Studio docs
- [Gemini Voices API](https://ai.google.dev/api/voices) — Gemini API reference

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/SOF3_evPje8"
    title="Design and replicate voices with Gemini 3.8 Flash TTS"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
