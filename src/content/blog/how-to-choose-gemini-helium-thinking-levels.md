---
title: "How to Choose Gemini Helium Thinking Levels for Coding"
description: "Step-by-step guide to Gemini Helium thinking levels from minimal to xhigh in the app, AI Studio, and API to cut costs and speed coding."
pubDate: 2026-12-26T19:30:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Hydrogen as the efficient model for high-volume coding, parallel subagents, and everyday tasks. At its default thinking level it matches Hydrogen’s top intelligence score while using over 40% fewer output tokens.

Helium offers five thinking levels: minimal, low, medium, high (default), and xhigh. You control reasoning depth per request. Higher levels cost more tokens and take longer but handle harder problems. Lower levels finish faster and spend less on simple work.

![Person coding on a laptop overlooking city lights at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Access Helium in the Gemini app

Open the Gemini app or gemini.google.com. Free users mostly see Helium through the Auto selector. Paid Google AI Pro or Ultra users can pick Helium manually from the model menu near the input box.

The app does not expose the full five-level thinking slider. Auto routes multi-step questions to Helium. For precise control, move to Google AI Studio or the API.

## Test thinking levels in Google AI Studio

1. Go to aistudio.google.com and sign in.
2. Create a new prompt.
3. Open the model picker and select Gemini Helium (gemini-helium).
4. Choose a thinking level from the dropdown: minimal, low, medium, high, or xhigh.
5. Paste your code or problem and run it.

Watch the token counter. Minimal finishes almost instantly on classification or extraction. High balances quality and speed for most coding. xhigh digs deeper on multi-step bugs but uses more tokens.

## Call Helium from the Gemini API

Install the official SDK:

```bash
pip install --upgrade google-genai
```

Set your API key from AI Studio as GEMINI_API_KEY.

Here is a Python example that sets the thinking level:

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle empty lists safely and add unit tests.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium"
        )
    ),
)

print(response.text)
```

For multi-turn agent work, use the Interactions API:

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="Fix the race condition in this retry queue and explain the lock change.",
    generation_config={"thinking_level": "high"},
)
print(interaction.output_text)
```

Thinking tokens bill at the output rate of $7.50 per million. Start at high, then drop to medium or low once quality holds.

## Match levels to coding tasks

- **Minimal**: Fast routing, log triage, JSON extraction, simple classification. Near-off thinking, lowest cost.
- **Low**: Quick rewrites, semantic checks, high-volume subagent lookups.
- **Medium**: Interactive UI iteration, tool calls, most bug fixes. Good speed-quality trade-off.
- **High** (default): Complex coding, multi-step agents, multimodal work. Recommended starting point.
- **xhigh**: Hard debugging, full-repo investigations, problems where high falls short. Highest token use.

Google’s internal tests show Helium finishes coding turns up to twice as fast at xhigh compared with Hydrogen, and lowers estimated costs 20–30% at medium.

![Programmer working at a multi-monitor desk with RGB lighting](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Tips for lower spend and better results

Keep prompts focused on one clear outcome. Ask for the corrected function plus tests, not a full explanation unless you need it.

Test the same prompt across levels in AI Studio before you lock the setting in production. Measure quality against your own evaluation set.

Use Helium as a parallel subagent while a larger model like Neon handles planning. Helium handles scoped edits and lookups quickly.

For Android apps, pair Helium with Firebase AI Logic. See our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Watch a free demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini Helium for FREE (2 Platforms)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you fine control over speed, cost, and quality through its five thinking levels. Use minimal or low for high-volume simple work, medium or high for everyday coding, and xhigh only when the problem demands it. Start in AI Studio, then move the winning level into your API calls.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio docs
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud
- [Use Gemini Helium for FREE (2 Platforms)](https://www.youtube.com/watch?v=RpD7Joof75A) — YouTube
