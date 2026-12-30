---
title: "How to Use Lyria 4 in Google Flow Music to Create and Edit Songs"
description: "Practical guide to Lyria 4 in Google Flow Music: generate full tracks, upload stems, edit sections, translate lyrics, and export. Available for adults 18+."
pubDate: 2026-12-30T17:30:00
heroImage: "https://images.unsplash.com/photo-1511379938547-c1f69419868d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "productivity", "google"]
noindex: false
---

Google released Lyria 4 on 15 December 2026. It is a music model that generates full songs up to five minutes long and lets you edit specific sections, stems, or lyrics without starting over. The full feature set is available in Google Flow Music.

Lyria 4 works as a studio collaborator. It builds a structured plan before generating audio, accepts your own recordings as references, and supports stem isolation and multilingual lyric translation. This guide walks through the practical steps on the free plan.

## Open Google Flow Music and confirm Lyria 4

Go to flowmusic.google (or the Flow Music app on Android or iOS) and sign in with a Google account. You must be 18 or older and in a supported region. The free plan requires no credit card.

Start a new session. Check the model selector and choose Lyria 4 if it is not already selected. The interface is simple: a prompt box at the bottom, a session list on the left, and an editor that appears after the first generation.

Free accounts receive daily credits. Higher-volume work or certain advanced exports may require a Google AI plan.

## Generate your first track from a text prompt

Describe the song in the prompt box. Include genre, mood, tempo, key instruments, and what the lyrics should be about. You can also paste your own lyrics.

Example: “High-energy synth-pop track with female vocals about a rainy night in Tokyo. Tempo around 120 BPM. Include a catchy chorus and a short instrumental break.”

Submit the prompt. Lyria 4 first creates a timestamped song plan (intro, verses, chorus, bridge, outro) with tempo, instrumentation, and lyrics. Review the plan if the interface shows it, then let it generate the audio. Tracks range from about 45 seconds to five minutes at 48 kHz stereo.

Listen to the result. You can download it as MP3 or WAV, or open it in the editor for changes.

![Musician working at a studio desk with keyboard and laptop](https://images.unsplash.com/photo-1511379938547-c1f69419868d?auto=format&fit=crop&w=800&q=80)

## Build around your own recording or hummed melody

Lyria 4 accepts audio references. Click the Add button in the prompt area. You can record directly with your microphone, upload a file (instrumental stem, guitar riff, drum loop, or vocal take), or hum a short melody.

The model can layer new instruments around your clip, turn a hummed melody into a full arrangement, or generate a track that matches the style and rhythm of your upload. Vocal uploads are supported in Flow Music; pure instrumental references work in the API as well.

Keep the reference short (a few seconds to about 20 seconds works well for style matching). After generation, open the editor to swap individual stems or adjust sections while keeping the parts you like.

## Edit sections, stems, and lyrics without regenerating the whole song

Open a finished track in the editor. You can isolate or replace individual stems (drums, bass, guitar, keys, vocals). You can also select a specific time range and rewrite only that section.

Common edits include:

- Change the genre while preserving the melody and lyrics.
- Rewrite a verse or chorus line and keep the original melody and rhythm.
- Translate lyrics into English, Spanish, French, Italian, Portuguese, or Japanese while retaining the singer’s vocal timbre.
- Extend or shorten a section.

Each edit turn is treated as a new request in the API (billed per request on the paid tier). In Flow Music the free plan covers a limited number of edits per day.

![Audio waveform and music production interface on a laptop](https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=800&q=80)

## Export and practical tips

Download finished tracks in MP3, WAV, or M4A. Flow Music also supports creating a simple video from the track if you need social content.

Tips that improve results:

- Lead with the genre and mood. “Early 1990s boom-bap hip-hop” is clearer than “cool beat.”
- Provide section structure or timestamps if you have a clear form in mind.
- Use a short audio reference when you want a specific vocal style or instrumental feel.
- Edit one element at a time. Stem swaps and section rewrites stay more consistent than asking for many changes at once.
- All generated audio carries a SynthID watermark. You can verify it in the Gemini app if needed.

If you also work with Gemini’s text and image models, the same clear, structured prompting style carries over. For broader Gemini developer tips, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Watch a walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UTa6klmVhPU"
    title="Google Lyria 4: The New King of AI Music Generation? (Flow Music)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Lyria 4 turns music generation into an iterative studio process. Start with a clear prompt or a short recording in Google Flow Music, review the song plan, generate the track, then edit only the sections or stems you want to change. Free accounts can try the full workflow today.

The model handles full-length songs, stem-level control, and lyric translation while keeping melody and vocal character intact. Open Flow Music, generate one short track, and test a single stem swap—that is the fastest way to see the difference from earlier music models.

## Sources

- Google blog: Lyria 4 launches in Google Flow Music (15 December 2026)
- Google DeepMind model page for Lyria 4
- Google AI Studio documentation on music generation with Lyria 4
- Google Flow Music help pages on audio references and stem editing
