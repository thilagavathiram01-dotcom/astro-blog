---
title: "How to Try Gemini Live Duplex 1 in AI Studio"
description: "Step-by-step guide to testing Gemini Live Duplex 1 full-duplex audio and video conversations in Google AI Studio."
pubDate: 2027-01-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1759984782076-2909625b0aa8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai-tools", "google"]
noindex: false
---

Gemini Live Duplex 1 lets you talk over the model while it talks back, and it keeps watching your camera or screen the whole time. Google released it on December 16, 2026 as the first full-duplex model in the Live family. You can try it today in Google AI Studio without writing any code.

Unlike earlier voice modes that wait for silence before answering, Duplex 1 processes your audio, live video, and its own speech on one continuous timeline. You can interrupt it, drop in short acknowledgements, or show a changing scene and get reactions in real time. The model is primarily optimized for English and offers more than 2,000 voices.


![Woman wearing headphones speaking while using a laptop by a window](https://images.unsplash.com/photo-1759984782076-2909625b0aa8?auto=format&fit=crop&w=800&q=80)


## What full-duplex means in practice

Most voice AI still uses turn-taking. You finish speaking, the model answers, and if you start talking again it usually stops. Gemini Live Duplex 1 shares the conversational floor. It can offer short listening cues such as “mm-hmm” or “right” while you speak, then jump in with a critique or correction when there is an opening.

It also keeps processing 1 frame-per-second video while it is speaking. Point the camera at a drawing or your screen and it updates its response as the image changes. Official demos show it guessing a pirate ship as the sketch develops and reacting during a live debate.

Gemini Live 1 is the companion model focused on multilingual production scale across 70+ languages. Duplex 1 is the experimental full-duplex option currently available for testing in AI Studio and via the Live Interactions API on the v1beta endpoint.

## Open Google AI Studio and start a session

1. Go to [aistudio.google.com](https://aistudio.google.com/) and sign in with a Google account.
2. In the left navigation, open the Live or Audio section (labels can vary slightly as the interface updates).
3. Select the model **Gemini Live Duplex 1** (`gemini-live-duplex-1`). You may also see Gemini Live 1 listed; choose Duplex 1 for overlapping conversation.
4. Allow microphone access when the browser prompts you. Headphones reduce echo.
5. Optionally turn on camera or screen share if you want visual input.
6. Start the session and begin speaking.

Sessions run in the browser. Free tier limits typically allow a small number of active sessions and requests per day (one active session and five requests per project in late December 2026 reports). Idle sessions close after about 60 seconds of silence.

You can add system instructions before starting to set a role, such as “You are a debate partner who pushes back on weak claims” or “Help me practice English conversation and correct only one mistake at a time.”

## Test interruption and continuous vision

Start with a simple check: ask “What is the capital of France?” Confirm you hear a clear answer and can interrupt it.

Then test the full-duplex behavior:

- Ask for a long explanation, for example “Explain how photosynthesis works in detail.” While it is speaking, interrupt with “Skip the chemistry and give me the version for a ten-year-old.”
- Drop short acknowledgements (“yeah,” “got it”) while it talks and notice whether it continues or resets.
- Turn on the camera and sketch something simple while talking. The model should update its guesses as the drawing changes.
- Share your screen and ask for live feedback on a slide or code snippet.

The model can interject to catch a mistake or offer a counterpoint without waiting for you to finish. Because video stays active, visual context does not freeze when it starts speaking.


![Person working at a laptop with headphones in a focused workspace](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)


## Limits, safety, and practical notes

Duplex 1 is available for adults testing in Google AI Studio and building with the Live Interactions API. It is not yet in the consumer Gemini mobile app; the app uses Gemini Live 1. Always-on listening raises privacy questions, so Google advises against background-only apps and recommends clear user consent.

Audio streams include an imperceptible SynthID watermark so generated speech can be identified. Free usage has daily caps. For production voice agents that need broader language support, Gemini Live 1 is the model Google positions for global scale.

You cannot send new text or files mid-session in the current interface. Plan your test prompts in advance. If the session ends, start a fresh one.

## Related ways to work with Gemini sources

If you prefer turning documents into listenable discussions rather than live conversation, Gemini Notebook’s Audio Overviews offer Deep Dive, Brief, and Immersive formats. See our guide on [how to generate Audio Overviews in Gemini Notebook](/blog/generate-audio-overviews-gemini-notebook-guide/) for the Studio panel steps.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fUG4HaMqnek"
    title="Introducing Gemini Live Duplex 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for clearer sessions

Use a quiet room and a decent microphone. Short system instructions that define the role and expected style produce more useful behavior than a blank start. For visual tests, keep the camera steady and the subject well lit so the 1 FPS stream remains useful.

Compare the same prompt on Gemini Live 1 versus Duplex 1 to feel the difference in interruption handling. Live 1 is stronger for multilingual task completion; Duplex 1 is stronger when you want overlapping speech and continuous vision.

## Conclusion

Gemini Live Duplex 1 turns voice interaction into something closer to a real conversation. You can think out loud, show what is in front of you, and redirect without waiting for a rigid turn. Open Google AI Studio, select the Duplex 1 model, allow your microphone, and try interrupting it mid-answer.

The feature is still early and English-focused, but the official demos and AI Studio access make it straightforward to test today. Once you see how it handles an interruption or updates a guess while you draw, the difference from ordinary turn-taking voice modes becomes clear.

**Sources**
- Google Blog: Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1 (Dec 16, 2026)
- Google AI Studio Live Interactions API documentation
- Gemini Live Duplex 1 model card (DeepMind)
