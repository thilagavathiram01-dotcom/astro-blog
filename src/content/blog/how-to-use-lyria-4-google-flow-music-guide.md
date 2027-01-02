---
title: "How to Use Lyria 4 in Google Flow Music"
description: "Step-by-step guide to creating, editing stems, and refining songs with Lyria 4 in Google Flow Music using audio references and prompts."
pubDate: 2027-01-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

Google released Lyria 4 on December 15, 2026, as its newest music model for co-production. It plans a full song structure before generating audio and supports targeted edits to sections or individual stems without regenerating the entire track. You can start from a text prompt, a hummed melody, or an uploaded audio clip in Google Flow Music.<grok type="render_inline_citation" citation_id="175" />

The model produces tracks from 45 seconds to five minutes at 48 kHz stereo. It works in Google Flow Music for full creation and editing, with additional access via the Gemini API, Google AI Studio, and a limited preview in the Gemini app for Google AI Ultra subscribers. Every generated or edited track includes a SynthID audio watermark.<grok type="render_inline_citation" citation_id="206" />

## Access Google Flow Music

Open flowmusic.google in a web browser or install the Google Flow Music app on Android or iOS. Sign in with a Google account. You must be 18 or older and in a supported region. The free plan provides daily credits with no credit card required. Paid plans tied to Google AI Plus, Pro, or Ultra increase limits and concurrent generations.<grok type="render_inline_citation" citation_id="176" />

Select New session or start in the Producer chat. Confirm Lyria 4 appears as the available model. The interface centers on a continuous conversation similar to the Gemini agent, so you can refine ideas across multiple turns.

![Music production studio with computer and audio equipment](https://images.unsplash.com/photo-1754435619365-ee0c7f638622?auto=format&fit=crop&w=800&q=80)

## Create Your First Track

Describe the song in the prompt box. Include genre, mood, tempo, key instruments, and what the lyrics should cover. You can paste your own lyrics or let the model draft them. For example: "Make a high-energy synth-pop track with female vocals about a rainy night in Tokyo, around 2 minutes, 110 BPM."

Lyria 4 first maps a structured outline. It sets sections such as intro, build-up, verse, chorus, bridge, and outro, along with timestamps, tempo, instrumentation, style, and lyrics. Review this plan before full generation. You can request changes to the plan conversationally.<grok type="render_inline_citation" citation_id="175" />

Add an audio reference if you have one. Upload a guitar riff, drum loop, synth line, or short vocal take (up to about 40 MB). You can also hum or sing a melody directly into the microphone. The model uses this as an anchor for melody, style, or instrumentation while generating the full arrangement. Vocal uploads face regional restrictions in some areas, including parts of the EEA.<grok type="render_inline_citation" citation_id="180" />

Send the prompt. Listen to the results. Hover to play and select the version you prefer. Download in MP3, WAV, or M4A. Free and paid plans both support unlimited downloads of completed tracks.

## Edit Sections and Stems

Open an existing song from the Songs list. Describe a precise change in the chat. Examples include "Shorten the intro to 4 bars," "Make the kick drum punchier," or "Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords, and tempo."

For surgical edits, use the Remix tools. Choose Extend or Replace, select the specific section of the waveform, describe the change, and generate. The rest of the track stays intact. You can isolate or replace a single instrument or vocal stem in one turn.<grok type="render_inline_citation" citation_id="182" />

Lyric edits work the same way. Rewrite a specific line or verse while the model preserves the original melody and rhythm. You can also request melody-preserving lyric translation into languages such as Spanish, French, Italian, Portuguese, or Japanese.

Genre shifts and restyles follow the same pattern. Ask to turn the arrangement into early-2000s jungle or a classical version while keeping core musical ideas. The model extracts or reimagines stems as needed.<grok type="render_inline_citation" citation_id="225" />

![Home recording studio setup with keyboard, speakers, and guitar](https://images.unsplash.com/photo-1764669930307-4ba89f8469af?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Name the structure explicitly. A prompt that lists "soft piano intro, beat drops at 0:20, no vocals until chorus" produces more usable results than a vague "chill beat." Review the song plan and adjust it before committing to full audio.

Start with your own recording when possible. A 5-to-20-second hummed melody or instrument loop gives the model a stronger anchor than text alone. Then layer additional parts one by one.

Make one change at a time. After a stem swap or section edit, listen from a few bars before the change through a few bars after. Ask for a follow-up if the transition needs smoothing.

Export stems if you plan to finish in a DAW. Flow Music supports stem isolation so you can bring individual tracks into other software.

## Related Tools and Limitations

Developers can call the lyria-4 model through the Gemini API or try it in the Music Playground inside Google AI Studio. The API charges a flat rate per request on the paid tier. In the Gemini app, eligible Google AI Ultra subscribers get an early preview with audio uploads; full editing arrives later.<grok type="render_inline_citation" citation_id="206" />

If you already use the Gemini agent for everyday tasks, the continuous chat style in Flow Music will feel familiar. See our guide on [how to use the new Gemini agent app](/blog/how-to-use-new-gemini-agent-app/) for related productivity workflows.

Current limits include challenges with very short local edits inside dense mixes, fine mix adjustments, complex meter changes, and pronunciation in some languages. Google continues to improve these areas. All outputs carry SynthID watermarking and C2PA credentials for transparency.

## Watch a Walkthrough

Google DeepMind published a short series on practical workflows. This episode shows how to build a track from an audio reference and edit lyrics:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Lyria 4 shifts music generation from one-shot prompts to iterative co-production. You plan the structure, anchor it with your own audio when useful, then refine individual sections and stems while keeping what already works. Start at flowmusic.google, describe a clear idea, and iterate from there. The same principles apply whether you need a short loop or a full five-minute track.

## Sources

- Google Labs: Introducing Lyria 4 in Google Flow Music (December 15, 2026)
- Google DeepMind: Lyria 4: Evolving music generation into co-production (December 15, 2026)
- Google DeepMind YouTube: Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)
- Google Flow Music help and product pages
