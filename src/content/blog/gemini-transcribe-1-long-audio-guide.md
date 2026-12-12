---
title: "How to Transcribe 8-Hour Audio with Gemini Transcribe 1"
description: "Step-by-step guide to Gemini Transcribe 1 for accurate batch transcription of recordings up to 8 hours in Google AI Studio and the Gemini API."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Transcribe 1 on 10 December 2026. The model handles pre-recorded audio up to eight hours long in a single request. It adds word-level timestamps, supports 93 languages, and improves accuracy over Gemini 3.5 Transcribe.

This guide shows how to use it in Google AI Studio for quick tests and via the Gemini API for production work. You will also see when to choose the companion Gemini Transcribe Live 1 model instead.

![Person speaking into a studio microphone during a recording session](https://images.unsplash.com/photo-1779223372803-c700b06c1086?auto=format&fit=crop&w=800&q=80)

## What Gemini Transcribe 1 Does

Gemini Transcribe 1 targets batch transcription of existing audio files. It processes continuous recordings up to eight hours without splitting them. Word-level timestamps let you jump to exact moments in the source. On recordings under 15 minutes it can separate up to eight speakers.

The model accepts up to 1,000 custom vocabulary terms so domain-specific names, drug names, or product codes are spelled correctly. It automatically detects the spoken language across 93 languages. Google reports a non-streaming word error rate of 2.2 percent on Artificial Analysis, down from 2.6 percent for the previous generation, and roughly 30 percent faster processing.

Gemini Transcribe Live 1 is the streaming counterpart. Use it for real-time voice agents, live phone calls on 8 kHz lines, and noisy short replies. It supports 88 languages and ranks first on Voice Arena for streaming accuracy.

Both models are available today in the Gemini API, Google AI Studio, the Gemini app, and YouTube automatic captions (including Shorts). Chrome and Google Antigravity receive them in an ongoing rollout.

## Try It in Google AI Studio

Google AI Studio is the fastest way to test the model without writing code.

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with a Google account.
2. Start a new prompt or open the model picker.
3. Select `gemini-transcribe-1` from the available models.
4. Upload an audio file (supported formats include common ones used by the Gemini API). Keep the file under the eight-hour limit.
5. Optionally add a list of custom terms in the request configuration if your domain uses specialized vocabulary.
6. Run the transcription. The response returns the text, timestamps when requested, and speaker labels on shorter files.

The free tier lets you experiment. On the free tier Google may use the content to improve its products. Switch to the paid tier when you need production guarantees and no training use of your audio.

## Call the Gemini API

For apps or automated pipelines, use the Gemini API with model ID `gemini-transcribe-1`.

Obtain an API key from Google AI Studio or Google Cloud. Then send an audio file (or a URI to a file in Google Cloud Storage) along with any custom vocabulary and a request for timestamps or diarization.

A typical flow looks like this:

- Prepare the audio (trim silence if it helps, confirm format and sample rate).
- Set the model to `gemini-transcribe-1`.
- Include up to 1,000 custom terms if needed.
- Request word-level timestamps and, for files under 15 minutes, speaker diarization.
- Handle the returned transcript and metadata.

Pricing on the paid tier is $1.25 per million audio input tokens and $7.50 per million text output tokens. Google estimates a blended rate of about $0.19 per hour of audio based on 25 audio tokens per second and 175 text tokens per minute. That is roughly 37 percent lower than Gemini 3.5 Transcribe. The free tier has no charge but allows Google to use the data for product improvement.

For real-time work switch the model string to `gemini-transcribe-live-1` and use the Live API streaming interface. Live 1 is priced higher (about $0.38 per hour blended) and is optimized for continuous audio streams rather than long pre-recorded files.

![Podcast recording setup with microphones and headphones](https://images.unsplash.com/photo-1559523161-0fc0d8b38a7a?auto=format&fit=crop&w=800&q=80)

## Practical Tips

- Prefer Gemini Transcribe 1 for meetings, podcasts, lectures, and any file you already have. Use Live 1 when the audio is arriving in real time.
- Add custom vocabulary early. It reduces errors on proper nouns and technical terms without changing the rest of the transcript.
- Speaker diarization works only on recordings shorter than 15 minutes. For longer files, run diarization on segments or accept a single-speaker transcript.
- Word-level timestamps make it straightforward to build searchable archives or synced captions.
- Test on your own audio first. Benchmarks show gains, but real-world noise, accents, and overlapping speech still vary.
- Monitor token usage. Long files consume more input tokens; the eight-hour cap is the practical limit per request.

If you already work with other Gemini models, the same authentication and client libraries apply. See our earlier post on [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for general API patterns that carry over.

## Watch the Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Y9Bg9FZlmJs"
    title="Gemini Transcribe 1 Just Launched — 8 Hours of Audio for 19 Cents"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Transcribe 1 makes long-form transcription practical in one request. You get higher accuracy, word-level timestamps, custom vocabulary, and multi-speaker support on shorter clips, at a lower price than the previous Gemini transcription model. Start in Google AI Studio to validate results on your audio, then move the same model ID into your application code via the Gemini API.

The companion Live model covers real-time use cases. Together they cover most batch and streaming transcription needs that previously required separate pipelines.

## Sources

- Google blog: [Gemini Transcribe 1: Higher-accuracy AI speech-to-text](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- Google DeepMind model card: [Gemini Transcribe 1 & Gemini Transcribe Live 1](https://deepmind.google/models/model-cards/gemini-transcribe-1/)
- Google AI Studio documentation: [Gemini Transcribe 1](https://aistudio.google.com/docs/models/gemini-transcribe-1)
- YouTube video used above (verified 12 December 2026)
