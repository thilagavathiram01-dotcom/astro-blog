---
title: "How to Use Tool Retrieval in the Gemini API for Agents"
description: "Step-by-step guide to Tool Retrieval in the Gemini Interactions API: defer tool schemas, reduce tokens, and scale agents with Gemini 4 models."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Agents that call dozens of tools hit a hard limit. Every request carries the full JSON schema for every function. Token counts climb, latency rises, and the model starts picking the wrong tool. Tool Retrieval, now in preview in the Gemini Interactions API, solves this by loading parameter schemas only when the model needs them.

Google released the feature on 19 November 2026. It works with Gemini 3.6 and later models, including all Gemini 4 models, and has no separate charge. You pay standard input and output rates. The search block adds a small fixed number of tokens, and each loaded schema is billed as input for the rest of the conversation.

## Why Tool Retrieval matters for scaling agents

A few dozen function declarations can consume tens of thousands of tokens on every request. Tool selection accuracy also drops as the candidate list grows. With Tool Retrieval the model still sees the name and short description of every deferred tool, so it knows what is available. The full parameter schema stays out of context until the model asks for it by name.

All three steps—search, schema load, and function call—happen inside a single API request on the server-side mode. There is no index to build or host. You can keep your most-used tools loaded up front and defer the long tail. The feature also works with prefix caching: deferred schemas stay out of the start of the prompt, so the cached prefix remains identical across turns.

It pairs cleanly with remote MCP servers. Set `defer_loading: true` on an `mcp_server` tool and every tool that server exposes is loaded on demand.

![Developer reviewing code on a laptop](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Enable server-side Tool Retrieval

Server-side retrieval is the default and the simplest path. Add a `tool_search` tool to the tools array and set `defer_loading: true` on each function you want to hold back. The API requires the `v1beta` version.

Here is the minimal Python pattern from the official documentation:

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
    # Add the rest of your deferred tools here
]

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Order A-1042 arrived damaged. Please refund 40 dollars.",
    tools=tools,
)
```

Inside that single call the response `steps` contain three entries: a `tool_search_call` that names the function, a `tool_search_result` that returns the full schema, and the final `function_call` with the arguments. Your code then executes the function and returns a `function_result` on the next turn exactly as with normal function calling.

Leave frequently used tools without `defer_loading` so their schemas are always present. Measure token usage on your own traffic; you save when the schemas you never load outweigh the ones you do.

## Client-side retrieval for dynamic registries

If you maintain your own tool registry, embedding index, or per-user permission filter, declare the search tool with `"execution": "client"`. Client-side retrieval adds one round trip per search because your application runs the lookup. Tools do not need to be declared up front, so you can inject new tools mid-conversation when a user connects an integration.

The flow is: the model emits a function call for your search tool, you return the matching function declarations in the `function_result`, and the model then calls the discovered tool on the following turn.

Choose server-side when latency matters and the tool library is known and stable. Choose client-side when the set of tools changes per user or per session.

## Practical tips for production use

Write clear, distinctive descriptions. The model selects tools from name plus description alone until the schema is loaded. Vague descriptions increase the chance it requests the wrong tool or fails to request one.

Inspect the `steps` array while debugging. The `tool_search_call` and `tool_search_result` entries show exactly which tools the model considered.

Combine Tool Retrieval with built-in tools such as Google Search or Code Execution in the same Interactions API request. The context circulation features of Gemini 3 and later models support mixing them.

Start with a small set of deferred tools, measure input tokens before and after, then expand. Because loaded schemas remain in the conversation, a long-running agent that discovers many tools can still grow its context; keep the deferred set focused.

The feature is in preview. The API surface may change before general availability. Pin the `v1beta` version and watch the changelog.

For related model choice and coding workflows see our guide on [how to use Gemini 4 Neon](/blog/how-to-use-gemini-4-neon/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/lEL4ivPkYpY"
    title="How Tool Retrieval in the Gemini API Saves Tokens"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

![Abstract digital interface representing AI tools](https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80)

## Conclusion

Tool Retrieval removes the tax of shipping every schema on every request. Agents can now keep large libraries on standby, load only what the current task needs, and still complete the search, schema load, and function call inside one API round trip. The change is small—add one tool and a flag—yet it directly improves cost, latency, and selection accuracy as your agent grows.

Start with the official documentation, enable it on a test project with Gemini 4 Hydrogen or Neon, and measure the token difference on your real tool set. The savings compound quickly once the library moves past a few dozen functions.

## Sources

- Introducing Tool Retrieval in the Gemini API, Google Blog, 19 November 2026. https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/
- Tool retrieval, Google AI Studio documentation. https://aistudio.google.com/docs/tool-retrieval
- Interactions API overview, Google AI for Developers. https://aistudio.google.com/docs/interactions-overview
