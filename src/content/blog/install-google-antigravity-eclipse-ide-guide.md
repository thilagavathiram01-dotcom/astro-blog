---
title: "Install Google Antigravity in Eclipse IDE"
description: "Step-by-step guide to install the Google Antigravity extension in Eclipse, sign in, and run Gemini-powered AI agents inside your workspace."
pubDate: 2026-12-04T14:00:00
heroImage: "https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "gemini", "google"]
noindex: false
---

Enterprise Java teams keep large codebases in Eclipse. Switching editors just to try AI agents adds friction. Google Antigravity now ships as an official Eclipse Marketplace extension so you can keep your existing perspectives, keybindings, and build paths while adding autonomous Gemini agents.

The extension went live on December 3, 2026. It follows earlier Antigravity support for VS Code, JetBrains, Visual Studio, Xcode, and Zed. This guide covers prerequisites, installation, sign-in, and everyday use based on the official Antigravity Eclipse documentation and the Google Developers Blog announcement.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Confirm these items before you start:

- Eclipse 2026-06 or later on Windows, macOS, or Linux.
- A Google Account that has any Antigravity plan (the free tier works) or a Gemini Enterprise-enabled account.
- Workspace and folder trust enabled for the projects you open. The extension respects Eclipse trust controls from the first launch.

If you already use Antigravity in another IDE or the desktop app, the same Google Account carries over.

## Install the extension

1. Open Eclipse.
2. Choose Help > Eclipse Marketplace from the menu bar.
3. Search for “Google Antigravity”. The listing is published by Antigravity Eclipse Publisher.
4. Click Install and complete the wizard.
5. Restart Eclipse when prompted.

On the first launch after installation the Antigravity view opens automatically on the right side of the editor area. Confirm that you trust the current project folders when asked.

You can show or hide the view later from Antigravity > Toggle Chat, or with the shortcut Cmd+Option+E on macOS and Ctrl+Alt+K on Windows and Linux.

## Sign in

The panel prompts you to authenticate on first use. A browser window opens.

- Personal accounts: sign in with your regular Google Account.
- Enterprise accounts: choose Use Business Account. For standard Google Cloud, Workspace, or Cloud Identity accounts select Continue with Google Cloud. For Workforce Identity Federation (WIF / BYOID) expand Use Advanced SSO Config, paste the provider resource name supplied by your administrator, and choose Sign In with SSO.

After the browser step returns, select your billing model and license (or the Google Cloud project and region if prompted). You can change accounts, authentication method, model preferences, or MCP servers later under Antigravity > Settings.

## What the extension does inside Eclipse

Antigravity docks inside your current perspective and matches the IDE theme. It uses Eclipse’s native Compare editor for side-by-side review of proposed changes, with single-step undo and inline accept/reject. Unsaved buffers and concurrent edits stay protected; pending reviews survive IDE restarts.

Type @terminal in the chat to pull recent command buffers, exit codes, and build failures so the agent can propose fixes in place. Generated artifacts open in dedicated preview tabs. You can send one-click feedback or crash reports from the extension view.

Agents plan multi-step work, spin up sandboxed subagents, run tests, and connect to data through the Model Context Protocol while you stay in control. High-impact actions still require explicit approval.

![Code editor close-up on a dark theme](https://images.unsplash.com/photo-1637778352878-f0b46d574a04?auto=format&fit=crop&w=800&q=80)

## First tasks to try

Open a Java project or any folder you already trust. Start with a small request:

- “Explain the purpose of the selected class and list its main dependencies.”
- “Generate a unit test for the method under the cursor and run it.”
- “Propose a refactor that extracts the repeated validation logic into a helper, then show the diff.”

Review the implementation plan before the agent writes code. Accept or reject changes in the Compare editor. If you work from the terminal often, ask the agent to diagnose a failing build by pasting or referencing the latest output with @terminal.

For multi-agent or remote-agent workflows that span several projects, you can still use the Antigravity desktop app or CLI alongside the Eclipse extension. The same account and harness power all of them. See our earlier guide on [voice mode and remote agents in Antigravity](/blog/how-to-use-voice-mode-and-remote-agents-in-google-antigravity/) for those surfaces.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/nTOVIGsqCuY"
    title="Learn the basics of Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for daily use

Keep the chat view docked on the right so it does not cover the editor. Use the native Compare editor rather than copying large diffs into the chat. Trust only the workspaces you intend the agent to modify.

If the view does not appear after restart, choose Window > Show View and look for Antigravity, or re-run the Toggle Chat command. Check Help > About Eclipse to confirm you are on 2026-06 or newer.

Enterprise teams should confirm IAM policies and project access before rolling the extension out widely. The official docs cover Gemini Enterprise authentication in more detail.

## Conclusion

The Eclipse extension removes the need to leave a mature enterprise IDE to use Antigravity agents. Install it from the Marketplace, sign in with your existing Google Account, and start with small, reviewable tasks. Official documentation and the Marketplace listing stay the authoritative sources as the extension evolves.

## Sources

- Google Developers Blog: Bringing Google Antigravity to Your Eclipse IDE! (December 3, 2026)
- Antigravity Docs: Eclipse IDE Extensions
- Eclipse Marketplace: Google Antigravity listing
