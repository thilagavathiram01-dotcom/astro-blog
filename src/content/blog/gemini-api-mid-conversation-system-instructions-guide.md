---
title: "How to Use Mid-Conversation System Instructions in Gemini API"
description: "Step-by-step guide to mid-conversation system instructions and tool updates in the Gemini API Interactions API while keeping the prompt cache intact."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "developer", "ai-tools", "how-to"]
noindex: false
---

Long-running Gemini agents often need new rules or different tools halfway through a session. Until December 3, 2026, changing the system instruction or the tools list forced the model to reprocess the entire conversation history. That raised costs and added latency.

Google released mid-conversation system instructions in public preview for the Interactions API. You can now send a `system_input` step that carries the same authority as the top-level system instruction. Earlier turns stay cached.

This guide shows exactly how to use the feature with Python examples taken from the official documentation.

## What mid-conversation system instructions do

The feature lets you append a new instruction or update function tools at any turn. You pass the previous interaction ID and place one `system_input` step directly before the `user_input` step. The top-level `system_instruction` stays unchanged so the prompt prefix remains cacheable.

Each `system_input` becomes its own step in the conversation history. It stays active for the rest of the session. When a newer instruction conflicts with an earlier one, the model follows the most recent instruction. Rules on different topics remain in force together.

The Interactions API is the recommended interface for new Gemini projects. Mid-conversation instructions are available across all Gemini 4 models on the v1beta endpoint. Support for Gemini Enterprise Agent Platform is planned.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Why the cache stays intact

Previous workarounds had drawbacks. Putting new rules in a user message preserved the cache but carried less weight and could be imitated by users. Rewriting the system instruction or tools list invalidated the cache and forced the model to reread everything.

`system_input` avoids both problems. Because it appends at the current turn boundary, all preceding tokens remain identical. Those tokens stay eligible for cached-token rates. There is no separate fee for the feature. Tokens inside the `system_input` step are billed at the normal input rate for the model you call.

If you are already building Android apps with Gemini models, see our earlier guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

## Step-by-step: send a system instruction mid-conversation

Install the latest Google GenAI SDK and set your API key. Use the v1beta endpoint.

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

The model now refuses the deployment request and suggests diagnostics instead. You can retrieve the full interaction later with `client.interactions.get(id=turn2.id)`. The response lists every `system_input`, `user_input`, and `model_output` step in order. That makes auditing multi-turn agents straightforward.

Send at most one `system_input` per turn. It must sit directly before `user_input`. Do not send it alone or inside a function-calling loop.

![Close-up of computer code displayed on a screen](https://images.unsplash.com/photo-1753998943413-8cba1b923c0e?auto=format&fit=crop&w=800&q=80)

## Update function tools without breaking the cache

Tool declarations sit at the start of the prompt. Changing the top-level tools list between turns invalidates the cache. Keep the same tools list on every request and use `added_tools` and `removed_tools` inside `system_input`.

Only function tools are supported for these updates right now. MCP server tools are not yet available this way.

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

The API processes `removed_tools` before `added_tools` in the same step, so you can replace a tool definition in place. Tool updates remain in effect until a later `system_input` changes them. Always authorize function calls on your backend before executing them. Keep untrusted user content out of `system_input`.

## Practical use cases

Apply session-dependent constraints such as workspace settings, account entitlements, or spending limits that appear mid-conversation.

Reinforce formatting, tone, or policy rules deep into a long session as context grows.

Enable write or account-action tools after the user authenticates or a plan is approved, then remove them when the session returns to read-only review.

Disable a tool and update guidance when a downstream dependency goes offline, then restore it once the service recovers.

Start with a small set of tools and add more as the task needs them without declaring every tool up front.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZgH_wnmedQ"
    title="The Gemini Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable results

Keep the top-level `system_instruction` and the top-level tools list identical on every turn. That is the documented pattern that keeps earlier turns eligible for the prompt cache.

Add a short text note inside the same `system_input` when you remove a tool. The note gives the model context so it can explain why an action is unavailable.

Test conflict resolution. The model favors the most recent instruction when two rules clash. Verify that behavior matches your product requirements.

Monitor token usage. The feature has no extra fee, but longer conversations still accumulate tokens. Cached-token rates apply to the unchanged prefix.

The feature is in public preview. Behavior and supported models may change. Check the official Gemini API documentation before shipping production agents.

## Conclusion

Mid-conversation system instructions remove a long-standing friction point for Gemini agents. You can adapt rules and function tools on any turn while earlier conversation history stays cached and billed at the lower rate. The Interactions API makes the steps explicit and easy to audit.

Start with a simple instruction change on Gemini 4 Neon or Hydrogen, then layer in tool updates once the pattern is stable. The official docs and the Interactions API overview contain the full request schemas and any later updates.

**Sources**

- Blog.google: Introducing mid-conversation instructions in the Gemini API (December 3, 2026)
- Google AI Studio: Mid-conversation system instructions documentation
- Gemini API Interactions API overview and reference
