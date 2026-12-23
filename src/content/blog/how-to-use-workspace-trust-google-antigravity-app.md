---
title: "How to Use Workspace Trust in Google Antigravity App"
description: "Protect your machine with Workspace Trust and Restricted Mode when opening untrusted repos in the Google Antigravity App. Full how-to."
pubDate: 2026-12-23T10:30:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "security", "developer"]
noindex: false
---

Opening an unfamiliar repository in an AI coding tool can expose your machine to untrusted code. Google Antigravity App addresses this with Workspace Trust. Until you explicitly trust every folder in a project, the app runs in Restricted Mode and blocks executable customizations defined inside the repository.

This feature rolled out in recent App versions. It stops repositories from automatically starting MCP servers, running shell hooks, loading custom agents, executing Python workflows, or injecting environment variables.

![Laptop screen showing code in a dark editor](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## What Restricted Mode blocks

Restricted Mode separates executable repository code from inert text and your personal tools. The official docs list the exact boundaries.

Blocked items include:

- Repository or workspace `mcp_config.json` files for Model Context Protocol servers.
- Repository or workspace `hooks.json` files.
- Agent files inside the workspace or listed by a repository manifest.
- Repository `workflow.json` definitions and Python workflow scripts.
- Executable components of repository-bundled or non-installed plugins (MCP servers, hooks, agents, workflows, and sidecars).
- Environment variables defined in repository `.gemini/config.json` files.

Allowed items stay active:

- User-global, organization-managed, and built-in MCP configurations, hooks, agents, and workflows.
- Plugins you installed yourself or that appear in your global `plugins.json`.
- Your normal system and user environment.
- Repository rules, agent skills, and Markdown workflows.

If a multi-folder project contains even one untrusted folder, the entire project stays in Restricted Mode until you trust every folder.

## How to trust or untrust folders

You can grant or revoke trust from three places in the Antigravity App.

### When creating a project

If you create a project that includes an untrusted folder with blocked customizations, the app opens a Trust folders dialog. Review the list of untrusted folder paths. Click Trust to allow their customizations starting from your next message. Click Stay restricted (or press Esc) to keep the project restricted.

Clean folders without blocked executable customizations open immediately without a prompt.

### From the Restricted Mode banner

When an open project is restricted and has blocked customizations, the app shows “This project is in Restricted Mode” above the chat input. Hover or focus the banner to see a summary of what is blocked. Click Trust to trust all untrusted folders immediately. The banner disappears and the change takes effect from your next message.

### From Project Settings

Open Settings > Projects. Each local folder row shows a trust badge and action button:

- Trusted: You explicitly trusted this folder. Click Untrust to revoke it.
- Trusted (inherited): The folder inherits trust from a parent directory, repository root, or linked Git worktree. Hover the badge to see the granting path, or click Untrust.
- Not trusted: Click Trust to trust it.

Clicking Untrust on an inherited folder removes every stored trust entry that grants it trust. Other subfolders that relied on the same parent also become untrusted.

## How trust inheritance works

Workspace trust uses your local filesystem hierarchy and Git layout so you do not approve every subfolder.

Subfolders inherit from trusted parents. If you trust `/path/to/projects`, then `/path/to/projects/my-app` inherits trust automatically.

Parent discovery walks up from a project folder to its repository root. Trusting a subfolder allows customizations located in parent directories up to that root.

Linked Git worktrees created with `git worktree add` inherit trust from their verified main repository. An untrusted folder cannot spoof a worktree link to borrow trust from an unrelated trusted repository.

Folders stored inside the Antigravity App data directory (such as managed worktrees) do not inherit trust from your home directory or the app data directory itself. They are trusted only through their own entry or their verified main repository.

Trust decisions are stored locally on your computer and are not synced across devices. Paths are normalized to canonical, symlink-resolved forms. Updates write atomically and reload automatically across open windows on the same computer.

![Close-up of computer hardware and circuit board](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## When changes take effect

Trust or untrust changes apply starting from your next message in a conversation. If you untrust a folder while workspace MCP servers from that folder are already running, the agent stops using them on the next message. Those servers exit when you restart the Antigravity App.

## Practical tips

Review the list of folders carefully before trusting a third-party repository. Prefer trusting specific subfolders over broad parent directories when possible.

Combine Workspace Trust with the permission presets and Terminal sandbox. The default Request Review preset still asks before sensitive actions even in a trusted project.

For multi-folder projects, trust every folder that contains executable customizations you want to run. One untrusted folder keeps the whole project restricted.

If you previously trusted a parent and later want tighter control, use Project Settings to untrust specific folders. This cascades correctly for inherited trust.

For more on customizing the Antigravity App, see our guide on [creating custom themes with free Remote Agents](/blog/create-custom-themes-google-antigravity-free-remote-agents/).

## Conclusion

Workspace Trust gives you an explicit boundary before repository-defined code can run on your machine. Restricted Mode blocks MCP servers, hooks, custom agents, Python workflows, executable plugins, and repository environment variables until you trust every folder in the project.

Use the create-project dialog, the Restricted Mode banner, or Project Settings to manage trust. Inheritance from parents and Git worktrees reduces friction for your own code while keeping third-party repositories isolated by default.

Update the Antigravity App, open a test repository, and confirm the Restricted Mode banner appears until you trust the folders. Pair it with permission presets for layered protection.

### Sources

- Google Antigravity Docs: Workspace trust (https://antigravity.google/docs/workspace-trust/)
- Google Antigravity Docs: Projects (https://antigravity.google/docs/projects/)
- Google Antigravity Docs: Feature overview (https://antigravity.google/docs/features/)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/nTOVIGsqCuY"
    title="Learn the basics of Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
