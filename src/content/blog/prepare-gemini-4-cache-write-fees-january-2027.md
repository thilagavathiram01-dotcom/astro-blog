---
title: "Prepare for Gemini 4 Cache Write Fees on January 12"
description: "Gemini 4 models charge 1.25x for cache writes from January 12, 2027. Learn how to opt out or keep the 95% read discount."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google will start billing cache writes on every Gemini 4 model at 1.25 times the base input rate on January 12, 2027. Cached reads stay at a 95 percent discount. The change applies automatically unless you opt out.

This update makes prompt caching more predictable for repeated workloads such as agent loops. Single-use prompts will cost more unless you turn writes off.

![Developer reviewing code on multiple monitors](https://images.unsplash.com/photo-1759884247447-beea12f8a207?auto=format&fit=crop&w=800&q=80)

## What changes on January 12

Cache writes currently cost the normal input rate. Starting January 12 they cost 1.25x that rate. Once written, the content stays eligible for the 0.05x read discount for a default minimum of five minutes.

Caching remains on by default. No code changes are required to keep using it. Gemini 3 and earlier models are unaffected. The Batch API continues to use free implicit caching for now.

You can add the opt-out today. It takes effect on the start date.

## When the write fee pays off

A single write at 1.25x plus one read at 0.05x totals 1.30x. Sending the same tokens twice without caching costs 2.00x. Two reads after a write total 1.35x versus 3.00x without caching.

Workloads that reuse the same long prefix more than once inside the five-minute window save money. Unique prompts that never repeat pay the surcharge unless you disable writes.

Agent loops, document chat, and tool-calling sessions with stable system instructions benefit most. One-off classification or summarization calls do not.

## How to opt out of cache writes

Add a cache control object that sets the mode to off. The request then bills at the normal 1.0x input rate.

In the Google Gen AI Python SDK the field sits on the generate content or interactions call. Check the latest SDK docs for the exact parameter name, as it may appear under generation config or as a top-level field.

On the Interactions API the setting applies only to that turn. It does not carry forward when you continue with a previous interaction ID.

You can test the opt-out before January 12. The API accepts the field today and applies the billing change on the effective date.

## Code example for opt-out

Here is a minimal Python sketch using the google-genai client. Adjust the exact parameter path to match your SDK version:

```python
from google import genai

client = genai.Client(api_key="YOUR_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Summarize this unique document once.",
    config={
        "cache_control": {"mode": "off"}
    }
)
print(response.text)
```

For multi-turn agent work that reuses a long system prompt, leave caching enabled. The five-minute guarantee helps loops that fire several calls in quick succession.

## Tips for agent and long-context workloads

Keep the stable prefix first. System instructions, tool schemas, and fixed documents should appear before any changing user content. This raises the chance of a cache hit.

Monitor cache hit rates in your billing dashboard after January 12. If hit rates stay low, switch those routes to opt-out mode.

Batch jobs remain a cheaper path for non-interactive work. They keep free implicit caching for the moment, though Google notes that support for the new model will arrive later.

If you already track Gemini 3.8 Flash pricing after the January 1 doubling, review both changes together. See our earlier guide on adapting to the Flash price increase and Helium for related cost comparisons.

![Calculator and documents representing cost tracking](https://images.unsplash.com/photo-1768839722382-d483ad9b079a?auto=format&fit=crop&w=800&q=80)

## Watch a practical caching demo

This video walks through making a cache that hits on every call and explains why prefix order matters:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Cwb9SbTJCOk"
    title="Prompt Caching: Make a Cache That Hits Every Call"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Gemini API release notes, December 11, 2026 entry on upcoming caching changes.
- Context caching documentation on ai.google.dev.
- Gemini pricing page for base rates and cached read discounts.

Prepare your requests before January 12. Repeated workloads gain a reliable discount window. Unique calls avoid the surcharge with a one-line opt-out. Test both paths now so the switch does not surprise your bill.
