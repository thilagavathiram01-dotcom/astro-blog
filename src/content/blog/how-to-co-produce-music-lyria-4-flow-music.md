---
title: "How to Co-Produce Music with Lyria 4 in Flow Music"
description: "Step-by-step guide to using Google Lyria 4 in Flow Music for song planning, audio references, stem edits, and lyric translation."
pubDate: 2027-01-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1707690614050-c0ff0b536ad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai", "productivity", "google"]
noindex: false
---

Google’s Lyria 4 turns music generation into real co-production. Instead of generating a full track and starting over for every tweak, it builds a timestamped song plan first. You can then edit one section, swap one stem, or rewrite lyrics while keeping the rest intact.

This guide shows how to use it in Google Flow Music, the full studio experience available on the web, Android, and iOS. You need a Google account and must be 18 or older. A free plan gives daily credits with no card required.

## What Lyria 4 Adds to the Workflow

Earlier models answered a single prompt with a finished clip. Lyria 4 starts with structure. It maps intro, build-up, verse, chorus, bridge, and outro. It notes BPM, instruments, style, and lyrics for each part. Tracks run from about 45 seconds to five minutes at 48 kHz.

You can upload your own recordings—hummed melodies, guitar riffs, drum loops, or vocal takes—and anchor the arrangement to them. Prompt-controlled stem editing lets you isolate or replace instruments. Lyric translation keeps the singer’s timbre and melody across English, Spanish, French, Italian, Portuguese, and Japanese. Every output carries a SynthID watermark.

These features roll out in Flow Music today. The Gemini API and AI Studio support generation and editing (instrumental uploads on the API for now). The Gemini app offers an early preview for Google AI Ultra subscribers.

![Music studio mixing console with laptop and equipment](https://images.unsplash.com/photo-1707690614050-c0ff0b536ad3?auto=format&fit=crop&w=800&q=80)

## Step-by-Step: Make Your First Track in Flow Music

Open [flowmusic.google](https://flowmusic.google/) or search for the Google Flow Music app. Sign in with your Google account.

1. Start a new session. Describe the song in the prompt box. Include genre, mood, tempo, key instruments, and what the lyrics should cover. Example: “Upbeat indie pop, 120 BPM, bright electric guitar, female vocals about a rainy city night, three-minute length.”

2. Add an audio reference if you have one. Tap Add at the bottom of the prompt. Record a hum, upload a short clip (5–20 seconds works well for style), or drop a stem. The model builds around it rather than ignoring it.

3. Send the prompt. Lyria 4 generates a structured plan first, then the audio. Play the results and pick the version that matches your intent.

4. Refine without regenerating. Open the track and use the chat. Ask for targeted changes: “Shorten the intro to four bars,” “Make the chorus drums punchier,” or “Rewrite the second verse lyrics while keeping the melody.”

5. For precise edits, use Remix or section tools. Select a time window, describe the change (replace the guitar with strings in the bridge), and generate. Stem swaps work the same way: “Swap the bass for a synth bass in the chorus, keep everything else.”

6. Translate or restyle. Request a full lyric translation or a genre flip (“Turn this into an electronic club mix while preserving the vocal and main melody”).

7. Export. Download the full track or stems for your DAW. Formats typically include MP3, WAV, or M4A depending on the plan.

The process takes a few minutes for a usable sketch. Iteration happens in the same conversation instead of new generations from scratch.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/kqsnjxIbCTg"
    title="Build a track with audio & edit lyrics | How to with Lyria 4 (Ep. 1)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Name the structure in your prompt. “Soft piano intro, beat drops at 0:20, no vocals until the chorus, warm ending” gives clearer direction than “chill beat.”

Upload clean references. A short hummed melody or isolated drum loop anchors better than a dense full mix. Confirm you hold the rights to any uploaded audio.

Keep the plan in mind. Because edits reference the timestamped outline, specify sections (“in the bridge”) or time ranges. The model preserves what you do not mention.

Check the watermark. Use the Gemini app or SynthID tools if you need to verify provenance later.

Limits still exist. Very short local tweaks inside dense mixes, fine mixing adjustments, complex time-signature changes, and some lyric pronunciation remain areas of improvement. Test a few versions before committing to a direction.

If you work with other Google AI tools, the same conversational style appears in [building Android apps with Google AI Studio](/blog/build-android-apps-google-ai-studio/). The pattern of planning first, then refining specific parts, transfers across creative tasks.

![Headphones resting on an audio mixing console](https://images.unsplash.com/photo-1697884750207-3697ef106d93?auto=format&fit=crop&w=800&q=80)

## Access, Pricing, and Next Steps

Flow Music is the best starting point for most users. Free daily credits cover several tracks. Paid plans add volume. On the Gemini API, each request (including edits) costs around $0.10 on the paid tier; blocked requests are not billed. AI Studio offers a Music Playground for testing.

Broader Gemini app access and full editing features arrive over the coming months. YouTube Dream Track integration is rolling out for Shorts and Studio.

Start with a short reference and a clear structure prompt. Iterate on one section at a time. Export stems when you want to finish the arrangement in your own tools. The shift from one-shot generation to planned co-production makes the difference for usable results.

## Sources

- [Lyria 4: Evolving music generation into co-production](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) — Google DeepMind, December 15, 2026
- [Introducing Lyria 4 in Google Flow Music](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) — Google, December 15, 2026
- Official Flow Music and Gemini API documentation for access and feature availability
