---
title: "How to Use Gemini Helium in AI Studio and API"
description: "Step-by-step guide to accessing Gemini Helium in Google AI Studio and via the Gemini API for fast, efficient high-volume AI tasks."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It targets high-volume workloads with strong intelligence, lower latency, and reduced token use compared to Gemini Hydrogen.

Helium matches Hydrogen’s top intelligence scores at the default thinking level while using over 40% fewer output tokens. It supports a 1 million token context window and costs $1.50 per million input tokens and $7.50 per million output tokens.

This guide shows how to try Helium in Google AI Studio and call it through the Gemini API.

## What Gemini Helium Offers

Helium handles coding tasks, document work, multi-step workflows, and parallel subagents. It includes thinking levels from minimal (API only) to xhigh, with high as the default.

Internal tests show faster coding turns and fewer unrequested actions. It scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh, up from 50 for Hydrogen.

You can access it in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app (via auto selection for free users), and other surfaces.

![Developer working on a laptop with code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Try Gemini Helium in Google AI Studio

Google AI Studio lets you test models without writing code.

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with a Google account.
2. Start a new prompt or open the model settings.
3. Select **gemini-helium** from the model list.
4. Choose a thinking level: minimal (API), low, medium, high (default), or xhigh.
5. Enter a prompt, such as a coding task or document summary, and run it.

You can enable tools like Google Search grounding if available. Free tier access exists for prototyping. Check current limits in the interface, as they can change.

For Android app building with Gemini models, see our earlier guide on [building Android apps with Google AI Studio](/blog/build-android-apps-google-ai-studio/).

## Call Gemini Helium via the Gemini API

Developers use the model ID `gemini-helium`.

Install the Google GenAI SDK:

```bash
pip install --upgrade google-genai
```

Basic Python example (replace with your API key):

```python
from google import genai

client = genai.Client(api_key="YOUR_GEMINI_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain how to optimize a Python loop for large datasets.",
)
print(response.text)
```

Set thinking levels through the API configuration where supported. Refer to the official [developer's guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) for full parameters, including video processing modes that default to AUTO.

Enterprise setups can use Google Cloud projects with application default credentials.

![Laptop screen showing programming code](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Tips for Best Results

- Start with the default high thinking level for balanced quality and speed. Drop to medium or low for high-volume, latency-sensitive tasks.
- Use Helium for scoped edits, bug fixes, and subagent research while reserving larger models for open-ended planning.
- Monitor token usage. Fewer output tokens can lower costs even at the same per-token rate.
- Test prompts in AI Studio before integrating into production code.
- Check model availability and free tier limits regularly, as rollout continues.

## Watch a Gemini Helium Demo

Google demonstrated Helium building a walking Chrome Dino robot through coding and simulation tasks.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/i9DWEDar2ok"
    title="Walking Chrome Dino: Gemini Helium"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium brings efficient performance for everyday and high-volume AI work. Start in Google AI Studio for quick tests, then move to the API for integration.

Official details confirm the model’s availability, pricing, and capabilities as of the December 18, 2026 announcement.

## Sources

- [Introducing Gemini Helium – Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Developer's guide to Gemini Helium – Google Cloud](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
- [What's new in Gemini Helium – Google AI Studio docs](https://aistudio.google.com/docs/whats-new-gemini-helium)
