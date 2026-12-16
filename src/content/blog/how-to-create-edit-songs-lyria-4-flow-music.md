---
title: "How to Create and Edit Songs with Lyria 4 in Flow Music"
description: "Step-by-step guide to Lyria 4 in Google Flow Music: plan songs, upload audio references, edit stems and sections, translate lyrics."
pubDate: 2026-12-16T16:30:00
heroImage: "https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "ai", "google"]
noindex: false
---

Google released Lyria 4 on December 15, 2026. The model plans a full song structure before generating any audio, then lets you edit individual sections, stems, or lyrics without regenerating the track. It is available now in Google Flow Music on the web, Android, and iOS.

This guide shows how to start a song, add your own recordings, make precise edits, and export the result. If you already use Gemini for other tasks, the continuous chat interface in Flow Music will feel familiar. See our guide on the [new Gemini agent](/blog/how-to-use-gemini-agent-for-daily-productivity/) for related productivity workflows.

![Recording studio with guitars and mixing console](https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=800&q=80)

## What Lyria 4 Adds

Lyria 4 generates tracks from 45 seconds to five minutes at 48 kHz. Before producing audio it drafts a timestamped outline that covers structure (intro, verse, chorus, bridge, outro), tempo (BPM), instrumentation, style, and lyrics.

Key capabilities confirmed in Google’s announcements:

- Audio references: upload a vocal sample, instrument riff, drum loop, hummed melody, or short style clip to guide the song.
- Stem generation and replacement: isolate or swap instruments or vocals while keeping the rest of the track intact.
- Targeted inpainting: rewrite a specific window of the song or individual lyric lines without starting over.
- Genre and language shifts: change musical style or translate lyrics while preserving the original melody, rhythm, and vocal character.

Every generated or edited track includes an imperceptible SynthID watermark. Google states the model takes named artists only as broad inspiration and applies filters to avoid matching existing copyrighted content.

## Open Google Flow Music and Start a Track

1. Go to [flowmusic.google](https://flowmusic.google/) and sign in with a Google account.
2. Choose Get started. The interface centers on a continuous Producer chat.
3. Describe the song you want. A simple starting prompt works: “Upbeat indie rock song about a late-night train ride, 120 BPM, with acoustic guitar and light drums.”

Lyria 4 first shows the planned outline. Review the sections, tempo, and instrumentation. You can adjust the plan in the chat before generating audio. For example: “Make the chorus bigger with layered vocals and add a short guitar solo after the second chorus.”

Once the outline looks right, generate the track. Listen from the beginning and note any sections that need work.

![Headphones and audio interface on a desk](https://images.unsplash.com/photo-1760348213351-76638ffff25c?auto=format&fit=crop&w=800&q=80)

## Upload Your Own Audio as a Reference

You do not have to start from text. Record a short clip on your phone or import an existing file.

Supported starting points include:

- A drum beat or loop
- A guitar or synth riff
- A vocal take or hummed melody
- A 5-to-20-second style reference clip

In the chat, upload the file and tell Lyria what to do with it. Example prompts:

- “Build a full pop track around this guitar loop. Keep the opening sparse.”
- “Turn this hummed melody into a piano line and add drums and bass.”
- “Generate vocals in a similar style to this recording and write original lyrics about driving at night.”

Vocal upload availability can vary by region. Instrumental uploads are more widely supported at launch. The model aims to keep singers and instrumentation consistent across the full track.

## Edit Sections, Stems, and Lyrics

After the first generation, refine without starting over.

To change one section, open the song and use the chat. Example: “Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords, and tempo.”

Listen from the end of the previous section so you can hear the transition. If the result is still too loud or busy, follow up: “Leave the snare out for the first two bars of the chorus.”

Stem-level edits work the same way. You can ask to extract, swap, or re-orchestrate a single instrument while the vocals and other parts stay locked. Genre swaps are also available: “Turn this into an R&B version while keeping the original vocal melody and lyrics.”

For lyrics, request a rewrite of specific lines or a full translation. Google notes that translations preserve the singer’s vocal timbre, melody, and rhythmic cadence.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0EnhSZ5kg4g"
    title="Google Lyria 4 Is Here – How to Edit Songs in Flow Music & Who Gets It in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Export and Use the Result

Once the track is ready, export it from Flow Music. You can download the full mix or isolate stems for further work in a traditional digital audio workstation. The continuous chat history stays available so you can return later and make additional targeted changes.

Lyria 4 is also rolling out to the Gemini API and Google AI Studio (instrumental uploads supported now, vocal uploads coming), the Gemini app as an early preview for eligible Google AI Ultra subscribers, and YouTube Dream Track for Shorts (with Studio support planned).

## Tips for Better Results

- Start with a clear structure request if you have a preferred length or form.
- Reference specific timestamps or section names when editing so the model knows exactly what to change.
- Describe sound and production style instead of naming specific artists.
- Iterate in short turns: generate, listen, then request one focused change.
- Check the outline before generating long tracks to save time on large revisions.

## Conclusion

Lyria 4 shifts music generation from one-shot prompts to a collaborative studio workflow. The combination of pre-planned structure, audio references, and non-destructive section and stem edits makes it practical for sketching ideas or refining full tracks inside Google Flow Music.

Try it at [flowmusic.google](https://flowmusic.google/). For the full model details see the [DeepMind announcement](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) and the [Flow Music launch post](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/).

## Sources

- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/)
- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)
- [Lyria 4 on Google DeepMind](https://deepmind.google/models/lyria/)
- [Lyria 4 Prompt Guide](https://deepmind.google/models/lyria/prompt-guide/)
