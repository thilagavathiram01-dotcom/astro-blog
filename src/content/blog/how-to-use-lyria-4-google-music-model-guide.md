---
title: "How to Use Lyria 4: Google's New Music Model"
description: "Step-by-step guide to creating and editing songs with Google DeepMind's Lyria 4 in Flow Music, AI Studio, and the Gemini API."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1511376777868-611b54f68947?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google DeepMind launched Lyria 4 on December 15, 2026. The model plans a full song structure before it generates audio, builds around your own recordings, and lets you edit a single section or instrument without starting over. Tracks run from about 45 seconds to five minutes at 48 kHz stereo.

You can try it today in Google Flow Music. Developers reach it through the Gemini API and the Music Playground in Google AI Studio. An early preview is also available in the Gemini app for eligible Google AI Ultra subscribers. Every generated or edited track includes a SynthID watermark.

## What Lyria 4 Can Do

Lyria 4 first writes a timestamped song plan that covers the intro, build-up, verse, chorus, bridge, and outro. It notes tempo, instruments, style, and lyrics. You can revise that plan conversationally, then generate audio.

Upload a single stem such as a drum loop, guitar riff, or vocal take and layer new parts around it. Hum a melody or supply a short style clip as an anchor. After generation you can rework one section’s lyrics or instrumental passage, swap or re-orchestrate a stem, flip the genre, or translate lyrics while keeping the original melody and vocal character.

![Musician working at a keyboard with laptop](https://images.unsplash.com/photo-1511376777868-611b54f68947?auto=format&fit=crop&w=800&q=80)

## Create Your First Track in Flow Music

1. Open Google Flow Music at flowmusic.google (or the mobile apps) and sign in with a Google account. You must be 18 or older.
2. Start a new session.
3. Describe the song in the prompt box. Include genre, mood, tempo, instruments, and what the lyrics should cover. Paste your own lyrics if you have them.
4. Optionally add a reference: record a hum, upload an instrumental clip, or use a short style sample.
5. Generate. Listen to the results and choose the version you prefer.
6. Edit instead of regenerating. Select a section and use the available Compose or Remix tools to change lyrics, swap an instrument, extend a part, or translate lines.

Flow Music supports export to a DAW workflow. Free daily credits are available on the free plan; paid plans expand usage.

## Use Lyria 4 in AI Studio and the API

In Google AI Studio open the Music Playground and select the Lyria 4 model. Provide a text prompt and, if desired, an instrumental audio file. Instrumental uploads are supported; vocal uploads are coming later in some surfaces.

Developers call the model with ID `lyria-4` via the Gemini API. Pricing is $0.10 per request on the paid tier, including each edit turn. Output is 48 kHz stereo MP3 by default or WAV. The response also returns the song plan and lyrics as text.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Start simple. A short description such as “upbeat indie rock about a late-night train ride” is enough for Lyria to map sections and generate. Refine after you hear the first version.

Specify constraints when they matter. Mention BPM, key, or target length. Ask for “instrumental only, no vocals” if you want a pure backing track.

Edit in place. Changing one section or stem keeps the rest of the song intact and is usually faster than regenerating from scratch.

Check the watermark. Every track carries an inaudible SynthID mark you can verify in the Gemini app or Google’s SynthID portal.

For related Gemini creative tools, see our guide on [using Gemini Helium for everyday coding and agent tasks](/blog/how-to-use-gemini-helium-thinking-levels-coding/).

![Headphones and audio equipment on a desk](https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=800&q=80)

## Availability and Safeguards

Lyria 4 is rolling out in Flow Music with full creation and editing controls. The Gemini API and AI Studio Music Playground support generation and editing with instrumental uploads. The Gemini app offers an early preview for eligible AI Ultra subscribers. YouTube Dream Track uses it for custom soundtracks, starting in Shorts.

Google includes safeguards designed to respect artists and copyright. Stick to official Google sites (flowmusic.google, aistudio.google.com, gemini.google.com) to avoid unofficial lookalikes.

## Conclusion

Lyria 4 turns music generation into a collaborative studio process. Plan the song first, build around your own audio, then edit individual sections or stems without losing the rest of the track. Start in Google Flow Music for the full interface, or call `lyria-4` from AI Studio and the API if you are building something custom. The combination of planning, reference audio, and precise edits makes it practical for both quick ideas and more polished work.

## Sources

- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google Blog, 15 December 2026
- [Lyria 4 model page](https://deepmind.google/models/lyria/) — Google DeepMind
- [How to create effective prompts with Lyria](https://deepmind.google/models/lyria/prompt-guide/) — Google DeepMind
