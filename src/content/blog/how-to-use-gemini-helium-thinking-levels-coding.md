---
title: "How to Use Gemini Helium Thinking Levels for Coding"
description: "Step-by-step guide to Gemini Helium thinking levels, pricing, and subagent use for faster, cheaper coding in AI Studio and Antigravity."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as the new efficient model for high-volume coding, parallel subagents, and everyday tasks. It matches or exceeds Gemini Hydrogen’s top scores while using over 40% fewer output tokens at the default thinking level.<grok type="render_inline_citation" citation_id="350" />

Developers can access it today in Google AI Studio, the Gemini API, Antigravity, and the Gemini app. This guide shows how to choose thinking levels, cut costs on coding tasks, and pair Helium as a worker subagent.

## What Gemini Helium Changes for Developers

Helium uses the same $1.50 per million input tokens and $7.50 per million output tokens as Hydrogen. It keeps the 1 million token context window.<grok type="render_inline_citation" citation_id="389" />

At its default thinking setting it matches Hydrogen’s top intelligence score while writing fewer tokens. In Google’s internal live coding tests it lowered estimated costs 20–30% at medium thinking and finished coding turns up to twice as fast at the highest setting.<grok type="render_inline_citation" citation_id="350" />

It also climbs 56 points on Arena’s Code Arena WebDev leaderboard and leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at xhigh.<grok type="render_inline_citation" citation_id="350" />

![Data center servers glowing at night](https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=800&q=80)

## Choose the Right Thinking Level

Helium offers five thinking levels: minimal (API only), low, medium, high (default), and xhigh. Higher levels spend more compute on harder problems but raise latency and token use.<grok type="render_inline_citation" citation_id="395" />

1. Open Google AI Studio or your API client.
2. Select the model `gemini-helium`.
3. Set the thinking level in the generation config.
4. Start with high for most coding. Drop to medium or low for simple edits and routing.
5. Use minimal only for latency-sensitive classification or triage after you verify accuracy.

In Python with the Google GenAI SDK the call looks like this:

```python
from google import genai

client = genai.Client()
response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle null inputs safely.",
    config={"thinking_config": {"thinking_level": "MEDIUM"}}
)
print(response.text)
```

Test the same prompt at high and medium. Measure output tokens and latency before you lock the setting for production.

## Use Helium as a Parallel Subagent

Helium is built to run research, file lookups, and implementation steps while a larger model such as Gemini Neon or Carbon plans the overall task.<grok type="render_inline_citation" citation_id="350" />

In Google Antigravity you can assign Helium to worker roles. The larger model coordinates, Helium executes scoped changes, and both share the same codebase context.

Steps to try it:

1. Open a project in Antigravity.
2. Start a new agent session with Neon or Carbon as the coordinator.
3. Instruct it to spawn Helium subagents for specific files or tests.
4. Review the diffs. Helium tends to make targeted edits rather than rewriting surrounding code.
5. Accept or iterate. Internal tests showed 40% fewer developer cancellations or reverts compared with Hydrogen.<grok type="render_inline_citation" citation_id="350" />

This pattern keeps costs down on high-frequency tool calls while the planner model handles long-horizon reasoning.

![Scientist reviewing code on a laptop in a lab](https://images.unsplash.com/photo-1581093577421-f561a654a353?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Lower Cost and Higher Reliability

- Cache repeated context. Helium supports implicit caching so shared system prompts and large files cost less on later turns.
- Prefer structured outputs for tool schemas. Helium returns them reliably and reduces follow-up tokens.
- Watch for shortcuts. Google reports Helium took coding shortcuts on only 1.2% of internal tasks versus 3.2% for Hydrogen.<grok type="render_inline_citation" citation_id="350" />
- Pair with existing agent guides. If you already use multi-agent workflows, see our earlier post on [agentic cheminformatics in Antigravity](/blog/agentic-cheminformatics-google-antigravity-guide/).
- Monitor token spend. At medium thinking the model often finishes faster and cheaper than Hydrogen on the same coding tasks.

## Conclusion

Gemini Helium gives developers a faster, more token-efficient model for everyday coding and subagent work without raising the price. Start in AI Studio with the default high thinking level, measure a few real tasks, then drop the level or move Helium into worker roles when latency or cost matters.

The same model is already the default for the new Gemini agent in the app, so the patterns you learn here transfer directly to personal workflows as well.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google, December 18, 2026
- [Gemini Helium platform docs](https://docs.cloud.google.com/gemini/platform/models/gemini/helium) — Google Cloud
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
