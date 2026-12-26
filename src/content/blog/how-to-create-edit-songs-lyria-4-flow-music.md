---
title: "How to Create and Edit Songs with Lyria 4 in Flow Music"
description: "Step-by-step guide to using Lyria 4 in Google Flow Music. Upload audio, edit stems, rewrite lyrics, and generate full tracks up to five minutes."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1598488034952-e765864231a2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google released Lyria 4 on 15 December 2026. The model sits inside Google Flow Music and treats song creation as a collaborative studio session rather than a one-shot prompt. You can start from a hummed melody or a short recording, then edit single sections, swap individual stems, or translate lyrics while the rest of the track stays intact.

Lyria 4 first writes a timestamped song plan that covers structure, tempo, instruments, style, and lyrics for tracks from 45 seconds up to five minutes. You steer the direction conversationally and revise specific parts after you listen. This guide shows the practical steps to open Flow Music, generate a first draft, and make precise edits.

If you already use voice agents for other creative work, the same multi-step mindset appears in our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## What Lyria 4 adds in Flow Music

Previous Lyria models generated a clip and required a full restart for changes. Lyria 4 changes that workflow.

Core capabilities include:

- Audio inputs and references: upload a vocal sample, instrument riff, drum loop, or hummed melody to guide melody, vocals, and style while keeping consistency across the track. Vocal upload availability varies by region.
- Stem generation and replacement: isolate or replace drums, bass, keys, or vocals without regenerating the whole song.
- Targeted inpainting and lyrics: rework one moment or rewrite specific lines while the melody stays locked.
- Cross-genre and multilingual adaptations: shift musical style or translate lyrics into other languages while preserving original melody, rhythm, and (for translation) vocal character.

Every generated or edited track carries an imperceptible SynthID audio watermark. You can check it in the Gemini app or at the SynthID detection portal. Google built the model with filters against existing content and requires users to follow its Terms of Service and generative AI prohibited-use policies.

![Music production workstation with digital audio software on screen](https://images.unsplash.com/photo-1632582204758-5ac65783517a?auto=format&fit=crop&w=800&q=80)

## Open Google Flow Music and start a session

Flow Music is available on Android, iOS, and the web at flowmusic.google. You need a Google account, must be 18 or older, and must be in a supported region (more than 140 countries and territories, including the US and UK).

1. Install the Google Flow Music app from the Play Store or App Store, or open the web version in a browser.
2. Sign in with your Google account.
3. Select Lyria 4 in the model selector if it is not already the default.
4. If you plan to upload personal recordings, open settings and turn off “Help improve Google Flow Music” before you upload. This stops your clips from being used for product improvement.
5. Start a new project or open the conversational chat interface.

Free accounts receive daily top-up credits. Paid plans unlock higher limits and more concurrent songs. Exact credit amounts and pricing can change; check the Flow Music pricing page for current details.

## Generate your first track from a prompt or audio reference

You can begin with text, a short audio clip, or both.

Text-only start:

1. Describe the track in the prompt box: genre, mood, tempo range, instruments, and what the lyrics should cover.
2. Mention a desired length (45 seconds to five minutes) if you have one in mind.
3. Send the prompt. Lyria 4 first produces a structured outline, then generates the audio.
4. Listen to the full draft. Note sections you want to change.

Audio reference start:

1. Record or upload a 5-to-20-second clip of humming, a riff, a drum loop, or a vocal take.
2. Tell the model how to use it: “Use this hummed melody as the main hook and build a full track around it in a mid-tempo electronic style.”
3. Generate. The model can turn a hummed melody into an instrument part or layer additional instruments and vocals around your stem.
4. Review the result. Consistency across singers and instrumentation is a stated goal of the model.

Google’s partner examples include electronic duo Mathame using audio references to reshape melodies on the fly, and producer Patrick Jordan-Patrikios building material for his album *Hallucinations* with conversational prompting and stem tools.

## Edit stems, sections, and lyrics

Once the first draft exists, you refine it without starting over.

Stem replacement:

- Select the instrument or vocal track you want to change.
- Prompt a specific swap: “Replace the drums in the chorus with a brushed kit” or “Swap the synth for acoustic guitar in the verse.”
- Generate the replacement. The rest of the arrangement stays in place.

Targeted section edits:

- Identify the timestamp or section (verse, chorus, bridge).
- Describe the change: “Rework only the first four bars of the bridge with a quieter dynamic” or “Rewrite the second line of the chorus while keeping the melody exactly the same.”
- Review the updated section against the surrounding track.

Lyric translation:

- Choose the lines or full chorus you want translated.
- Specify the target language (supported examples include Spanish, French, Italian, Portuguese, and Japanese).
- Ask the model to keep the original melody, rhythm, and vocal timbre.
- Listen and adjust phrasing if needed.

You can iterate conversationally. Ask for one change, listen, then request the next. Export options include MP3, WAV, or M4A, and you can split stems for use in a traditional DAW.

![Vocalist wearing headphones in a recording studio](https://images.unsplash.com/photo-1720722294053-9b01e4bbf40f?auto=format&fit=crop&w=800&q=80)

## Tips for stronger results

- Give concrete constraints early: approximate BPM, key instruments, and section lengths.
- Start with a short reference clip rather than a long one if you want the model to expand the idea.
- Make one type of change at a time (stems, then lyrics, then genre) so you can evaluate each step.
- Listen on headphones or studio monitors; small timing or tonal issues are easier to catch.
- Check SynthID if you need to verify that a track was generated or edited with Lyria.
- Keep personal uploads private by disabling product-improvement sharing before you begin.
- Export stems if you plan to finish the arrangement in another program.

Availability of vocal uploads can differ by product and region. In the Gemini app, Lyria 4 is currently an early preview for eligible Google AI Ultra subscribers, with full editing features expected later. Developers can access generation and editing (instrumental uploads first) through the Gemini API and Google AI Studio Music Playground. API pricing is $0.10 per song request, including editing turns.

## Watch the official walkthrough

Google DeepMind published a short series showing real workflows with Lyria 4. Episode 1 covers building a track from audio references and editing lyrics.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Lyria 4 in Google Flow Music turns song generation into an iterative studio process. You plan the structure first, anchor the track to your own audio if you choose, then edit individual stems, sections, or lyrics without regenerating the entire piece. Tracks run up to five minutes, carry SynthID watermarks, and can be exported for further work.

Open Flow Music, start with a short hummed melody or a clear text prompt, and make one targeted edit today. Check the official Google posts below for the latest availability notes and regional details.

## Sources

- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google, 15 December 2026
- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google DeepMind, 15 December 2026
- [Lyria 4 model page](https://deepmind.google/models/lyria/) — Google DeepMind
- [Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)](https://www.youtube.com/watch?v=kqsnjxIbCTg) — Google DeepMind, YouTube
