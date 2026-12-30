---
title: "Use Antigravity's Four New Updates for Parallel Agents"
description: "Step-by-step guide to forking remote sessions, enhanced file viewer, interactive MCP Apps, and plugin sync in Google Antigravity."
pubDate: 2026-12-30T16:00:00
heroImage: "https://images.unsplash.com/photo-1763568258235-f40425a94af9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "developer", "google"]
noindex: false
---

Google Antigravity shipped four updates on December 29 that connect its web remote agents more tightly with the desktop app. You can now fork an active remote session, preview remote files on desktop, interact with MCP Apps in the browser, and keep plugins synced across both surfaces.

These changes let you test parallel approaches without losing work and review agent output more easily. All four are available now for personal Google Accounts on the web and in the latest desktop app. Enhanced File Viewer also reaches Workspace and Enterprise plans in the app.

![Code on a computer screen with AI context menu](https://images.unsplash.com/photo-1763568258235-f40425a94af9?auto=format&fit=crop&w=800&q=80)

## Fork remote sessions on the web

Remote agents run in Google-managed cloud environments. Previously, changing direction mid-task meant starting over or forcing the same agent to pivot. The new Fork in New Sandbox option copies the current conversation, code, and files into a fresh isolated sandbox.

Open a remote session at antigravity.google.com. When the agent has made progress, look for the Fork in New Sandbox control in the conversation interface. Click it. The original session stays intact. The new copy starts with the same state so both agents can continue on different ideas.

Use this when you want to compare two fixes for the same bug, try a safer refactor versus a faster one, or explore a design alternative without discarding the first path. Keep the original as the reference while the fork experiments.

Start with a small task the first time so you can see the copy complete quickly. Large sessions with many open files still work, but smaller forks are easier to monitor in parallel.

## Review remote files in the desktop app

The Enhanced File Viewer already existed for remote agents on the web. It now appears in the Antigravity desktop app as well. Side-panel previews render HTML, charts, tables, Markdown, notebooks, images, and SVGs that the remote agent produces.

Open the desktop app and connect to a remote session. Generated files show up with richer previews instead of plain text or download-only links. Click a file in the side panel to inspect it without leaving the app or switching to the browser.

This is useful after a remote agent finishes a multi-file change. You can check the rendered HTML or chart output on desktop while the browser session stays open for further prompts. Workspace and Enterprise users get the same viewer in the app.

![Programmer working at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Interact with MCP Apps in remote web chats

Model Context Protocol (MCP) plugins previously returned raw text or JSON in remote web chats. Interactive MCP Apps now embed live dashboards, previews, and tool interfaces directly inside the conversation and side panel.

Connect an MCP plugin that supports the interactive format. When the agent calls the tool, the response appears as a usable UI rather than a code block. You can click through the dashboard or adjust controls without copying output elsewhere.

This reduces context switching during long remote runs. Official Antigravity notes describe MCP Apps as bundling an interactive HTML interface with the tool’s plain-text output. Check the plugin marketplace for ones that already expose the interactive surface.

## Keep plugins synced across desktop and web

Marketplace plugins now stay in sync between the desktop app and remote agents on the web. Install and sign in to a plugin once. Enabling, disabling, or uninstalling it on one surface updates the other.

Plugins that include hooks pause for a local review before they activate on desktop. This prevents automatic activation of potentially sensitive hooks when you switch from web to desktop. Review the prompt, then allow or block the hook.

The two-way sync covers installation state and sign-in. You no longer need to reinstall the same plugin on every device or surface. Personal Google Accounts receive this immediately; Workspace and Enterprise plans follow the same pattern where the features are enabled.

## Tips for using the new controls together

- Fork a remote session, then open the desktop app to review the forked files with the Enhanced File Viewer while the web chat continues.
- Enable an MCP plugin with interactive apps on the web, then confirm the same plugin is active on desktop after sync.
- Leave permissions on Request Review for the first few parallel forks so you approve file changes before they land.
- Update the desktop app to the latest version before you expect the file viewer or plugin sync. Older builds may not show the new controls.
- For model selection inside these sessions, see the guide on [accessing Claude Opus 5.5 in Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## Conclusion

The four December updates make remote agents easier to steer and inspect from either the browser or the desktop app. Fork a session when you want parallel experiments, use the file viewer for richer previews, interact with MCP Apps in the chat, and rely on plugin sync so your tools stay consistent. Start with a short remote task today to confirm the controls appear on your account.

## Sources

- Google Antigravity announcement on X, December 29, 2026
- Antigravity documentation and changelog references for remote agents and MCP Apps

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ocDKAY0W8fw"
    title="The Best Google Antigravity Course In The World"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
