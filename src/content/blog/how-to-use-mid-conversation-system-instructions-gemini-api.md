---
title: "How to Use Mid-Conversation System Instructions in Gemini API"
description: "Learn how to update system instructions and tools mid-conversation in the Gemini Interactions API with system_input while keeping the prompt cache intact."
pubDate: 2026-12-04T10:00:00
heroImage: "https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "developer", "tutorials", "how-to"]
noindex: false
---

Long-running Gemini agents often need new rules or different tools after the first turn. Until December 3, 2026, changing the top-level system instruction or tools list forced a full reprocess and broke the prompt cache. The Interactions API now supports a `system_input` step that appends instructions or tool updates while earlier turns stay cached.

This feature is in public preview on the v1beta endpoint for all Gemini 4 models (neon, carbon, hydrogen). Tokens in the new step bill at standard input rates. Cached tokens from previous turns still receive the discounted rate. Support for Gemini Enterprise Agent Platform is planned.

## Why mid-conversation updates matter

Agents that run for dozens of turns hit changing constraints. A support bot may learn an account is under billing review. An ops assistant may receive a deployment freeze. Putting the new rule in a user message weakens its authority. Rewriting the system instruction invalidates the entire prefix and raises cost and latency.

`system_input` carries the same weight as the original system instruction. It takes precedence over user messages. The original instruction and every prior `system_input` remain in context. When rules conflict, the model favors the most recent one.

![Developer focused on code at a dual-monitor setup](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Set up the client

Use the Google GenAI SDK with the v1beta API version. Keep the same top-level `system_instruction` and tools list on every call so the prompt prefix stays cacheable.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
system_instruction = "You are an infrastructure troubleshooting assistant."
```

You need a Gemini API key with access to Gemini 4 models. The feature works only with models that support the Interactions API on v1beta.

## Send a system instruction mid-conversation

Start a normal turn. Then chain the next turn with `previous_interaction_id` and place one `system_input` step immediately before `user_input`.

```python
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

The model now refuses the deploy command and suggests diagnostics instead. Each `system_input` appears as its own step when you call `client.interactions.get(id=turn2.id)`. This makes the full trace easy to audit.

Rules that cover different topics stay active together. Only send text in the content array. One `system_input` per turn. It must sit directly before `user_input`. Violations return HTTP 400.

## Update function tools without breaking the cache

Tool declarations live at the start of the prompt. Changing the top-level tools list between turns invalidates the cache. Leave the original tools list unchanged and use `added_tools` and `removed_tools` inside `system_input`.

Only function tools are supported. MCP server tools cannot be added or removed this way.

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

The API processes `removed_tools` before `added_tools`, so you can replace a tool definition in place. Tool updates remain in effect until a later `system_input` changes them. Always authorize function calls on your backend. Do not place untrusted user content inside `system_input`.

![Close-up of a developer typing on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Practical use cases

Session-dependent constraints work well. Apply a spending limit or jurisdiction rule once the model discovers it. Re-emphasize formatting or policy rules deep in a long conversation so they do not fade.

Dynamic permissions are another fit. Enable write tools after the user completes authentication, then remove them when the session returns to read-only mode. If a downstream service goes offline, remove the related tool and add a short note so the model can explain the limitation.

For large tool catalogs, start with a small set and add more only when the task needs them. This keeps the initial prompt shorter and still preserves the cache.

## Pricing and rules to remember

There is no extra fee. Tokens inside `system_input` count as normal input tokens for the model you call. Earlier conversation turns remain eligible for cached-token rates because the prefix does not change.

Key constraints:

- Send at most one `system_input` per turn.
- Place it directly before `user_input`.
- Do not send it alone or while returning a function result.
- Content must be text only.
- Function tools only for add/remove.

If you break any rule the API returns HTTP 400. Keep the top-level `system_instruction` and tools identical across turns.

See our related guide on [using the Interactions API with Gemini 4 Argon for coding](/blog/how-to-use-gemini-4-argon-interactions-api-coding/) for more multi-turn patterns.

## Watch a related overview

This video covers the broader Interactions API, including server-side history and tool use:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZgH_wnmedQ"
    title="The Gemini Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production agents

State what changed when you add a new rule. The model sees the full history of instructions, but an explicit note reduces ambiguity. Retrieve the interaction after important turns and log the steps array for debugging.

Test conflict resolution. Create two opposing rules and confirm the later one wins. Monitor cache hit rates in your billing reports. Because the prefix stays stable, you should see high cache utilization on long sessions.

Handle errors cleanly. A 400 usually means the placement or count of `system_input` is wrong. Check the model ID and API version first. Store the interaction ID so you can resume or inspect later.

## Conclusion

Mid-conversation system instructions let agents adapt rules and tools without sacrificing the prompt cache. Use `system_input` on the v1beta Interactions API with Gemini 4 models, keep the top-level instruction stable, and authorize every function call yourself. The feature is available in public preview as of December 3, 2026.

Start with a simple instruction change, then add tool updates once the pattern is stable. The combination of preserved cache and system-level authority makes long-running agents more practical and cheaper.

## Sources

- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions-overview)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
