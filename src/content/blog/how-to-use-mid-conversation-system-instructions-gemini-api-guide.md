---
title: "How to Use Mid-Conversation System Instructions in Gemini API"
description: "Step-by-step guide to update system instructions and function tools mid-conversation in the Gemini API without breaking the prompt cache."
pubDate: 2026-12-06T22:30:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "google", "developer"]
noindex: false
---

Long-running Gemini agents hit a wall when rules or available tools change after the first turn. Until December 3, 2026, you either stuffed new rules into a user message (weaker authority) or rewrote the top-level system instruction (broke the prompt cache and forced a full reprocess). The Interactions API now solves this with a `system_input` step.

This feature is in public preview on the v1beta endpoint for all Gemini 4 models (Carbon, Neon, Hydrogen, and Argon). It carries the same authority as your top-level system instruction, takes precedence over user messages, and leaves earlier turns eligible for cached-token rates. There is no separate fee.

## Why the Prompt Cache Matters

Prompt caching reuses the identical prefix of a conversation so you pay cached rates instead of full input rates. Changing the top-level `system_instruction` or the top-level tools list alters that prefix and invalidates the cache. The model must reprocess the entire history.

`system_input` appends at the current turn boundary. Everything before it stays identical, so the cache remains valid. Tokens inside the new `system_input` are billed at the standard input rate for the model you call. Earlier turns keep their cached pricing.

![Developer workspace with code on a laptop](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## How to Send a Mid-Conversation Instruction

Use the Interactions API with the v1beta client. Keep the top-level `system_instruction` unchanged on every turn. Pass the previous interaction ID, then place one `system_input` step immediately before the `user_input` step.

Here is the official pattern from Google’s documentation:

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

Each `system_input` stays active for the rest of the session alongside the original system instruction. Rules on different topics remain in force together. When a newer instruction conflicts with an earlier one, the model favors the most recent.

You can retrieve the full interaction later. The steps appear in order (system_input, user_input, model_output), which makes auditing multi-turn agents straightforward.

## Updating Function Tools Mid-Session

Tool declarations sit at the start of the prompt, so changing the top-level tools list also breaks the cache. Leave the same top-level tools list on every turn. Use `added_tools` and `removed_tools` inside a `system_input` step to change which functions the model can call.

Only function tools are supported for dynamic updates. MCP server tools are not. When both fields are present, removals are processed before additions, so you can replace a tool in place.

Official example that removes a refund tool and adds an escalation tool:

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

Tool updates remain in effect until a later `system_input` changes them. Adding a short text note when you remove a tool gives the model context so it can explain why an action is unavailable.

![Code editor and laptop on a desk](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Rules and Limits

The API returns HTTP 400 if you break these rules:

- Send `system_input` directly before a `user_input` step.
- Send at most one `system_input` per turn.
- Do not send `system_input` on its own or during a function-calling loop (when returning a `function_result`). Wait until the next user turn.
- Content must be text only.
- Include text in content unless the step only adds or removes tools.

`system_input`, `added_tools`, and `removed_tools` steer model behavior. Your application must still authorize every function call on the backend before executing it. Keep untrusted user content out of `system_input`.

## Practical Agent Use Cases

Session-dependent constraints work well here. Apply a budget cap, jurisdiction rule, or workspace setting the moment you learn it.

Long-horizon reinforcement helps too. Re-emphasize formatting, tone, or policy rules deep into a multi-turn session as context grows.

Dynamic permissions are a strong fit. Enable write or account-action tools after the user completes authentication, then remove them when the session returns to read-only review.

Live operational changes become simple. Disable a tool and update guidance when a downstream dependency goes offline, then restore it once service recovers.

Large tool catalogs benefit as well. Start with a small set and add more as the task needs them without declaring every tool up front or breaking the cache.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Production

Test cache behavior in Google AI Studio before production. Confirm that earlier turns still receive cached-token rates after a `system_input`.

State what changed when you reverse a previous rule. Write “Refunds are available again. Ignore the earlier instruction that paused refunds.” because earlier instructions stay in context.

Pair this with the Interactions API’s server-side state. Chain turns with `previous_interaction_id` and let the API manage history.

If you are building Android apps that call Gemini, see our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for the base setup. The same pattern applies once the client SDK supports the updated Interactions API.

## Conclusion

Mid-conversation system instructions remove a long-standing friction point for Gemini agents. You can adapt rules and function tools on any turn while the prompt cache stays intact. Start with the v1beta endpoint, keep your top-level system instruction and tools list unchanged, and insert one `system_input` step before each user message that needs an update.

The feature is available now across all Gemini 4 models. Support for Gemini Enterprise Agent Platform is planned.

## Sources

- [Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google Blog, December 3, 2026
- [Mid-conversation system instructions documentation](https://aistudio.google.com/docs/mid-conversation-instructions) — Google AI Studio
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions) — Google AI for Developers
- [Get started with the Interactions API](https://www.youtube.com/watch?v=iOK1-b_9Dlg) — Google for Developers
