---
title: "How to Use Mid-Conversation System Instructions in Gemini API"
description: "Update system instructions and tools mid-conversation in the Gemini Interactions API with system_input while preserving the prompt cache."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Long-running Gemini agents hit a wall when rules or tools change mid-session. Rewriting the top-level system instruction or tools list forces the model to reprocess the full history, adding cost and latency. Putting the new rule in a user message preserves the cache but carries less authority and invites prompt injection.

Google added a `system_input` step to the Interactions API on December 3, 2026. It lets you append system-level instructions or update function tools at any turn while earlier turns stay eligible for the prompt cache. The feature is in public preview on the `v1beta` endpoint for Gemini 4 models (Carbon, Neon, Hydrogen, and Argon).

![Developer working at a multi-monitor coding setup](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## How system_input works

Pass the previous interaction ID in `previous_interaction_id`. Place one `system_input` step directly before the `user_input` step in the input array. Keep the top-level `system_instruction` (and the original tools list) identical across turns so the cached prefix remains valid.

Each `system_input` becomes its own step in the conversation history. It stays active for the rest of the session alongside the original system instruction. When a newer instruction conflicts with an earlier one, the model favors the most recent.

Rules:
- Exactly one `system_input` per turn, placed immediately before `user_input`.
- Do not send it alone or while returning a `function_result`.
- Text content only in the content field (tool updates use separate fields).
- Violations return HTTP 400.

Tokens in `system_input` steps are billed at the model’s standard input rate. Earlier turns remain eligible for cached-token rates. There is no separate fee for the feature.

## Python example: add a rule mid-conversation

Here is the pattern from Google’s announcement, adapted for clarity.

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
                "text": (
                    "A production deployment freeze is now active. "
                    "Recommend read-only diagnostics and do not allow further rollouts."
                ),
            }],
        },
        {
            "type": "user_input",
            "content": [{
                "type": "text",
                "text": "Give me the command to deploy a new release.",
            }],
        },
    ],
)
print(turn2.output_text)
```

You can retrieve the full trace with `client.interactions.get(id=turn2.id)`. The response lists `system_input`, `user_input`, and `model_output` steps in order, which simplifies auditing.

![Laptop displaying source code on a desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)

## Update tools without breaking the cache

Tool declarations sit at the start of the prompt, so changing the top-level `tools` list invalidates the cache. Leave the original tools list unchanged on every turn. Use `added_tools` and `removed_tools` inside `system_input` to adjust which functions the model can call.

Only function tools are supported for now (not MCP server tools). Removals are applied before additions, so you can replace a tool definition in place.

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
    tools=tools,  # keep identical
    input=[
        {
            "type": "system_input",
            "content": [{
                "type": "text",
                "text": "This account is under billing review. Explain that refunds are paused and offer to escalate.",
            }],
            "removed_tools": [{"type": "function", "name": "issue_refund"}],
            "added_tools": [{
                "type": "function",
                "name": "create_escalation_ticket",
                "description": "Escalate a billing review issue to support.",
                "parameters": {
                    "type": "object",
                    "properties": {"order_id": {"type": "string"}},
                    "required": ["order_id"],
                },
            }],
        },
        {
            "type": "user_input",
            "content": [{"type": "text", "text": "Refund order 12345."}],
        },
    ],
)
print(turn2.output_text)
```

Tool updates stay in effect until a later `system_input` changes them. Your application must still authorize every function call on the backend. Keep untrusted user content out of `system_input`.

## Practical use cases

Session-dependent constraints work well: apply a budget cap, jurisdiction rule, or workspace setting discovered partway through. Long-horizon sessions benefit from reinforcing formatting or policy rules deep in the conversation as context grows.

Dynamic permissions are straightforward. Enable write tools after authentication, then remove them when the session returns to read-only mode. Live operational changes are possible too: disable a tool when a downstream service goes offline and restore it once recovery completes.

Large tool catalogs can start small. Add functions only when the task needs them instead of declaring every tool up front.

## JavaScript and REST notes

The same pattern works in the JavaScript SDK (`@google/genai` 2.3.0+). Set `httpOptions: { apiVersion: "v1beta" }` and structure the input array identically. For REST, POST to `https://generativelanguage.googleapis.com/v1beta/interactions` with the same payload shape, including `previous_interaction_id` and the ordered input steps.

If you manage history client-side (`store: false`), append every prior model step unchanged (including thought signatures) and insert the `system_input` immediately before the next user message.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iOK1-b_9Dlg"
    title="Get started with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production agents

Always resend the exact same top-level `system_instruction` string and original tools list. Any byte difference can invalidate the cache. Combine multiple changes into a single `system_input` step when possible.

Finish any in-flight function-calling loop before sending a new `system_input`. The API rejects the request otherwise. Inspect traces with `interactions.get` during development so you can see the ordered steps clearly.

Pair this with solid base system instructions. For broader Gemini 4 patterns, see our earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Conclusion

`system_input` removes the trade-off between cache efficiency and instruction authority for long-running Gemini agents. Update rules or function tools at any turn, keep earlier history cached, and maintain full system-level precedence. The feature is available now in public preview on Gemini 4 models via the Interactions API `v1beta` endpoint. Start with the official examples, keep the top-level prefix identical, and authorize tool calls in your own backend.

## Sources

- Google Blog: Mid-conversation system instructions in the Gemini API (Dec 3, 2026)
- Google AI Studio docs: Mid-conversation instructions
- Interactions API overview (ai.google.dev)
