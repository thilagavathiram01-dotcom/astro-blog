---
title: "How to Create Songs with Lyria 4 in Flow Music"
description: "Step-by-step guide to Lyria 4 in Google Flow Music. Hum melodies, upload references, edit stems and sections for tracks up to five minutes."
pubDate: 2026-12-20T16:00:00
heroImage: "https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google released Lyria 4 on December 15, 2026. The model works as a studio collaborator inside Google Flow Music. It plans a full song structure before generating any audio, then lets you edit individual sections, stems, or lyrics without starting over.

Tracks run from 45 seconds to five minutes at 48 kHz. You can begin with a text description, a hummed melody, or an uploaded audio reference. Free accounts get daily credits. You must be 18 or older.

This guide walks through the exact steps to create and refine your first track.

## Open Google Flow Music and start a session

Go to flowmusic.google in a browser, or open the Flow Music app on Android or iOS. Sign in with your Google account and accept the terms.

Click New session on the left. The interface uses a continuous chat, similar to the Gemini agent. The model selector should show Lyria 4. If it does not, open settings at the bottom of the prompt box and choose it.

Confirm you have credits remaining for the day. Free plans include a daily allowance; paid plans raise the limit.

![Home music studio desk with laptop and keyboard](https://images.unsplash.com/photo-1794645808003-4bcdf6fa9590?auto=format&fit=crop&w=800&q=80)

## Describe the song or add a reference

In the prompt box, write a clear brief. Include genre, mood, tempo in BPM, main instruments, vocal style if any, and approximate length. Example: “High-energy synth-pop track with female vocals about a rainy night in Tokyo, 110 BPM, around two minutes.”

For better control, open the Add button below the prompt. You can record a short vocal or instrumental clip with your microphone, upload an audio file up to 40 MB, or even add an image for lyrics or cover inspiration.

A hummed melody or 5-to-20-second style clip works well as an anchor. The model builds the rest of the arrangement around it while keeping the core idea intact.

Send the prompt. Lyria 4 first shows a timestamped song plan: intro, verse, chorus, bridge, outro, with notes on tempo, instruments, and lyrics for each section. Review this plan. Request changes such as “shorten the intro to four bars” or “add a piano in the bridge” before generating the full audio.

## Generate, listen, and edit sections

Once the plan looks right, generate the track. Hover over the result and press Play. Listen all the way through.

To refine, open the song and type a targeted request in the chat. Examples that work well:

- Change only the drums in the chorus to a brushed kit. Keep the vocal melody, chords, and tempo.
- Rewrite the second verse lyrics to sound more hopeful. Leave everything else unchanged.
- Translate the chorus into Spanish while keeping the original melody and vocal timbre.

For precise edits, use the editor (still in beta on some accounts). Select a time range on the waveform, describe the change, and generate. The rest of the track stays the same.

You can also isolate or replace individual stems (vocals, drums, bass, etc.). Download the finished track as MP3, WAV, or M4A. Stems download as a zip when available.

![Close-up of headphones and music equipment on a desk](https://images.unsplash.com/photo-1725272408390-71281ca0bdfd?auto=format&fit=crop&w=800&q=80)

## Tips for stronger results

Start simple. A short instrumental bed for a video is easier than a full five-minute song on the first try. Specify “instrumental only” if you do not want vocals.

Name the structure explicitly: “soft piano intro, beat drops at 0:20, no vocals, warm ending.” This helps the planning step.

Keep references short and clear. A clean hummed hook or a single guitar riff guides the model better than a long, muddy recording.

Iterate in small steps. After the first generation, fix one thing at a time. Large simultaneous changes can drift from the original idea.

Every generated or edited track includes a SynthID audio watermark. This marks the output as AI-created for transparency.

For developers who want to integrate music generation into apps, the Gemini API supports Lyria 4. See the official documentation for the Music Playground in Google AI Studio.

If you are already using Gemini models for coding or agent workflows, the same principles of clear intent and verification apply here. Check the tips in our [guide on working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0EnhSZ5kg4g"
    title="Google Lyria 4 Is Here – How to Edit Songs in Flow Music & Who Gets It in Gemini"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Where else you can try Lyria 4

Flow Music gives the fullest set of creation and editing tools today, on web, Android, and iOS.

Google AI Ultra subscribers get an early preview inside the Gemini app, focused on generating from hums or audio references. Full editing tools arrive later.

Developers can call the model through the Gemini API and the Music Playground in Google AI Studio. Instrumental uploads are available now; vocal uploads are coming. Gemini for business is in private preview.

On YouTube, Lyria 4 powers Dream Track for custom soundtracks in Shorts (and soon in Studio).

## Conclusion

Lyria 4 turns music generation into an iterative studio process. You plan the structure first, generate the audio, then refine specific sections, stems, or lyrics while the rest stays locked.

Open Flow Music, start with a clear prompt or a short reference recording, review the song plan, and edit in small steps. The free tier is enough to experiment and produce usable tracks for videos, presentations, or personal projects.

**Sources**

- Blog.google: Introducing Lyria 4 in Google Flow Music (December 15, 2026)
- Google DeepMind: Lyria 4 model details
- Google Flow Music official site and help documentation
- YouTube: Google Lyria 4 editing demonstration
