---
title: "How to Change Gemini API System Instructions Mid-Conversation"
description: "Step-by-step guide to using system_input in the Gemini Interactions API to update rules and tools mid-session while keeping the prompt cache intact."
pubDate: 2026-12-06T11:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "developer", "ai-tools", "tutorials"]
noindex: false
---

Long-running Gemini agents often need new rules halfway through a session. A deployment freeze starts. A user upgrades their plan. A tool goes offline. Until December 2026, changing the system instruction or the tools list forced the model to reprocess the entire history and invalidated the prompt cache.

Google added a `system_input` step to the Interactions API. It lets you append new instructions or adjust function tools on any turn. Earlier tokens stay eligible for cached rates. The feature is in public preview for all Gemini 4 models on the v1beta endpoint.

This guide shows exactly how to use it with Python examples drawn from Google’s announcement.

## Why mid-conversation updates matter

Prompt caching keeps long agent sessions affordable. When the prefix of the conversation stays identical, Google bills the repeated tokens at the lower cached rate. Changing the top-level system instruction or the tools array breaks that prefix. The model rereads everything.

Developers previously had two imperfect options. They could hide new rules inside a user message (cheap, but the model treats them with less authority and users can try to override them). Or they could rewrite the system instruction (full authority, full cost).

The new step solves both problems. It carries the same weight as the original system instruction, takes precedence over user messages, and leaves prior turns cached.

![Developer reviewing code on a laptop](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How system_input works

You keep the top-level `system_instruction` identical on every call. You pass the previous turn’s ID in `previous_interaction_id`. Inside the `input` array you place one `system_input` step immediately before the `user_input` step.

Each `system_input` becomes its own step in the conversation history. It stays active for the rest of the session. When instructions conflict, the model follows the most recent one. Different topics can coexist.

You may send only one `system_input` per turn. It can contain text, tool changes, or both. Sending it alone or during a function-result loop returns HTTP 400.

### Step-by-step: add a new rule

1. Install the latest `google-genai` SDK and create a client pointed at v1beta:

```python
from google import genai
client = genai.Client(http_options={"api_version": "v1beta"})
```

2. Send the first turn with a fixed system instruction:

```python
system_instruction = "You are an infrastructure troubleshooting assistant."
turn1 = client.interactions.create(
  model="gemini-4-neon",
  system_instruction=system_instruction,
  input="Latency just spiked on our service. What should I check first?",
)
```

3. On the next turn, keep the same system instruction and insert the new rule:

```python
turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  system_instruction=system_instruction,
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
      "content": [{"type": "text", "text": "Give me the command to deploy a new release."}],
    },
  ],
)
print(turn2.output_text)
```

The model now refuses the deployment command and suggests diagnostics instead. When you call `client.interactions.get(id=turn2.id)`, the `system_input` appears as its own step alongside the user message and model output. That makes auditing straightforward.

## Updating tools mid-conversation

Tool declarations live at the start of the prompt. Changing the top-level `tools` list also breaks the cache. Leave the original tools array unchanged on every request. Use `added_tools` and `removed_tools` inside the `system_input` step to adjust which functions the model can call.

Only function tools are supported today. MCP server tools cannot be added or removed this way.

Example: a support agent starts with store hours and refund tools. On the next turn the account enters a billing review, so you remove the refund tool and add an escalation tool:

```python
tools = [
  {"type": "function", "name": "get_store_hours", ...},
  {"type": "function", "name": "issue_refund", ...},
]
# first turn uses tools=tools
# second turn:
turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  tools=tools,  # identical list
  input=[
    {
      "type": "system_input",
      "content": [{"type": "text", "text": "This account is under billing review. Explain that refunds are paused and offer to escalate."}],
      "removed_tools": [{"type": "function", "name": "issue_refund"}],
      "added_tools": [{
        "type": "function",
        "name": "create_escalation_ticket",
        "description": "Escalate a billing review issue to support.",
        "parameters": {"type": "object", "properties": {"order_id": {"type": "string"}}, "required": ["order_id"]},
      }],
    },
    {"type": "user_input", "content": [{"type": "text", "text": "Refund order 12345."}]},
  ],
)
```

When both fields appear, the API processes removals first, so you can replace a tool definition in place. Add a short text note so the model can explain why an action is unavailable.

![Abstract digital interface representing AI agent workflows](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Practical use cases

- Session-dependent constraints such as workspace limits or account entitlements discovered after the first message.
- Reinforcing format, tone, or safety rules deep into a long conversation.
- Enabling write tools only after the user authenticates, then removing them for a read-only review phase.
- Disabling a tool when a downstream service is offline and restoring it later.
- Starting with a small tool set and adding more as the task grows, without declaring everything up front.

## Tips and caveats

Tokens inside `system_input` are billed at the normal input rate for the model. There is no extra fee. Earlier turns remain eligible for cached pricing.

Treat `system_input` as an orchestration control, not a security boundary. Your backend must still authorize every function call. Keep untrusted user content out of the system step.

The feature is preview-only. The API surface may change before general availability. Enterprise Agent Platform support is planned but not yet available.

If you are still on the older `generateContent` endpoint, migrate to the Interactions API first. Google recommends it for all new projects because of server-side state management and clearer step-based traces.

You can also watch the official introduction to the Interactions API for broader context on how multi-turn sessions work:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

For related Gemini model integration patterns on Android, see our guide to [adding Gemini 4 models with Firebase AI Logic](/blog/add-gemini-4-carbon-android-firebase-ai-logic/).

## Conclusion

Mid-conversation system instructions remove a long-standing friction point for agent developers. You can adapt rules and tools as the session evolves without paying the full cost of reprocessing history. The pattern is simple: keep the top-level instruction and tools list stable, chain with `previous_interaction_id`, and insert one `system_input` step before the next user message.

Start with a small test in Google AI Studio or the Python SDK on a Gemini 4 model. Once the preview stabilizes, the same technique will fit production agents that run for dozens of turns.

**Sources**

- Google blog: Introducing mid-conversation instructions in the Gemini API (3 December 2026)
- Google AI Studio docs: Mid-conversation system instructions
- Interactions API overview
