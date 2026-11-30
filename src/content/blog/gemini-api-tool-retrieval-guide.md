---
title: "How to Use Gemini API Tool Retrieval to Cut Token Costs"
description: "Step-by-step guide to Gemini API Tool Retrieval. Defer tool schemas, reduce input tokens, and scale agents with Gemini 4 models."
pubDate: 2026-11-30T12:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "developer"]
noindex: false
---

Agents that call dozens of tools pay a steep price. Every full parameter schema rides along on every request. Input tokens climb. Latency rises. Tool selection accuracy falls as the list grows.

Google released Tool Retrieval in preview on 19 November 2026 for the Gemini Interactions API. It lets the model see every tool name and description while loading the full schema only when it needs that tool. All of this happens inside a single API call.<grok type="render_inline_citation" citation_id="20" />

This guide shows how to enable it, when to use server-side versus client-side mode, and how it works with Gemini 4 models.

## Why Tool Retrieval Exists

A typical enterprise agent may expose 50–200 functions: refunds, inventory checks, calendar updates, CRM lookups, and more. Sending every schema on every turn wastes tokens on tools the current task never touches.

Tool Retrieval keeps the active set small. The model still knows what exists. It requests a schema by name only when required. Google runs the search on the server by default, so you build no index.<grok type="render_inline_citation" citation_id="40" />

It works with Gemini 3.6 and later, including all Gemini 4 models (Hydrogen, Neon, Argon, Carbon), exclusively on the Interactions API. The older generateContent endpoint does not support it.<grok type="render_inline_citation" citation_id="51" />

## Enable Server-Side Tool Retrieval

Server-side mode is the default and the simplest. Add one tool of type `tool_search` and set `defer_loading: true` on the functions you want to hold back. Keep your most frequent tools loaded normally.

Here is the minimal Python pattern from Google’s documentation:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

tools = [
    {"type": "tool_search"},
    {
        "type": "function",
        "name": "issue_refund",
        "description": "Refund an order to the original payment method.",
        "defer_loading": True,
        "parameters": {
            "type": "object",
            "properties": {
                "order_id": {"type": "string"},
                "amount": {"type": "number"},
            },
            "required": ["order_id", "amount"],
        },
    },
    # ... additional deferred tools
]

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Order A-1042 arrived damaged. Please refund 40 dollars.",
    tools=tools,
)
```

Inside that single request the model issues a `tool_search_call`, receives the schema in `tool_search_result`, then emits the `function_call`. All three steps appear in `interaction.steps` for debugging.<grok type="render_inline_citation" citation_id="40" />

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

You can also set `defer_loading: true` on an entire remote MCP server. Every tool that server exposes then loads on demand. This avoids listing hundreds of tools one by one.

## Pricing and Token Behaviour

There is no separate charge for Tool Retrieval. You pay the standard input and output rates of the model you call. Enabling `tool_search` adds a small fixed block of input tokens. Each schema the model actually loads is billed as input for the remainder of the conversation—the same as if you had declared it up front.

You save tokens when the schemas you never load outweigh the ones you do. Google recommends measuring this against your own traffic. Deferred schemas also play well with prefix caching: they appear later in the conversation, so the cached prefix stays stable across turns.<grok type="render_inline_citation" citation_id="40" />

## Client-Side Retrieval for Custom Registries

If you maintain your own tool registry, embedding index, or per-user permission filter, declare the search tool with `"execution": "client"`. Your application then performs the lookup and returns the matching function declarations.

```python
tools = [{
    "type": "tool_search",
    "execution": "client",
    "name": "search_tools",
    "description": "Search the internal tool registry for functions.",
    "parameters": {
        "type": "object",
        "properties": {"query": {"type": "string"}},
        "required": ["query"],
    },
}]
```

When the model calls `search_tools`, you run your lookup and send the results back as a `function_result`. Tools do not need to be declared up front, so you can introduce new ones mid-conversation—for example when a user connects a new integration. This mode adds one extra round trip per search.<grok type="render_inline_citation" citation_id="51" />

## Practical Tips for Production Agents

Keep the three to five tools used in nearly every conversation loaded (no `defer_loading`). Defer the long tail.

Write clear names and descriptions. The model sees only these for deferred tools. Place the service or action first in the name. Use a short first sentence that states what the tool does. A separate `short_description` field is available if the full description is long.

Test with Gemini 4 Hydrogen or Neon first. Both support the feature and balance speed with capability. Monitor `interaction.steps` to confirm which tools the model requested.

Combine Tool Retrieval with other Gemini capabilities. For example, you can still use built-in tools such as Google Search alongside deferred custom functions in the same interaction.

If you are already using Gemini on Android or with Firebase AI Logic, the same models that support Tool Retrieval are available there. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for the mobile side of the stack.

![Laptop showing software development environment](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qawTEqGYhRM"
    title="Gemini API Tool Retrieval: Tool Schemas Load On Demand"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Tool Retrieval removes a practical bottleneck for agents that grow beyond a handful of functions. By deferring parameter schemas you reduce input tokens, keep selection accurate, and avoid building your own search index for the common case.

Start with server-side mode on Gemini 4 Hydrogen or Neon. Measure token usage on your traffic, keep frequent tools loaded, and defer the rest. For dynamic or permission-sensitive registries, switch to client-side execution.

The feature is still in preview and requires the v1beta API version, so expect the surface to evolve. Official documentation and the Google AI Studio docs remain the best references as it moves toward general availability.

**Sources**

- [Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) — Google Blog, 19 November 2026
- [Tool retrieval documentation](https://aistudio.google.com/docs/tool-retrieval) — Google AI Studio
- [Gemini API Tools overview](https://ai.google.dev/gemini-api/docs/tools)
