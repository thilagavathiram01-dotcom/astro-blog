---
title: "How to Use Free Antigravity Remote Agents Now"
description: "Practical steps to start free Google Antigravity Remote Agents on web, app, or CLI with Gemini Helium for cloud coding tasks that keep running offline."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer", "google"]
noindex: false
---

Google Antigravity Remote Agents now run for free on every personal Google Account. You no longer need a Pro or Ultra subscription to offload coding work to Google’s cloud. Close your laptop and the agent keeps working. Check progress from your phone later.

This guide shows how to start a session, attach a repository, and get useful results without a paid plan. All steps come from official Antigravity documentation.

## What Free Remote Agents Include

Remote Agents execute in an isolated Google-managed cloud environment. They continue after you close the browser or put your machine to sleep. Free and Google AI Plus accounts receive Gemini Helium and Gemini Hydrogen with a weekly quota that resets. Paid Pro and Ultra plans refresh quotas every five hours and unlock additional models such as Neon and Carbon.

Cloud scheduled Automations still require a Pro, Ultra, or eligible business plan. Free users can still start one-off remote sessions, attach GitHub repositories, use browser tools, and run parallel subagents within the weekly limit.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Start a Free Remote Session on the Web

No install is required for the web version.

1. Open antigravity.google.com and sign in with any personal Google Account.
2. Type a prompt in the message box for a quick conversation, or click the new-project button next to Projects in the left sidebar.
3. Choose Remote and optionally add a GitHub repository, Google Drive files, or uploaded files (up to 8 MiB per file, 50 files and 100 MiB per project).
4. Name the project and start chatting.

The agent clones attached GitHub repositories into the cloud workspace. Private repositories must share the same owner or organization within one project. Create separate projects for repositories owned by different accounts.

If you also use Remote Control for local machines, switch instances from the sidebar on desktop or the top bar on mobile.

## Start from the Antigravity App or CLI

In the desktop app (version 2.28.3 or later for personal accounts):

- Switch the runtime selector in the message box from This Computer to Remote.
- Or open the project selector, choose New Project, then select Remote.
- Add resources if needed and send your first prompt.

From the CLI (1.4.12 or later):

```
agy update
agy --remote-agent
```

Add `-c` to continue the most recent remote session. Sign-in status and plan appear at startup or via `/help`.

![Close-up of hands typing code on a laptop](https://images.unsplash.com/photo-1614741118887-7a4ee193a5fa?auto=format&fit=crop&w=800&q=80)

## Attach Resources and Set Up the Environment

Each new remote conversation starts fresh. Configure automatic setup so packages install without manual steps.

- For shared GitHub repositories, add `.agents/environment.json` with an install command, for example `{"install": "npm install"}`. Optional terminal entries can start background servers.
- Or save a project-level setup script under Project Settings > Environment.

Type `/env-setup` in chat and the agent inspects your attached resources, verifies commands, and proposes the configuration. It can open a pull request for the JSON file or update the project script.

Store API keys as Network secrets (injected only on outbound requests to allowed hosts) rather than plain environment variables when possible. Add them under Settings > Environment or Project Settings > Environment. Environment variables remain available inside the shell for tools that need them.

Rules from AGENTS.md or GEMINI.md and skills under `.agents/skills` load automatically. Upload personal skill folders (each with a SKILL.md) from the Plugins panel; they stay available across remote conversations.

## Practical Tips for Free Users

Watch your weekly quota. A long multi-agent run early in the week can exhaust the limit until the next reset. Start with focused prompts and break large tasks into smaller ones.

Use the Overview panel on desktop web or the app to review diffs, open a terminal inside the cloud environment, and preview web apps the agent starts. Browser use runs inside the cloud environment so you can test live without a local browser.

Compare this with earlier remote agent setups in our guide on [using Remote Agents in Google Antigravity](/blog/how-to-use-remote-agents-google-antigravity/). The free access expands the same tools to more people, with the main difference being quota refresh rate and model selection.

For irreversible actions the agent pauses for confirmation. You can interrupt at any time from any device signed into the same account.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_YIAcXZg9Yk"
    title="Remote Agents in Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Free Antigravity Remote Agents remove the subscription barrier for cloud-based agentic coding. Sign in on the web, attach a repository, and let Helium handle the work while your laptop stays closed. Monitor the weekly quota and add setup scripts so every new session is ready. The same patterns that work for paid users now apply to free accounts, with clear limits documented by Google.

## Sources

- [Remote Agents documentation](https://antigravity.google/docs/remote-agents/) — Google Antigravity
- [Working remotely overview](https://antigravity.google/docs/learn/working-remotely/) — Google Antigravity
- [Plans and quotas](https://antigravity.google/docs/plans/) — Google Antigravity
- [Official Remote Agents video](https://www.youtube.com/watch?v=_YIAcXZg9Yk) — Google Antigravity YouTube channel
