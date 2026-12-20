---
title: "How to Use Gemini Helium in AI Studio and App"
description: "Step-by-step guide to using Gemini Helium free in the Gemini app and Google AI Studio. Covers thinking levels, coding tasks, and API basics."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the intelligence of larger models on many benchmarks while using fewer tokens and finishing tasks faster.<grok type="render_inline_citation" citation_id="13" />

Helium targets high-volume workflows, parallel subagents, and everyday coding. You can try it free in the Gemini app through auto selection and in Google AI Studio by name. Paid API access costs $1.50 per million input tokens and $7.50 per million output tokens with a 1 million token context window.<grok type="render_inline_citation" citation_id="40" />

This guide shows how to access it on both surfaces, adjust thinking levels, and apply it to practical tasks.

## Access Gemini Helium in the Gemini App

Open the Gemini app on Android, iOS, or gemini.google.com. Sign in with your Google account.

Look for the model selector near the prompt box. Free users see Auto mode. Tap it and choose Helium under the daily help or similar category when the option appears. Google routes many prompts to Helium automatically when it fits the request.<grok type="render_inline_citation" citation_id="40" />

Type a clear prompt. For multi-step work, describe the goal and any tools you want used. Helium powers the new Gemini agent for continuous conversations that keep working after you stop typing.<grok type="render_inline_citation" citation_id="16" />

On mobile, tap the Live icon for voice. Helium supports faster replies on agentic tasks such as summarizing emails or building lists from photos you show the camera.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Try Helium by Name in Google AI Studio

Go to aistudio.google.com and sign in. Accept the terms if this is your first visit.

Start a new prompt. In the model selector or Run settings, choose Gemini Helium (model ID gemini-helium). The free tier lets you test it without a credit card.<grok type="render_inline_citation" citation_id="22" />

Set the thinking level. Options run from Minimal to XHigh. High is the default and balances quality with speed. Lower levels reduce latency and cost for simple routing or high-volume calls. XHigh improves scores on harder benchmarks such as the Artificial Analysis Intelligence Index.<grok type="render_inline_citation" citation_id="40" />

Enable Grounding with Google Search if you need current web results. Adjust the output token limit up to the 1 million maximum for long generations.

Paste a coding or analysis prompt and click Run. Compare the same prompt on Helium versus another model in a second tab to judge the difference yourself.

## Practical Coding Example with Helium

Helium improves on previous models for targeted edits, bug fixes, and multi-file work. In internal tests it cut unrequested actions by more than half and reduced developer cancellations by 40 percent.<grok type="render_inline_citation" citation_id="40" />

Try this prompt in AI Studio:

"Review this Python function for edge cases and return a corrected version with brief comments. Do not rewrite surrounding code."

Attach a short code snippet. Helium tends to make precise changes rather than full rewrites. Switch to Medium thinking if you want faster iteration on small fixes. Use XHigh when you need deeper root-cause analysis across a larger file.

For agent workflows, pair Helium as a subagent while a larger model plans. It handles research, file lookups, and implementation steps efficiently.

![Laptop screen showing data charts and analytics](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Call Helium from the Gemini API

Install the official SDK:

```bash
pip install --upgrade google-genai
```

Set your API key from AI Studio as an environment variable. Then:

```python
from google import genai

client = genai.Client(api_key="YOUR_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Summarize the key points of this text in three bullets.",
    config={"thinking_config": {"thinking_level": "MEDIUM"}}
)
print(response.text)
```

The free tier covers testing. Production use bills at the published rates. Monitor token usage because lower thinking levels reduce output tokens and cost.

## Tips for Better Results

- Start with the default High thinking level. Drop to Low or Minimal only for simple classification or routing where speed matters more than depth.
- Give clear constraints in prompts. Helium follows instructions more tightly than earlier models and flags assumptions before editing.
- Use it for parallel subagents on research or data extraction while reserving larger models for open-ended planning.
- Check the model card and safety report for domain limits if your work involves sensitive topics.<grok type="render_inline_citation" citation_id="40" />
- Test the same prompt across thinking levels in AI Studio before committing to API volume.

Free access in the app and AI Studio is the fastest way to evaluate Helium. Paid plans add higher rate limits and access in Search AI Mode for Pro and Ultra subscribers.

## Conclusion

Gemini Helium brings stronger performance at lower cost and latency for high-volume and agentic work. You can start free today in the Gemini app or Google AI Studio. Adjust thinking levels to match your latency and quality needs, then move to the API once you confirm the results.

For related agent features, see our guide on the [new Gemini agent on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

Sources:
- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio documentation
- Gemini API developer guides

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8fb1B1hvwUM"
    title="Compare Pet Insurance Quotes for Your Cat in One Go with Gemini Helium"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
