---
title: "How to Use Gemini Helium: App, Studio and API Guide"
description: "Practical steps to use Gemini Helium free in the Gemini app, Google AI Studio, and API. Covers thinking levels, tips, and setup for everyday tasks."
pubDate: 2026-12-28T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini Hydrogen as the fast, efficient model for high-volume work and everyday tasks. Free users get it through Auto mode in the Gemini app. Paid plans let you pick it directly. Developers access it via AI Studio and the API with model ID `gemini-helium`.

Helium matches Hydrogen’s top intelligence score at its default thinking level while using over 40% fewer output tokens. It scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh thinking. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens. The context window is 1 million tokens unified across input, thinking, and output.

This guide shows how to start using it today in the app, AI Studio, and code.

## Access Gemini Helium in the Gemini App

Open the Gemini app on Android, iOS, or go to gemini.google.com. Sign in with your personal Google Account. Free accounts route multi-step prompts to Helium automatically when you leave the model selector on Auto. You do not pick it manually.

On Google AI Plus, Pro, or Ultra plans, tap the model name near the prompt box. Select Helium from the list. The selection sticks for that conversation. Free users stay on Auto for chat. Tasks mode also uses Helium where available.

Start with a simple prompt such as “Summarise my last three emails and list action items.” Check the response speed. Helium is built for quicker replies on multi-step to-dos compared with earlier models.

If you do not see Helium options, confirm you are signed in with a personal account, not a work or school one. Update the app from the Play Store or App Store. Rollout continues globally for the app.

![Person using a smartphone for AI tasks](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Use Google AI Studio for Testing

Google AI Studio gives the clearest control. Go to aistudio.google.com and sign in. Click Create new prompt. Open the model picker on the right and choose Gemini Helium.

Set the Thinking level dropdown. Options are minimal, low, medium, high (default), and xhigh. High works for most coding, tool calls, and document analysis. Switch to medium for interactive prototyping or low for high-volume extraction. Use xhigh only for hard multi-step problems when latency is not critical.

Upload a PDF, image, or short video clip and run a test prompt. Helium handles multimodal inputs including Office documents and OpenDocument files. Note the token use in the response details. Lower thinking levels cut output tokens and speed replies.

AI Studio also lets you generate an API key for later use. Free tier access exists for prototyping. This setup confirms which model answered, unlike the app’s Auto routing.

## Call Helium Through the Gemini API

For production apps, use the Gemini API or Vertex AI. The model ID is `gemini-helium`. Install the Google Gen AI SDK (`google-genai` for Python or `@google/genai` for JavaScript).

A basic Python call looks like this:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")
response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain the difference between thinking levels in one paragraph.",
    config={"thinking_config": {"thinking_level": "MEDIUM"}}
)
print(response.text)
```

The API supports five thinking levels: MINIMAL, LOW, MEDIUM, HIGH (default), and XHIGH. Setting a thinking_budget returns an error. Helium defaults to high thinking. It supports Google Search grounding, code execution, function calling, structured output, and computer use.

For high-volume workloads, start at minimal or low and measure accuracy. Helium lowers estimated costs by 20% to 30% at medium thinking in internal coding tests versus Hydrogen. It finishes agent tasks faster on Arena’s Agent Arena Index.

Long decodes extend output up to the full 1M token window minus input. Video processing defaults to auto: short clips in one pass, longer ones with agentic sampling.

## Adjust Thinking Levels for Better Results

Thinking level controls quality, speed, and cost. High is the recommended starting point for everyday coding, agent loops, and knowledge work. It matches Hydrogen’s top score with fewer tokens.

Drop to medium for live UI iteration or responsive chat. Use low or minimal for classification, routing, or extraction where speed matters most. Reserve xhigh for complex debugging or multi-document analysis. Test the same prompt across levels and keep the lowest that meets your quality bar.

On AA Index v5.1, scores rise with thinking depth: roughly 21 at minimal, 25 at low, 40 at medium, 50 at high, and 55 at xhigh. Output tokens and latency climb too. Monitor both in AI Studio or API logs.

For agentic work, Helium reduces unrequested actions and fabricated claims compared with Hydrogen in internal tests. It flags unverified details before editing code.

![Laptop screen showing code and development tools](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Everyday Use

Ask for sources when facts matter: “Answer only from the attached report and quote the lines you use.” Tell it to reply “not stated” if information is missing. This reduces hallucinations on knowledge questions.

Break multi-step jobs into clear stages. Helium handles parallel subagents well for research or file lookups under a larger coordinating model. In the app, combine it with Tasks for scheduled summaries of Gmail or Calendar.

Test prompts in AI Studio first. Confirm token counts and thinking level before moving to the API. For Android apps, pair Helium with Firebase AI Logic for on-device or hybrid flows. See our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

Watch for knowledge cutoff around March 2026. Ground responses with search tools for current events. Review agent actions in Activity when available.

## Limitations and Safety

Helium strengthens safeguards against misuse, including cyber and biological risks. It cuts successful biological red-teaming attacks versus Hydrogen in Gray Swan tests. Prompt injection success is lower in its class on updated benchmarks.

It can still hallucinate or slow on complex video. Knowledge may lag in some domains. Work and school accounts lack full agent features. Availability in AI Mode in Search requires Pro or Ultra in some regions.

Always review critical actions before approval. Helium stops on monitored misaligned actions in internal deployments rather than retrying.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XMOlZBVLuyY"
    title="Gemini Helium FREE API Access – 3 Ways to Try Google's New AI Model!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium brings faster, cheaper, and more disciplined execution for coding, documents, and daily tasks. Free users start in the app with Auto. Developers get full control in AI Studio and the API with five thinking levels. Test a prompt today at high thinking, then tune down for cost. Check the official model card and developer guide for the latest parameters.

Sources: Google DeepMind announcement on blog.google, Gemini Helium model card on deepmind.google, and Gemini platform documentation.
