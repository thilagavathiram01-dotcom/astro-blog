---
title: "Create and Edit Songs with Lyria 4 in Flow Music"
description: "Step-by-step guide to creating and editing songs with Google’s Lyria 4 in Flow Music using audio references, section edits, and stem swaps."
pubDate: 2026-12-30T12:00:00
heroImage: "https://images.unsplash.com/photo-1794645808003-4bcdf6fa9590?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "google"]
noindex: false
---

Google released Lyria 4 on 15 December 2026. The model plans a full song structure before it generates any audio. It also lets you start from your own recordings and edit specific sections or instruments without regenerating the entire track.

This guide shows how to create and refine songs in Google Flow Music, the studio environment where Lyria 4’s full set of controls is available. If you used earlier Lyria models in the Gemini app, the [Lyria 3.5 song creation guide](/blog/create-songs-lyria-3-5-gemini-app/) covers those workflows.

![Home music studio setup with laptop, keyboards and monitors](https://images.unsplash.com/photo-1794645808003-4bcdf6fa9590?auto=format&fit=crop&w=800&q=80)

## What Lyria 4 changes

Lyria 4 maps out timestamped sections (intro, verse, chorus, bridge, outro), tempo, instrumentation, style and lyrics before it produces sound. Tracks can run from 45 seconds up to five minutes in 48 kHz stereo.

Key capabilities include:

- Audio references: upload a drum loop, guitar riff, synth line, vocal take, or hummed melody and build around it.
- Section and stem editing: rework lyrics or replace instruments in a chosen window while the rest of the song stays the same.
- Genre and language shifts: move a track between styles or translate lyrics while keeping the original melody and vocal character.

Every generated or edited track includes a SynthID audio watermark. You can verify it in the Gemini app or at the SynthID detection portal. This supports transparency when you share or use the audio.

## Access Google Flow Music

You need a Google account, must be 18 or older, and must be in a supported region. The free plan requires no credit card and includes daily credits plus unlimited downloads.

1. Go to [flowmusic.google](https://flowmusic.google/) or open the Google Flow Music app on Android or iOS.
2. Select Continue with Google and sign in.
3. Accept the terms. On first login you can optionally link Google AI membership benefits.

Once signed in, select New session on the left to start a conversation with the producer. You can also explore existing songs or spaces from the left sidebar if you have previous work.

## Create your first song

In the prompt box, describe the track. Google’s own example is: “Make a high-energy synth-pop track with female vocals about a rainy night in Tokyo.”

You can also specify length, tempo, instruments, or mood. Select Send. Flow Music generates results; hover over a track and select Play to listen. Generation usually takes under a minute for shorter tracks.

Optional references sit at the bottom of the prompt box:

- Recording: capture audio from your microphone (hum a melody, sing a hook, or play an instrument). Trim is available for recordings up to about four minutes in some views.
- Audio: upload an existing file (drum loop, riff, or vocal take). Vocal uploads vary by region and product; the Gemini API currently accepts instrumental uploads only.
- Image: supply a picture to inspire lyrics or cover art.

After generation, rate tracks with the available feedback controls if they appear. This helps future results align better with your preferences. You can also start a new session and remix a favorite track to build a variation.

![Professional recording studio with monitors and mixing console](https://images.unsplash.com/photo-1760780567530-389d8a3fba75?auto=format&fit=crop&w=800&q=80)

## Edit sections, stems and style

Open Songs on the left, select a track, or use Remix to attach it to the prompt box. Then describe the change.

Examples that work well:

- “Shorten the intro to 4 bars.”
- “Add a bridge before the final chorus.”
- “Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords and tempo.”
- “Make the kick drum punchier.”
- “Change the instruments to an acoustic folk vibe.”

You can also request stem isolation or replacement, lyric rewrites that preserve the melody, or a full genre flip (for example, moving an Island Pop groove into R&B). Because the underlying plan stays timestamped, targeted edits leave the rest of the arrangement intact.

Voice Mode is available in some sessions: open it, allow microphone access, and speak revisions while holding the on-screen control or the P key. The producer can respond with clarifying questions.

## Practical workflow examples

Start with a short reference and expand it. Record a 10-second guitar riff or hummed chorus, then prompt: “Build a full three-minute indie track around this riff with male vocals and a steady drum groove.” Listen, then request a bridge or a different vocal style on the second chorus only.

For lyric work, generate a draft, then say: “Rewrite the second verse with more concrete images about city lights. Keep the melody and rhyme scheme.” Or translate: “Translate the chorus into Spanish while keeping the original vocal timbre and rhythm.”

Genre experiments are straightforward. After a basic track, try: “Flip this into an R&B version. Preserve the main melody and lyrics but slow the tempo slightly and replace the synths with electric piano and soft drums.”

## Tips for better results

Start with a clear, specific prompt that names genre, energy, vocal style and subject. Adding your own short audio reference (5–20 seconds) anchors the output more tightly than text alone.

When editing, name the exact section or stem and state what must stay unchanged. Short local tweaks inside dense mixes and fine mixing adjustments are still improving, so test a couple of phrasings if the first edit does not land exactly where you want.

Download finished tracks in MP3, WAV or M4A. You can also split stems or open a track in the editor for further adjustments. For DAW work, Flow Music can export certain instrument and effect plugins as VST3 or AU files on macOS after you request a plugin version.

If you previously created songs with Lyria 3.5, the same conversational style still applies, but Lyria 4 adds the structured plan, longer maximum length, and native section/stem controls. Save ingredients (favorite vocal takes or loops) so you can reuse them across sessions.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UTa6klmVhPU"
    title="Google Lyria 4: The New King of AI Music Generation? (Flow Music)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limits and availability

Lyria 4 is available today in Google Flow Music. The Gemini API and AI Studio Music Playground support generation and editing (instrumental uploads on the API; vocal uploads coming later). An early preview is rolling out in the Gemini app for eligible Google AI Ultra subscribers. YouTube Dream Track uses it for custom soundtracks in Shorts (and soon in Studio).

Prompts that name specific artists are treated as broad inspiration. Outputs are filtered against existing content. Users must follow the Terms of Service and Gen AI prohibited-use policies. Very short local tweaks in dense mixes, complex time-signature changes, and certain lyric pronunciations remain active areas of improvement.

## Sources

- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google DeepMind, 15 December 2026
- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google, 15 December 2026
- [Create & manage songs in Google Flow Music](https://support.google.com/flow/answer/17084348) — Google Flow Help
- [Get started with Google Flow Music](https://support.google.com/flow/answer/17083868) — Google Flow Help
