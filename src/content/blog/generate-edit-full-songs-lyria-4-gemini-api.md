---
title: "Generate and Edit Full Songs with Lyria 4 Gemini API"
description: "Learn how to generate and edit 48 kHz stereo songs up to 5 minutes using the Lyria 4 model on the Gemini Interactions API. Includes code samples and tips."
pubDate: 2026-12-19T14:00:00
heroImage: "https://images.unsplash.com/photo-1632582204758-5ac65783517a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Lyria 4 turns text prompts and instrumental audio into full songs of 45 seconds to five minutes at 48 kHz stereo. Google DeepMind released the model on December 15, 2026. It plans sections, BPM, instruments and lyrics before generating audio, then supports multi-turn edits through the Gemini Interactions API.

Developers can call `lyria-4` on the paid tier only. Each generation or edit request costs $0.10. Outputs include an imperceptible SynthID watermark and C2PA provenance metadata. Vocal uploads are not supported on the API yet; only purely instrumental audio references are accepted.

![Music production workspace with laptop and audio software](https://images.unsplash.com/photo-1632582204758-5ac65783517a?auto=format&fit=crop&w=800&q=80)

## Set up the Gemini client for Lyria 4

Pin the API version to `v1beta`. Recent Google Gen AI SDKs default to `v1`, and Lyria endpoints return 404 errors without the pin. Set a client timeout of at least 300 seconds because full-song generation can take time.

Install the SDK and set your `GEMINI_API_KEY` environment variable. The key must belong to a billing-enabled project on the paid tier.

```python
from google import genai
from google.genai import types

client = genai.Client(
    http_options=types.HttpOptions(api_version="v1beta", timeout=300_000)
)
```

Store interactions when you plan multi-turn edits so you can pass `previous_interaction_id` on later calls.

## Generate a full-length song

Send a text prompt that describes genre, mood, structure and approximate length. The model returns both audio (default 192 kbps MP3) and a text song plan with lyrics and section timestamps.

```python
interaction = client.interactions.create(
    model="lyria-4",
    input="A 2-minute upbeat indie-pop song with warm acoustic guitars, crisp drums and bright synth hooks about a midnight coastal drive. Include an intro, two verses, chorus and outro.",
    store=True,
)

audio = interaction.output_audio
if audio and audio.data:
    with open("song.mp3", "wb") as f:
        f.write(base64.b64decode(audio.data))

print(interaction.output_text)  # song plan and lyrics
```

You can request WAV output through response format options documented in the Music generation guide. Guide duration in the prompt or with explicit timestamps such as `[0:00 - 0:30] Intro`.

## Edit sections, stems and lyrics across turns

Pass the previous interaction ID to keep the song context. Request one focused change per turn: inpaint a time window, swap one stem, extend the track, or revise lyrics.

```python
edit = client.interactions.create(
    model="lyria-4",
    previous_interaction_id=interaction.id,
    input="From 0:45 to 1:00, replace the drum pattern with a brushed kit and keep the rest of the arrangement unchanged.",
    store=True,
)
```

Stem edits are limited to one change per call. Chain turns to isolate drums, swap bass, or add a new layer. Lyric translation is available for English, Spanish, French, Italian, Portuguese and Japanese while preserving melody and vocal character.

![Headphones on a table in a studio setting](https://images.unsplash.com/photo-1737885197886-9e34a03ad226?auto=format&fit=crop&w=800&q=80)

## Use instrumental audio references

Upload a purely instrumental WAV or MP3 clip (minimum 3 seconds, up to about 5 minutes). The prompt decides the mode:

- Style conditioning samples roughly a 30-second window to inspire a new structure.
- Direct arrangement locks to the uploaded timeline for remixes, covers or extensions.

Raw vocal uploads are rejected. The model also supports direct editing of an uploaded instrumental track without a prior generation turn.

## Prompting tips that improve results

Start with genre and era. Name concrete instruments and energy levels. Use section tags such as `[Verse]` and `[Chorus]` or timestamp ranges. Ask for instrumental-only output when you do not want vocals. Avoid naming specific living artists; the model treats such references as broad inspiration or blocks them.

For multi-turn work, refer to sections or timestamps that appear in the song plan text returned with the previous response. Keep each edit request short and specific.

## Pricing, limits and responsibility

Lyria 4 is billed at $0.10 per request on the paid tier, including every editing turn. A three-turn session (generate, inpaint, extend) therefore costs $0.30. Free tier is not available. Song length stays between roughly 45 seconds and 5 minutes. All outputs carry SynthID watermarking.

The model does not support image inputs, thinking configuration, Google Search grounding, or the Live API. Streaming buffers until generation completes rather than emitting incremental audio chunks.

If you prefer a visual studio interface, try the same model in Google Flow Music. That workflow is covered in our [guide to creating and editing songs with Lyria 4 in Flow Music](/blog/how-to-create-edit-songs-lyria-4-flow-music/).

## Watch a studio session

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/7xRooahzm-8"
    title="Making a track with Mathame and Lyria 4"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google DeepMind blog: Lyria 4 announcement (December 15, 2026)
- Google AI Studio: Lyria 4 model card and Music generation guide
- Gemini API Interactions documentation for multi-turn editing
