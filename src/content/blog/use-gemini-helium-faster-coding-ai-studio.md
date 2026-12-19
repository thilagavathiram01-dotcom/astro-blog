---
title: "How to Use Gemini Helium for Faster Coding Workflows"
description: "Switch to Gemini Helium in Google AI Studio and the API for faster coding turns, fewer tokens, and lower costs on high-volume agent tasks."
pubDate: 2026-12-19T16:11:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "ai", "productivity", "google", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It replaces Gemini 4 Hydrogen for most high-volume and agent work. At the same API price, it matches Hydrogen's top intelligence score while using over 40% fewer output tokens at the default thinking level. Coding turns finish up to twice as fast at the highest setting in Google's internal tests.

Helium uses the model ID `gemini-helium`. It keeps the 1 million token context window. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens. It adds a minimal thinking level for low-latency calls and sets video processing to automatic by default.

You can try it today in Google AI Studio, the Gemini API, Google Antigravity, the Gemini app, and selected Workspace features for eligible plans. Free Gemini app users reach it through Auto model selection. This guide shows the practical steps to switch and get value from the efficiency gains.

## Why Helium matters for coding and agents

Helium targets everyday coding, document analysis, mixed-length video, and parallel subagent workflows. Google reports it leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at the xhigh thinking level, up from 50 for Hydrogen. At default high thinking, it reaches the same 50 while cutting output tokens sharply.

In live coding tests, medium thinking lowered estimated costs by 20% to 30%. It completes turns up to 2x faster at xhigh. On coding benchmarks, it improved scores on tasks like repository-wide bug finding and secure code generation compared with Hydrogen. Parallel subagents let it handle research and edits while a larger model coordinates.

For developers already on Hydrogen, the upgrade is mostly a model ID change. The same price and larger effective throughput make it the default for high-volume workloads. See our earlier guide on [working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for complementary prompting habits.

![Multiple monitors showing code in a developer workspace](https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=800&q=80)

## Switch in Google AI Studio

Open [Google AI Studio](https://aistudio.google.com). Sign in with your Google account. Free and paid tiers both support Helium.

1. Start a new chat or open an existing project.
2. Click the model selector in the interface.
3. Choose Gemini Helium (`gemini-helium`).
4. Set the thinking level. Options are minimal (API-focused low latency), low, medium, high (default), and xhigh.
5. Send a coding prompt. Example: "Refactor this Python function for clarity and add type hints and a unit test."

High is the recommended starting point for most coding. Drop to medium or low for faster iteration on simple changes. Use xhigh for hard multi-step debugging or architecture decisions. Temperature and top-p stay fixed at defaults; custom values are ignored.

You can also build full apps in AI Studio Build mode with Helium selected. The model handles scaffolding, edits, and explanations in the same session. Check the official model page in AI Studio docs for the latest parameter details.

## Call Helium from the Gemini API

Get an API key from AI Studio if you do not have one. The model is available on free and paid tiers.

Use the Interactions API or GenerateContent. Here is a minimal Python example with the google-genai SDK:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Write a Python script that reads a CSV and prints the top 5 rows by a numeric column. Include error handling.",
    config={
        "thinking_config": {"thinking_level": "HIGH"}
    }
)
print(response.text)
```

For low-latency high-volume calls, set thinking_level to MINIMAL. Note that thinking_budget is no longer accepted and returns a 400 error. Stick to thinking_level.

Helium supports structured output, function calling, context caching, and office document inputs (docx, xlsx, pdf, and more). Video processing defaults to AUTO: short clips use a single pass, longer ones use multi-turn agentic sampling. Override per part if needed.

On Google Cloud, the model is available in the global and us regions. Set your location accordingly in the Vertex AI or Gemini platform client. Pricing and limits match the AI Studio API.

## Use Helium in Antigravity and agents

Google Antigravity pairs Helium as a fast worker subagent with larger models such as Gemini Neon or Carbon for coordination. This is useful for big repository tasks where one model plans and Helium executes scoped edits, research, or file lookups in parallel.

In the Gemini app, Helium is the default model for the new Gemini agent. It handles multi-step to-dos in one continuous conversation and finishes work after you hang up. Free users get it via Auto; paid plans can select it directly.

For Android developers integrating via Firebase AI Logic, update the model name in your configuration. Our post on [adding Gemini 4 Hydrogen to Android Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) shows the pattern; swap in `gemini-helium` for the efficiency gains.

![Close-up of a mechanical keyboard in a coding setup](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

- Start with high thinking for new tasks, then lower it once the approach is clear.
- Give clear, scoped instructions. Helium follows targeted edit requests more tightly than broader rewrites.
- Use parallel subagents in Antigravity for large codebases. Let the orchestrator model handle planning.
- Cache long contexts. Implicit caching kicks in around 4,096 tokens and reduces repeated costs.
- Test video and document inputs early. Automatic handling covers most cases, but verify long videos.
- Monitor token usage. The 40%+ reduction at default is real on typical coding and analysis prompts, but complex reasoning still consumes more at xhigh.
- Keep prompts specific about output format. Structured output works well for JSON or code blocks.

Avoid over-prompting for simple changes. The efficiency gains shine when you let the model finish a turn with fewer tokens rather than forcing long explanations.

## Watch the official announcement

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium is the practical upgrade for developers who want Hydrogen-level results with lower latency and token use. Switch the model ID in AI Studio or your API calls today. Set thinking levels to match the task, and use it as a subagent for parallel work.

The same pricing means the efficiency shows up immediately in cost and speed. Start with a familiar coding prompt and compare the output length and response time against your previous Hydrogen runs. Most teams will keep Helium as the default for high-volume coding and agent loops while reserving larger models for the hardest coordination tasks.

## Sources

- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio model documentation for gemini-helium
- Google Cloud Gemini platform docs for Gemini Helium
- Official Google Gemini YouTube channel announcement
