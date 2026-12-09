---
title: "How to Prototype Managed Agents in Google AI Studio"
description: "Step-by-step guide to building and testing Managed Agents in Google AI Studio Playground with Antigravity templates, tools, and sandboxes."
pubDate: 2026-12-09T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google"]
noindex: false
---

Google AI Studio now includes a dedicated Agents mode in the Playground. You can prototype managed agents without writing API calls first. The feature uses the Antigravity agent running in a secure Linux sandbox hosted by Google.

This guide shows how to access the interface, select templates, configure tools and environments, and run your first agent session.

## Access the Agents Playground

Open [Google AI Studio](https://aistudio.google.com/). In the navigation panel, select Playground. Toggle the switch from Chat to Agents.

The Agents view loads pre-built templates based on the Antigravity agent. These templates pre-configure tools and environment settings. All templates are open-source and available in the [google-gemini/gemini-managed-agents-templates](https://github.com/google-gemini/gemini-managed-agents-templates) repository.

![Laptop displaying code on a wooden desk with headphones and accessories](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## Choose a Template and Run a Session

Select a template such as the base Antigravity preview, AI Radio, customer support, or data analyst. Templates link specialized `AGENTS.md` files and skills.

Click Sources under the Environment section to inspect the loaded files. Then enter a prompt or pick a startup example.

For the weather dashboard example, the agent spins up a remote environment, runs Bash and Python commands, searches the web, parses data, and generates an interactive HTML file. You can download the output files from the session.

Observe the agent's reasoning steps, tool calls, and file operations in the interface. Use the Stop button if the run takes longer than expected or goes off track.

## Configure Tools and Environment

Under Agent settings, toggle built-in tools:

- Google Search for real-time web grounding
- URL Context to fetch and parse specific pages
- Code Execution for Bash and Python in the sandbox
- Filesystem Tools to read, write, list, and delete files

The environment is an ephemeral Ubuntu-based Linux sandbox with Python 3.12 and Node.js 22. You provision it by mounting sources before starting a session.

Options include:

- Inline Files (up to 100KB) written directly in the UI
- Google Cloud Storage buckets (public or private with OAuth)
- GitHub repositories (public or private with a PAT)

You can also restore a previous environment by entering its Environment ID.

Once the first message is sent, the environment configuration locks for that session. Network access is restricted by default. Add domains to the allowlist in the Network panel and inject headers for authenticated services if needed.

![Programmer working at a multi-monitor desk setup with code on screens](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Control Behavior with AGENTS.md and SKILL.md

Place an `AGENTS.md` file in the environment to set system instructions and persona. The agent loads it automatically into context.

Add skills under `.agents/skills/` folders with a `SKILL.md` file defining workflows and capabilities. You can include supporting scripts.

This file-based approach lets you customize without complex orchestration code. Templates demonstrate the pattern for radio show production, customer support, and other use cases.

## Safety, Cost, and Oversight Tips

A single agent run can consume significant tokens because it plans, executes code, observes results, and iterates. Scope prompts narrowly and include clear termination criteria. Example: "Review the pull request and stop once you generate the markdown summary. Do not write the fix."

The agent can call the Gemini API from inside the sandbox using your key, which may add extra charges beyond token counts. Monitor runs and stop them if they diverge.

Use least-privilege credentials. Prefer short-lived tokens. Test tools against sample data before connecting to production systems. Always review generated code, data changes, or external actions before deploying them.

For more on working with Gemini models, see our [5 developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0YXe7u-i1qU"
    title="Getting Started with Managed Agents"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## From Playground to API

Once a configuration works in the Playground, move to the Interactions API. Use `client.interactions.create` with `agent="antigravity-preview-09-2026"` (or your custom agent ID), an input string, and `environment="remote"`.

You can continue multi-turn sessions by passing the previous interaction ID and the same environment ID. Stream responses or download the environment snapshot as a tarball.

Custom agents are created via `client.agents.create` by specifying an ID, base agent, system instruction, and sources.

## Conclusion

Google AI Studio's Agents Playground lowers the barrier to prototyping managed agents. Start with templates, inspect and edit sources, configure tools and network access, and run sessions in a hosted sandbox. Move successful setups to the Gemini API for production use.

Official documentation is available at the [Agents in AI Studio](https://aistudio.google.com/docs/aistudio-agents) page and the [Managed Agents overview](https://ai.google.dev/gemini-api/docs/agents).

## Sources

- Google AI Studio: Agents in AI Studio playground
- Google AI for Developers: Managed agents overview and quickstart
- Google blog: Introducing Managed Agents in the Gemini API
- YouTube: Getting Started with Managed Agents (Google for Developers)
