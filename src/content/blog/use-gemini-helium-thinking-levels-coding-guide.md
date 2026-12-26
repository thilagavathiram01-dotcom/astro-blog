---
title: "How to Use Gemini Helium Thinking Levels for Coding"
description: "Step-by-step guide to select Gemini Helium thinking levels from minimal to xhigh in AI Studio and the API for faster cheaper coding and agent work."
pubDate: 2026-12-26T21:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Gemini Helium matches the intelligence of Gemini Hydrogen at its default thinking level while using more than 40% fewer output tokens. Developers get five thinking levels that trade latency and cost for deeper reasoning on coding tasks. This guide shows how to choose and set them in Google AI Studio and the Gemini API.

Helium rolled out on December 18, 2026. It is available on free and paid tiers in AI Studio and the API. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens. The 1 million token context window is the same as Hydrogen.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Understand the five thinking levels

Helium supports these levels:

- **minimal**: Lowest latency. Best for simple routing, classification, or high-volume calls. Higher chance of incomplete answers on complex questions.
- **low**: Fast responses with basic reasoning.
- **medium**: Balanced for most coding edits and short agent steps. Internal tests show 20% to 30% lower estimated costs versus Hydrogen at this level.
- **high** (default): Matches Hydrogen’s top intelligence score with over 40% fewer output tokens. Strong for multi-step coding and tool use.
- **xhigh**: Deepest reasoning. Completes coding turns up to twice as fast as Hydrogen in Google’s internal tests and scores 55 on the Artificial Analysis Intelligence Index v5.1 (versus 50 for Hydrogen).

Setting a thinking_budget returns an error. Use the thinking_level parameter only.

## Set thinking levels in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com).
2. Create a new prompt or open an existing one.
3. Select **gemini-helium** from the model picker.
4. Open the thinking level control and choose minimal, low, medium, high, or xhigh.
5. Run a test prompt such as a code review or a small function rewrite. Compare output length and quality across two levels on the same input.

AI Studio shows the selected level on the right panel. Free and paid accounts both support Helium. The UI does not expose minimal in every surface, but the API does.

## Call Helium with a specific thinking level in the API

Install the Google Gen AI SDK:

```bash
pip install --upgrade google-genai
```

Create a client and pass the thinking_config:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle empty lists and add type hints.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium"
        )
    )
)
print(response.text)
```

Replace "medium" with "minimal", "low", "high", or "xhigh". The same pattern works with the Interactions API for multi-turn agent flows. Implicit context caching applies automatically on shared prefixes of 4,096 tokens or more, giving a 95% discount on those tokens.

For production workloads, start with medium for routine edits and raise to high or xhigh only when the task needs multi-step debugging or parallel subagent coordination. Helium works well as a worker under a larger model such as Neon for long-horizon tasks.

![Laptop and smartphone on a desk showing coding software](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Practical coding workflow

1. Test the same prompt at medium and high in AI Studio. Note output token count and correctness.
2. Move the winning level into your API client or agent config.
3. Use minimal for simple classification or routing steps inside an agent loop.
4. Enable code execution or function calling when the task needs to run tests or call tools.
5. Monitor cost per task. Google’s internal coding tests showed lower estimated costs at medium thinking compared with Hydrogen.

Pair this with earlier Gemini model guides such as the [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) when you migrate existing Hydrogen or Argon prompts.

## Tips

- Prefer medium for most day-to-day coding. It balances quality and token use.
- Raise to xhigh only for hard debugging or repository-wide changes. The extra reasoning cost is still lower than running a larger model for every step.
- Watch for the automatic video processing change. Helium defaults to AUTO mode, which routes short clips statically.
- Keep prompts specific. Ask the model to quote relevant lines when you need grounded answers from documents or code.
- Update your client libraries. Newer SDK versions handle the default thinking level and video processing correctly.

## Video overview

The Google Gemini channel announced Helium with a short overview of the model’s everyday improvements:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers the same intelligence as Hydrogen at lower token cost and with five clear thinking levels. Choose medium for routine coding, high as the solid default, and xhigh when depth matters. Set the level once in AI Studio to test, then lock it into your API calls.

Start with a single function or agent step today. Compare token use against your previous Hydrogen baseline. The official developer guide and model page list every parameter if you need finer control.

## Sources

- Introducing Gemini Helium (Google Blog, Dec 18, 2026): https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Gemini Helium model page: https://docs.cloud.google.com/gemini/platform/models/gemini/helium
- Developer's guide to Gemini Helium: https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium
- What's new in Gemini Helium (AI Studio docs): https://aistudio.google.com/docs/whats-new-gemini-helium
