---
title: "How to Update Gemini Instructions Mid-Conversation"
description: "Step-by-step guide to using system_input in the Gemini Interactions API to update rules and tools without breaking the prompt cache."
pubDate: 2026-12-05T09:30:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "developer"]
noindex: false
---

Long-running Gemini agents often need new rules or different tools halfway through a session. Until December 3, 2026, the only options were weak user messages or a full cache reset.

Google added mid-conversation system instructions and tool updates in public preview. The feature works through the Interactions API on the v1beta endpoint across all Gemini 4 models.

This guide shows how to send a `system_input` step, keep earlier turns cached, and update function tools without rewriting the top-level system instruction.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Why mid-conversation updates matter

Agents that run for dozens of turns hit changing conditions. A user might finish OAuth. A spending limit might appear. A downstream service might go offline.

Previous workarounds had drawbacks. Putting new rules in a user message lacked system-level authority and left room for prompt injection. Rewriting the top-level system instruction or tools list forced the model to reprocess the entire history, raising both cost and latency.

The new `system_input` step carries the same authority as the original system instruction. It takes precedence over user messages. Earlier turns stay eligible for cached-token rates.

## Set up the Interactions API client

Install the current `google-genai` package and point it at the v1beta endpoint.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
system_instruction = "You are an infrastructure troubleshooting assistant."
```

Keep the same `system_instruction` string on every turn. Changing it invalidates the prompt cache prefix.

## Send a system_input step

Pass the previous interaction ID and place one `system_input` step immediately before `user_input`.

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
                    "text": "A production deployment freeze is now active. Recommend read-only diagnostics and do not allow further rollouts.",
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

Each `system_input` becomes its own step in the conversation history. It stays active for the rest of the session. When a newer instruction conflicts with an earlier one, the model favors the most recent.

You can retrieve the full ordered steps with `client.interactions.get(id=turn2.id)` for auditing.

## Update function tools mid-session

Leave the top-level `tools` list unchanged on every call. Use `added_tools` and `removed_tools` inside `system_input` to change which functions the model can call.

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
                    "text": "This account is under billing review. Explain that refunds are paused and offer to escalate.",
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

Removals are applied before additions, so you can replace a tool definition in place. Only function tools are supported today; MCP server tools are not yet available for mid-conversation updates.

Your application must still authorize every function call on the backend. Do not place untrusted user content inside `system_input`.

![Close-up of a laptop screen with Python code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Practical use cases

**Session-dependent constraints.** Apply account entitlements, spending limits, or jurisdiction rules discovered after the first turn.

**Instruction reinforcement.** Restate formatting, tone, or policy rules deep into a long session so they do not fade as context grows.

**Dynamic permissions.** Enable write tools after the user completes authentication, then remove them when the session returns to read-only review.

**Live operational changes.** Disable a tool and add explanatory text when a dependency is down, then restore it once the service recovers.

**Large tool catalogs.** Start with a small tool set and add more as the task requires them, avoiding a massive initial declaration that would break the cache.

## Pricing and availability

There is no separate fee for mid-conversation instructions. Tokens inside `system_input` steps are billed at the standard input rate for the model you call. Earlier turns remain eligible for cached-token pricing.

The feature is in public preview on the Interactions API (v1beta) for all Gemini 4 models in Google AI Studio and the Gemini platform. Support for Gemini Enterprise Agent Platform is planned.

## Rules and limitations

Send at most one `system_input` per turn. It must sit directly before `user_input`. Do not send it alone or inside a function-calling loop when returning a `function_result`.

Violations return HTTP 400. The API surface may change before general availability, so test thoroughly in preview.

## Related reading

If you are already working with file uploads, see our guide to [file slicing controls in the Gemini API](/blog/how-to-use-file-slicing-controls-gemini-api/) for reducing token costs on large documents.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OdrOmc_RX8A"
    title="Build agents with Gemini API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Mid-conversation `system_input` steps let agents adapt rules and tools without restarting the conversation or invalidating the prompt cache. Keep the top-level system instruction and tools list stable, append updates at the turn boundary, and authorize function calls on your backend.

Start with one concrete task today and compare token usage against the old rewrite approach. The difference shows up quickly on long sessions.

## Sources

- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google Blog, December 3, 2026
- [Mid-conversation system instructions](https://ai.google.dev/gemini-api/docs/mid-conversation-instructions) — Google AI for Developers
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions-overview) — Google AI for Developers
