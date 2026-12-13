---
title: "How to Evaluate and Tune GPT-Live with Audio Understanding"
description: "Step-by-step guide to evaluate pronunciation, regional accents, and dialect consistency in GPT-Live conversations using Audio Understanding and automate the tuning loop."
pubDate: 2026-12-13T18:00:00
heroImage: "https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "chatgpt"]
noindex: false
---

A shopping assistant greets a customer by name, checks a delivery date, and confirms the package will arrive in time. The transcript looks perfect. Then you play the recording and hear the assistant mispronounce the customer’s name twice.

Other problems hide even better. A voice can sound natural yet miss the regional accent you chose. An assistant may slowly adopt the caller’s dialect even when you want it to keep the brand voice you designed. Listening to every test call yourself does not scale, especially across languages.

OpenAI’s December 11, 2026 guide shows how to use Audio Understanding to evaluate GPT-Live recordings and automate the tuning loop. You send a recording plus a specific question to a frontier model through the Responses API. The model returns a description of what it hears plus timestamps so you can replay the exact moments that need attention.

## What Audio Understanding catches that transcripts miss

Audio Understanding analyzes speech, music, and background sounds. For voice agents it checks qualities the transcript never shows:

- Accent, regional fit, and pronunciation
- Pacing, pauses, intonation, and naturalness
- Voice consistency across turns
- Language switches and spoken accuracy
- Turn-taking and response timing
- Audio artifacts such as clipping or broken words

You define success before you start. A numerical scale works well for comparing voices. A simple rubric (Full pass / Partial pass / Fail / Not applicable) works when you need a binary decision on one requirement.

![Studio microphone ready for voice recording](https://images.unsplash.com/photo-1650513737281-882e597ee5e5?auto=format&fit=crop&w=800&q=80)

## Step-by-step: record, evaluate, revise, compare

The loop has four stages.

1. **Record.** Generate a passage or multi-turn conversation with your current voice and session instructions. This becomes the baseline.
2. **Evaluate.** Send the recording and your criteria to Audio Understanding. Ask for scores or pass/fail judgments plus timestamps for any problems.
3. **Revise one thing.** Change either a session instruction (for a single word or situation) or the voice description (then create a new voice with prompt-to-voice). Do not change both at once.
4. **Replay and compare.** Run the same caller material again and ask Audio Understanding to score the new recording against the same rubric, ideally without revealing which take came first.

Repeat until the relevant criteria reach Full pass or you hit a practical limit (for example, ten rounds).

## Pronunciation cue without changing the voice

In one test the shopping assistant mispronounced the name Lakshmi twice in a short Hindi passage. The team kept the same voice and added a short pronunciation cue to the session instructions:

> लक्ष्मी — अंत में ‘क्ष्मी’, ‘क्ष्माई’ नहीं

After the cue, Audio Understanding reported that both mentions matched the requested pronunciation. In a blind comparison it preferred the second take for the name while rating overall Hindi delivery a tie.

This is the preferred first move when you like the voice but need a specific word corrected.

## Tuning a custom voice for regional accent

The team wanted an accent familiar to listeners in central and northern Spain. The baseline voice scored only 1.3/5 for regional fit even though naturalness scored 4/5.

They used Codex to automate the loop. In each round Audio Understanding scored three excerpts, compared them with the baseline, and described what sounded off. Codex revised the voice description, created a new voice with prompt-to-voice, and recorded the same passage.

| Model judgment | Baseline | Peninsular Spanish | Madrid + pronunciation |
| --- | --- | --- | --- |
| Regional fit | 1.3/5 | 2.0/5 | 5.0/5 |
| Naturalness | 4.0/5 | 4.0/5 | 4.0/5 |
| Pace & pauses | 4.3/5 | 4.7/5 | 4.7/5 |
| Clarity | 5.0/5 | 5.0/5 | 5.0/5 |
| Consistency | 5.0/5 | 5.0/5 | 5.0/5 |

Scoring only naturalness would have hidden the improvement. Separating regional fit showed the Madrid voice reaching 5/5 across excerpts.

## Checking dialect consistency across a full call

A single turn can confirm an accent. Longer calls reveal gradual drift. The team tuned a custom voice to stay in Gulf Arabic (Khaleeji) regardless of the caller’s dialect. They generated synthetic conversations of at least five turns with GPT-Live, then used Audio Understanding feedback to refine both voice and prompt.

In two key tests (one Egyptian Arabic caller, one Levantine Arabic caller) the final combination kept Khaleeji wording, pronunciation, and rhythm on all ten replies.

## Practical tips for reliable results

- Change one factor at a time. Test the four combinations (original/new voice × original/revised instructions) on the same caller recordings when you need to isolate effects.
- Write criteria a listener can actually judge. Include reference facts or pronunciation targets the model needs.
- Calibrate against human listeners who know the language. Replay clips where scores differ and revise the rubric if necessary.
- Leave out voice names, generation prompts, and previous scores when you ask for a blind comparison.
- Save prompts, voice IDs, recordings, and scores so you can detect regressions later.

You can hand the whole loop to Codex with a clear goal and stopping condition, for example: “Stop after ten rounds or when every relevant criterion earns a Full pass. Flag any regressions.”

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Sxn7LP2ijrg"
    title="Evaluating GPT-Live"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Putting it together for your agent

Start with one concrete problem you already hear in a recorded call. Add a pronunciation cue or revise a single phrase in the voice description, replay the same material, and let Audio Understanding compare the takes. If you are just getting started with GPT-Live, pair this evaluation practice with the setup steps in our guide to [building a GPT-Live-1 voice agent with the API](/blog/how-to-build-a-gpt-live-1-voice-agent-with-the-api/).

Audio Understanding does not replace human review for high-stakes agents, but it removes the bottleneck of listening to every test call yourself. The official cookbooks on the OpenAI Developers site contain runnable notebooks that implement the exact loop described here.

**Sources**

- [Evaluating and tuning GPT-Live conversations with Audio Understanding](https://developers.openai.com/blog/evaluating-gpt-live-with-audio-understanding) (OpenAI Developers, December 11, 2026)
- [Guide on Evaluating & Tuning GPT-Live Conversations with Audio Understanding](https://developers.openai.com/cookbook/examples/audio/audio_understanding_voice_tuning_guide)
- [Evaluating and tuning GPT-Live voices with Audio Understanding](https://developers.openai.com/cookbook/examples/audio/audio_understanding_voice_tuning)
- [Audio understanding](https://developers.openai.com/api/docs/guides/audio-understanding) API documentation
- [Evaluating GPT-Live](https://developers.openai.com/api/training/gpt-live/8-evaluating-gpt-live) training lesson
