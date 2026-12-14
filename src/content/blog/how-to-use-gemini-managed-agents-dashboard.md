---
title: "How to Use the Gemini Managed Agents Dashboard in AI Studio"
description: "Step-by-step guide to the Managed Agents Dashboard in Google AI Studio. Observe, configure, trigger, and debug Gemini agents from one console."
pubDate: 2026-12-14T13:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini"]
noindex: false
---

Google AI Studio added the Managed Agents Dashboard on December 8, 2026. Developers who deploy Gemini Managed Agents through the Interactions API or SDKs now have a single console to observe, configure, trigger, and debug them.

The dashboard sits under Dashboard > Observe > Agents. It scopes to your selected Google Cloud project. Agents run in secure Linux sandboxes that Google hosts. You no longer piece together logs and scripts for basic management.

This guide walks through access, the five tabs, and practical tips. It draws from the official [Agents in Google AI Studio](https://aistudio.google.com/docs/aistudio-agents) documentation and the Gemini API agents overview.

## Access the dashboard

Open [Google AI Studio](https://aistudio.google.com). Sign in with the account linked to your Google Cloud project.

Click Dashboard in the left navigation. Choose Observe, then Agents. Or go directly to https://aistudio.google.com/agent-dashboard.

Use the project switcher in the top bar to select the Cloud project that holds your agents. The left rail lists agents by name, ID, or description. Search or filter to find one.

Select an agent. The right side shows five tabs: Configuration, Triggers, Interactions, Files & environment, and Network & credentials.

A header toolbar lets you open documentation, export SDK snippets with Get code, or copy the Agent ID and Environment ID.

![Developer workspace with multiple screens showing code and tools](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Configuration tab

This tab shows the agent’s current settings. Edit the display name, description, model, and system instructions inline.

Toggle built-in tools: Code Execution, Google Search, and URL Context. View or adjust custom function schemas. See any configured MCP servers.

Click Get code in the header to export matching SDK snippets for the current setup. Changes apply immediately for future runs.

## Triggers tab

Scheduled (Cron) and Webhook triggers let agents run without a manual prompt.

List existing triggers. Create a new one by choosing the type. For Cron, set the schedule. For Webhook, configure the endpoint details.

Edit, pause, or delete any trigger. Inspect execution history. Use Run now on a scheduled trigger to test it on demand.

After a run, switch to the Interactions tab to review the result.

## Interactions tab

This tab traces every run. It lists API-initiated and trigger-initiated interactions in chronological order.

Each entry shows status, interaction count, and token usage. Expand a run to see step-by-step tool calls, parameters, and sandbox responses.

Use it to debug failures or confirm that a trigger fired correctly. Token counts help track costs, since a single interaction can consume many tokens during multi-step agent loops.

## Files & environment tab

Managed agents persist state in a /workspace directory inside the Linux sandbox.

Browse, search, upload, and edit files here. The explorer shows both /workspace and environment files.

This replaces SSH or custom scripts for simple file checks. Environments last up to 7 days of inactivity before permanent deletion. VMs spin down after brief inactivity and restore on the next request.

## Network & credentials tab

Outbound network access is controlled by allowlists. Inspect the domains or patterns the agent can reach.

Verify bound credentials. Write-only secrets stay hidden. The egress proxy injects them at request time so they never appear in the sandbox.

Follow least-privilege practices. Prefer short-lived tokens. Rotate credentials on a schedule. Only grant access the agent truly needs, because it may use any credential available to it.

![Close-up of code on a computer monitor](https://images.unsplash.com/photo-1542831371-29b0f74f9713?auto=format&fit=crop&w=800&q=80)

## Prototype first in the Playground

The dashboard manages deployed agents. For interactive testing, use the AI Studio Playground.

Switch to the Playground tab and toggle Agents. Pre-built templates appear. They configure the base Antigravity agent with tools and an environment that includes AGENTS.md and SKILL.md files.

Templates are open-source in the google-gemini/gemini-managed-agents-templates repository. Run one to see the harness in action. Note that the agent can call the Gemini API with your key, which may add token charges.

## Tips for daily use

- Scope tasks narrowly in prompts or system instructions. Clear termination criteria reduce runaway token use.
- Stop a long-running agent from the UI if it drifts.
- Export code snippets after configuration changes so your application stays in sync.
- Test triggers with Run now before relying on schedules.
- Review Interactions after every significant change.
- Keep network allowlists tight and credentials minimal.
- Pair the dashboard with the Gemini API CLI for shell or CI workflows.

Environment compute is not billed during the current preview. Model inference and tool usage follow standard Gemini rates. A typical multi-step run can use 100k to 3M tokens.

For related agent work in Workspace, see our guide to [using the Gemini Agent in Google Workspace](/blog/how-to-use-gemini-agent-in-google-workspace/).

## Watch a walkthrough

This official-style tutorial covers Managed Agents in AI Studio and the API:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0YXe7u-i1qU"
    title="Getting Started with Managed Agents"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Managed Agents Dashboard removes friction from operating Gemini Managed Agents. One console covers configuration, scheduling, execution history, files, and network controls.

Start by deploying an agent via the Interactions API or SDK, then open the dashboard for the matching project. Iterate on settings, add a trigger, and inspect the next run. The same tools that power Google’s own agent work are now available in a visual interface.

Official sources:
- [Agents in Google AI Studio](https://aistudio.google.com/docs/aistudio-agents)
- [Gemini API Agents overview](https://ai.google.dev/gemini-api/docs/agents)
- Changelog entry for December 8, 2026
