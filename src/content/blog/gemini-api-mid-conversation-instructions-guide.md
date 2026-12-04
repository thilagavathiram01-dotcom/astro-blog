---
title: "Gemini API Mid-Conversation Instructions Guide"
description: "How to update system instructions and function tools mid-conversation in the Gemini API while keeping the prompt cache intact."
pubDate: 2026-12-04T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google added mid-conversation system instructions and tool updates to the Gemini API on December 3, 2026. The feature is in public preview on the Interactions API (v1beta) for all Gemini 4 models. You can now change rules or available functions partway through a long session without forcing the model to reprocess the full history.

This matters for agents that run for dozens or hundreds of turns. Permissions, budgets, or downstream services change. Previously you either stuffed new rules into a user message (weaker authority) or rewrote the top-level system instruction (broke the cache). The new `system_input` step fixes both problems.

## Why the cache stays intact

Prompt caching reuses identical prefix tokens across turns. Changing the top-level `system_instruction` or the tools list invalidates that prefix. The model then reprocesses everything that came before, which raises both latency and cost.

With the new step you keep the original `system_instruction` and the original tools list identical on every request. You append a `system_input` step at the current turn boundary. Everything before that boundary stays byte-for-byte the same, so the cache continues to hit.

Tokens inside the new `system_input` itself are billed at the normal input rate for the model you call. Earlier turns remain eligible for cached rates.

![Developer workspace with laptop and code on screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## How to send a mid-conversation instruction

Use the Interactions API client with the v1beta endpoint. Pass the previous turn’s ID and place one `system_input` step immediately before `user_input`.

Here is the pattern from Google’s announcement, adapted for clarity:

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
  system_instruction=system_instruction,  # keep identical
  input=[
    {
      "type": "system_input",
      "content": [{
        "type": "text",
        "text": "A production deployment freeze is now active. Recommend read-only diagnostics and do not allow further rollouts."
      }],
    },
    {
      "type": "user_input",
      "content": [{
        "type": "text",
        "text": "Give me the command to deploy a new release."
      }],
    },
  ],
)
print(turn2.output_text)
```

The new instruction carries the same authority as the original system instruction and takes precedence over user messages. It stays active for the rest of the session. When later instructions conflict, the model follows the most recent one. Non-conflicting rules remain in force together.

You may send at most one `system_input` per turn. It must sit directly before `user_input` and cannot appear alone or while you are returning a function result. Violations return HTTP 400.

## Updating function tools mid-session

Tool declarations live at the start of the prompt, so changing the top-level tools array breaks the cache. Leave that array unchanged and use `added_tools` and `removed_tools` inside `system_input`.

Only function tools are supported today. MCP server tools cannot be added or removed this way.

Example (support agent that loses refund capability and gains an escalation tool):

```python
tools = [
  {"type": "function", "name": "get_store_hours", ...},
  {"type": "function", "name": "issue_refund", ...},
]

turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  tools=tools,  # identical list every turn
  input=[
    {
      "type": "system_input",
      "content": [{
        "type": "text",
        "text": "This account is under billing review. Explain that refunds are paused and offer to escalate."
      }],
      "removed_tools": [{"type": "function", "name": "issue_refund"}],
      "added_tools": [{
        "type": "function",
        "name": "create_escalation_ticket",
        "description": "Escalate a billing review issue to support.",
        "parameters": {...},
      }],
    },
    {"type": "user_input", "content": [{"type": "text", "text": "Refund order 12345."}]},
  ],
)
```

When both fields appear, the API processes removals first, then additions. Tool changes persist until a later `system_input` modifies them. Adding a short text note helps the model explain why a previously available action is now blocked.

Your application must still authorize every function call on the backend. Never put untrusted user content into `system_input`.

![Hands typing code on a laptop](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Practical use cases

- **Session-dependent constraints**: Apply a spending limit, jurisdiction rule, or workspace setting discovered after the conversation starts.
- **Mode switches**: Enable write tools after the user authenticates, then remove them when the session returns to read-only review.
- **Operational changes**: Disable a tool when a downstream service is offline, then restore it once the service recovers.
- **Large catalogs**: Start with a small tool set and add more only when the task needs them, without declaring everything up front.
- **Instruction reinforcement**: Re-state formatting or policy rules deep in a long multi-turn session as context grows.

## Pricing and availability

There is no extra fee for the feature. `system_input` tokens cost the standard input rate of the model you call (Gemini 4 Carbon, Neon, or Hydrogen). Cached rates continue to apply to earlier turns.

The preview is available now through the Gemini API Interactions API on the v1beta endpoint. Support on the Gemini Enterprise Agent Platform is planned.

## Tips for production use

Keep the top-level `system_instruction` and tools list completely unchanged across turns. Any difference breaks the cache.

Audit traces are straightforward. Call `client.interactions.get(id=...)` and you will see each `system_input`, `user_input`, and `model_output` step in order.

Test conflict resolution. When a later instruction overrides an earlier one, confirm the model behaves as expected before you ship.

For related Gemini API work, see our guide to [adding Gemini 4 models with Firebase AI Logic](/blog/add-gemini-4-neon-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google blog: Introducing mid-conversation instructions in the Gemini API (Dec 3, 2026)
- Google AI Studio docs: Mid-conversation system instructions
- Interactions API overview (ai.google.dev)

Update your agents today. Start with a simple rule injection, then move to dynamic tool sets once the pattern is stable.
