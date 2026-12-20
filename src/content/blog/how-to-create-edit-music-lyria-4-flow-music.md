---
title: "How to Create and Edit Music with Lyria 4"
description: "Generate tracks up to 5 minutes, upload audio references, edit stems and translate lyrics with Lyria 4 in Google Flow Music. Step-by-step guide."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1712577196138-dcf2baf1c31c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "how-to"]
noindex: false
---

Google released Lyria 4 on 15 December 2026. The model plans a full song structure before it generates any audio. Creators in Google Flow Music can now upload their own recordings, rewrite single sections, swap stems and translate lyrics while keeping the original melody.

This guide shows how to access Lyria 4, start a track from text or audio, and make precise edits without regenerating the whole piece. It builds on earlier Lyria tools. See our previous guide on [creating songs with Lyria 3.5 in Gemini](/blog/create-songs-with-lyria-3-5-gemini/) for the earlier workflow.

## What Lyria 4 changes in Flow Music

Lyria 4 maps out timestamped sections (intro, build-up, verse, chorus, bridge, outro) plus BPM, instrumentation, style and lyrics before producing sound. Tracks run from 45 seconds to five minutes at 48 kHz. You can revise one part after listening.

New tools include:

- Audio references: upload a vocal sample, riff, drum loop or hummed melody as an anchor.
- Stem generation and replacement: isolate or swap instruments or vocals.
- Targeted inpainting: rewrite lyrics or reshape a passage in a selected window.
- Cross-genre and lyric translation: shift style or translate while preserving melody, rhythm and vocal character.

Every output carries a SynthID watermark. Check it in the Gemini app or at the SynthID detection portal.

![Musician wearing headphones in a recording studio](https://images.unsplash.com/photo-1720722294053-9b01e4bbf40f?auto=format&fit=crop&w=800&q=80)

## Access Google Flow Music and select Lyria 4

Open [flowmusic.google](https://flowmusic.google/) or [flowmusic.app](https://www.flowmusic.app/) in a browser. The app is also available on Android and iOS. Sign in with a Google account. You must be 18 or older and in a supported region. The free plan requires no credit card and includes daily credit top-ups.

Start a new session. Look for the model selector and choose Lyria 4 if it appears. Availability is rolling out, so it may not show on every account immediately. The interface uses a continuous chat style for prompting and revisions.

Paid Flow Music plans (Starter, Plus, Member) raise concurrent generations and monthly credits. These tiers are also bundled with certain Google AI subscriptions. Developers can access the model via the Gemini API (model ID lyria-4) and Google AI Studio Music Playground, currently on the paid tier. Instrumental uploads are supported; vocal uploads are coming soon on the API.

## Start a track from a text prompt or your own audio

Describe the song in the prompt box. Include genre, mood, tempo, key instruments and the subject of the lyrics. Mention length if you want something specific between 45 seconds and five minutes.

Example prompt: “High-energy synth-pop track with female vocals about a rainy night in Tokyo, around 2 minutes, 110 BPM.”

To use an audio reference, tap the add control in the prompt area. Record from your microphone, upload a file (vocal, riff or loop), or add an image for style or cover art. Lyria 4 can turn a hummed melody into an instrument part or build a full arrangement around a short clip. Confirm you own the rights to any uploaded material. Uploads of minor voices are blocked. Vocal upload availability varies by region and product.

Send the prompt. Play the results and rate them if the option appears. The model may return more than one version.

## Edit sections, stems and lyrics

Once a track exists, open it and continue in the chat or use the editor. Tell the model exactly what to change and what to keep.

Examples:

- “Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords and tempo.”
- “Rewrite the first verse lyrics to feel more hopeful. Keep the melody and rest of the track.”
- “Translate the chorus into Spanish while preserving the singer’s timbre and rhythm.”

For surgical edits, select a time window in the timeline or editor and describe the change. Stem tools let you extract, swap or re-orchestrate individual layers. Genre flips reimagine the whole track in a new style while locking the core melody and vocals.

Download finished tracks as MP3, WAV or M4A. Stem downloads are available on every plan, including free. Prefer WAV for further work in a DAW because the source is 48 kHz.

![Close-up of professional studio headphones](https://images.unsplash.com/photo-1737885197886-9e34a03ad226?auto=format&fit=crop&w=800&q=80)

## Tips for better results

Be specific about structure and what must stay unchanged. The timestamped plan makes targeted requests more reliable than vague ones.

Start with a short reference clip (5–20 seconds) when you have a clear melody or groove in mind. Layer instruments one at a time if the full arrangement drifts.

Check the song plan when it is shown. Adjust BPM, instrumentation or section lengths before generating if the outline does not match your intent.

Avoid naming specific artists in prompts if you want original output. The model treats artist names as broad inspiration and applies filters against existing content.

Export stems and continue in your DAW for fine mixing, automation or complex time-signature changes. Lyria 4 still improves on very short local tweaks inside dense mixes and certain lyric pronunciations.

## Limits and responsible use

Section editing, stem swaps, genre changes and audio references work well for most cases. Fine-grained mixing, complex meter shifts and some language pronunciations remain areas of ongoing research.

All tracks include SynthID. Google trained the model on materials it has rights to use. Prompts that reference certain artists or songs may be blocked on the API. Follow the Terms of Service and prohibited-use policies.

For developers, each request that returns audio on the Gemini API is billed (listed at $0.10 per song/request, with edits counting separately). Flow Music uses its own credit system.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Lyria 4 in Google Flow Music shifts AI music from one-shot generation to iterative co-production. Upload a reference, review the planned structure, then edit sections and stems until the track matches your idea. Start free at flowmusic.google, experiment with one change at a time, and export when ready.

## Sources

- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google Blog, 15 December 2026
- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google DeepMind, 15 December 2026
- Google Flow Music: flowmusic.google / flowmusic.app
