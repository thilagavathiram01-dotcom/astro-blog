---
title: "How to Create and Edit Songs with Lyria 4"
description: "Step-by-step guide to Google's Lyria 4 in Flow Music: hum melodies, edit stems, swap sections, and generate full tracks up to 5 minutes."
pubDate: 2026-12-19T11:30:00
heroImage: "https://images.unsplash.com/photo-1615458317538-72c46d9359d8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google"]
noindex: false
---

Google released Lyria 4 on 15 December 2026. The model plans a full song structure before it generates any audio. You can start from a hummed melody or your own recording, then change one section, one instrument, or one lyric line without regenerating the rest of the track.

This guide shows how to use Lyria 4 inside Google Flow Music. You need a Google account, must be 18 or older, and must be in a supported region. The free plan includes daily credits and does not require a credit card.

If you already use voice agents in the Gemini app, the same idea of collaborative editing appears here for music. See our guide to [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/) for a related example of staying in one conversation while work continues.

## What Lyria 4 changes

Earlier music models usually returned a finished clip. If the chorus was wrong, you started over. Lyria 4 first creates a timestamped outline that covers the intro, build-up, verse, chorus, bridge, and outro. It also notes BPM, instrumentation, style, and lyrics.

Because the plan stays structured, you can ask for a change in plain language after you listen. The model keeps the parts that already work. Tracks run from 45 seconds to five minutes and render at 48 kHz.

You can also supply audio references. Upload a drum loop, guitar riff, vocal take, or hummed melody. The model builds an arrangement around it. A hummed tune can become an instrument part. A short 5-to-20-second style clip can set the overall feel.

![Woman wearing headphones while reviewing a waveform in a studio](https://images.unsplash.com/photo-1720722294053-9b01e4bbf40f?auto=format&fit=crop&w=800&q=80)

## Open Flow Music and start a session

Flow Music is available on the web, Android, and iOS. Open [flowmusic.google](https://flowmusic.google/) or search for the app in your store. Sign in with your Google account.

1. Accept the terms if prompted.
2. Start a new session.
3. Check the model selector if one is shown and confirm Lyria 4 is active.
4. If you plan to upload personal recordings, review the privacy setting that controls whether your uploads help improve the product.

Describe the song in the prompt box. Include genre, mood, tempo, key instruments, and what the lyrics should cover. Mention a target length if you have one. Example: “Upbeat indie pop, 110 BPM, acoustic guitar and soft synths, female vocals, about a rainy evening walk, around two minutes.”

You can also record a short hum or upload a clip first, then add the text description.

## Generate and review the plan

Send the prompt. Lyria 4 maps the structure before it produces audio. Review the outline if the interface shows it. Check section lengths, instrumentation, and lyric ideas.

Listen to the generated track. Play it against any reference material you uploaded. Note which parts you want to keep and which ones need work.

Tracks include an imperceptible SynthID watermark. You can verify it later in the Gemini app or on Google’s SynthID detection portal.

## Edit stems, sections, and lyrics

Once a version is close, stay in the same conversation. Ask for targeted changes.

- Swap one instrument: “Change only the drums in the chorus to a brushed kit. Keep the vocals, chords, and tempo.”
- Rewrite a lyric line: “Rewrite the second line of the chorus to sound more hopeful. Keep the melody and vocal character the same.”
- Adjust a window: Select a time range if the editor supports it, then describe the change for that section only.
- Flip the genre: “Turn this into an electronic version while keeping the original melody and vocals.”
- Translate: “Translate the chorus into Spanish while preserving the singer’s timbre and phrasing.”

Stem editing lets you isolate or replace drums, bass, guitar, keys, or vocals. The rest of the arrangement stays locked. You can also build outward from a single stem you uploaded.

Google notes that very short local tweaks inside a dense mix, fine mixing adjustments, complex time-signature changes, and pronunciation in some languages are still improving. Make one clear request at a time for the cleanest result.

![Studio headphones and audio interface on a desk](https://images.unsplash.com/photo-1760348213351-76638ffff25c?auto=format&fit=crop&w=800&q=80)

## Download and move to your DAW

When the track sounds right, download it. Flow Music supports MP3, WAV, and M4A. Stem downloads are available on the free plan as well. Choose WAV if you plan further editing.

Export the stems and import them into your usual digital audio workstation. You can keep the Lyria arrangement as a sketch and replace individual layers with your own performances.

Every generated or edited track carries the SynthID watermark. Commercial use rules depend on your plan and the current Terms of Service. Review them before you use a track in paid work.

## Tips for better results

- Name the structure you want. “Soft piano intro, beat enters at 0:20, no vocals until the chorus” gives clearer direction than a single adjective.
- Start with a short reference clip if you already have a melody in your head.
- Request one change at a time so transitions stay natural.
- Use the free daily credits to test ideas before you move a track into a paid workflow.
- If vocal uploads are limited in your region or product, try an instrumental stem first.

Availability of certain upload types can vary by product and region. The Gemini API currently supports instrumental uploads, with vocal uploads listed as coming soon. In the Gemini app, eligible Google AI Ultra subscribers have an early preview.

## Watch a walkthrough

This short video covers the plan-first workflow, audio references, stem swaps, and section edits in Flow Music.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/hT-iOjXNVFs"
    title="Google Lyria 4 in Flow Music: Hum a Tune, Get a 5-Minute Song, Swap Stems and Rewrite Lyrics"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Lyria 4 turns music generation into a back-and-forth studio session. You supply a prompt, a hum, or a stem. The model plans the song, generates audio up to five minutes long, and lets you revise one part while the rest stays intact. Flow Music is the place to try the full set of controls today.

Open a session, start with a short description or a hummed melody, and make one targeted edit. Check the official posts below for the latest availability notes.

## Sources

- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google, 15 December 2026
- [Lyria 4 launches in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google, 15 December 2026
- [Lyria 4 model page](https://deepmind.google/models/lyria/) — Google DeepMind
- [Google Flow Music](https://flowmusic.google/)
