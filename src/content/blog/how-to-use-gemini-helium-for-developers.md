---
title: "How to Use Gemini Helium for Fast Coding and Agents"
description: "Step-by-step guide to Gemini Helium in AI Studio, API and Antigravity. Use thinking levels for efficient high-volume AI coding tasks."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini Hydrogen as the fast, efficient model for high-volume coding, parallel subagents, and everyday tasks.

Helium matches Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens. In internal live coding tests it cut estimated costs 20–30% at medium thinking and finished turns up to twice as fast at xhigh.<grok type="render_inline_citation" citation_id="30" />

Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. The context window is a unified 1,048,576 tokens for input, thinking, and output.<grok type="render_inline_citation" citation_id="20" />

This guide shows how to access and use Helium as a developer.

## What Gemini Helium Offers

Helium adds a fifth thinking level called minimal (API only) for low-latency, high-volume calls. The five levels are minimal, low, medium, high (default), and xhigh.

It handles text, images, audio, and video input. Video processing defaults to AUTO. Office and OpenDocument files are supported as inputs. Structured output, function calling, code execution, computer use, and implicit context caching are available.<grok type="render_inline_citation" citation_id="25" />

On Arena’s Code Arena WebDev leaderboard Helium scored 1,755 versus Hydrogen’s 1,699 and ranked as the fastest model in the top 10. It also leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at xhigh (Hydrogen scored 50).<grok type="render_inline_citation" citation_id="30" />

For Android app integration see the existing [Firebase AI Logic guide](/blog/add-gemini-helium-android-firebase-ai-logic/).

![Developer workspace with multiple screens showing code and AI tools](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Access Helium in Google AI Studio

Google AI Studio is the fastest way to test prompts.

1. Open [aistudio.google.com](https://aistudio.google.com).
2. Create a new prompt.
3. Open the model picker in the right panel.
4. Select Gemini Helium (model ID: gemini-helium).
5. Choose a thinking level from the dropdown: minimal, low, medium, high, or xhigh.
6. Add files, images, or short video if needed and run your prompt.

Free and paid tiers both support Helium. Explicit context caching is not available; only implicit caching works.<grok type="render_inline_citation" citation_id="28" />

## Call Helium Through the Gemini API

Use the model ID gemini-helium in either the GenerateContent or Interactions API.

A minimal Python example with the google-genai SDK:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle edge cases cleanly: def process(data): return data[0]",
    config={
        "thinking_config": {"thinking_level": "MEDIUM"},
    },
)
print(response.text)
```

Temperature, top_p, and top_k are fixed and ignored if you set custom values. Candidate count is fixed at 1. Setting a thinking_budget returns an error; use thinking_level instead.<grok type="render_inline_citation" citation_id="25" />

Helium is available in the global and us multi-regions.

## Use Helium in Google Antigravity

Open the model picker next to the prompt box and select Gemini Helium. Choose one of the four thinking presets: Low, Medium, High, or Extra High (minimal is API-only).

Helium works well as a parallel subagent. A larger model such as Gemini Neon can plan while multiple Helium workers research, look up files, and implement changes.<grok type="render_inline_citation" citation_id="30" />

## Thinking Levels and When to Use Them

- **Minimal**: Lowest latency for routing, classification, or high-volume simple calls. API only.
- **Low / Medium**: Everyday coding edits, bug fixes, and UI iteration. Medium often gives the best cost-speed balance.
- **High** (default): Balanced reasoning for multi-step tasks.
- **Xhigh**: Harder repository-wide debugging, complex documents, or when quality matters more than speed.

Internal tests showed Helium completed coding turns up to twice as fast at xhigh compared with Hydrogen while still reducing cost at medium.<grok type="render_inline_citation" citation_id="30" />

![Laptop on a desk with code editor open](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical Tips

Start with medium for most coding work and raise the level only when the model misses edge cases or needs deeper root-cause analysis. Because output token use is lower, you can run more parallel subagents inside the same budget.

Helium is stronger at targeted edits than full rewrites. In internal evaluations it cut unrequested actions by more than half and fabricated claims nearly in half versus Hydrogen.<grok type="render_inline_citation" citation_id="30" />

For long documents or video, rely on the unified 1M-token window and AUTO video mode. Test safety-sensitive prompts carefully; Helium includes strengthened safeguards against misuse in cyber and biological domains.<grok type="render_inline_citation" citation_id="21" />

## Conclusion

Gemini Helium gives developers a faster, cheaper model that matches or exceeds Hydrogen on coding and agent benchmarks while using fewer tokens. You can try it immediately in AI Studio, call it via the API with the gemini-helium ID, or select it in Antigravity.

Start with the medium thinking level on a real coding task from your own repository. Measure latency and cost against your previous Hydrogen baseline, then adjust the thinking level as needed.

### Sources

- [Introducing Gemini Helium — blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Gemini Helium model card — DeepMind](https://deepmind.google/models/model-cards/gemini-helium/)
- [Gemini Helium documentation — Google Cloud](https://docs.cloud.google.com/gemini/platform/models/gemini/helium)
- [What’s new in Gemini Helium — Google AI Studio](https://aistudio.google.com/docs/whats-new-gemini-helium)
- [Developer’s guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini 4 Helium for FREE ( 2 Platforms )"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
