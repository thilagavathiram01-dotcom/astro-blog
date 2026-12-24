---
title: "How to Set Up Gemini Helium Parallel Subagents in AI Studio"
description: "Step-by-step guide to using Gemini Helium for parallel subagents and coding agents in Google AI Studio. Tune thinking levels and migrate projects."
pubDate: 2026-12-24T17:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "ai"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as the new default for high-volume coding and parallel subagent work. It matches Gemini Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens. Developers get up to twice the coding speed at the highest thinking level and 20% to 30% lower estimated costs at medium thinking.

Helium ships with a unified 1 million-token context window and five thinking levels: minimal, low, medium, high (default), and xhigh. You can run it today in Google AI Studio on both free and paid tiers, the Gemini API, and Google Antigravity. Pair it with larger models like Gemini Neon for planning while Helium handles parallel execution.

## Why Helium Fits Parallel Subagents

Helium is built for disciplined execution. In Google’s internal live coding tests it reduced repeat file reads by 54% and cut developer cancellations or reverts by 40% compared with Hydrogen. On SWE-sweep with the Antigravity CLI harness using parallel subagents it scored 18.9% versus Hydrogen’s 13.5%.

It works well as a worker under a planner model. Neon or Carbon can design the approach or debug a hard issue. Then multiple Helium instances run file lookups, write targeted edits, generate unit tests, or inspect code in parallel. The model also supports code execution, function calling, structured outputs, and computer use.

![Developer workspace with multiple screens showing code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Access Helium in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com) and sign in.
2. Start a new prompt or open AI Studio Build for full-stack apps.
3. Select the model picker and choose Gemini Helium (`gemini-helium`).
4. Set the thinking level. High is the default and works for most coding and agent tasks. Drop to medium for interactive UI prototyping or low/minimal for high-throughput classification.
5. Attach files, PDFs, or short videos if needed. Helium defaults video processing to auto.
6. Run your prompt and watch the token counter as you adjust thinking levels.

Free tier users get rate-limited access. Paid tiers unlock higher limits and the same $1.50 input / $7.50 output pricing per million tokens as Hydrogen. Implicit caching applies on prompts of 4,096 tokens or more.

## Set Up Coding Agent Skills for Migration

Google provides agent skills so coding tools stay current. Install the gemini-api-dev skill to help your agent migrate projects to Helium.

In a terminal run:

```bash
npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global
```

Then in your agent (Antigravity, Cursor, Claude Code, or others) you can prompt:

```
Migrate this project to gemini-helium using https://aistudio.google.com/docs/models/gemini-helium.md and https://raw.githubusercontent.com/google-gemini/gemini-skills/main/skills/gemini-api-dev/SKILL.md. Ask me to confirm which files or directories to edit first.
```

Or use the skill command:

```
/gemini-api-dev migrate my app to Gemini Helium
```

The skill covers the Interactions API, current model IDs, and SDK patterns. It also points agents to the live Gemini Docs MCP server at https://gemini-api-docs-mcp.dev so they can search and read official documentation.

For Antigravity users the Gemini API plugin bundles skills and the MCP server in one install.

## Build a Simple Parallel Subagent Workflow

Start in AI Studio or with the API. Use Neon for the planning turn, then hand off to Helium workers.

Example pattern (Python with the google-genai SDK):

```python
from google import genai

client = genai.Client()

# Planner turn
plan = client.interactions.create(
    model="gemini-4-neon",
    input="Design a 3-step plan to add rate limiting to our FastAPI service. List files to edit."
)

# Worker turns with Helium
for step in ["implement middleware", "write unit tests", "update OpenAPI schema"]:
    result = client.interactions.create(
        model="gemini-helium",
        input=f"Execute this step: {step}. Use the plan: {plan.output_text}",
        generation_config={"thinking_level": "medium"}
    )
    print(result.output_text)
```

Set thinking_level to medium or high for execution turns. Reserve xhigh for the rare hard debugging step. This keeps cost and latency low while the planner model handles the open-ended work.

In Antigravity you can run Helium as parallel subagents directly. The CLI harness showed the largest SWE-sweep gains with this pattern.

![Laptop screen with code and terminal open](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Tune Thinking Levels and Migration Checklist

| Thinking level | Best for | Notes |
|----------------|----------|-------|
| minimal | Fast extraction, classification | Near-off thinking, lowest latency |
| low | High-throughput processing | Light reasoning |
| medium | Interactive coding, UI iteration | Faster responses, lower tokens |
| high | Default for most agent and coding work | Balanced |
| xhigh | Hard multi-step bugs | Highest token use |

When migrating from Hydrogen or Gemini 3.8 Flash:

- Change the model ID to `gemini-helium`.
- Review video processing (defaults to auto) and PDF page handling.
- Remove explicit caching calls; Helium uses implicit caching only.
- Drop temperature, top_p, and top_k parameters; the server ignores or rejects them.
- Raise max_output_tokens if you previously capped it below 65,536.
- Test the new minimal level for simple turns.

Helium does not support image generation or the Live API. Use other models for those features.

## Tips for Production Use

Keep planner models (Neon or Carbon) for architecture and hard debugging. Send scoped edits, test writing, and file inspections to Helium. Batch tool calls where possible.

Monitor token usage in AI Studio. Because Helium uses fewer output tokens at the default level, high-volume loops stay cheaper. For long outputs beyond 64K tokens set background to true.

If you already have a post on basic Helium access, this workflow builds on it. See our [guide to using Gemini Helium for developers](/blog/how-to-use-gemini-helium-for-developers/) for setup basics.

## Conclusion

Gemini Helium gives developers a fast, efficient model for the execution layer of agentic coding. Its five thinking levels, 1M context window, and strong results as a parallel subagent make it practical for daily work in AI Studio and coding tools. Start with the default high level, install the agent skills for clean migration, and pair it with a planner model when the task grows large. Official docs and the migration prompt make the switch straightforward.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio: Gemini Helium model page and What’s new guide
- Google AI Studio: Coding agent setup and developer resources
- Artificial Analysis Intelligence Index v5.1 (cited by Google)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fxDoksmr29Y"
    title="Gemini Helium Review: Testing vs Hydrogen in AI Studio"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
