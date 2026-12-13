---
title: "How to Use GPT-6.3 Astra in ChatGPT and API"
description: "Step-by-step guide to GPT-6.3 Astra: native audio/video, persistent mode, 3x usage, and API setup with gpt-6.3-astra."
pubDate: 2026-12-13T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "chatgpt", "tutorials"]
noindex: false
---

OpenAI released GPT-6.3 Astra on 11 December 2026. It is the new flagship model available in ChatGPT, Codex, and the API as `gpt-6.3-astra`. Plus, Pro, and Business users get three times the usage of GPT-6.2 Astra. API pricing stays the same and serving is 25 percent faster.

This guide shows how to access the model, use its new audio and video understanding, enable persistent mode, and call it from the API.

## What is new in GPT-6.3 Astra

GPT-6.3 Astra improves coding, visual design, and professional work. On Terminal-Bench 4.1 it scores 67.3 percent, higher than Claude Fable 5.2 and Gemini 4 Neon, at roughly one-tenth of Fable’s cost per task.

For the first time an Astra model processes sound and video natively. It no longer relies on transcripts or still frames. It can detect tone changes, background sounds, and subtle motion that earlier methods missed. It also encodes video frames together to use fewer tokens.

Persistent mode, available in Codex and the Responses API, lets the model work on one request for hours or more than a day. It reviews its own assumptions and improves across attempts.

![Person coding on a laptop at night overlooking city lights](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Access GPT-6.3 Astra in ChatGPT

The model is rolling out to Plus, Pro, Business, Edu, and Enterprise accounts.

1. Open ChatGPT and start a new chat.
2. Click the model selector at the top.
3. Choose GPT-6.3 Astra if it appears. Availability is staged, so check again later if it is missing.
4. Upload audio or video files when you need native perception. Ask questions about tone, timing, or movement.

Usage limits for Plus, Pro, and Business are three times higher than for GPT-6.2 Astra on the same plan. You can use the model for more of your daily work without hitting caps as quickly.

## Enable persistent mode in Codex

Persistent mode is useful for long-running coding or design tasks.

1. Open Codex (chatgpt.com/codex or the desktop app).
2. Go to settings.
3. Turn on persistent mode.
4. Submit a complex request. The model can continue for hours, refining output through repeated testing.

OpenAI reports that persistent mode raised scores on internal math research problems from 67.3 percent at max effort to 78.5 percent when given up to 24 hours.

![Code displayed on a black screen](https://images.unsplash.com/photo-1743090660977-babf07732432?auto=format&fit=crop&w=800&q=80)

## Call GPT-6.3 Astra from the API

Use the model ID `gpt-6.3-astra`. Pricing is unchanged from GPT-6.2 Astra: $8 per million input tokens, $0.40 for cached input, and $40 for output.

Here is a basic Python example with the OpenAI library:

```python
from openai import OpenAI

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-6.3-astra",
    messages=[
        {"role": "user", "content": "Explain how to migrate this Python function to Rust."}
    ]
)

print(response.choices[0].message.content)
```

For audio or video, pass the file in the content array according to the current API docs. The model processes these inputs directly.

API serving speeds for standard and fast modes are 25 percent higher than before.

## Practical tips

- Start with medium effort for most tasks. OpenAI says this setting gives the best balance of quality and cost on key benchmarks.
- Use persistent mode only for tasks that benefit from extended iteration, such as animation refinement or complex kernel generation. Shorter tasks finish faster without it.
- When uploading long videos, note that the model can revisit short segments at higher detail if needed.
- Check the system card for safety details. The model meets the same Preparedness thresholds as GPT-6.2 Astra: Critical for cybersecurity and High for biological/chemical capabilities and AI self-improvement.
- If you also use OpenAI models on Google Cloud, see our guide to [accessing OpenAI models in Model Garden](/blog/access-openai-models-google-cloud-model-garden/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/DqJv5m-Tr6s"
    title="Introducing GPT-6.3 Astra"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

GPT-6.3 Astra is available now for eligible ChatGPT and Codex users and through the API. Native audio and video understanding, higher usage limits, and persistent mode expand what you can finish in one session. Pricing and the core model ID make the switch straightforward.

Test it on a real project that previously needed multiple models or manual steps. Official details are on the [OpenAI announcement page](https://openai.com/index/introducing-gpt-6-3-astra/).

## Sources

- OpenAI: Introducing GPT-6.3 Astra (11 December 2026)
- OpenAI system card for GPT-6.3 Astra
- OpenAI developer documentation for model IDs and pricing
