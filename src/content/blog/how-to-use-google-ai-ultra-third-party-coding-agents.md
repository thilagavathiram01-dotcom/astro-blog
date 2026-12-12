---
title: "How to Use Google AI Ultra in Third-Party Coding Agents"
description: "Connect your Google AI Ultra plan to OpenCode, Amp, Pi and more for Gemini 4 access. Separate monthly allowance through January 9, 2027."
pubDate: 2026-12-12T15:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google AI Ultra subscribers can now run Gemini 4 models inside selected third-party coding agents. The 30-day pilot started December 9, 2026 and runs through January 9, 2027. Usage draws from a separate monthly allowance that does not touch your limits in Google Antigravity, the Gemini app, or Google AI Studio.

This guide shows eligibility, the exact connection steps, available models, and practical limits based only on Google’s official announcement and AI Studio documentation. For heavy daily coding, Antigravity remains the primary surface with the highest weekly limits and deepest Gemini 4 integration. See our earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Who can use the pilot

Only individual Google AI Ultra subscribers and family plan managers on a personal Google Account (@gmail.com) qualify. The pilot is available in regions that support both Google AI Ultra and the Gemini API.

Shared Google Family group members, Google AI Pro and Plus plans, and all Google Workspace, Education, or Google AI Ultra for Business accounts are excluded during the pilot. Work or commercial code should use a paid Gemini API key instead.

Connecting grants the app inference-only permissions. It does not give access to Gmail, Google Drive, Google Chat, Gemini app chats, Cloud Billing, or your API keys.

## Eligible coding agents

Google lists seven officially supported apps. Use only their built-in “Google AI Ultra plan” option:

- Amp (ampcode.com)
- fx from Vercel (fx.sh)
- Hermes Agent (hermes-agent.nousresearch.com)
- omp (stencil.so)
- OpenClaw (openclaw.ai)
- OpenCode (opencode.ai)
- Pi (pi.dev)

Using the plan through unlisted apps, unofficial plugins, or proxies can result in permanent loss of access. Look for the partner app’s name on Google’s sign-in screen. Reusing an Antigravity login remains against Antigravity’s Terms of Service.

![Person coding on a laptop at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Available Gemini models

Once connected, four models become available:

- **Gemini 4 Neon**: Deep reasoning with fast end-to-end completion for software engineering, knowledge work, and science.
- **Gemini 4 Carbon**: Highest capability for long-horizon projects, deep debugging, and complex research.
- **Gemini 4 Hydrogen**: Speed and efficiency for everyday interactive coding and agent workflows.
- **Gemini 3.5 Flash-Lite**: Low-latency performance for fast searches and lightweight background tasks.

The allowance is shared across all connected eligible apps. Google has not published exact token numbers for the third-party pool. If you exhaust it, switch to a Gemini API key at any time. Ultra subscribers can also claim monthly API credits in AI Studio.

## Step-by-step connection

1. Open the eligible coding agent and go to its model provider or settings page.
2. Select the option labeled Google AI Ultra plan (not Gemini API key).
3. Your system browser opens. Sign in with the personal Google Account that holds the Ultra subscription.
4. Confirm the partner app name appears on the Google consent screen, then choose Connect.
5. Return to the agent. Pick a Gemini 4 model (Neon, Carbon, Hydrogen, or Flash-Lite).
6. Start a task. Usage is billed against the separate monthly allowance.

You can disconnect an app anytime from the agent’s settings or from myaccount.google.com/connections.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/WN5O4vWCa54"
    title="5 developer tips for working with Gemini 4"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for better results

Start with a small, well-scoped task to confirm the connection works and to observe response quality. Neon suits most end-to-end coding jobs. Reserve Carbon for the hardest multi-file refactors or research-heavy debugging.

Provide clear success criteria. Include a test command, expected output, or a short verification step so the agent can check its own work. Keep proprietary client code on Antigravity or Vertex AI paths; third-party pilot traffic may be subject to Google’s unpaid-services terms for model improvement.

Monitor the shared allowance. Because one pool serves all seven apps, heavy use in OpenCode reduces capacity left for Amp or Pi. If you hit the limit mid-task, fall back to an API key without losing the conversation context in most agents.

For long-running work that needs the highest weekly limits, stay inside Google Antigravity. The third-party pilot is designed for extra capacity in tools you already prefer, not as a full replacement.

## What happens after the pilot

The pilot ends January 9, 2027. Google will use developer feedback to decide whether to extend it, expand the list of apps, or change eligibility and limits. Supported apps, models, and plans may change at any time.

Check the official AI Studio page (aistudio.google.com/docs/google-ai-plan-in-other-apps) for the latest list before connecting a new agent.

## Sources

- Google blog: Try your Google AI Ultra plan in eligible coding agents (December 9, 2026)
- Google AI Studio documentation: Use your Google AI Ultra plan in eligible coding agents
- Official list of eligible apps and connection flow on the same AI Studio page

This pilot gives Ultra subscribers a practical way to bring Gemini 4 into the coding agents they already use without draining their main Antigravity quota. Connect only the listed apps, watch the shared allowance, and keep Antigravity as the home for your heaviest daily work.
