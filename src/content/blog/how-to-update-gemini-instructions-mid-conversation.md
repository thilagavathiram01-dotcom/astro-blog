---
title: "How to Update Gemini Instructions Mid-Conversation"
description: "Update Gemini system instructions and tools mid-conversation with the Interactions API system_input step while keeping the prompt cache intact."
pubDate: 2026-12-05T12:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "developer"]
noindex: false
---

Long-running Gemini agents often need new rules or tools after the first turn. Until December 2026, changing the system instruction or tools list forced a full reprocess of conversation history and broke the prompt cache. Google now supports mid-conversation updates through the Interactions API.

The new `system_input` step lets you append instructions or adjust function tools without invalidating earlier turns. It carries the same authority as the top-level system instruction and takes precedence over user messages. Earlier turns stay eligible for cached-token rates.

![Developer working on code for AI applications](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Why Mid-Conversation Updates Matter

Developers previously used two workarounds. They could bury new instructions inside a user message, but those messages lack the weight of system instructions and users can try to override them. Or they rewrote the system instruction or tools list, which invalidated the cache, raised latency, and increased cost.

The Interactions API (v1beta) solves this for all Gemini 4 models. You keep the original `system_instruction` and tools list identical on every turn. Then you insert one `system_input` step immediately before `user_input` and pass the previous turn’s ID via `previous_interaction_id`. The prefix stays valid in the cache.

Each `system_input` becomes its own step in the conversation history. Rules on different topics remain active together. When a newer instruction conflicts with an earlier one, the model favors the most recent instruction. You can retrieve the full ordered steps later with `client.interactions.get` for easier auditing.

## How to Send a System Instruction Mid-Conversation

Start with the official Python SDK. Set the API version to v1beta and keep the top-level system instruction unchanged.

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

The model sees both the original system instruction and the new freeze rule. It refuses the deploy command and suggests diagnostics instead. Tokens inside the `system_input` step bill at the normal input rate; prior turns reuse the cache.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UoI0JTp6kmc"
    title="Gemini Interactions API Tutorial with Python"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Updating Tools Without Breaking the Cache

Tool declarations sit at the start of the prompt, so changing the top-level `tools` list between turns also breaks the cache. Leave the same tools list on every call. Use `added_tools` and `removed_tools` inside `system_input` to change which functions the model can call.

Only function tools are supported today, not MCP server tools. When a step contains both fields, the API processes removals before additions, so you can replace a tool in place. Add a short text note so the model can explain why an action is unavailable.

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

The model now lacks the refund tool and offers the escalation path instead.

![Close-up of programming code on a laptop screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Rules and Best Practices

The API returns HTTP 400 if you break these rules:

- Place `system_input` directly before a `user_input` step.
- Send at most one `system_input` per turn.
- Do not send `system_input` alone or during a function-calling loop when returning a `function_result`.
- Include text in `content` unless the step only adds or removes tools.
- Send text only inside `content`.

Because earlier instructions stay in context, state what changed when you reverse a previous rule. For example, write “Refunds are available again. Ignore the earlier instruction that paused refunds.”

Your application must still authorize every function call on the backend. Keep untrusted user content out of `system_input`. The feature is in public preview on the v1beta endpoint for all Gemini 4 models. Support for Gemini Enterprise Agent Platform is planned.

## Pricing and Practical Uses

There is no separate fee. Tokens in `system_input` steps use the model’s standard input rate. Earlier conversation turns remain eligible for cached-token rates when rules or tools change.

Common uses include:

- Applying session-dependent constraints such as a budget cap or jurisdiction rule discovered mid-conversation.
- Reinforcing formatting or policy rules deep into a long multi-turn session.
- Enabling write tools after authentication and removing them later.
- Disabling a tool when a downstream service goes offline, then restoring it.
- Starting with a small tool set and adding more as the task evolves without declaring every tool up front.

If you already build multi-turn agents with Gemini, the Interactions API is the recommended path. See our earlier guide on [adding Gemini 4 models with Firebase AI Logic](/blog/add-gemini-4-argon-android-firebase-ai-logic/) for related setup steps.

## Conclusion

Mid-conversation system instructions remove a long-standing friction point for Gemini agents. You can adapt rules and function tools on any turn while the prompt cache stays intact. Start with the v1beta endpoint, keep your top-level system instruction and tools list unchanged, and insert one `system_input` step before each user message that needs an update.

## Sources

- Google Blog: Mid-conversation system instructions in the Gemini API (3 December 2026)
- Google AI Studio Docs: Mid-conversation system instructions
- Interactions API overview
