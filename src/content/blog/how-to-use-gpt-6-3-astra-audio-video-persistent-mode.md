---
title: "How to Use GPT-6.3 Astra for Audio, Video, and Long Tasks"
description: "Step-by-step guide to GPT-6.3 Astra native audio and video understanding plus persistent mode in ChatGPT and the API."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials", "how-to"]
noindex: false
---

OpenAI released GPT-6.3 Astra on December 11, 2026. The model adds native audio and video understanding plus a persistent mode that can run for hours or up to a day on hard problems.

Plus, Pro, and Business users get three times the usage of GPT-6.2 Astra. API pricing stays the same: $8 per million input tokens, $0.40 for cached input, and $40 for output. Serving speed increased 25 percent.

This guide shows how to access the model, use its new perception features, and run persistent tasks in ChatGPT and the API.

## Access GPT-6.3 Astra

GPT-6.3 Astra rolls out in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise accounts. Developers call it as `gpt-6.3-astra` in the Responses API or Agents API.

In the ChatGPT desktop app, select GPT-6.3 Astra from the model picker under the message box. If a Power slider appears, open Advanced settings. In Codex, use the model picker or the /model command.

Confirm the model is available before starting a long session. Early access may vary by account.

![Laptop showing code and AI interface](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Use native audio understanding

Earlier models needed a separate transcription step. GPT-6.3 Astra processes audio directly as tokens. It detects changes in speaker tone, background sounds, overlapping speech, and other details transcripts miss.

Upload an audio file in ChatGPT or pass it through the Responses API. Ask questions about tone, specific exchanges, or background noise. The model can listen again to short sections if needed.

This works for voice agent evaluation, pronunciation checks, or analyzing meeting recordings. Pair it with existing text context for better results.

## Analyze video directly

GPT-6.3 Astra encodes consecutive video frames together. This uses fewer tokens than processing every frame alone. It follows motion, matches sounds to on-screen action, and can revisit segments at a higher frame rate.

Upload a video or provide a file in the API. Ask the model to reconstruct events, spot subtle movements, or answer questions about an hour-long recording. OpenAI showed an example where the model rebuilt a tennis rally path in 3D from sound and motion in a generated video.

For developers, use the video understanding guide in the OpenAI API docs. Start with shorter clips to test token use and accuracy.

![Developer workspace with multiple screens](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Run persistent mode for long tasks

Persistent mode lets GPT-6.3 Astra work on one request for hours without further prompts. It questions its assumptions and uses results from each attempt to improve the next. OpenAI documentation notes it can run up to 24 hours on hard problems in coding, science, or other domains.

In Codex or the API, set a deadline or allow the model to continue until the task finishes. Use it for large codebase migrations, simulating many user paths in an app, or projects that previously required overnight prompting.

Provide clear success criteria at the start. The model still benefits from a verification path such as tests or logs. Monitor token use because long runs consume more resources.

## Tips for better results

Start with medium effort for most day-to-day work. OpenAI reports strong scores and lower cost per task at this setting on several benchmarks, including Terminal-Bench 4.1 where GPT-6.3 Astra scored 67.3 percent.

Combine audio or video input with text context from your project. Ask the model to explain its observations before generating code or edits. For coding tasks, point it at your existing tests so it can iterate.

Compare outputs against GPT-6.2 Astra on the same prompt if both remain available. Early testers noted clearer communication and better use of prior context.

If you work with Google models, the guide on [5 developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) covers similar long-running and multimodal patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/i-dwTuumiPA"
    title="This video was made by GPT-6.3 Astra"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Pricing and limits

API pricing matches GPT-6.2 Astra. ChatGPT Plus, Pro, and Business users receive three times the previous usage allotment. Standard and fast API modes run 25 percent faster.

Audio and video features roll out gradually in ChatGPT and Codex. Check your account for availability. Free-tier limits do not apply to this model.

Track costs on long persistent runs. Cached input pricing helps when you reuse context across steps.

## Conclusion

GPT-6.3 Astra extends OpenAI’s flagship model with direct perception of sound and motion plus longer autonomous runs. Select the model in ChatGPT or Codex, upload audio or video for analysis, and use persistent mode for tasks that previously needed repeated prompting.

Start with a short audio or video test, then move to a persistent coding or analysis job with clear verification steps. Official documentation covers the Responses API and video understanding endpoints for developers.

**Sources**

- OpenAI: Introducing GPT-6.3 Astra (December 11, 2026)
- OpenAI Developers: Using GPT-6.3 documentation
- OpenAI YouTube: This video was made by GPT-6.3 Astra
