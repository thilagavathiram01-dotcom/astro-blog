---
title: "How to Create and Edit Songs with Lyria 4 in Flow Music"
description: "Generate tracks up to 5 minutes, edit stems and lyrics, and use audio references with Lyria 4 in Google Flow Music."
pubDate: 2026-12-19T14:00:00
heroImage: "https://images.unsplash.com/photo-1694789144593-43bed567b108?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "google"]
noindex: false
---

Google released Lyria 4 on December 15, 2026. The model plans a full song structure before it generates any audio. You can start from a hummed melody or your own recording, then change one section, one instrument, or one lyric line without regenerating the entire track.

Lyria 4 is available now in Google Flow Music on the web, Android, and iOS. It also appears in the Gemini API, Google AI Studio, and as an early preview in the Gemini app for eligible Google AI Ultra subscribers. Every generated or edited track includes a SynthID audio watermark.

This guide shows how to create and refine a track in Flow Music using the official features Google announced.



![Musician at a home studio surrounded by synthesizers and guitar](https://images.unsplash.com/photo-1694789144593-43bed567b108?auto=format&fit=crop&w=800&q=80)



## What Lyria 4 adds over earlier models

Previous Lyria models generated a clip in one pass. If the chorus needed a change, you started over. Lyria 4 first creates a timestamped outline that covers structure, tempo, instruments, style, and lyrics for tracks from about 45 seconds to five minutes.

Key capabilities from Google’s announcement:

- Audio references: upload a vocal sample, instrument riff, drum loop, or hummed melody to guide the song.
- Stem generation and replacement: isolate or swap instruments or vocals while keeping the rest of the track.
- Targeted inpainting: rework one section’s lyrics or instrumental passage without touching the rest.
- Genre and language shifts: translate lyrics or change style while preserving melody and rhythm.

Output is 48 kHz stereo audio. For earlier music generation in the Gemini app, see the guide on [creating tracks with Lyria 3.5](/blog/lyria-3-5-gemini-music/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Access Google Flow Music

Flow Music is the primary surface for the full set of Lyria 4 tools. Open [flowmusic.google](https://flowmusic.google/) or [flowmusic.app](https://www.flowmusic.app/) in a browser, or install the app from the Play Store or App Store. Search for the official Google Flow Music app.

You need a Google account and must be 18 or older. The free plan provides daily credits with no credit card required in supported regions. Paid Flow Music plans and Google AI subscriptions can unlock higher limits. Confirm Lyria 4 appears in the model selector, as rollout is gradual.

Sign in with the account you want to use. If you plan to upload personal recordings, check the settings for data improvement options and adjust them before generating.

## Start a new track

1. Select New session or the equivalent create option.
2. Choose Lyria 4 in the model selector if it is not already active.
3. Describe the song in the prompt box. Include genre, mood, tempo, key instruments, and the topic of any lyrics. Google’s example style is a high-energy synth-pop track with female vocals about a rainy night in Tokyo. Mention a target length if you want something specific between 45 seconds and five minutes.
4. Optionally add an audio reference. Use the Add control to record a short hum or melody from your microphone, or upload an instrumental clip, drum loop, or riff. Vocal uploads are available in Flow Music; availability can vary by region.
5. Send the prompt and wait for the model to generate. It first outlines the structure, then produces the audio.

Listen to the result. Flow Music shows the track with sections you can inspect.



![Recording studio desk with microphones, headphones, and mixing controls](https://images.unsplash.com/photo-1615458317538-72c46d9359d8?auto=format&fit=crop&w=800&q=80)



## Edit one section or stem

Once the track exists, stay in the same conversation. Tell the model exactly what to change and what to keep.

Examples that match the capabilities Google described:

- “Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords, and tempo.”
- “Rewrite the lyrics of the first verse to mention a morning walk. Keep the melody and the rest of the song the same.”
- “Replace the bass with a warmer synth line in the bridge only.”
- “Translate the chorus lyrics into Spanish while keeping the original melody and vocal character.”

You can also request a genre flip that preserves the core melody and vocals, or isolate a stem to replace it. Each edit that returns new audio counts against your credits or API quota. Listen to the transition points to confirm the change blends with the surrounding sections.

## Tips for better results

Write prompts that name structure and constraints. “Lo-fi hip hop at 80 BPM with soft piano, beat enters at 20 seconds, instrumental only” gives the model clearer direction than a single adjective.

Start with a short reference clip of 5 to 20 seconds when you have a specific melody or groove in mind. The model anchors the full arrangement to that clip.

Make one change at a time. After each edit, play the section against the previous version so you can hear whether the transition is clean.

Check the SynthID watermark status if you plan to share the file publicly. Anyone can verify audio with the tool in the Gemini app or the SynthID detection portal.

Avoid naming specific living artists in prompts if you want the model to treat the request as broad inspiration rather than an attempt to copy a style closely.

## Other places to use Lyria 4

Developers can call the model with ID `lyria-4` through the Gemini API. Instrumental uploads are supported; vocal uploads are coming later. Pricing is listed at $0.10 per request that returns audio, and each edit turn is billed separately. Google AI Studio has a Music Playground for testing without writing code.

Eligible Google AI Ultra subscribers see an early preview in the Gemini app with upgraded musicality and audio uploads. Editing tools there arrive in later months.

YouTube uses Lyria 4 in Dream Track for custom soundtracks, starting with Shorts and expanding to Studio.

## Limits to keep in mind

Tracks max out around five minutes. Very short local tweaks inside a dense mix, fine mixing adjustments, and certain complex time-signature changes are still improving. Lyric pronunciation quality varies by language. Vocal uploads are not available on every surface yet.

Confirm you hold the rights to any audio you upload. Generated output carries the SynthID watermark and follows Google’s Gen AI prohibited use policies.

## Conclusion

Lyria 4 turns music generation into an iterative studio process. Open Flow Music, describe or upload a starting idea, let the model plan the song, then refine individual sections and stems with clear follow-up prompts. Export the 48 kHz file when the result matches what you need.

Test a short instrumental first to learn the editing flow, then add vocals or a personal reference. The same structured approach works whether you need a quick background track or a longer piece you will continue refining.

## Sources

- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google
- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google DeepMind
- [Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)](https://www.youtube.com/watch?v=kqsnjxIbCTg) — Google DeepMind
- [Google Flow Music](https://flowmusic.google/) — Google
- [Lyria model page](https://deepmind.google/models/lyria/) — Google DeepMind
