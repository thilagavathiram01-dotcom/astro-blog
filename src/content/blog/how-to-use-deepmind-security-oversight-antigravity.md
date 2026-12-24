---
title: "How to Use DeepMind Security Oversight in Antigravity"
description: "Enable Google DeepMind's real-time security oversight agent in Antigravity Auto mode to protect AI agent actions from prompt injections."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258235-f40425a94af9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "security", "developer", "google", "tutorials"]
noindex: false
---

Google DeepMind’s new security oversight agent inspects AI agent actions before they run. It pairs rule-based checks with selective AI reasoning to block prompt injections while letting most safe work continue. The feature is rolling out in Google Antigravity Auto mode and for code execution in the Gemini app.

This guide shows how to enable and use the oversight in Antigravity so your coding agents stay safer without constant interruptions. For background on Antigravity itself, see our [guide to accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## What the security oversight agent does

The agent sits between an AI agent and the tools it wants to use. It reviews proposed actions such as running a terminal command or opening a web link. Most routine actions pass silently. Suspicious or high-impact ones are blocked or paused for approval.

DeepMind pairs ordinary code rules with tools like Open Source Insights. The system only calls an AI model when a decision needs deeper judgment. In internal tests covering tens of millions of actions, nearly 99% passed without interruption. Gray Swan AI testing showed nearly 3x fewer successful prompt injections when the oversight ran alongside existing safeguards.

The approach is hybrid by design. Fixed rules handle the majority of checks quickly. AI reasoning covers edge cases that rules alone miss.

![Developer reviewing AI-generated code with security tools on screen](https://images.unsplash.com/photo-1763568258235-f40425a94af9?auto=format&fit=crop&w=800&q=80)

## How to enable Auto mode with oversight in Antigravity

Antigravity’s Auto permission preset activates the security oversight for eligible accounts. Follow these steps:

1. Open the Antigravity app or CLI.
2. Go to Settings > Permissions > Permission Preset.
3. Select **Auto**. This runs commands inside the terminal sandbox by default and auto-evaluates others so safe, reversible actions proceed while risky ones still ask for approval.
4. Confirm the terminal sandbox is enabled. Auto mode requires it on personal accounts and supported Google Cloud setups.
5. Restart the agent session or start a new one. The status bar should indicate Auto mode.

On the CLI, set `agentMode` to `auto` in `~/.gemini/antigravity-cli/settings.json` or use `/config`. Auto mode is available from recent CLI versions on macOS, Linux, and Windows.

Enterprise accounts may need an admin to allow the Auto preset in the Gemini Admin Console.

## What happens during a session

Once Auto mode is on, the oversight agent monitors key actions:

- Terminal commands (inside and outside the sandbox)
- Web link access
- Certain file operations outside the workspace

Safe commands run immediately. High-risk ones (deleting unsaved work, sending data to unknown sites) pause for your approval. The system tracks data origin within a session to catch multi-step attacks that span multiple tool calls.

You still control the overall permission preset. Switching back to Request Review restores the more conservative prompts.

![Cybersecurity concept with lock icon on a laptop in a server environment](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Tips for safer agent workflows

- Prefer Auto mode for day-to-day coding. It reduces prompt fatigue while the oversight blocks obvious threats.
- Review any “Ask” prompts carefully. They surface the highest-risk proposed actions.
- Keep the terminal sandbox enabled. It limits the blast radius even if an action is approved.
- Test with known-safe repositories first. Confirm the oversight behaves as expected before larger projects.
- Combine with other layers: workspace trust settings, least-privilege API keys, and regular dependency scanning.

The oversight is one layer. It works best alongside sandboxing, data-loss prevention, and normal access controls.

## Limitations to know

Multi-session attacks remain harder to catch because the oversight record resets between sessions. Cross-session prompt injection still succeeded at a higher rate in DeepMind’s paper. The initial rollout covers selected actions only; more coverage is planned over time.

The feature is currently aimed at individual users in Antigravity Auto mode. Broader enterprise and API availability will expand later.

## Watch a recent Antigravity update

This video covers recent Antigravity improvements, including Auto mode enhancements that align with the new security checks:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3FGRgi9QxwY"
    title="Mission Report Ep. 10 | Antigravity Updates"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Google DeepMind’s security oversight agent gives Antigravity users a practical way to let coding agents work more autonomously while reducing prompt-injection risk. Enable Auto mode, keep the sandbox on, and review the occasional high-risk prompt. The hybrid rule-plus-AI design keeps interruptions low for routine work.

Start with a small project, confirm the behavior matches your expectations, then expand. Safer agents mean faster development without giving up control.

## Sources

- Google DeepMind: [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
- blog.google: [DeepMind brings real-time security to AI agents](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/)
- Google Antigravity Docs: [Agent settings](https://antigravity.google/docs/agent-settings/) and [Permissions](https://antigravity.google/docs/permissions)
- YouTube: [Mission Report Ep. 10 | Antigravity Updates](https://www.youtube.com/watch?v=3FGRgi9QxwY)
