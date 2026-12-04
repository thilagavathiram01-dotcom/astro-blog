---
title: "How to Use Mid-Conversation Instructions in Gemini API"
description: "Update system instructions and function tools mid-conversation in the Gemini API Interactions API while keeping the prompt cache intact for lower costs."
pubDate: 2026-12-04T10:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Long-running Gemini agents often need new rules or different tools after the first turn. Until December 2026, changing the system instruction or the tools list forced the model to reprocess the full history and broke the prompt cache.

Google’s Interactions API now lets you send a `system_input` step at any turn. It carries the same authority as the top-level system instruction, takes precedence over user messages, and leaves earlier turns eligible for cached-token rates.<grok type="render_inline_citation" citation_id="90" />

This guide shows how to use it with Gemini 4 models on the v1beta endpoint.

![Developer coding on a laptop with code on the screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Why mid-conversation updates matter

Agents that run for dozens of turns hit two common problems. Permissions change after authentication. Downstream services go offline and tools must be disabled. New constraints appear, such as a spending limit or a deployment freeze.

Putting the new rule in a user message keeps the cache but gives it lower priority. Users can also try to override it. Rewriting the top-level system instruction or tools list invalidates the cache, so the model re-reads every previous token and costs rise.

The `system_input` step solves both issues. It appends at the current turn boundary, so the prefix stays identical and the cache remains valid.

## Requirements and setup

You need the Google GenAI Python SDK and a Gemini API key. Set the client to the v1beta endpoint.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
```

The feature is in public preview for all Gemini 4 models: Gemini 4 Carbon, Gemini 4 Neon, and Gemini 4 Hydrogen. Support for Gemini Enterprise Agent Platform is planned later.<grok type="render_inline_citation" citation_id="90" />

Keep the top-level `system_instruction` and the original tools list identical on every call. Only the new `system_input` changes.

## Send a system instruction mid-conversation

Pass the previous interaction ID and place one `system_input` step directly before the `user_input` step.

```python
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
        {"type": "text", "text": "Give me the command to deploy a new release."}
      ],
    },
  ],
)
print(turn2.output_text)
```

Each `system_input` becomes its own step in the history and stays active for the rest of the session. Rules on different topics remain in effect together. When a newer instruction conflicts with an earlier one, the model favors the most recent.<grok type="render_inline_citation" citation_id="90" />

You can retrieve the full ordered steps with `client.interactions.get(id=turn2.id)` for auditing.

## Update function tools without breaking the cache

Tool declarations sit at the start of the prompt. Changing the top-level tools list between turns invalidates the cache. Leave the same tools list on every turn and use `added_tools` and `removed_tools` inside `system_input`.

Only function tools are supported this way; MCP tools are not.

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
print(turn2.output_text)
```

The API processes `removed_tools` before `added_tools` when both appear in the same step. Tool updates stay in effect until a later `system_input` changes them. Always authorize function calls on your backend; `system_input` only steers the model.<grok type="render_inline_citation" citation_id="90" />

![Close-up of computer code on a screen](https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80)

## Practical use cases

Session-dependent constraints work well here. Apply a newly discovered workspace setting, account entitlement, or spending limit without restarting the conversation.

Long-horizon sessions benefit from reinforcement. Re-emphasize formatting, tone, or policy rules deep into a multi-turn flow as context grows.

Dynamic permissions are straightforward. Enable write or account-action tools after the user completes authentication, then remove them when the session returns to read-only review.

Live operational changes fit the pattern. Disable a tool and update guidance when a downstream dependency goes offline, then restore it once the service recovers.

Large tool catalogs become manageable. Start with a small set and add more as the task needs them, without declaring every tool up front.

## Pricing and limits

Tokens inside `system_input` steps are billed at the standard input token rates for the model you call. There is no separate fee. Earlier turns stay eligible for cached-token rates when rules or tools change.<grok type="render_inline_citation" citation_id="90" />

You may send one `system_input` step per turn, and it must sit directly before `user_input`. Violations return HTTP 400. Keep untrusted external or end-user content out of `system_input`.

## Tips for production agents

- Leave the top-level `system_instruction` and tools list unchanged on every turn.
- Add a short text note when you remove a tool so the model can explain why an action is unavailable.
- Retrieve the interaction after important turns to audit the ordered steps.
- Authorize every function call on your own backend before execution.
- Test conflict resolution: newer instructions take precedence over earlier ones.

If you are already building multi-turn agents with Gemini 4 Neon, pair this pattern with the model’s thinking levels for better multi-step reliability. See our guide on [using Gemini 4 Neon for coding and analysis](/blog/how-to-use-gemini-4-neon-for-coding-and-analysis/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZgH_wnmedQ"
    title="The Gemini Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Mid-conversation system instructions and tool updates let long-running Gemini agents adapt without paying the full cost of reprocessing history. The Interactions API keeps the cache intact while giving new rules the same authority as the original system instruction.

Start with a simple instruction change on Gemini 4 Neon or Hydrogen, then layer in dynamic tool updates once the pattern is stable. The feature is available now in public preview on the v1beta endpoint.

## Sources

- Google: Introducing mid-conversation instructions in the Gemini API (blog.google, 3 December 2026)
- Google AI Studio: Mid-conversation system instructions documentation
- Gemini API Interactions API overview
