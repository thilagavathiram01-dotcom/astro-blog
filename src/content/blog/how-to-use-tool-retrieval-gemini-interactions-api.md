---
title: "How to Use Tool Retrieval in Gemini API for Agents"
description: "Step-by-step guide to Tool Retrieval in the Gemini Interactions API. Load tool schemas on demand to cut tokens and keep selection accurate."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1759662011366-8a743eae9649?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Agents that call dozens of tools face a hidden cost. Every request carries the full parameter schema for each function. Token counts rise, latency grows, and the model struggles to pick the right tool from a long list.

Google addressed this on November 19, 2026, with Tool Retrieval in the Gemini API. The feature is available in preview inside the Interactions API. It lets the model see tool names and short descriptions while loading full schemas only when needed.

This guide shows how to enable it, structure your tools, handle the response steps, and decide between server-side and client-side retrieval.

## Why Tool Retrieval Matters for Agents

When an agent library grows past a few dozen functions, sending every schema on every turn wastes input tokens. Google notes that this also lowers selection accuracy as the candidate list lengthens.

Tool Retrieval keeps the active set small. The model still knows what exists because it receives names and descriptions. It requests a schema only for the tools the current task requires. The search, schema load, and function call all happen inside one Interactions API request for the server-side mode.

There is no extra fee. Tokens are billed at the normal rate for the model you call. A small fixed block is added for the tool_search tool itself. Loaded schemas are charged as input for the rest of the conversation, the same as if they had been declared up front. Savings appear when most schemas stay unloaded.

The feature works with Gemini 3.6 and later models, including all Gemini 4 models, and only in the Interactions API. It requires the v1beta API version.

![Developer typing on a keyboard in front of code screens](https://images.unsplash.com/photo-1759662011366-8a743eae9649?auto=format&fit=crop&w=800&q=80)

## Enable Server-Side Tool Retrieval

Server-side retrieval is the default and simplest path. Gemini runs the search. You do not build or host an index.

Add a tool of type tool_search to your tools array. On every function you want to hold back, set defer_loading to true. Leave frequently used tools without that flag so they stay available immediately.

Here is the pattern from Google’s announcement, adapted for clarity:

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
    # Add more deferred functions here. Keep high-frequency tools undeferred.
]

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Order A-1042 arrived damaged. Please refund 40 dollars.",
    tools=tools,
)
```

Inside that single call the model issues a tool_search_call, receives the schema in a tool_search_result, then emits the function_call. All three appear in interaction.steps. Inspect those steps when you debug tool names or descriptions.

After the model returns the function_call, your code executes the real function and sends a function_result back in a follow-up interaction, exactly as with ordinary function calling.

Deferred schemas stay out of the prompt prefix. This keeps prefix caching effective across turns.

Tool Retrieval also works with remote MCP servers. Set defer_loading true on an mcp_server tool and every function that server exposes loads on demand.

## Choose Client-Side Retrieval When You Control the Registry

If you maintain your own tool registry, embedding index, or per-user permission filter, declare the tool_search with execution set to client. You supply the search parameters. When the model calls your search tool, your application returns matching function schemas in the function_result.

This mode adds one round trip per search because your code performs the lookup. Tools do not need to be declared up front, so you can introduce new tools mid-conversation when a user connects an integration.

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

# When the model emits a function_call for search_tools,
# return matching function schemas in the next function_result.
```

Use server-side for latency-sensitive flows. Use client-side when you need custom filtering or a dynamic registry.

![Close-up of a mechanical keyboard under teal lighting](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Production Agents

Leave your highest-frequency tools undeferred. The model can call them without a search step. Defer the long tail.

Write clear, distinctive descriptions. The model selects from names and descriptions only until it requests a schema. Vague wording increases the chance it picks the wrong tool or requests unnecessary schemas.

Measure token usage on your own traffic. Google provides no universal savings number. Compare a baseline that sends every schema against a deferred setup on representative requests.

Watch the steps array. tool_search_call, tool_search_result, and function_call give a clear audit trail of what the model considered.

Because the feature is in preview, pin the google-genai SDK version and test against the v1beta endpoint. The surface may change before general availability.

For multi-step agent workflows that already use the Interactions API, Tool Retrieval slots in with little extra code. If you are new to the Interactions API, start with the official overview and the Deep Research example in our related guide.

## Watch a Short Overview

The following video summarizes the November 19 announcement and walks through the request flow:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/VMVK91ONMc0"
    title="Google's Gemini API Adds Tool Retrieval—Full Tool Definitions Load on Demand"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google blog: Introducing Tool Retrieval in the Gemini API (November 19, 2026)
- Google AI Studio documentation: Tool retrieval
- Interactions API overview

Tool Retrieval removes a practical limit on agent size. Agents can keep large tool libraries without paying the full token and accuracy cost on every turn. Start with server-side retrieval on your next Interactions API agent, measure the token difference, and defer only the tools that are rarely needed.

For more on building with the Interactions API, see our guide to [Gemini Deep Research with the Interactions API](/blog/gemini-deep-research-interactions-api/).
