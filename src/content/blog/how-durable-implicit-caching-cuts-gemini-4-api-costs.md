---
title: "How Durable Implicit Caching Cuts Gemini 4 API Costs"
description: "Learn how Gemini 4 durable implicit caching stores prefixes on SSD for up to 12 hours, raising hit rates with no extra fee on the Gemini API."
pubDate: 2026-12-05T10:30:00
heroImage: "https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "google"]
noindex: false
---

Google added durable implicit caching for Gemini 4 models on December 4, 2026. Evicted prompt prefixes now move to encrypted SSD storage for up to 12 hours instead of being dropped. Cache hits still receive the 95% discount on input tokens, and there is no storage fee.

This change helps long-running agents and repeated document workflows keep costs lower when requests arrive minutes or hours apart. The feature is automatic on the Gemini API and Google AI Studio.

## What Changed on December 4

Implicit caching has been the default for Gemini 2.5 and newer models. On Gemini 4 models (Hydrogen, Neon, Carbon, and Argon) it only caches prefixes that meet the 4,096-token minimum. Previously, when memory pressure forced an eviction, the prefix disappeared.

Now the API can store those evicted prefixes in durable storage. A later request that reuses the same prefix can still receive a cache hit. The stored data stays encrypted, isolated to your project, and is never used for training on Paid Services.

Projects with an approved zero data retention exception remain on in-memory caching only. Everyone else gets the SSD tier automatically.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## How the Two Tiers Work

The cache has two layers:

1. In-memory (RAM) storage for the hottest prefixes. Capacity is limited, so the system evicts less-recent entries.
2. Durable SSD storage that receives those evicted prefixes and keeps them for up to 12 hours.

Hits from either tier receive the same 95% discount. You still pay the full input rate for any tokens that miss. There is no separate storage charge for the durable tier.

On the Interactions API, setting `store=False` still uses implicit caching (including the durable tier on Gemini 4). The setting only opts out of server-side conversation history storage.

## Structure Prompts for Higher Hit Rates

Implicit caching matches from the first token. The first difference between two requests breaks the cache for everything after it. Gemini 4 serializes requests in a fixed order:

- Model configuration and built-in server tools (thinking_level comes first).
- Tool and function declarations.
- Your system_instruction.
- Conversation history and the latest user message.

Keep thinking_level, the tools array, and the system_instruction identical across requests. Place shared reference documents or long static text immediately after the system instruction and before any variable user content. Put timestamps, request IDs, and the current question at the very end.

Changing thinking_level or reordering non-deferred tools invalidates the entire prefix. Resend the same tools and system_instruction on every turn when you use previous_interaction_id.

## Measure Your Savings

Check the usage metadata in each response. Look for total_cached_tokens versus total_input_tokens. On Gemini 4 Neon, cached input is $0.15 per million tokens while standard input is $3.00. A 100,000-token prefix that hits the cache costs $0.015 instead of $0.30.

Send a warm-up request that contains the shared prefix, then follow with the real queries. Group related requests close together when possible. Even with the 12-hour durable window, the system still prioritizes recent activity.

![Server rack with network cables in a data center](https://images.unsplash.com/photo-1695668548342-c0c1ad479aee?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Agents and Document Workflows

- Place the longest static content (policy manuals, codebases, or knowledge bases) as early as possible in the prompt.
- Avoid injecting current time, user IDs, or session tokens into the system instruction.
- For multi-turn agents, keep history append-only and preserve thought signatures and tool-call details exactly.
- If a follow-up turn adds fewer than 2,050 tokens, the API reprocesses the trailing 2,050 tokens of the previous turn at the standard rate. Most tool-using turns exceed this threshold.
- Monitor hit rates in production. Implicit caching remains best-effort; the durable tier raises the odds but does not guarantee a hit.

Developers already building with Gemini 4 Live can combine these caching practices with the Live API session. See our guide to [using Gemini 4 Live in Google AI Studio](/blog/how-to-use-gemini-4-live-google-ai-studio/) for the voice and proactive video setup.

## Watch a Discussion on Caching Trade-offs

This episode examines the practical impact of prompt and KV caching when new Gemini 4 models arrive.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/7F-vWZ54_Q8"
    title="The Hidden Tax of New AI Models: KV Caching, Gemini 4 & Agent Harnesses"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Durable implicit caching gives Gemini 4 developers a longer window to reuse expensive prompt prefixes without extra fees. Structure requests so static content stays at the front, keep configuration stable, and check cached token counts to confirm the savings.

The feature is live now on the Gemini API for all Gemini 4 models. Official details appear in the December 4 release notes and the context caching documentation.

## Sources

- Gemini API release notes, December 4, 2026: Durable implicit caching (SSD) for Gemini 4 models
- Context caching guide, Google AI for Developers
- Zero data retention documentation, Gemini API
- Gemini 4 model pricing pages
