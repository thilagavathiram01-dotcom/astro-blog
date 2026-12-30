---
title: "How to Set Gemini Helium Thinking Levels for Better Results"
description: "Choose the right Gemini Helium thinking level in the app, AI Studio, and API. Match speed, cost, and accuracy for coding and everyday tasks."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. At its default thinking level it matches Gemini Hydrogen’s top intelligence score while using over 40% fewer output tokens. The model costs $1.50 per million input tokens and $7.50 per million output tokens and carries a 1-million-token context window.

Helium is available in the Gemini app (via Auto for free accounts, selectable on paid plans), Google AI Studio, the Gemini API, Google Antigravity, and Gemini for business. It also powers the new Gemini agent for many users.

The main control you have is the thinking level. Helium supports five: minimal, low, medium, high (default), and xhigh. Choosing the right one changes latency, token spend, and answer quality.

## What the thinking levels actually do

Thinking levels tell the model how much internal reasoning to perform before it answers. Higher levels spend more tokens on reasoning and usually produce stronger results on multi-step work. Lower levels trade some depth for speed and lower cost.

According to Google’s documentation:

- **xhigh** — deepest reasoning. Use for hard multi-step coding, complex debugging, and long analytical tasks when latency is not critical.
- **high** (default) — balanced starting point for everyday coding, tool use, and document analysis.
- **medium** — faster and cheaper for interactive agents, scoped edits, and computer-use turns. Google’s internal live coding tests showed 20–30% lower estimated costs versus Hydrogen at this level.
- **low** — quick responses for straightforward turns, routing, and light summaries.
- **minimal** — lowest latency. Intended for high-volume calls. Available via the API (not always shown in every UI).

Setting an old-style thinking_budget parameter returns an HTTP 400 error on Helium. Use the discrete thinking_level values only.

On the Artificial Analysis Intelligence Index v5.1, Helium scores 55 at xhigh (up from Hydrogen’s 50).

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Set thinking levels in Google AI Studio

Google AI Studio is the fastest place to experiment because the thinking control is visible next to the model picker.

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in.
2. Create a new prompt.
3. In the model selector, choose **Gemini Helium** (gemini-helium).
4. Open the thinking level dropdown. Select Minimal, Low, Medium, High, or XHigh.
5. Run your prompt. Watch the token counter to see how output length changes.

Start with High for most tests. Drop to Medium or Low when you need faster replies or lower cost, then raise it again if the answer quality falls.

AI Studio works on both free and paid tiers, so you can test before you move the same settings into production code.

## Set thinking levels in the Gemini app

Free accounts mainly reach Helium through the Auto selector. Paid Google AI Pro and Ultra subscribers can pick Helium by name and often adjust the thinking level for that conversation.

1. Open the Gemini app or gemini.google.com.
2. Start a new chat.
3. Tap or click the model name near the prompt box.
4. Choose Helium if it appears.
5. If a thinking control is shown, set it to Medium or High for most work.

On free accounts Auto decides. For important questions you can still re-ask in AI Studio with an explicit level to confirm quality.

If you are already using the new Gemini agent, Helium is the default model behind many of those background tasks. Adjusting thinking level there (when available) affects how thoroughly the agent plans multi-step work.

## Set thinking levels in the Gemini API

Developers control the level through the generationConfig object.

Example with the Google Gen AI Python SDK:

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle edge cases and explain the changes.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level="medium"
        )
    )
)
print(response.text)
```

Valid string values are "minimal", "low", "medium", "high", and "xhigh". The default when omitted is high.

The same parameter works on the Interactions API. For long videos Helium defaults to automatic processing (short clips static, longer ones agentic), which pairs well with medium or high thinking when you need accurate timestamps or summaries.

You can also request thought summaries (include_thoughts=True) if you want to inspect the model’s reasoning steps. This is useful when debugging why a coding change failed.

## Practical tips for choosing a level

Match the level to the task instead of always using the default.

- Quick rewrites, translations, or classification: low or minimal.
- Everyday coding, bug fixes, and UI iteration: medium or high. Medium often cuts cost while staying strong.
- Multi-file refactors, complex debugging, or research synthesis: high or xhigh.
- Parallel subagent work (Helium as a worker under Neon or Carbon): medium is a good default for the workers.

Google’s internal tests showed Helium completing coding turns up to twice as fast at xhigh compared with Hydrogen, and cutting estimated live coding costs 20–30% at medium. Those gains only appear if you actually change the level.

Always verify important outputs. Higher thinking reduces some error classes but does not eliminate them. For document work, ask the model to cite the source passages it used.

If you are migrating existing Hydrogen prompts, re-benchmark them. Medium and high on Helium are retuned, so the same level name can behave differently.

For Android developers integrating Helium via Firebase AI Logic, the thinking level is set in the generation config the same way as the API example above. See our guide on [adding Gemini Helium to Android apps with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/) for the full setup.

![Laptop showing code on a wooden desk](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Watch the official announcement

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you a fast, efficient model whose quality you can tune with five thinking levels. Default to high for most work, drop to medium when you want lower cost and latency on coding or agent tasks, and reserve xhigh for the hardest problems. Test the difference in AI Studio first, then lock the same setting into your API calls or app integration.

The combination of strong intelligence, lower token use, and explicit thinking control makes Helium a practical default for both everyday Gemini users and developers building high-volume workflows.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [Gemini Helium model documentation](https://docs.cloud.google.com/gemini/platform/models/gemini/helium) — Google Cloud
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio
