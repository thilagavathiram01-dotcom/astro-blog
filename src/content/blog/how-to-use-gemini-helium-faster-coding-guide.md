---
title: "How to Use Gemini Helium for Faster Coding Tasks"
description: "Step-by-step guide to Gemini Helium in AI Studio and the API for faster coding, fewer tokens, and efficient agent workflows."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini Hydrogen as the efficient model for high-volume coding, parallel subagents, and everyday tasks. At its default thinking level it matches Hydrogen’s top intelligence score while using over 40% fewer output tokens.

Helium costs the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. It offers a 1 million-token context window and five thinking levels from minimal to xhigh. Developers can try it today in Google AI Studio, the Gemini API, and Google Antigravity. Free users reach it in the Gemini app through auto model selection.

![Laptop screen showing colorful code](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium Improves

Helium focuses on speed and discipline. In Google’s internal live coding tests it cut estimated costs 20% to 30% at medium thinking and completed coding turns up to twice as fast at xhigh. On Arena’s Code Arena WebDev leaderboard it scored 1,755 versus Hydrogen’s 1,699 and ranked as the fastest model in the top 10.

It also reduces unnecessary work. Internal evaluations showed more than half fewer unrequested actions and nearly half fewer fabricated claims compared with Hydrogen. Developers cancelled or reverted edits 40% less often. On SWE-sweep with the mini-SWE harness it scored 9.1% versus Hydrogen’s 5.3%. On Gray Swan’s Indirect Prompt Injection Benchmark 2.0 only 1.3% of attacks succeeded against Helium versus 3.7% for Hydrogen.

These gains make Helium practical for scoped edits, bug fixes, UI iteration, codebase investigations, and parallel subagent work under a larger model such as Gemini Neon.

## Try Helium in the Gemini App

Open the Gemini app on Android or iOS. For free accounts, leave auto model selection on. Prompts that need stronger reasoning route to Helium when appropriate. Google AI Pro and Ultra subscribers can select Helium directly in many surfaces, including AI Mode in Search.

Ask it to rewrite a function, summarize a pull request, or turn notes into a checklist. Helium replies faster on multi-step tasks than earlier models in its class. It also serves as the default model for the new Gemini agent that keeps working across connected Google apps after you end the conversation.

## Use Helium in Google AI Studio

1. Go to aistudio.google.com and sign in.
2. Start a new chat prompt.
3. Select the model `gemini-helium` from the model picker.
4. Choose a thinking level. Minimal is available via the API for low-latency work. High is the default.
5. Paste your code or describe the change. Enable code execution or structured output if you need them.
6. Review the response and iterate.

AI Studio also lets you export the prompt as code in Python, JavaScript, or other languages. Use this to move a working prompt into your application quickly.

![Code on a computer screen](https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=800&q=80)

## Call Helium from the Gemini API

Create an API key in Google AI Studio under API Keys. Set it as the environment variable `GEMINI_API_KEY`.

A minimal Python example with the official Google GenAI SDK looks like this:

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle empty lists and add type hints."
)
print(response.text)
```

For the Interactions API (recommended for agentic work) the pattern is similar. Set thinking level in the generation config when you need more or less reasoning. Helium supports text, image, audio, video, PDF, and Office document inputs. Video processing defaults to AUTO: short clips use single-pass mode and longer videos use agentic mode.

You can also point an OpenAI-compatible client at the Gemini endpoint and set the model to `gemini-helium`. This simplifies migration for teams already using OpenAI SDKs.

## Tips for Better Results

- Start with the default high thinking level for most coding tasks. Drop to medium or low when latency matters more than depth.
- Use Helium as a parallel subagent. Let a larger model plan while Helium handles research, file lookups, and implementation steps.
- Cache long system prompts or repeated context. Implicit caching applies a large discount on prefixes of 4,096 tokens or more.
- Check the model card and safety report for details on safeguards against prompt injection and misuse.
- Compare outputs side-by-side with Hydrogen on your own tasks if you still have access to the older model.

For related advice on working with Gemini models, see [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/i9DWEDar2ok"
    title="Walking Chrome Dino: Gemini Helium"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers a faster, more token-efficient model for everyday coding and agent workflows without raising the price. It improves on Hydrogen in quality, discipline, and security while keeping the same cost and context window. Try it first in Google AI Studio with a real task from your codebase, then move the working prompt to the API or Antigravity.

The model is available today across the Gemini API, AI Studio, Antigravity, the Gemini app, and selected Workspace features. Official details appear on the Google blog and the Gemini Helium model card.

**Sources**
- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google Cloud documentation: Gemini Helium and developer guide
- DeepMind model card for Gemini Helium
- Arena Code Arena and Artificial Analysis Intelligence Index results cited by Google
