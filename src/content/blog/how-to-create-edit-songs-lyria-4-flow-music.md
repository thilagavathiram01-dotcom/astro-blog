---
title: "How to Create and Edit Songs with Lyria 4 in Flow Music"
description: "Step-by-step guide to planning, generating, and editing tracks with Google’s Lyria 4 in Flow Music using audio references and stem swaps."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1632582204758-5ac65783517a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google released Lyria 4 on December 15, 2026. The model plans a full song outline before it generates any audio. You can start from your own recording, edit one section or stem, and keep the rest of the track intact. It is available today in Google Flow Music with the full set of controls.

Earlier models forced a restart when one part did not fit. Lyria 4 keeps a timestamped plan of sections, tempo, instruments, and lyrics. That plan lets you revise a chorus or swap drums without regenerating the whole file. Tracks run from 45 seconds to five minutes at 48 kHz stereo.

![Home music studio desk with laptop, MIDI keyboard, and studio monitors](https://images.unsplash.com/photo-1794645808003-4bcdf6fa9590?auto=format&fit=crop&w=800&q=80)

## Open Google Flow Music and start a session

Go to flowmusic.google in a browser. Sign in with a personal Google account. The interface centers on a continuous Producer chat. Describe the song you want or upload an audio reference right away.

Flow Music is the full studio version. The Gemini app offers an early preview for eligible Google AI Ultra subscribers. Editing tools arrive there later. Developers can use the Music Playground in Google AI Studio or the Gemini API.

## Generate from a text prompt or your own audio

Start simple. Type a prompt such as “an upbeat indie rock song about a late-night train ride, 120 BPM, with warm electric guitar and light drums.” Lyria 4 first shows the structured outline. Review the sections, tempo, and instrumentation. Adjust the plan in chat before it renders audio.

You can also upload a recording. Acceptable references include a drum loop, guitar riff, synth line, hummed melody, or short style clip of 5 to 20 seconds. In Flow Music, vocal takes are supported. The model can build a full arrangement around the clip or turn a hummed melody into an instrument.

Once the track plays, listen from the start. Note which section needs work. The plan stays available so later prompts target specific windows.

## Edit sections, stems, and lyrics

Select a window or describe the change in chat. Example: “Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords, and tempo.” The rest of the song stays the same. You can rewrite lyrics in one section while the melody remains locked.

Stem editing isolates or swaps one instrument layer per request. Ask to remove the bass in the verse or re-orchestrate the strings around the existing vocals. Genre swaps work the same way. Turn an acoustic ballad into an electronic club mix and keep the original melody and vocals.

Lyric translation covers English, Spanish, French, Italian, Portuguese, and Japanese. The singer’s timbre, melody, and cadence stay intact. Export the finished track or stems for use in a DAW.

![Hands playing a pad controller in a music production setup](https://images.unsplash.com/photo-1757245684178-a0bdd25e56a5?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Describe the outcome and what must stay unchanged. Vague prompts produce generic results. Include genre, approximate BPM, and section structure when you know them. After the first generation, refine in short turns rather than rewriting the whole prompt.

Every generated or edited track carries a SynthID audio watermark. You can verify it in the Gemini app or at the SynthID detection portal. Prompts that name specific artists are treated as broad style inspiration on most surfaces.

If you previously used Lyria 3.5 in the Gemini app, the Flow Music workflow adds the plan and targeted edits. See the earlier overview in our [guide to creating songs with Lyria 3.5 in the Gemini app](/blog/create-songs-lyria-3-5-gemini-app/).

## Watch a short editing walkthrough

The video below shows the Flow Music chat interface and a targeted drum edit in the chorus.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0EnhSZ5kg4g"
    title="Google Lyria 4 Is Here – How to Edit Songs in Flow Music"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Availability and next steps

Lyria 4 is live in Google Flow Music today. The Gemini API and AI Studio Music Playground support instrumental uploads and multi-turn editing. The Gemini app preview for Ultra subscribers includes upgraded musicality and audio uploads. Broader editing access follows in the coming months. YouTube Shorts also receives Dream Track support.

Open Flow Music, start with a short prompt or a 10-second loop from your phone, and revise one section. The timestamped plan keeps the parts that already work while you change the rest.

**Sources**

- Google DeepMind: Lyria 4: Evolving music generation into co-production (15 December 2026)
- Google Labs: Introducing Lyria 4 in Google Flow Music (15 December 2026)
- Google DeepMind: Lyria 4 prompt guide
