---
title: "How to Use Gemini Helium for Fast Coding and Agents"
description: "Step-by-step guide to Gemini Helium: pricing, five thinking levels, API setup in AI Studio, and tips for efficient coding and parallel subagents."
pubDate: 2026-12-23T14:00:00
heroImage: "https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "ai"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini Hydrogen as the fast, efficient model for high-volume coding, parallel subagents, and everyday multi-step tasks. At the default thinking setting it matches Hydrogen’s top intelligence score while using over 40% fewer output tokens. In internal coding tests it cut estimated costs 20–30% at medium thinking and finished turns up to twice as fast at the highest setting.

Helium is available today in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app (via auto selection for free users), and AI Mode in Search for Pro and Ultra subscribers. It is also the default model for the new Gemini agent. This guide shows developers exactly how to start using it.

![Developer workspace with multiple monitors and code](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium Offers

Helium has a 1-million-token context window shared across input, thinking, and output. Pricing is $1.50 per million input tokens and $7.50 per million output tokens (thinking tokens count as output). Implicit caching is available. The model supports five thinking levels: minimal (API only), low, medium, high (default), and xhigh.

On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh (up from Hydrogen’s 50). On Arena’s Code Arena WebDev it reaches 1,755 versus Hydrogen’s 1,699 and is the fastest model in the top 10. It also leads its class on Zapier’s AutomationBench v1.5 at 52.0% and scores 74.3% on Agents’ Last Exam. Internal tests show 40% fewer developer cancellations or reverts and more than half fewer unrequested actions compared with Hydrogen.

These numbers come directly from Google’s launch post. Helium is built to act as a reliable parallel subagent while larger models such as Gemini Neon handle open-ended planning.

## How to Access Gemini Helium

### Google AI Studio (fastest way to test)

1. Open [aistudio.google.com](https://aistudio.google.com).
2. Create a new prompt or open an existing project.
3. In the model selector choose **gemini-helium**.
4. Set the thinking level (High is the default; try Minimal or Low for latency-sensitive tests).
5. Enable tools such as Google Search or code execution if needed.
6. Run your prompt. Free-tier usage is available; paid tiers follow the published rates.

### Gemini API

Use the model ID `gemini-helium`. Both the standard GenerateContent endpoint and the Interactions API support it. Thinking level is controlled via the API parameter. Start with the official Google Gen AI SDK (`google-genai` for Python or `@google/genai` for JavaScript/TypeScript).

Minimal example (Python):

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle edge cases cleanly.",
    config={"thinking_config": {"thinking_level": "MEDIUM"}}
)
print(response.text)
```

Adjust the thinking level per request. Minimal is ideal for routing and classification; xhigh is for hard multi-step debugging.

### Google Antigravity

Helium appears in the model picker. Use it for scoped edits, bug fixes, and parallel subagent work. Pair it with Neon for larger orchestration tasks.

![Close-up of syntax-highlighted code on screen](https://images.unsplash.com/photo-1627398242454-45a1465c2479?auto=format&fit=crop&w=800&q=80)

## Choosing the Right Thinking Level

Thinking tokens are billed at the full output rate, so the level you choose directly affects cost and speed.

- **Minimal**: Near-off thinking. Best for classification, JSON extraction, and high-volume routing.
- **Low**: Fast triage, simple rewrites, and lightweight subagent calls.
- **Medium**: Balanced choice for interactive agents and scoped code edits. Google notes it is calibrated slightly higher than Hydrogen’s medium.
- **High** (default): Everyday coding, multi-step tool loops, and document analysis.
- **xhigh**: Complex debugging, multi-document reasoning, and tasks where quality matters more than latency.

Start at High. Drop to Medium or Low when latency or volume is the priority. Reserve xhigh for cases where High falls short. Google’s internal coding tests showed the biggest relative cost savings at medium thinking.

## Practical Tips for Developers

Use Helium for high-frequency tool calls that would be too expensive on larger models. It excels at targeted changes inside existing codebases rather than full rewrites. In live internal tests it reduced repeat file reads by 54%.

When building agent systems, run Helium as a parallel subagent for research, file lookups, and implementation while a larger model coordinates. This pattern is already recommended in Google’s materials.

Monitor token usage. Because thinking is billed as output, a high thinking level on a simple prompt can increase cost more than expected. Test the same prompt across levels in AI Studio before scaling.

For Android or Firebase projects that already call Gemini models, you can switch the model string to `gemini-helium` in existing Firebase AI Logic or Vertex AI setups. See related posts on adding Gemini models to Android apps for the surrounding integration patterns.

## Video: Helium in Action

Google’s own short demo shows Helium designing CAD models, planning Raspberry Pi wiring, and training a MuJoCo policy to produce a walking Chrome Dino robot in one weekend inside Antigravity.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/i9DWEDar2ok"
    title="Walking Chrome Dino: Gemini Helium"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers a faster, more token-efficient model at the same price as Hydrogen, with stronger results on coding and agent benchmarks. The five thinking levels let you dial cost and quality per request. Start in Google AI Studio today, then move the same model ID into your API or Antigravity workflows. For related Gemini integration patterns, see [how to add Gemini models to Android apps with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Sources

- Google DeepMind: [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) (December 18, 2026)
- Google Cloud documentation: Developer's guide to Gemini Helium
- Artificial Analysis Intelligence Index v5.1 and Arena leaderboards (cited in the official post)
