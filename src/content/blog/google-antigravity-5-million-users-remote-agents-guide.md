---
title: "Google Antigravity Hits 5M Users: Remote Agents Guide"
description: "Google Antigravity reached 5 million weekly users and reset Gemini quotas. Step-by-step guide to new remote agent features including /swarm, terminal, and Git."
pubDate: 2026-12-06T15:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "developer"]
noindex: false
---

Google Antigravity reached 5 million weekly active users on December 5, 2026. Varun Mohan, who leads the product at Google DeepMind, announced the milestone on X and confirmed a full Gemini quota reset for all users.

The growth follows the October launch of the Gemini 4 family. Sundar Pichai noted that Antigravity daily active users rose more than 60 percent, and Google AI Ultra paid subscriptions more than doubled. The same week brought major upgrades to remote agents, closing the gap between cloud and local sessions.

This guide shows what the quota reset means in practice and how to use the new remote agent capabilities.

## What the 5 Million User Milestone Means

Antigravity started as an agent-first desktop app and CLI. Weekly active users moved from more than 1.5 million in February 2026 to more than 2.4 million in July, then to 5 million in December. The figure comes from Mohan’s announcement and earlier statements by Pichai.

The quota reset gives every account a fresh Gemini allowance. Users who had exhausted their limits received an immediate refresh. The app also added a Search settings field in the top-left corner and a removable winter theme.

Remote agents, previously limited compared with local sessions, now support the same core tools. These updates rolled out to Google AI Pro and Ultra subscribers.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## New Remote Agent Features

Remote agents run in Google-managed cloud sandboxes. Tasks continue even if you close the laptop or switch devices. The December update adds nine capabilities that match local agent behavior:

- **/swarm**: Spin up a coordinated team of parallel cloud agents on a shared board. Agents split coding, testing, and verification across isolated workers.
- **Interactive terminal**: Open a shell inside the running sandbox to run commands, inspect files, and check development servers.
- **Git source control**: Review file-by-file diffs, stage changes, write commit messages, and push to GitHub without leaving Antigravity.
- **Setup scripts**: Automatically install runtimes and dependencies when a new cloud environment boots, scoped to the repository or project.
- **Custom skills**: Upload personal skill folders under Customizations so workflows follow you into every cloud session.
- **Browser use**: Agents open web apps inside the sandbox browser, click through flows, inspect logs, and verify UI changes.
- **80+ new plugins**: Includes Firebase, Flutter, and third-party integrations.
- **Bring your own credentials**: Pass environment variables or store API keys as network secrets. Secrets stay out of the sandbox and inject only on requests to allowed hosts.
- **Scheduled automations**: Run recurring tasks hourly, daily, or weekly in the background.

These features appear in the Antigravity App, CLI, and web interface at antigravity.google.com. Availability is rolling out gradually to Pro and Ultra personal accounts.

## Step-by-Step: Start a Remote Agent Session

1. Open the Antigravity desktop app or visit antigravity.google.com and sign in with a Google AI Pro or Ultra account.
2. Create or select a project. For GitHub work, connect the repository through OAuth if prompted. Choose Remote under the project selector.
3. Select a Gemini 4 model (Neon, Hydrogen, or Carbon) from the model picker. Carbon works best for long-horizon tasks; Neon balances speed and capability.
4. Type your task in the composer. For multi-agent work, start with `/swarm` followed by the brief. The coordinator launches parallel workers in isolated git worktrees and a verifier.
5. Monitor progress in the Overview panel. Click Terminal to open an interactive shell. Use Review Changes for Git diffs, staging, and commits.
6. Approve actions or steer agents from the app, CLI, or any browser on another device. Sessions persist when your local machine sleeps.
7. When the agent finishes, review the pull request or download artifacts. Scheduled automations continue independently.

If you previously used remote agents, the new terminal, Git, and browser tools appear in the same Overview panel once the cloud environment is running.

## Tips for the Quota Reset and Remote Work

Check remaining quota in app settings or via the CLI usage command after the reset. Paid Ultra accounts receive higher limits than Pro. The reset does not change plan tiers; it only refreshes the current window.

Use setup scripts for repositories that need specific runtimes. Store API keys as network secrets rather than embedding them in prompts. Custom skills travel with the account, so document recurring workflows once.

For large migrations, prefer `/swarm` over a single long conversation. The shared message board and agent roster keep parallel work transparent. Pair remote agents with the existing Orchestrator feature when a frontier model should plan and a faster model should execute.

Earlier guides cover related surfaces: see [how to use remote agents in Google Antigravity](/blog/how-to-use-remote-agents-google-antigravity/) for the original setup, and [how to use /swarm with Gemini 4 Carbon](/blog/use-swarm-google-antigravity-gemini-4-carbon/) for multi-agent patterns.

![Close-up of a mechanical keyboard in a coding setup](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/lOIiZD4iuto"
    title="Google Antigravity Just Became a Whole New App (20 New Features You Need to See)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The 5 million weekly user mark and the simultaneous quota reset show continued demand for agent-first coding tools. The remote agent upgrades remove the main practical differences between local and cloud sessions: you can now inspect terminals, manage Git, run browsers, schedule work, and coordinate swarms without staying at the keyboard.

Start with a small repository task on a Pro or Ultra account, add a setup script, and test `/swarm` on a multi-file change. The fresh quota gives room to experiment while the new tools are still rolling out.

## Sources

- [Google Antigravity resets Gemini quota & upgrades remote agents, now has 5M users](https://9to5google.com/2026/12/05/google-antigravity-5-million-users/) — 9to5Google, December 5, 2026
- [Remote Agents documentation](https://antigravity.google/docs/remote-agents/) — Google Antigravity Docs
- [Varun Mohan announcement on X](https://x.com/_mohansolo/status/2129336314948681895) — December 5, 2026
- [Sundar Pichai remarks on Gemini 4 Neon metrics](https://9to5google.com/2026/12/04/gemini-4-neon-pushes-usage-to-all-time-highs-sundar-pichai-says/) — December 4, 2026
