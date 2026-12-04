---
title: "How to Update System Instructions Mid-Conversation in Gemini API"
description: "Step-by-step guide to send system_input steps in the Gemini Interactions API so agents adapt rules and tools without breaking the prompt cache."
pubDate: 2026-12-04T19:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer", "how-to"]
noindex: false
---

Long-running Gemini agents often need new rules halfway through a session. A support bot might discover an account freeze. An infrastructure agent might hit a deployment hold. Until now, changing the system instruction or tools forced the model to re-read the entire history and invalidated the prompt cache.

Google added mid-conversation system instructions in preview on 3 December 2026. The Interactions API now accepts a `system_input` step that carries the same authority as the top-level system instruction while earlier turns stay cached. This guide shows the exact pattern from the official announcement.

## Why the cache used to break

Developers previously had two imperfect options. You could bury new instructions inside a user message so the cache survived, but those messages carried less weight and users could try to override them. Or you could rewrite the top-level system instruction or tools list. That change made every prior token invalid, so the model reprocessed the whole conversation and you paid full input rates again.

The new `system_input` step sits at the current turn boundary. Everything before it remains identical, so the prompt cache stays valid. The model treats the new instruction with system-level priority.

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How to send a mid-conversation instruction

Use the Interactions API client with the v1beta endpoint. Keep the original `system_instruction` string unchanged on every call so the prefix stays cacheable. Pass the previous interaction ID, then place one `system_input` step directly before the `user_input` step.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
system_instruction = "You are an infrastructure troubleshooting assistant."

turn1 = client.interactions.create(
  model="gemini-4-neon",
  system_instruction=system_instruction,
  input="Latency just spiked on our service. What should I check first?",
)

turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  system_instruction=system_instruction,
  input=[
    {
      "type": "system_input",
      "content": [
        {
          "type": "text",
          "text": (
            "A production deployment freeze is now active. "
            "Recommend read-only diagnostics and do not allow further rollouts."
          ),
        }
      ],
    },
    {
      "type": "user_input",
      "content": [
        {
          "type": "text",
          "text": "Give me the command to deploy a new release.",
        }
      ],
    },
  ],
)
print(turn2.output_text)
```

Each `system_input` becomes its own step in the conversation history. It stays active for the rest of the session alongside the original system instruction. When a later instruction conflicts with an earlier one, the model favors the most recent.

You can retrieve the full trace with `client.interactions.get(id=turn2.id)`. The response lists `system_input`, `user_input`, and `model_output` steps in order, which makes debugging straightforward.

## How mid-conversation tool updates work

Tool declarations normally sit at the start of the prompt, so changing the top-level tools list also breaks the cache. Leave the same tools list on every turn. Inside the `system_input` step, use `added_tools` and `removed_tools` to change which functions the model can call.

Only function tools are supported this way today; MCP server tools are not. The API processes removals before additions, so you can replace a tool definition in place.

```python
tools = [
  {
    "type": "function",
    "name": "get_store_hours",
    "description": "Look up opening hours for a store.",
    "parameters": {
      "type": "object",
      "properties": {"store_id": {"type": "string"}},
      "required": ["store_id"],
    },
  },
  {
    "type": "function",
    "name": "issue_refund",
    "description": "Refund an order.",
    "parameters": {
      "type": "object",
      "properties": {"order_id": {"type": "string"}},
      "required": ["order_id"],
    },
  },
]

turn1 = client.interactions.create(
  model="gemini-4-neon",
  input="Hi, I have a question about my order.",
  tools=tools,
)

turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  tools=tools,
  input=[
    {
      "type": "system_input",
      "content": [
        {
          "type": "text",
          "text": (
            "This account is under billing review. Explain "
            "that refunds are paused and offer to escalate."
          ),
        }
      ],
      "removed_tools": [{"type": "function", "name": "issue_refund"}],
      "added_tools": [
        {
          "type": "function",
          "name": "create_escalation_ticket",
          "description": "Escalate a billing review issue to support.",
          "parameters": {
            "type": "object",
            "properties": {"order_id": {"type": "string"}},
            "required": ["order_id"],
          },
        }
      ],
    },
    {
      "type": "user_input",
      "content": [{"type": "text", "text": "Refund order 12345."}],
    },
  ],
)
```

Tool changes stay in effect until a later `system_input` modifies them. Adding a short text note when you remove a tool gives the model context so it can explain why an action is unavailable.

![Code on a monitor during a programming session](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Practical use cases

Session-dependent constraints work well here. Apply workspace settings, account entitlements, or spending limits that you only learn partway through the conversation.

Long-horizon sessions benefit from reinforcement. Re-state key formatting, tone, or policy rules once the context window has grown large.

Dynamic permissions are another fit. Enable write or account-action tools after the user authenticates, then remove them when the session returns to read-only review.

Live operational changes are straightforward. Disable a tool and update guidance when a downstream service goes offline, then restore it once the service recovers.

Large tool catalogs become manageable. Start with a small set and add more as the task needs them without declaring every schema up front.

## Pricing and supported models

There is no separate fee for mid-conversation instructions. Tokens inside `system_input` steps are billed at the standard input token rates of the model you call. Earlier turns remain eligible for cached-token rates.

The feature is available in public preview across all Gemini 4 models on the Interactions API (v1beta endpoint). Support for Gemini Enterprise Agent Platform is planned.

Your application must still authorize every function call on the backend before execution. Keep untrusted external or end-user content out of `system_input`.

## Watch a practical Interactions API walkthrough

This short tutorial shows basic text generation with the Interactions API in Python, the same client pattern used for the system_input examples above.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UoI0JTp6kmc"
    title="Gemini Interactions API Tutorial with Python | Simple Text Generation"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable use

- Keep the top-level system_instruction string identical on every turn.
- Place only one system_input step per turn, immediately before user_input.
- Include a short text note whenever you remove a tool so the model can explain the restriction.
- Authorize every function call yourself; system_input only steers the model.
- Measure cache hit rates on your own traffic before and after the change.

If you also process large documents, pair this pattern with file slicing so you control both instruction updates and token spend. See our earlier guide on [how to use file slicing controls in the Gemini API](/blog/how-to-use-file-slicing-controls-gemini-api/).

## Conclusion

Mid-conversation system instructions let agents adapt rules and tools without paying to reprocess history. Send a system_input step, keep the original system instruction stable, and earlier turns stay cached. The same mechanism updates function tools on the fly.

Start with a single constrained session. Verify the cache behavior on your account, then expand to dynamic permissions and live operational changes.

## Sources

- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google Blog, 3 December 2026
- [Mid-conversation instructions (Gemini API docs)](https://aistudio.google.com/docs/mid-conversation-instructions) — Google AI for Developers
- [Interactions API overview](https://aistudio.google.com/docs/interactions-overview) — Google AI for Developers
