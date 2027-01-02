---
title: "How to Set Gemini Helium Thinking Levels for Better Results"
description: "Learn how to choose and set Gemini Helium thinking levels in Google AI Studio and the API for faster responses and higher quality on coding and analysis tasks."
pubDate: 2027-01-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1753513291124-4f615bf1f6de?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of its predecessor, Gemini Hydrogen, while using over 40% fewer output tokens at the default setting.<grok type="render_inline_citation" citation_id="20" />

Helium adds a fifth thinking level called minimal. Developers and users can now trade latency and cost against reasoning depth across five discrete levels. The default is high. Setting the wrong level wastes tokens or produces shallow answers. This guide shows exactly how to choose and set them in Google AI Studio and the Gemini API.

![Developer workspace with laptop displaying code](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## What the five thinking levels do

Gemini Helium supports minimal, low, medium, high, and xhigh. You set the level with the thinking_level parameter. Google states that high is the default and recommended starting point for everyday coding, multi-step tool loops, and document analysis.<grok type="render_inline_citation" citation_id="55" />

- **Minimal**: Near-off thinking. Lowest latency and token use. Best for classification, JSON extraction, routing, or simple extraction tasks where the answer is explicit in the input.
- **Low**: Brief internal check. Suitable for fast repo search, log triage, simple rewrites, and high-volume subagent work.
- **Medium**: Balanced. Good for live interactive coding, scoped edits, and computer-use turns. Google reports 20–30% lower estimated live-coding costs versus Hydrogen at this level.
- **High** (default): Matches Hydrogen’s peak intelligence with more than 40% fewer output tokens. Use for everyday multi-step coding, reviews, and tool calling.
- **Xhigh**: Maximum reasoning depth. Highest latency and cost. Intended for repo-wide bug hunts, concurrency issues, hard proofs, and complex multi-document analysis. Scores 55 on the Artificial Analysis Intelligence Index v5.1.<grok type="render_inline_citation" citation_id="51" />

You cannot fully disable thinking on Helium. Minimal is the lowest available setting. Thought signatures must be replayed in multi-turn conversations when using the generateContent endpoint.

## When to pick each level

Start with high for most production work. Drop to medium or low only after measuring quality on your own prompts. Raise to xhigh when a task fails at high and the extra latency is acceptable.

| Level | Typical use | Latency / cost | Notes |
|-------|-------------|----------------|-------|
| Minimal | Routing, extraction, classification | Lowest | Verify accuracy; hallucination risk is higher |
| Low | Simple rewrites, triage, subagents | Low | Good for parallel workers |
| Medium | Interactive coding, scoped PRs | Medium | Often the best cost/quality trade-off for coding |
| High | Default multi-step work | Higher | Recommended starting point |
| Xhigh | Hard debugging, complex analysis | Highest | Use sparingly |

Independent testing has shown hallucination rates rise at lower levels. For factual or high-stakes answers, prefer medium or high.

## Set thinking levels in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in.
2. Create a new prompt or open an existing chat.
3. In the right-hand model panel, select **Gemini Helium** (model ID gemini-helium).
4. Expand the run settings or model settings panel.
5. Open the **Thinking level** dropdown.
6. Choose minimal, low, medium, high, or xhigh.
7. Run the prompt. Compare output quality, latency, and token counts across levels on the same input.

AI Studio also lets you enable thought summaries so you can inspect the model’s intermediate reasoning. This is useful when tuning prompts for agent loops.

## Set thinking levels in the Gemini API

Install the official SDK:

```bash
pip install -U google-genai
```

Set your API key as the environment variable GEMINI_API_KEY. Then pass thinking_level inside generation_config.

Python example with the Interactions API:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Refactor this function to handle empty lists safely.",
    generation_config={
        "thinking_level": "medium",
        "thinking_summaries": "auto"
    }
)
print(interaction.output_text)
```

For the classic generateContent endpoint the structure is similar; place thinkingConfig under generationConfig. Always replay thought_signature values from previous turns when continuing a conversation.

You can route different request types to different levels inside the same application. Send short classification prompts to minimal and multi-step coding tasks to high or xhigh. Measure token usage and success rate before locking in the routing logic.

![Person coding on a laptop next to a plant](https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Measure on your own data. Google’s internal coding tests showed large token reductions, but your workload may differ.
- Prefer medium for most interactive coding sessions. It often delivers the best balance of speed and quality.
- Enable thought summaries during development so you can see where the model spends tokens.
- For agent workflows, use Helium as a parallel subagent under a larger model such as Gemini Neon when the parent needs frontier reasoning.
- Watch free-tier rate limits. High and xhigh consume more output tokens and can hit quotas faster.
- If you are migrating from Gemini 3.8 Flash or earlier Flash models, start with minimal or low and re-benchmark accuracy.

Related reading: see our guide on [adding Gemini Helium to Android apps with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8olBU_vS62c"
    title="Everything You Need to Know About the New Gemini Agent"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium’s five thinking levels give precise control over cost, latency, and reasoning depth. High remains the safe default for most work. Minimal and low unlock high-volume, low-latency use cases that were previously expensive. Test the levels on representative prompts, measure token counts and quality, then lock in the setting that matches your requirements.

Official sources:
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Gemini thinking documentation](https://aistudio.google.com/docs/thinking)
- [Gemini Helium model guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
