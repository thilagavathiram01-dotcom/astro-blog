---
title: "How to Set Gemini Helium Thinking Levels for Better Results"
description: "Step-by-step guide to setting thinking levels on Gemini Helium in the app, AI Studio and API for faster, more accurate answers."
pubDate: 2027-01-02T16:00:00
heroImage: "https://images.unsplash.com/photo-1762330467572-5199bc772a20?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools"]
noindex: false
---

Gemini Helium, released on December 18, 2026, matches the peak intelligence of Gemini Hydrogen while using over 40% fewer output tokens at its default thinking level.<grok type="render_inline_citation" citation_id="96" /> You control how much reasoning it does before answering. Higher levels improve accuracy on hard tasks. Lower levels cut latency and cost on simple ones.

This guide shows how to set thinking levels in the Gemini app, Google AI Studio, and the API. All steps come from official Google documentation and product pages.

## What Thinking Levels Mean on Helium

Helium supports five levels in the API and Google AI Studio: minimal, low, medium, high (default), and xhigh.<grok type="render_inline_citation" citation_id="95" /> The Gemini app offers low, medium, and high.

- **Minimal**: Near-off thinking. Best for classification, extraction, or routing. Highest hallucination risk on knowledge questions.
- **Low**: Fast responses for straightforward queries, summaries, and light tool calls.
- **Medium**: Balanced speed and depth for everyday writing, planning, and interactive coding.
- **High**: Default in the API. Strong multi-step reasoning for coding, document analysis, and agent loops.
- **Xhigh**: Maximum depth for hard math, debugging, and long-horizon tasks. API and Antigravity only.

Google states that at high, Helium matches Hydrogen’s top score with far fewer tokens. At medium, internal coding tests showed 20–30% lower estimated costs versus Hydrogen.<grok type="render_inline_citation" citation_id="96" />



![Laptop displaying code on a desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)



## Set Thinking Levels in the Gemini App

Free accounts use Auto, which can route to Helium with an appropriate level. Paid Google AI Plus, Pro, and Ultra plans let you pick Helium manually.

1. Open the Gemini app or gemini.google.com and sign in.
2. Start a new chat.
3. Tap or click the model name near the prompt box.
4. Select **Helium** (or Everyday help).
5. Open the thinking level control next to the model name.
6. Choose Low, Medium, or High. The app defaults to Low on manual selection in many accounts.

Use Low for quick rewrites or translations. Switch to Medium for most daily work. Use High when accuracy matters more than speed, such as research or multi-step planning.

The new Gemini agent runs on Helium by default.<grok type="render_inline_citation" citation_id="11" /> Proactive daily briefings and task handling also use it.

## Configure Levels in Google AI Studio

AI Studio gives full control, including minimal and xhigh.

1. Go to aistudio.google.com and sign in.
2. Create a new prompt.
3. Open the model picker in the right panel.
4. Select **Gemini Helium** (gemini-helium).
5. Choose the Thinking level from the dropdown: minimal, low, medium, high, or xhigh.
6. Attach files or write your prompt and run it.

You can compare responses at different levels in the same session. Higher levels increase latency and token use. Thinking tokens are billed at the output rate of $7.50 per million tokens on paid tiers.<grok type="render_inline_citation" citation_id="96" />

## Set Thinking Levels via the Gemini API

The model ID is gemini-helium. Use the thinking_level parameter in the Google Gen AI SDK or REST.

Example in Python:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain how to optimize a React component for performance.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level=types.ThinkingLevel.HIGH
        )
    ),
)
print(response.text)
```

Supported values: MINIMAL, LOW, MEDIUM, HIGH (default), XHIGH.<grok type="render_inline_citation" citation_id="95" />

For multi-turn chats, include thought signatures from prior responses. Minimal requires them; omitting them returns a 400 error.

Pricing is $1.50 per million input tokens and $7.50 per million output tokens (including thinking tokens), with a 1 million token context window.<grok type="render_inline_citation" citation_id="96" /> Batch and Flex tiers are half price.

## Choose the Right Level for Your Task

Match the level to the job:

- Use **minimal** or **low** for high-volume classification, JSON extraction, or simple rewrites.
- Use **medium** for interactive coding, content editing, and planning.
- Use **high** for debugging, multi-document analysis, and agent tool loops.
- Use **xhigh** only when the extra depth justifies the latency, such as formal verification or complex concurrency bugs.

Test the same prompt at two levels before committing. On knowledge-heavy questions, lower levels raise the chance of unsupported claims. Independent tests have shown hallucination rates climbing sharply at low and minimal settings.

For coding agents, Helium at medium or high works well as an executor alongside larger models like Neon for planning. See our guide on [adding Gemini Helium to Android apps with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).



![White robot with AI button on a table](https://images.unsplash.com/photo-1684369176170-463e84248b70?auto=format&fit=crop&w=800&q=80)



## Tips for Better Results

- Start at high (API) or medium (app) and lower only after confirming quality.
- Ask for sources or quotes on factual questions: “Answer using only the attached document and quote the relevant lines.”
- Allow the model to say it does not know: “If the source does not state it, reply ‘not stated.’”
- Monitor token use in AI Studio or API logs. Thinking tokens count toward output costs.
- For free users, rely on Auto or Tasks, both of which can use Helium.

Watch this walkthrough of Helium access and thinking levels:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/drs1z1hCnBQ"
    title="How to Use Gemini Helium for Free (Google's New AI Model)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you fine control over reasoning depth. Set low or minimal for speed and volume. Use medium or high when you need reliable multi-step answers. The API and AI Studio expose all five levels; the app covers the three most useful ones.

Start with a short test prompt at two levels and compare the output quality, latency, and token count. That single check tells you which setting fits your workflow.

**Sources**

- Google Cloud documentation: Thinking capabilities for Gemini models (updated December 25, 2026)
- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google blog: Meet the new Gemini agent (December 14, 2026)
