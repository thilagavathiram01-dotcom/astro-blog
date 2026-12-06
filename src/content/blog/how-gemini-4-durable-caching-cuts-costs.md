---
title: "How Gemini 4 Durable Caching Cuts Input Costs"
description: "Learn how Gemini 4 durable implicit caching stores prefixes on encrypted SSD for up to 12 hours, raising hit rates at 95% input discount with no storage fee."
pubDate: 2026-12-06T12:00:00
heroImage: "https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Repeated long prompts used to force full reprocessing on every Gemini call. Gemini 4 models now keep evicted prefixes on encrypted durable storage (SSD) for up to 12 hours. The change raises cache hit rates with no extra storage fee and the same 95 percent cached-input discount.

This guide shows what changed on 4 December 2026, how the two-tier cache works, and the exact prompt patterns that keep the prefix stable.

## What durable implicit caching adds

Implicit caching has been on by default for Gemini 2.5 and newer models. When a request matches a cached prefix above the token floor, those tokens bill at the discounted rate. There are no setup calls and no storage fees.

On Gemini 3 and earlier models the cache lived only in memory (RAM). Capacity pressure or routing could evict a prefix within minutes. Gemini 4 models (Neon, Carbon, Hydrogen, Argon) may move an evicted prefix to encrypted SSD for up to 12 hours. Hits from SSD receive the identical 95 percent discount as in-memory hits.

Durable data stays isolated to your project, uses Google default encryption, and is never used to train models on Paid Services. Projects with an approved zero-data-retention exception stay on RAM-only caching.

The minimum prefix size remains 4,096 tokens. Retention is still best-effort. The server can drop an entry earlier based on capacity.

![Rows of modern server racks in a data center](https://images.unsplash.com/photo-1657875984407-55472ee47990?auto=format&fit=crop&w=800&q=80)

## Pricing that makes the hit matter

Cached input on Gemini 4 costs 95 percent less than standard input on every tier.

- Gemini 4 Hydrogen: $1.50 → $0.075 per 1M tokens
- Gemini 4 Neon: $3.00 → $0.15 per 1M tokens
- Gemini 4 Carbon / Argon: $4.00 → $0.20 per 1M tokens

Shared input is billed once per request. There is still no storage fee and no cache-write surcharge. Check `usage.total_cached_tokens` in the response to confirm a hit.

## Structure requests so the prefix stays stable

Gemini 4 serializes every request in a fixed order. The first differing token invalidates everything after it.

1. Model configuration and built-in server tools (`thinking_level` first).
2. Tools and function declarations (before system instruction).
3. System instruction.
4. Conversation history and the latest user message.

Keep thinking level, non-deferred tools, and system instruction identical across calls. Place timestamps, request IDs, and the current question at the very end of the input.

```python
from google import genai
from datetime import datetime, timezone
import uuid

client = genai.Client()

tools = [{
    "type": "function",
    "name": "lookup_order",
    "description": "Fetch status and shipping details for a customer order.",
    "parameters": {
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
    },
}]

system_instruction = (
    "You are a support assistant. Follow the handbook rules and call "
    "lookup_order when a customer asks about a specific order."
)

generation_config = {"thinking_level": "high"}

shared_handbook = "\n".join(
    f"Section {i}: Return window is 30 days for standard orders in region {i % 5 + 1}. "
    "Damaged shipments qualify for immediate replacement after order verification."
    for i in range(1, 351)
)

def ask_support(user_id: str, question: str):
    volatile_turn = (
        f"Request ID: {uuid.uuid4()}\n"
        f"Timestamp: {datetime.now(timezone.utc).isoformat()}\n"
        f"User ID: {user_id}\n"
        f"Question: {question}"
    )
    return client.interactions.create(
        model="gemini-4-neon",
        tools=tools,
        system_instruction=system_instruction,
        generation_config=generation_config,
        input=[
            {"type": "text", "text": shared_handbook},
            {"type": "text", "text": volatile_turn},
        ],
    )

first = ask_support("user_101", "What is the standard return window?")
second = ask_support("user_202", "Do damaged shipments get replaced?")
print("Cached tokens on second call:", second.usage.total_cached_tokens or 0)
```

Send the first request to populate the cache. Follow-up requests that share the identical prefix can hit even after several hours once the prefix has moved to SSD.

## Multi-turn and agent loops

Long conversations benefit most. On Gemini 4 every request recomputes a trailing 2,050-token window at the standard rate. When a new turn adds at least 2,050 tokens (counting model output, thinking, tool results, and the new user message), the full prior turn stays eligible for the cache.

Short follow-ups snap back and reprocess the last 2,050 tokens of the previous turn. Most agent turns exceed that threshold, so the history stays cached.

Pair this with mid-conversation system instructions when rules must change without invalidating the earlier cache. See our guide on [updating Gemini instructions mid-conversation](/blog/how-to-update-gemini-instructions-mid-conversation/).

![Engineer monitoring server equipment in a data facility](https://images.unsplash.com/photo-1752742111841-f490c48aa668?auto=format&fit=crop&w=800&q=80)

## Practical tips for higher hit rates

- Keep the shared prefix above 4,096 tokens and identical byte-for-byte.
- Send requests that share the prefix close together when possible; SSD extends the window but does not guarantee it.
- Avoid changing `thinking_level` or reordering non-deferred tools mid-session.
- Place volatile metadata (timestamps, UUIDs, user IDs) in the final content block.
- Monitor `total_cached_tokens` in production. A sudden drop usually means the prefix diverged.
- For guaranteed TTL control on older models, explicit caching is still available on Gemini 3 and 2.5 via the GenerateContent API.

## Watch the original implicit-caching walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/HsdW0WoUb08"
    title="Slash Your Gemini Bill Up To 75 % — Implicit Caching"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 durable implicit caching moves evicted prefixes to encrypted SSD for up to 12 hours at no storage cost. The 95 percent cached-input discount applies to both RAM and SSD hits. Structure your requests so the static prefix never changes and check usage metadata to confirm savings. The feature is already live on all Gemini 4 models through the Gemini API.

## Sources

- Gemini API changelog, 4 December 2026: Durable implicit caching (SSD) for Gemini 4 models
- Context caching documentation, Google AI Studio: https://aistudio.google.com/docs/caching
- Gemini API pricing page
