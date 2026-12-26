---
title: "Update Gemini Agent Rules Mid-Chat Without Cache Loss"
description: "Step-by-step guide to Gemini API mid-conversation system instructions and tool updates that keep the prompt cache intact."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Long-running Gemini agents often need new rules or different tools halfway through a session. Until December 2026, changing the system instruction or the tools list forced the model to reprocess the entire conversation history. That raised cost and added latency.

Google added a preview feature in the Interactions API that solves this. You send a `system_input` step that carries the same authority as the top-level system instruction. Earlier turns stay cached. The change is available on all Gemini 4 models through the v1beta endpoint.

This guide shows how to use it in practice.

## Why mid-conversation updates matter

Agents that run for dozens of turns encounter changing conditions. A user might finish authentication, a spending limit might appear, or a downstream service might go offline. You need to adjust permissions or reinforce a policy without starting over.

Two common workarounds existed before. Placing the new instruction inside a user message preserved the cache but gave the instruction lower priority. Users could also try to imitate it. Rewriting the top-level system instruction or tools list invalidated the cache. The model re-read every previous token.

The new `system_input` step avoids both problems. It is placed directly before the next `user_input`. It stays active for the rest of the session. When a later instruction conflicts with an earlier one, the model follows the most recent version. Rules that do not conflict continue to apply together.

![Laptop displaying an AI code editor interface](https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=800&q=80)

## How to send a system_input step

Use the Interactions API with the v1beta version. Keep the same top-level `system_instruction` on every turn so the cached prefix remains valid. Pass the previous interaction ID, then include one `system_input` step immediately before the new `user_input`.

Here is the basic pattern from Google’s documentation:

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
        {"type": "text", "text": "Give me the command to deploy a new release."}
      ],
    },
  ],
)
print(turn2.output_text)
```

The model now refuses the deployment request and suggests diagnostics instead. Each `system_input` is stored in the interaction history. You can retrieve the full trace with `client.interactions.get` and see the steps in order.

## Updating tools mid-session

Tool declarations sit at the start of the prompt. Changing the top-level tools list between turns breaks the cache. Leave that list identical on every request. Use `added_tools` and `removed_tools` inside the `system_input` step to change which functions the model can call.

Only function tools are supported. MCP server tools and built-in tools such as Google Search are not supported for these updates.

Example from the official post: a support agent starts with `get_store_hours` and `issue_refund`. On the next turn you remove the refund tool and add an escalation tool:

```python
turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  tools=tools,  # same list as turn 1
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

When both fields appear, the API processes removals before additions. You can replace a tool definition in place. Add a short text note so the model can explain why an action is unavailable.

Your application must still authorize every function call on the backend. Do not place untrusted user content inside `system_input`.

![Desk setup with laptop and phone for coding](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Practical use cases

- Session-dependent constraints: apply a budget cap or jurisdiction rule discovered mid-conversation.
- Long-horizon reinforcement: restate formatting or policy rules deep into a multi-turn session.
- Dynamic permissions: enable write tools after authentication, then remove them when returning to read-only mode.
- Live operational changes: disable a tool when a dependency goes offline and restore it later.
- Large tool catalogs: start with a small set and add tools only as the task requires them.

These patterns keep the agent adaptable without paying the full history cost on every change.

## Rules and limitations

Send at most one `system_input` per turn, placed directly before `user_input`. Do not send it alone or in the same request as a `function_result` step. Finish any tool-calling loop first. Content must be text only.

The feature is in public preview on the Interactions API (v1beta). It works across Gemini 4 models including Neon, Carbon, Hydrogen, and Helium. There is no separate fee. Tokens inside `system_input` are billed at the standard input rate. Earlier turns remain eligible for cached-token rates.

Support for the Gemini Enterprise Agent Platform is planned but not yet available. The API surface may change before general availability.

If you manage history on the client, set `store=false` and append the `system_input` step yourself before the next user message. Keep the original top-level tools list on every request.

## Tips for reliable agents

State what changed when you reverse a previous instruction. For example: “Refunds are available again. Ignore the earlier instruction that paused refunds.”

Test with short sessions first. Retrieve the interaction after each update and confirm the steps appear in the expected order.

Pair this with strong backend authorization. The model follows the new rules, but your code decides whether a function call is allowed.

Developers already building with Gemini Live or the Agent tab can apply similar orchestration ideas. Our earlier guide on [how to use the new proactive Gemini agent and Live](/blog/how-to-use-new-proactive-gemini-agent-live-2026/) covers the consumer side of the same agentic shift.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZgH_wnmedQ"
    title="The Gemini Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Mid-conversation system instructions let Gemini agents adapt rules and tools without sacrificing the prompt cache. Place one `system_input` step before the next user message, keep the top-level instruction and tools list unchanged, and use `added_tools` / `removed_tools` for dynamic functions.

The feature is in preview now on all Gemini 4 models. Start with a simple constraint update in a test session, then expand to permission changes and large tool catalogs. Check the official docs for the latest status as the API moves toward general availability.

## Sources

- Introducing mid-conversation instructions in the Gemini API — Google Blog, 3 December 2026: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
- Mid-conversation system instructions — Gemini API documentation: https://ai.google.dev/gemini-api/docs/mid-conversation-instructions
- Interactions API overview — Google AI for Developers: https://ai.google.dev/gemini-api/docs/interactions-overview
