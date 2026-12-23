---
title: "How to Use Gemini Helium with Interactions API for Coding"
description: "Step-by-step guide to Gemini Helium via the Interactions API: five thinking levels, multi-turn coding sessions, and efficient agent workflows at lower token cost."
pubDate: 2026-12-23T18:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer", "how-to"]
noindex: false
---

Gemini Helium delivers strong intelligence with lower token use for high-volume coding and agent work. The Interactions API is the recommended interface for new projects. This guide shows how to call Helium, set thinking levels, run multi-turn coding sessions, and keep costs down.

Helium uses the model ID gemini-helium. It costs $1.50 per million input tokens and $7.50 per million output tokens. At the default high thinking level it matches Hydrogen's top intelligence score while using more than 40 percent fewer output tokens. In internal coding tests, medium thinking lowered estimated costs by 20 to 30 percent.

## Set up the SDK and API key

Install the latest Google GenAI SDK. For Python:

```bash
pip install -U google-genai
```

For JavaScript:

```bash
npm install @google/genai
```

Create an API key in Google AI Studio and set the GEMINI_API_KEY environment variable. Both free and paid tiers support Helium. The unified context window is 1,048,576 tokens for input, thinking, and output combined. Default max output is 65,536 tokens per request; long decodes support higher limits with background mode or SDK continuation.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Make your first coding call

Use interactions.create. A basic Python example looks like this:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Write a Python function that implements a sliding-window rate limiter. Include type hints and a simple test."
)

print(interaction.output_text)
```

The server stores the interaction by default (store=True). This enables server-side state for follow-ups. Helium supports five thinking levels: minimal (API only), low, medium, high (default), and xhigh. Thinking tokens count as output tokens, so higher levels raise cost and latency.

## Control thinking level for coding work

Set thinking_level inside generation_config. Minimal or low works for simple extraction, classification, or routing. Medium balances speed and quality for interactive coding and scoped edits. High is the recommended starting point for most coding and multi-step tool use. Reserve xhigh for hard debugging or complex multi-step problems when latency is not critical.

Example with medium thinking and a higher output limit:

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="Refactor this Flask route to use dependency injection and add unit tests for the validation path.",
    generation_config={
        "thinking_level": "medium",
        "max_output_tokens": 65536
    }
)
print(interaction.output_text)
```

Start with high for complex tasks, then test lower levels on your own suite to cut token use while keeping quality. Passing the old thinking_budget parameter returns a 400 error on Helium.

![Close-up of code on a laptop screen with glasses nearby](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Run multi-turn coding sessions

Continue a conversation by passing previous_interaction_id. The server retrieves history so you do not resend the full context:

```python
follow_up = client.interactions.create(
    model="gemini-helium",
    input="Add retry logic with exponential backoff and log each attempt to stdout.",
    previous_interaction_id=interaction.id
)
print(follow_up.output_text)
```

This pattern keeps earlier decisions in context. You can attach error logs, file snippets, or test results in later turns. For large codebases, summarize the relevant modules first so the prompt stays focused. Set store=False if you prefer fully stateless calls.

Helium pairs well as a fast worker subagent under larger models such as Neon or Carbon. Send high-level planning to the larger model, then hand scoped research, file lookups, and targeted edits to Helium.

## Tips for efficient coding workflows

Give clear goals and success criteria. Ask the model to list edge cases before it writes code. Provide existing files or a short repository summary so changes stay grounded.

Include a way for the model to check its work, such as a test command or expected output. For multi-step refactors, keep the conversation going so earlier decisions stay visible. Validate results yourself: run the tests, review for security issues, and measure performance.

Use minimal or low thinking for high-volume, latency-sensitive turns such as triage or simple transforms. Raise to medium or high only when the task needs deeper reasoning. Monitor usage via the interaction object. Batch and Flex tiers cut the price in half when your workload allows.

See our related guide on [using Gemini Helium for developers](/blog/how-to-use-gemini-helium-for-developers/) for more on availability and thinking levels in AI Studio and Antigravity.

## Watch a quick overview

Here is a short walkthrough of the Interactions API from Google for Developers:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Common issues and pricing notes

A 400 error often means an unsupported parameter. Stick to thinking_level values of minimal, low, medium, high, or xhigh. Explicit context caching is not needed because implicit caching works for larger prompts. Older SDKs or direct REST calls may not default video parts to AUTO processing; set processing explicitly if you mix video into coding workflows.

Output tokens include thinking tokens. Higher thinking levels increase cost even when the final answer is short. Track spend in Google Cloud Billing and set caps. Helium is available in the Gemini API, AI Studio, Antigravity, the Gemini app, and AI Mode for Pro and Ultra subscribers.

## Conclusion

The Interactions API plus Gemini Helium gives you controllable reasoning, server-side state, and lower token use for coding and agent work. Start with medium or high thinking, chain turns with previous_interaction_id, and always verify the generated code. Test different levels against your own benchmarks to find the best speed-versus-quality trade-off for each task.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions/interactions-overview)
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
- [Gemini API changelog (December 18, 2026)](https://ai.google.dev/gemini-api/docs/changelog)
