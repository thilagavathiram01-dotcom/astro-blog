---
title: "How to Create Songs with Lyria 4 in Google Flow Music"
description: "Step-by-step guide to generating and editing full songs with Google Lyria 4 in Flow Music using audio references, stems, and section edits."
pubDate: 2027-01-01T12:00:00
heroImage: "https://images.unsplash.com/photo-1760780567530-389d8a3fba75?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Hum a short melody on your phone and turn it into a finished five-minute song. Google’s Lyria 4 model, released on 15 December 2026, makes that possible inside Flow Music. It plans the full arrangement first, then lets you edit individual sections or stems without starting over.

This guide shows exactly how to start a track, use your own audio, refine lyrics and instruments, and download the result.

## What Lyria 4 Adds to Flow Music

Lyria 4 is Google DeepMind’s latest music generation model. It works as a studio collaborator rather than a one-shot generator. Before it produces any audio, it creates a timestamped song plan that covers structure, tempo, instruments, style, and lyrics for tracks from about 45 seconds to five minutes.

Key capabilities confirmed in Google’s announcement include:

- Audio references: upload a vocal sample, instrument riff, drum loop, or hummed melody to guide melody, vocals, and style while keeping consistency across the track.
- Stem generation and replacement: isolate or swap instruments or vocals with precision.
- Targeted inpainting: rework one section or rewrite specific lyric lines while the rest of the song stays the same.
- Cross-genre and multilingual adaptations: shift style or translate lyrics while preserving the original melody, rhythm, and vocal character.

Every generated or edited track includes an imperceptible SynthID watermark. You can verify it in the Gemini app or at Google’s SynthID detection portal. Output is 48 kHz stereo audio.

Flow Music is available on the web at flowmusic.google, plus dedicated Android and iOS apps. A free plan exists with daily credits for users 18 and older in supported countries. Higher limits come with paid Flow Music plans or Google AI subscriptions.

![Professional recording studio setup with mixing console and speakers](https://images.unsplash.com/photo-1707690614050-c0ff0b536ad3?auto=format&fit=crop&w=800&q=80)

## How to Start Your First Song

1. Open Flow Music in a browser or install the official app from the Play Store or App Store. Sign in with a personal Google account.
2. Confirm you are 18 or older and in a supported region. The free plan requires no credit card.
3. Start a new session. Look for the model selector (often labeled Producer or Music model) and choose Lyria 4 if it is not already selected.
4. Type a clear prompt in the chat box. Include genre, mood, tempo range, key instruments, and what the lyrics should be about. Example: “Upbeat indie pop track, 110 BPM, bright guitars and synths, female vocals, lyrics about a late-night drive in the rain, around three minutes.”
5. Optionally add an audio reference. Tap the add or upload control to record a hum, sing a short phrase, or upload a short clip (guitar riff, drum loop, or vocal take). Google notes that vocal upload availability can vary by region.
6. Send the prompt. Lyria 4 first shows or uses the structured song plan. Review the outline if presented, then generate the audio.
7. Listen to the result. Play sections and note what works.

Tracks render quickly enough for rapid iteration. Start with shorter lengths if you want faster feedback.

## Editing Sections, Stems, and Lyrics

The real power appears after the first generation. You do not need to regenerate the whole song for small changes.

- Select a time range or section (intro, verse, chorus) and ask for a targeted change. Example: “Make the drums in the chorus punchier with a tighter snare, keep the vocals and chords the same.”
- Request stem isolation or replacement. “Replace the bass with a warmer synth bass from 1:20 to 1:45.”
- Edit lyrics locally: “Change the second line of the chorus to ‘We keep driving past the city lights’ while keeping the melody.”
- Translate: “Translate the verses into Spanish while preserving the melody and vocal style.” Supported languages include English, Spanish, French, Italian, Portuguese, and Japanese according to coverage of the launch.
- Genre shift: “Turn the whole track into a lo-fi hip-hop version but keep the same vocal melody and structure.”

Use the Remix or Editor tools in Flow Music for visual section selection when available. Make one change at a time so you can compare results easily. After each edit, listen before the next request.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Describe structure in the initial prompt. Mention intro length, when the beat drops, and whether you want a bridge. Specificity reduces the number of later edits.

Upload clean, short references (5–20 seconds works well for style anchors). A hummed melody or single instrument loop gives the model a clear anchor without conflicting material.

Check the song plan when it appears. Adjust tempo, instruments, or lyric themes conversationally before full generation if the outline does not match your idea.

Download the finished track and any available stems for use in a DAW. Flow Music supports export so you can continue mixing or adding live elements.

Respect intellectual property. Prompts that name specific living artists are treated as broad inspiration. Do not upload copyrighted material you do not have rights to use. Review Google’s Gen AI prohibited use policies.

If you also use Gemini for other creative tasks, the same continuous conversation style appears in the new Gemini Agent. See our guide on [using Agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/) for hands-free workflows.

![Mixing desk and laptop in a recording studio](https://images.unsplash.com/photo-1661261400335-7dc71eb2b5a6?auto=format&fit=crop&w=800&q=80)

## Where Else You Can Access Lyria 4

Google Flow Music is the full studio experience with the complete editing toolkit on day one. Developers can call the lyria-4 model through the Gemini API and Google AI Studio (instrumental uploads first, vocal uploads expanding later). An early preview with audio uploads is available inside the Gemini app for eligible Google AI Ultra subscribers; full editing there rolls out later. YouTube uses related Lyria capabilities for Dream Track in Shorts.

## Conclusion

Lyria 4 turns song creation into a multi-turn studio session. Start with a prompt or your own hummed idea, review the plan, generate the track, then refine one section or stem at a time. The free tier in Flow Music lets most people try the full workflow without payment. Open flowmusic.google today, select Lyria 4, and build the track that has been stuck in your head.

## Sources

- Google Blog: Introducing Lyria 4 in Google Flow Music (15 December 2026)
- Google DeepMind model information and SynthID documentation
- Flow Music official site and app listings
