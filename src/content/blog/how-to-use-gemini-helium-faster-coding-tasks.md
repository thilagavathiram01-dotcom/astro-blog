---
title: "How to Use Gemini Helium for Faster Coding and Tasks"
description: "Step-by-step guide to Gemini Helium: select it in the app, AI Studio, and API. Covers thinking levels, coding tips, and high-volume workflows."
pubDate: 2026-12-20T23:00:00
heroImage: "https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of its predecessor Hydrogen at the default thinking level while using over 40% fewer output tokens. Pricing sits at $1.50 per million input tokens and $7.50 per million output tokens with a 1 million-token context window.

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. It is available in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app, and AI Mode in Search for Pro and Ultra subscribers. This guide shows practical ways to access and use it for coding and daily work. For related agent features, see our guide on the [new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## Access Helium in the Gemini app

Open the Gemini app or gemini.google.com. Free users stay on Auto mode. Helium activates automatically for suitable requests. Paid Google AI subscribers can select it manually.

Tap the model selector next to the input box. Choose Helium from the list. The selection sticks for that conversation. On free accounts, Auto handles the choice. Helium also serves as the default model for the new Gemini agent in eligible regions.

Start with a clear prompt. For coding: “Refactor this Python function to use type hints and add error handling. Keep the same behavior.” Helium responds faster and with fewer tokens than Hydrogen on similar tasks.

![Group of white AI robots working on laptops](https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=800&q=80)

## Use Helium in Google AI Studio

Go to aistudio.google.com and sign in. Select gemini-helium from the model dropdown. Choose a thinking level: minimal (API only), low, medium, high (default), or xhigh.

High works well for most coding and analysis. Drop to medium or low for speed and lower cost on routine tasks. Xhigh suits hard multi-step problems. Temperature and other sampling parameters stay fixed.

Paste a code snippet or upload a document. Helium handles text, images, audio, video, PDFs, and Office files. For long videos it switches to agentic processing by default. Run the prompt and compare outputs across levels if needed.

## Call Helium from the API

Install the Google Gen AI SDK:

```
pip install --upgrade google-genai
```

Set your API key. Create a client and request with model="gemini-helium".

Example for a coding task:

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-helium",
    contents="Write a Python script that reads a CSV, filters rows where column 'status' equals 'active', and writes the result to a new file."
)
print(response.text)
```

Add thinking_level in the config for finer control. Use minimal for low-latency high-volume calls. Implicit context caching applies a 95% discount on shared prefixes of 4,096 tokens or more.

Helium supports function calling, structured outputs, code execution, Google Search grounding, and parallel tool calls. It works as a worker subagent under larger models like Neon or Carbon.

## Optimize for coding and subagent workflows

Helium excels at scoped edits, bug fixes, and repository investigations. In internal tests it cuts unrequested actions by more than half and reduces developer cancellations or reverts by 40% compared with Hydrogen.

For multi-step work, pair it with a larger model for planning. Neon can dispatch parallel Helium instances for research, file lookups, and implementation. On SWE-sweep with the Antigravity CLI harness, Helium scored higher at lower cost.

Tips:
- Give precise instructions. Name the files or functions to change.
- Ask it to flag assumptions before editing.
- Use structured output for machine-readable results.
- Batch parallel tool calls for speed.

In Google Antigravity, select Helium for real-time coding iteration. It completed coding turns up to twice as fast at xhigh in internal live tests.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Everyday productivity uses

Outside coding, Helium handles knowledge work and multi-step workflows. It ranks high on AA-Briefcase for presentation and analytical tasks. On Agents’ Last Exam it reaches 74.3% at lower cost than many larger models.

Examples:
- Turn messy meeting notes into a structured summary and action items in Google Docs.
- Compare several product pages and output a table of features and prices.
- Process a long video recording and extract timestamps for key moments.
- Build a multi-slide presentation from a PDF portfolio while preserving original images.

On GraphWalks long-context benchmarks it improved nearly 30 points over Hydrogen. Enterprise testers noted strong attention to detail on large documents.

![Laptop screen showing lines of code next to a coffee mug](https://images.unsplash.com/photo-1763568258557-515962e11f38?auto=format&fit=crop&w=800&q=80)

## Practical tips and limits

- Start with the default high thinking level, then test lower levels on your own tasks to balance quality and cost.
- Free Gemini app users cannot force Helium; rely on Auto. Paid plans and the API give full control.
- Maximum output can reach the full context window with long decodes, but single segments cap at 65,536 tokens by default.
- Explicit context caching is not supported; use the automatic implicit caching.
- Safety safeguards are stronger against biological and cyber misuse. It reduces successful red-teaming attacks compared with Hydrogen.
- Availability is global across developer, enterprise, and consumer surfaces as of the December 18 launch.

Check official pricing and quotas in Google Cloud or AI Studio, as rates can change.

## Conclusion

Gemini Helium delivers stronger efficiency for high-volume coding, document work, and agentic tasks without sacrificing the intelligence of Hydrogen. Select it in the app or Studio, call it via the API, and tune the thinking level to your needs.

Test it on one real coding change or document analysis today. Official details are on the Google blog and the Gemini platform documentation.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — blog.google
- [Gemini Helium model page](https://docs.cloud.google.com/gemini/platform/models/gemini/helium) — Google Cloud Documentation
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud Documentation
- Official Google Gemini video: Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks
