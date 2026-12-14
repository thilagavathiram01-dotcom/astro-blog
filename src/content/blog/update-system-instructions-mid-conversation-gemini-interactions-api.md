---
title: "Update System Instructions Mid-Conversation in Gemini API"
description: "Learn how to send system_input steps in the Gemini Interactions API to update rules and tools mid-conversation without breaking the prompt cache."
pubDate: 2026-12-14T12:00:00
heroImage: "https://images.unsplash.com/photo-1763568258239-d3b5c95019af?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai-tools", "developer", "google"]
noindex: false
---

Long-running Gemini agents often need to change rules or available tools halfway through a session. Until December 2026, the only options were to embed new instructions in a user message or rewrite the system instruction, which broke the prompt cache and raised costs.

The Interactions API now supports a `system_input` step that appends authoritative instructions or tool changes while keeping earlier turns cached. This guide shows the exact pattern with Python examples taken from the official announcement.

## Why Mid-Conversation Updates Matter

Agents that run for dozens of turns encounter new constraints: a deployment freeze, a billing review, or a permission change after authentication. Sending those rules as ordinary user messages weakens their priority. Rewriting the top-level system instruction forces the model to reprocess the entire history.

A `system_input` step carries the same weight as the original system instruction, takes precedence over user messages, and leaves the cached prefix intact. You can send one per turn, placed directly before the user input. New rules append; when they conflict with earlier ones, the model follows the most recent instruction.

For the basics of chaining turns, see our guide on [building multi-turn chats with the Interactions API](/blog/start-multi-turn-conversations-gemini-interactions-api/).

![Laptop screen showing lines of code next to a pair of glasses](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Set Up the Client

Use the official Python SDK version that supports the v1beta endpoint. Install or upgrade it:

```bash
pip install -U google-genai
```

Create the client with the v1beta API version and keep the same top-level system instruction on every turn:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
system_instruction = "You are an infrastructure troubleshooting assistant."
```

The feature is in public preview on Gemini 4 models (Hydrogen, Neon, Carbon, and others) through the Interactions API.

## Send a system_input Step

Pass the previous interaction ID and place the system_input object immediately before the user_input in the input list. Leave the top-level system_instruction unchanged.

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

The new instruction stays active for the rest of the session. When you retrieve the interaction, the system_input appears as its own step in the history, which makes debugging straightforward.

## Update Tools Mid-Session

Changing the top-level tools list also breaks the cache. Instead, keep the same tools list on every turn and use `added_tools` and `removed_tools` inside the system_input step. Only function tools are supported this way; MCP servers are not.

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

When both fields appear, the API removes tools first, then adds. Tool changes remain until a later system_input updates them. Always authorize function calls on your backend; system_input controls what the model may request, not what your application executes.

![Close-up of a laptop screen with terminal output and code](https://images.unsplash.com/photo-1762242298589-582f5f6c3fb1?auto=format&fit=crop&w=800&q=80)

## Practical Use Cases

Apply session-dependent constraints such as workspace settings or spending limits discovered partway through a conversation. Reinforce key formatting or policy rules deep into a long session. Switch modes by enabling write tools after authentication and removing them later.

Handle live operational changes: disable a tool when a downstream service goes offline and restore it when the service recovers. Grow a large tool catalog gradually by adding functions as the task needs them, without declaring every tool at the start.

Tokens inside system_input steps are billed at the normal input rate for the model. Earlier turns stay eligible for cached-token rates. There is no extra fee for the feature itself.

## Tips and Limits

Send at most one system_input step per turn, and place it directly before the user_input. The content must be text. Violating these rules returns an HTTP 400.

Keep the top-level system_instruction and tools list identical across turns so the cache prefix stays valid. State what changed in the text note when you remove a tool so the model can explain the restriction clearly.

The feature is available on Gemini 4 models through the v1beta Interactions API endpoint. Test on Hydrogen or Neon first, then move to Carbon for the hardest reasoning tasks.

## Watch the Interactions API Overview

This short video from Google covers the Interactions API surface, including server-side state and agent workflows. The mid-conversation pattern builds on the same create-and-chain approach.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Mid-conversation system instructions let agents adapt rules and tools without restarting the conversation or invalidating the prompt cache. Pass the previous interaction ID, insert a system_input step, and keep the original system instruction and tools list unchanged.

Start with the deployment-freeze example above, then add tool updates when your agent needs dynamic permissions. Official documentation at ai.google.dev and the December 2026 blog post contain the full reference.

## Sources

- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google, December 3, 2026
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions) — Google AI for Developers
- [Mid-conversation instructions documentation](https://aistudio.google.com/docs/mid-conversation-instructions) — Google AI for Developers
