---
title: "How Interoperable Context Lets AI Agents Share Skills"
description: "Learn how OpenAI, Microsoft, Nvidia and Notion's Interoperable Context lets AI agents share skills, plugins and knowledge bases across tools."
pubDate: 2026-12-08T17:00:00
heroImage: "https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "developer", "ai"]
noindex: false
---

Switching AI agents today often means starting from scratch. You rebuild instructions, re-upload documents and re-teach the same skills. OpenAI, Microsoft, Nvidia and Notion published a joint letter on 7 December 2026 that aims to change this.<grok type="render_inline_citation" citation_id="197" />

The letter, titled Interoperable Context, commits the four companies to expand support for standards that let context move between agents. Context means the habits, trusted sources, work methods and preferences that make an agent useful. Without it, even a strong model produces weaker results.

This guide explains what the letter actually promises, which existing standards it builds on, what stays private, and practical steps you can take today while the working group develops further formats.

![Group of AI robots working on laptops representing shared agent workflows](https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=800&q=80)

## What the Interoperable Context letter commits to

The letter states that agents are becoming the front door to work. As the number of agents and models grows, users should pair the agents they choose with context they control. It defines interoperable context as information available to different agents through common formats and protocols.<grok type="render_inline_citation" citation_id="197" />

Examples given include:

- A knowledge base shared across many agents
- Plugins, skills and instructions reused from a single source in any agent
- Documents and other artifacts that one agent creates and another can use

The companies commit to expand support for standards that enable this. Where standards already exist they will adopt and extend them. Where they do not, they will develop them together. They invite other companies to join the working group via join@interoperable-context.org.

The letter is a pledge, not a finished specification. No new protocol or deadline appears in the text. It positions four existing formats as the current foundation.

## The four standards already in use

The letter names MCP, AGENTS.md, Agent Skills and Agent Plugins as widely adopted standards that already make context reuse easier.<grok type="render_inline_citation" citation_id="197" />

MCP (Model Context Protocol), originally from Anthropic, gives agents a standardized way to connect to tools and data sources. AGENTS.md is an open Markdown format, released by OpenAI, that holds project-specific instructions such as build commands and conventions. Agent Skills and Agent Plugins package reusable capabilities.

These formats already live under the Linux Foundation’s Agentic AI Foundation in some cases. Supporting them today lets teams carry knowledge bases, coding instructions and plugins between tools that implement the standards.

Developers using Google Antigravity or Firebase AI Logic with Gemini models can already structure work around shared instructions. For a practical look at multi-agent setups on the Google side, see our guide to the [Orchestrator and Swarm remote agents in Google Antigravity](/blog/how-to-use-orchestrator-swarm-remote-agents-google-antigravity/).

## What does not move

Not all data needs to be interoperable. The letter explicitly notes that users and platforms may reasonably expect conversation histories, memories, personalization and other internal states to stay private within an agent or host platform. Providers may also protect proprietary model and system information.<grok type="render_inline_citation" citation_id="197" />

This carve-out keeps personal chat memory and platform-specific state inside each product. Shared skills and documents can travel; the agent’s accumulated memory of you may not.

The distinction matters for both privacy and product design. Teams gain the ability to reuse operational context without forcing every memory store into a common format.

![Abstract robot image illustrating AI agent interfaces](https://images.unsplash.com/photo-1485827404703-89b55fcc595e?auto=format&fit=crop&w=800&q=80)

## How to start using interoperable context today

You do not need to wait for new standards. Existing formats already deliver part of the benefit.

1. Store project instructions in AGENTS.md at the root of repositories. Coding agents that read the file pick up build steps, style rules and test commands automatically.
2. Package reusable capabilities as Agent Skills or plugins that multiple agents can load from the same source.
3. Connect tools and data through MCP servers. One server can serve several agents that implement the protocol.
4. Keep shared knowledge bases in formats the agents can both read—plain Markdown, structured files or databases exposed via MCP.
5. Test the hand-off. Create a document or skill in one agent and load it in another that supports the same standard. Measure how much setup time disappears.

For Android and Firebase developers already integrating Gemini models, the same principle applies: keep system instructions and tool definitions in shared files rather than hard-coding them inside a single app.

## Tips for teams adopting the approach

Keep the portable layer small and explicit. Put only the instructions, skills and documents that multiple agents need into shared formats. Leave conversational state and personalization where the letter says they may stay private.

Document which standards each agent you use actually implements. MCP support varies; AGENTS.md adoption is growing among coding agents. Check release notes before you rely on a format.

Review privacy settings. Even when skills move, the letter allows memories to remain platform-specific. Confirm what your chosen agents store and whether that storage meets your compliance needs.

If your organization wants to influence the next standards, the letter invites companies to join the working group. Email join@interoperable-context.org.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/YcpS1UDw1r4"
    title="Interoperable Context Explained: Why Your Agent's Memory Won't Move Between Platforms"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Interoperable Context is a commitment from OpenAI, Microsoft, Nvidia and Notion to expand the standards that let skills, plugins, knowledge bases and documents move between AI agents. The letter builds on MCP, AGENTS.md, Agent Skills and Agent Plugins, while leaving conversation histories and memories private to each platform.<grok type="render_inline_citation" citation_id="197" />

The practical result for developers is the ability to invest in shared instructions and tools once, then reuse them across agents. Start by adopting the four named formats today. The working group’s future standards will matter more if teams already treat context as portable.

## Sources

- [Interoperable Context letter](https://interoperable-context.org/letter)
- [AGENTS.md](https://agents.md/)
- Google Antigravity Orchestrator guide on this site
