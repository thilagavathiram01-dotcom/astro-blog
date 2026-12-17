---
title: "Gemini Live 1 & Duplex 1: Full-Duplex Voice AI Guide"
description: "How to use Gemini Live 1 and Duplex 1 for natural real-time voice and video conversations, with access steps, benchmarks, and developer tips."
pubDate: 2026-12-17T16:30:00
heroImage: "https://images.unsplash.com/photo-1758874384131-6b1802ea9f26?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "ai"]
noindex: false
---

Google released Gemini Live 1 and Gemini Live Duplex 1 on December 16, 2026. These models advance real-time audio-visual dialogue beyond rigid turn-taking.

Gemini Live Duplex 1 is the first full-duplex model from the company. It can see, listen, and talk at the same time. Gemini Live 1 upgrades the production engine for global scale across more than 70 languages.

Both models build on the Gemini 4 Live foundation with warmer voices and real-time video understanding. Developers can try them today in Google AI Studio. Gemini Live 1 is also rolling out in the Gemini app on mobile.

![Person speaking on a smartphone in a modern living room](https://images.unsplash.com/photo-1758874384131-6b1802ea9f26?auto=format&fit=crop&w=800&q=80)

## What Full-Duplex Means for Voice AI

Most voice assistants still operate like walkie-talkies. You finish speaking. The model waits for silence. Then it replies. Interruptions often cut the response short.

Gemini Live Duplex 1 removes those rigid boundaries. It processes continuous audio frames and live video at one frame per second while generating its own speech on the same timeline. You can think out loud, pause mid-sentence, or drop in quick acknowledgements such as “yeah” or “got it.” The model keeps its train of thought and can chime in with cues like “mm-hmm” or “right.”

It can also interject proactively to catch a mistake or push back during a debate. Both models support more than 2,000 preset voices. Duplex 1 is primarily optimized for English. Live 1 covers 70+ languages.

On the Artificial Analysis Speech-to-Speech Index, which measures task completion, reasoning, and human preference, Gemini Live Duplex 1 ranks first overall. Gemini Live 1 sits at third. Duplex 1 also averages 88.4 percent on Full-Duplex-Bench v1.5, which tests interruptions, listening cues, and background chatter.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Key Differences Between the Two Models

Gemini Live 1 targets production voice agents at scale. It improves multilingual task completion, reaches 88.0 percent on Tau-Bench 3.0 Voice (up from 79.2 percent previously), and narrates more naturally while running multi-step tool calls. It supports the Live Interactions API and the existing Live API. Platforms such as LiveKit, Pipecat, Agora, and Vercel integrate it out of the box.

Gemini Live Duplex 1 focuses on fluid collaboration. It keeps watching your camera or screen even while it speaks, so visual context stays current. Use it for brainstorming, live critique, screen co-working, or hands-free visual coaching. It runs only on the Live Interactions API over WebRTC or WebSocket under the model name gemini-live-duplex-1.

Both support implicit context caching with a 95 percent discount on cached input tokens. This lowers costs for long multi-turn sessions. Audio streams carry an imperceptible SynthID watermark so generated speech remains detectable.

![Close-up of a person speaking into a phone](https://images.unsplash.com/photo-1738566061848-80ce003ec272?auto=format&fit=crop&w=800&q=80)

## How to Try Gemini Live 1 and Duplex 1

Follow these steps to test the models today.

1. Open Google AI Studio at ai.studio. Sign in with your Google account.
2. Select Gemini Live 1 or Gemini Live Duplex 1 from the model options.
3. For Duplex 1, enable microphone access and optionally camera or screen share. Start a session and speak naturally. Test overlapping speech by saying short acknowledgements while the model talks.
4. In the Gemini app on Android or iOS, tap the Live icon. Gemini Live 1 powers the updated experience, including the ability to hand off tasks that continue after you hang up.
5. For developers, create an interaction via the Live Interactions API. Use WebRTC for Duplex 1 to handle echo cancellation and continuous framing. The official docs provide quickstart code for auth tokens and media streams.

Gemini Live 1 is generally available. Duplex 1 is in beta on v1beta with concurrency limits that scale by tier.

## Pricing and Access Details

Gemini Live 1 uses token-based pricing. Audio input runs about $0.005 per minute and audio output about $0.018 per minute on the paid tier, matching prior Live models. Text rates are $0.75 per million input tokens and $4.50 per million output tokens. A free tier exists with lower rate limits.

Gemini Live Duplex 1 bills primarily by session time. Audio costs $0.09 per minute. Audio plus 1 FPS video costs $0.105 per minute. Thinking tokens for background reasoning add extra charges. A limited free tier is available (around five requests per day). Standby pricing for idle sessions is planned but not yet active.

Check the current pricing page in Google AI Studio for exact figures, as rates can change. Critical infrastructure and enterprise access may differ from the public API.

## Practical Tips for Better Results

Use headphones or enable acoustic echo cancellation when testing Duplex 1. Open-mic speaker playback can bleed into the microphone and trigger false interruptions.

Keep tool calls fast. Slow functions can lead to filler speech or premature claims of results. Verify actual function results rather than relying only on spoken confirmations.

For multilingual production agents, start with Gemini Live 1. Reserve Duplex 1 for English-first interactive experiences where overlapping speech and continuous vision matter most.

If you are building Android apps, review related guidance on integrating Gemini models. See our earlier post on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Conclusion

Gemini Live 1 and Gemini Live Duplex 1 mark a clear step toward more natural voice interactions. Live 1 delivers reliable global-scale agents. Duplex 1 introduces true simultaneous seeing, listening, and speaking.

Try both in Google AI Studio today. For production work, start with Live 1 and its broad language support. For collaborative, visual sessions, experiment with Duplex 1 and its continuous timeline.

Official details and model cards are available on the Google blog and DeepMind pages. Pricing and limits appear in the Gemini API documentation.

### Sources

- Google blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (December 16, 2026)
- Google AI Studio Live Interactions API and Duplex documentation
- Artificial Analysis Speech-to-Speech Index and Full-Duplex-Bench v1.5 results reported by Google
