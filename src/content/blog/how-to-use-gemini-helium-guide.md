---
title: "How to Use Gemini Helium for Faster Everyday AI Tasks"
description: "Step-by-step guide to Gemini Helium in the Gemini app, AI Studio, and API. Learn thinking levels, benefits over Hydrogen, and setup for free and paid users."
pubDate: 2026-12-23T12:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. The model matches or beats the previous Hydrogen model on key benchmarks while using fewer tokens and finishing tasks faster.<grok type="render_inline_citation" citation_id="301" />

Helium is now the default model for the new Gemini agent and available to free users through automatic selection. This guide shows exactly where to find it and how to get the best results on web, mobile, and for developers.

![Person working with AI tools on a laptop](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium Improves

Helium is adapted from Gemini 4 Hydrogen. At its default thinking level it matches Hydrogen’s top intelligence score while using more than 40% fewer output tokens. In Google’s internal live coding tests it reduced estimated costs by 20–30% at medium thinking and completed coding turns up to twice as fast at the highest setting.<grok type="render_inline_citation" citation_id="301" />

On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh thinking, up from Hydrogen’s 50. It also leads its class on several agent and coding evaluations, including Zapier’s AutomationBench and Arena’s Code Arena for web development.<grok type="render_inline_citation" citation_id="301" />

Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million token context window.<grok type="render_inline_citation" citation_id="301" />

## Use Helium in the Gemini App

Free users reach Helium automatically when the system decides it is the right model for the prompt. Paid Google AI subscribers can select it manually.

1. Open the Gemini app on Android, iOS, or go to gemini.google.com.
2. Start a new chat.
3. Tap the model selector at the top of the input area (it may say Auto or the name of the current model).
4. Choose Gemini Helium if it appears, or leave Auto selected for free accounts.
5. Type your request and send.

Helium is the default model for the new Gemini agent. Open the Agent tab from the side menu to start a continuous conversation that can handle multi-step tasks without starting over. Related agent features are covered in our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Try Helium in Google AI Studio

AI Studio gives full control over thinking levels and is available on both free and paid tiers.

1. Go to aistudio.google.com and sign in.
2. Click Create new prompt.
3. Open the model picker in the right panel.
4. Select Gemini Helium (model ID: gemini-helium).
5. Choose a thinking level from the dropdown: minimal, low, medium, high (default), or xhigh.
6. Add your prompt, files, or images and run.

The minimal thinking level is useful for high-volume, low-latency calls that previously used smaller Flash models.

![Abstract technology visualization representing AI processing](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Call Helium from the Gemini API

Developers use the model ID `gemini-helium`. The same pricing and context window apply.

Basic Python example with the Google Gen AI SDK:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Summarize the key benefits of using fewer output tokens in agent workflows.",
)
print(response.text)
```

You can also set thinking level in the configuration object. Full details are in the official developer guide on Google Cloud documentation.

Helium supports function calling, code execution, computer use, and structured outputs. It works well as a parallel subagent alongside larger models such as Gemini Neon for research and file lookups while Neon handles high-level planning.

## Choose the Right Thinking Level

Helium offers five thinking levels:

- **Minimal**: Lowest latency for simple routing and high-volume tasks (API only in some surfaces).
- **Low**: Fast responses for straightforward questions.
- **Medium**: Balanced speed and quality; often reduces cost compared with Hydrogen.
- **High** (default): Strong reasoning for most everyday and coding work.
- **Xhigh**: Maximum intelligence for complex multi-step or long-context tasks.

Start with high for normal use. Drop to medium or low when you need speed or lower token usage. Raise to xhigh only for hard research or debugging problems.

## Practical Tips

- For multi-step tasks in the Gemini app, use the Agent tab so Helium keeps context across turns.
- In AI Studio, test the same prompt at medium and high to see token savings.
- Pair Helium with Google Search grounding when you need current information.
- For coding, describe the exact change you want; Helium tends to make more targeted edits than earlier models.
- Free users can still get Helium on complex prompts via Auto; paid users get direct selection.

## Limitations to Remember

Helium is not the absolute top model. Larger models such as Gemini Neon still lead on the most open-ended or highest-difficulty tasks. Availability of manual selection depends on your plan and region. Free tier rate limits apply in AI Studio and the API.

Always review generated code or important decisions before acting on them.

## Conclusion

Gemini Helium brings measurable gains in speed and token efficiency while keeping the same price as Hydrogen. Free users benefit through automatic routing, and paid users plus developers gain explicit control in the app, AI Studio, and API.

Open the Gemini app or AI Studio today and run a multi-step request. Most people notice faster replies and cleaner results on the first try.

## Sources

- Introducing Gemini Helium — Google Blog (December 18, 2026)
- Gemini Helium model card — Google DeepMind
- Developer’s guide to Gemini Helium — Google Cloud documentation
- Gemini Helium announcement video — Google Gemini YouTube channel
