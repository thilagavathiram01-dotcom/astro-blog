---
title: "How to Use Flex Inference in the Gemini API for Cost Savings"
description: "Step-by-step guide to Gemini API Flex inference. Cut token costs by 50% on latency-tolerant workloads with service_tier, retries, and timeouts."
pubDate: 2026-12-04T18:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "developer"]
noindex: false
---

Background agents and offline evaluations often wait minutes without issue. Standard Gemini API pricing still charges full rates for those jobs. Flex inference drops the price by half while keeping the same synchronous interface.

This guide shows how to enable the Flex tier, set client timeouts, and add retries. All details come from the official Gemini API documentation for the Interactions API.

## What Flex inference is

Flex is a preview inference tier. It offers a 50 percent discount versus standard rates in exchange for variable latency and best-effort availability. Target latency sits between one and fifteen minutes. The system uses sheddable capacity, so a sudden spike in standard traffic can delay or preempt your request.

You request it with a single field: `service_tier="flex"`. The default remains standard when you omit the field. The same Interactions API client and model IDs work. No separate endpoint exists.

Flex fits sequential workflows better than the Batch API. The next call can wait for the previous result without managing async job files. It counts against your normal rate limits rather than the higher Batch quotas.

![Laptop showing code in a dark editor](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Compare tiers before you choose

| Tier | Price relative to standard | Typical latency | Reliability | Interface |
|------|----------------------------|-----------------|-------------|-----------|
| Flex | 50% discount | 1–15 minutes | Best-effort, sheddable | Synchronous |
| Priority | 75–100% premium | Seconds | High, non-sheddable | Synchronous |
| Standard | Full price | Seconds to minutes | High / medium-high | Synchronous |
| Batch | 50% discount | Up to 24 hours | High for throughput | Asynchronous |

Use Flex for offline evaluations, background agent steps, content moderation queues, or research runs where a few minutes of delay is acceptable. Switch to Priority when users wait in real time. Keep standard for interactive apps that need consistent seconds-level responses.

Supported models include Gemini 4 Hydrogen, Neon, Argon, Carbon, and several Gemini 3 Flash variants. Check the current model page for the latest list.

## Make your first Flex request

Install the Google GenAI SDK if you have not already: `pip install google-genai`. Set your API key as the `GEMINI_API_KEY` environment variable.

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Summarize the key trends in this quarterly sales dataset and list three actions.",
    service_tier="flex"
)
print(interaction.output_text)
```

The call looks identical to a standard request except for the `service_tier` argument. The server routes it to Flex capacity. If capacity is full you receive a 503 or 429 instead of an automatic upgrade. This prevents surprise standard-tier charges.

You can pass the same parameter in JavaScript, Java, Go, or raw REST. In REST add `"service_tier": "flex"` to the JSON body.

## Raise timeouts and add retries

Flex requests may sit in a queue. The default client timeout often closes the connection too early. Set the HTTP timeout to at least ten minutes (600 000 milliseconds).

```python
from google import genai
import time

client = genai.Client(http_options={"timeout": 900000})

def call_flex_with_retry(prompt, max_retries=3, base_delay=5):
    for attempt in range(max_retries):
        try:
            return client.interactions.create(
                model="gemini-4-hydrogen",
                input=prompt,
                service_tier="flex"
            )
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            delay = base_delay * (2 ** attempt)
            print(f"Flex busy, retrying in {delay}s...")
            time.sleep(delay)

result = call_flex_with_retry("Classify these 50 support tickets by urgency and extract product names.")
print(result.output_text)
```

Exponential backoff handles transient 503s. After the last retry you can fall back to a standard request if the job cannot wait. Log the `x-gemini-service-tier` response header when available so you know which tier actually served the request.

![Clean desk with laptop running code editor and external monitor](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Practical tips for production use

Start with a small batch of non-critical jobs. Measure actual end-to-end latency on your own traffic before you move larger volumes. Flex latency varies with system load; some runs finish in under a minute, others approach the fifteen-minute target.

Keep prompts focused. The 50 percent discount applies to input and output tokens the same way standard pricing does, so shorter inputs still save more. Combine Flex with other cost controls such as file slicing when you process large documents. See our guide on [file slicing controls in the Gemini API](/blog/how-to-use-file-slicing-controls-gemini-api/) for complementary patterns.

Monitor error rates. A sudden rise in 503s means Flex capacity is constrained. You can pause the queue or switch the service tier for that workload. Because the API never auto-upgrades, your bill stays predictable as long as your client code only retries Flex requests on Flex.

For multi-turn agent flows, pass `previous_interaction_id` as usual. The Flex flag applies only to the current call. Earlier turns remain cached according to normal rules.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qfWpPEgea2A"
    title="Gemini API with Python - Getting Started Tutorial"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## When to stay on standard or Priority

Choose Priority for customer-facing chat or live decision engines. It costs more but stays non-sheddable and aims for second-level responses. Standard remains the right default for most interactive features. Flex is the economical middle ground when you control the schedule and can tolerate minutes of delay.

Document the tier choice in your configuration so future maintainers know why a particular job uses Flex. Test the fallback path before you rely on it in production.

## Conclusion

Flex inference gives you half-price Gemini API calls for any workload that can wait a few minutes. Add the `service_tier` field, raise the client timeout, and implement simple retries. The same models and Interactions API surface stay in place.

Start with one offline evaluation or background agent step. Confirm latency and error behavior on your traffic, then expand. Official documentation at Google AI Studio contains the latest supported models and exact rate-limit details.

Sources:
- [Flex inference](https://aistudio.google.com/docs/flex-inference) — Google AI Studio documentation
- [Priority inference](https://aistudio.google.com/docs/priority-inference) — Google AI Studio documentation
- [Interactions API overview](https://aistudio.google.com/docs/interactions-overview) — Google AI Studio documentation
