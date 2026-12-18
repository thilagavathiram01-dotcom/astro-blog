---
title: "How to Use Gemini Helium for Coding and Everyday Tasks"
description: "Step-by-step guide to accessing and using Gemini Helium for high-volume coding, parallel subagents, and everyday tasks in the Gemini app, API, and AI Studio."
pubDate: 2026-12-18T23:15:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "ai"]
noindex: false
---

Google released Gemini Helium today. The model replaces Gemini 4 Hydrogen as the fast, efficient option for high-volume workloads, parallel subagents, and complex everyday tasks. It matches Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens. Coding turns complete up to twice as fast at the xhigh level in internal tests.

Helium leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at xhigh. Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. The context window is 1 million tokens. It is available now in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app, and for Google AI Pro and Ultra subscribers in AI Mode.

This guide shows how to access Helium and put it to work.

## What Gemini Helium Adds

Helium improves on Hydrogen for speed, cost, and reliability. At the default high thinking level it matches Hydrogen’s intelligence while cutting output tokens. In live internal coding tests it lowered estimated costs 20% to 30% at medium thinking and finished turns up to 2× faster at xhigh.

It handles targeted code edits, parallel subagent work, multi-step workflows, and long-context documents better. On Zapier’s AutomationBench v1.5 it scored 52%. On Agents’ Last Exam it reached 74.3%. On GraphWalks (256k–1M tokens) it scored 86.8%. Developers cancel or revert its edits 40% less often than with Hydrogen in internal tests.

It supports five thinking levels: minimal, low, medium, high (default), and xhigh. Minimal is back for latency-sensitive, high-volume calls. Video processing defaults to automatic. Inputs include text, images, video, audio, and documents (PDF, Office, OpenDocument). Output is text. Code execution, function calling, and file search are supported.

![Laptop showing code in an editor](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Access Helium in the Gemini App

Open the Gemini app on Android, iOS, web, or desktop. Free users get Helium through automatic model selection when it fits the prompt. Google AI Pro and Ultra subscribers can select it directly.

Helium is now the default model for the new Gemini agent that launched earlier this week. Open the Agent tab from the side menu (or the home-screen prompt). Assign multi-step tasks such as research, document updates, or schedule checks. The agent continues work after you lock the phone or end the conversation and notifies you when finished.

For everyday prompts, just type or speak as usual. Helium replies faster and grounds answers more reliably on multi-step to-dos. Point the camera or share your screen during a Live session for visual tasks; the upgraded Gemini Live (powered by related models) works alongside it.

## Use Helium in Google AI Studio

1. Go to [aistudio.google.com](https://aistudio.google.com).
2. Create a new prompt or open an existing one.
3. Select the model dropdown and choose Gemini Helium (`gemini-helium`).
4. Adjust the thinking level if needed. Start with high for most work. Drop to medium or low for speed and cost. Use xhigh for hard multi-step coding or agent tasks. Use minimal for simple routing or high-volume calls.
5. Add inputs: paste text, upload images, video, audio, or documents. The 1M context window is shared across input, thinking, and output.
6. Run the prompt. Default max output is 65,536 tokens. For longer responses use asynchronous background execution or continuation.

AI Studio is free on all plans for prototyping. Helium supports the Interactions API and generateContent.

## Call Helium from the Gemini API

Use the model ID `gemini-helium`. Here is a minimal Python example with the Interactions API (default high thinking):

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Build an interactive single-file HTML token-bucket rate-limiter simulator with live sliders for burst size and request traffic."
)

print(interaction.output_text)
```

Set thinking level explicitly when you need control:

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="Your prompt here",
    generation_config={
        "thinking_level": "medium"
    }
)
```

Available levels: minimal, low, medium, high, xhigh. Setting an old thinking_budget returns an error. Implicit context caching gives a 95% discount on shared prefixes of 4,096 tokens or more.

Helium works in Google Antigravity as a fast worker. Pair it with a larger model such as Gemini Neon or Carbon for planning; Helium handles parallel research, file lookups, and targeted edits.

![Close-up of code on a screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Tips for Best Results

- Start most tasks at high. Evaluate quality, then drop the thinking level for production volume. Reserve xhigh for difficult debugging or multi-tool deliverables.
- For parallel subagents, let a larger model coordinate and send scoped work to Helium. This cuts latency and cost on research and implementation steps.
- Upload long documents or video once. Helium’s long-context accuracy helps on knowledge work and media analysis.
- Prefer targeted prompts. Helium makes smaller, more precise edits and flags unverified details before changing code.
- Monitor token use. Fewer output tokens at the default level stretch your quota or budget further than Hydrogen.
- Check official docs for migration notes from Hydrogen or earlier Flash models. Hydrogen remains available alongside Helium for now.

If you already use the Gemini agent or Live features, Helium improves the underlying speed and reliability. See our earlier guide on [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/) for hands-free multi-step patterns that pair well with it.

## Watch the Agent in Action

The new Gemini agent (now defaulting to Helium) handles continuous multi-step work. This overview shows the core flow:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8olBU_vS62c"
    title="Everything You Need to Know About the New Gemini Agent"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you Hydrogen-level intelligence at lower token cost and higher speed. Free users get it through auto selection in the Gemini app. Developers reach it immediately in AI Studio and the API. Enterprises can use it via Gemini for business and select Workspace features.

Switch high-volume coding, parallel agent tasks, and everyday prompts to Helium today. Test thinking levels on your own workloads, then lock in the lowest setting that meets quality needs. Official details live on the [Google blog announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) and the [AI Studio model page](https://aistudio.google.com/docs/models/gemini-helium).

## Sources

- Google blog: Introducing Gemini Helium (18 Dec 2026)
- Google AI Studio: Gemini Helium model documentation and what’s-new notes
- Artificial Analysis Intelligence Index v5.1 (scores cited by Google)
- Zapier AutomationBench v1.5, Agents’ Last Exam, GraphWalks, SWE-sweep (results published by Google)
