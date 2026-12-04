---
title: "How to Update Tools Mid-Conversation in Gemini API"
description: "Step-by-step guide to add or remove function tools mid-conversation in the Gemini API while keeping the prompt cache intact."
pubDate: 2026-12-04T11:30:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "developer", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Long-running Gemini agents often need to change available tools as a session evolves. A customer support agent might start with refund and order-lookup functions, then switch to escalation tools once an account enters review. Until recently, changing the tool list forced a full reprocess of conversation history and broke the prompt cache.

The Interactions API preview now lets you update function tools mid-conversation with a `system_input` step. Earlier turns stay cached, new rules carry system-level authority, and your application still authorizes every call on the backend. This guide shows the exact pattern from Google’s December 3, 2026 announcement.

For the broader mid-conversation system instruction pattern, see our companion post on [how to use mid-conversation system instructions in the Gemini API](/blog/how-to-use-mid-conversation-system-instructions-gemini-api/).

![Developer coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Why Tool Updates Mid-Conversation Matter

Agents that run for dozens or hundreds of turns rarely keep the same permissions the whole time. A user authenticates, a downstream service goes offline, or a billing hold appears. The classic workarounds were imperfect.

Putting a new tool restriction inside a user message keeps the cache but gives the instruction lower priority. Users can try to imitate it. Rewriting the top-level tools list makes the change official but invalidates the prefix cache. The model re-reads every previous token, raising both latency and cost.

The `system_input` step solves both problems. It appends at the current turn boundary so the cached prefix stays identical. You leave the original tools array unchanged on every request and declare additions or removals inside the step. Only function tools are supported today; MCP server tools are not yet included.

## Prerequisites

You need a Gemini API key with access to Gemini 4 models and the Interactions API on the v1beta endpoint. Install the official Google GenAI Python SDK:

```bash
pip install google-genai
```

Set your API key as an environment variable. The client must target v1beta:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
```

Supported models include gemini-4-neon, gemini-4-carbon, and gemini-4-hydrogen. Test the pattern in Google AI Studio before production traffic.

## Step-by-Step: Remove and Add Tools

The official example starts a support agent with two tools: `get_store_hours` and `issue_refund`. On the next turn the account enters billing review, so the agent removes the refund tool and adds an escalation tool.

Keep the same top-level `tools` list on every call. Place the changes inside a single `system_input` step that sits immediately before the `user_input` step.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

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
    tools=tools,  # unchanged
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

The model now sees the new instruction and the updated tool set. It should refuse the refund and offer the escalation ticket instead. When a step contains both `removed_tools` and `added_tools`, the API processes removals first, so you can replace a tool definition in place.

![Laptop and phone on a desk with coding software open](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Handling Function Calls After the Update

The model may still emit a function call for one of the remaining tools. Your application must execute the call on the backend, then return the result as a function response in the next interaction. The cache remains valid because the prefix has not changed.

Always authorize the call yourself. The `system_input` step only steers the model; it does not enforce permissions. Keep untrusted user content out of the system_input text field.

You can retrieve the full interaction history with `client.interactions.get(id=turn2.id)`. Each `system_input` appears as its own step alongside user and model turns, which makes audits straightforward.

## Pricing and Cache Behavior

Tokens inside the `system_input` step are billed at the standard input rate for the model. Earlier turns stay eligible for cached-token rates when you follow the documented pattern of leaving the top-level tools list unchanged. There is no separate fee for the mid-conversation update itself.

The feature is in public preview on the v1beta endpoint for all Gemini 4 models. Enterprise Agent Platform support is announced but not yet available.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZgH_wnmedQ"
    title="The Gemini Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Production Agents

Start with a small core tool set and add more only when the task requires them. This keeps the initial prompt shorter and still lets you expand later without a cache break.

Pair tool changes with a short text note inside the same `system_input`. The note gives the model context so it can explain why a previous action is no longer available.

Only one `system_input` step is allowed per turn, and it must sit immediately before the `user_input` step. Plan your orchestration so all related updates happen together.

Monitor cache hit rates in your billing dashboard after you ship. If hits drop, confirm that the top-level tools array is byte-for-byte identical across turns.

## Conclusion

Mid-conversation tool updates let Gemini agents adapt permissions and capabilities without the cost or latency of reprocessing history. The pattern is simple: keep the original tools list, declare additions and removals inside a `system_input` step, and continue to authorize every function call yourself.

Start with the support-agent example above in Google AI Studio, then wire the same flow into your backend. The cache stays intact, the newest rules take precedence, and long sessions remain practical.

## Sources

- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google Blog, December 3, 2026
- [Mid-conversation system instructions documentation](https://aistudio.google.com/docs/mid-conversation-instructions) — Google AI Studio
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions) — Google AI for Developers
- [Function calling with the Gemini API](https://ai.google.dev/gemini-api/docs/function-calling) — Google AI for Developers
