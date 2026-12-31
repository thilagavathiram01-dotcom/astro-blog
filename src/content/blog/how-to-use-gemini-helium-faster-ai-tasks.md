---
title: "How to Use Gemini Helium for Faster AI Tasks"
description: "Step-by-step guide to accessing Gemini Helium in AI Studio, the Gemini app, and Antigravity for efficient coding and daily workflows."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. It matches the top intelligence score of its predecessor, Gemini Hydrogen, while using over 40% fewer output tokens at the default thinking setting. Developers and everyday users can now access it for high-volume tasks, coding, and parallel subagent work.

Helium costs the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. It offers a 1 million token context window and five thinking levels. This guide shows you how to start using it today.

## What Makes Gemini Helium Different

Helium focuses on speed and efficiency for high-volume workloads. At its default thinking level, it reaches Hydrogen's highest intelligence score with fewer tokens. Google's internal live coding tests showed 20% to 30% lower estimated costs at medium thinking. At the xhigh level, coding turns completed up to two times faster.

It scores 55 on the Artificial Analysis Intelligence Index v5.1 at xhigh thinking, compared to 50 for Hydrogen. Helium supports text, image, audio, and video inputs. Video processing defaults to AUTO mode, handling short clips in one pass and longer ones with multi-turn sampling.

![Laptop displaying AI code editor interface](https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=800&q=80)

You can run Helium on its own or as a worker subagent under larger models like Gemini Neon or Carbon for complex tasks. The model ID is gemini-helium.

## How to Access Gemini Helium

Helium rolled out globally on December 18, 2026, across several Google surfaces.

In Google AI Studio and the Gemini API, it is available on free and paid tiers. Select gemini-helium from the model list. Free tier usage may help improve Google's services, so review the terms if that matters for your data.

In the Gemini app, Pro and Ultra subscribers can choose it directly. Free users reach it through Auto model selection, where the system picks the best model for the prompt. It also appears in AI Mode for Search on eligible plans.

Google Antigravity includes Helium for coding workflows. It serves as an executor model in Orchestrator setups, pairing with larger models for planning.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Step-by-Step: Use Helium in Google AI Studio

1. Open Google AI Studio at aistudio.google.com and sign in with your Google account.
2. Start a new chat or prompt.
3. Click the model selector at the top and choose gemini-helium.
4. Adjust the thinking level if needed. Options include minimal (for low-latency calls), low, medium, high (default), and xhigh. Note that the API rejects the older thinking_budget parameter.
5. Enter your prompt. For coding, provide clear context and expected output format. For document analysis, upload files within the 1M token limit.
6. Review the response. Helium tends to put answers upfront and flag assumptions.
7. Iterate as needed. Use the same chat for follow-ups to leverage the long context.

Test with a simple coding task first, such as generating a Python function with tests. Compare token usage against previous models if you have access to logs.

## Tips for Better Results with Helium

Start with the high thinking level for most tasks. Drop to medium or low for high-volume, simple queries where speed matters more than depth. Use minimal only for latency-sensitive calls via the API.

Provide specific instructions. Helium performs well on targeted edits and multi-step workflows. Ask it to flag unverified details before proceeding with code changes.

For video, rely on the default AUTO mode. Override to STATIC for short clips if you need single-pass processing.

Monitor costs. The same price per token as Hydrogen means savings come from fewer output tokens. Check your usage in AI Studio or the API dashboard.

![Person holding smartphone showing AI platform](https://images.unsplash.com/photo-1758626036095-676b425c4288?auto=format&fit=crop&w=800&q=80)

Combine Helium with tools you already use. In Antigravity, pair it with Neon for planning. In the Gemini app, try multi-step requests that previously felt slow.

For more prompt ideas that work across Gemini models, check our guide on [70 Google AI tips and prompts for 2026](/blog/70-google-ai-tips-prompts-2026-practical-guide/).

## Common Use Cases

Coding and refactoring benefit from Helium's speed on targeted changes. It reduces unnecessary reverts in internal tests.

Document summarization and analysis use the long context well. Process mixed-length videos or PDFs without splitting them.

Parallel subagent tasks run efficiently when Helium handles the worker role under a larger model.

Everyday queries in the Gemini app complete faster, especially with Auto selection.

## Conclusion

Gemini Helium gives you Hydrogen-level intelligence at lower token cost and higher speed. Access it in AI Studio, the Gemini app, Antigravity, or the API today. Start with the default high thinking level, then adjust based on your latency and accuracy needs.

Test it on your next coding session or multi-step task. Track token usage to confirm the efficiency gains for your workflows.

## Sources

- Google blog: Introducing Gemini Helium (December 18, 2026)
- Google AI Studio documentation for gemini-helium
- Google DeepMind model card for Gemini Helium
- Google Antigravity blog on Helium rollout
