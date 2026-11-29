---
title: "How to Install Claude Code: Desktop and Terminal"
description: "Install Claude Code via the desktop app or terminal on Mac, Windows, or Linux, then start your first session in 15 minutes."
pubDate: 2026-11-29T17:30:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials"]
noindex: false
---

Claude Code reads your project files, edits them, and runs commands. The free Claude plan does not include it. You need a paid plan (Pro, Max, Ultra, Team, or Enterprise) or a Claude Console account.

The desktop app is the fastest path for most people. The terminal works when you already live in the command line or need scriptable sessions. Both options use the same account and models.

This guide follows Anthropic’s official quickstart and desktop docs as of late November 2026. It covers the steps to open Claude Code, sign in, and make one small change.

## What you need before you start

Your computer must meet the published requirements: macOS 13 or later, Windows 10 version 1809 or later (or Windows Server 2019+), or a supported Linux distribution (Ubuntu 20.04+, Debian 10+, Alpine 3.19+). You also need at least 4 GB of RAM and an x64 or ARM64 processor.

An internet connection is required for install and sign-in. Work or school accounts may need an admin to enable Claude Code for the organization.

## Start with the desktop app

Download the Claude desktop app for your system. Anthropic lists direct links for macOS, Windows, and Linux (beta) on the Claude Code docs.

Install the app and sign in with your paid Claude account. On macOS the app lands in Applications. On Windows it appears in the Start menu. On Linux follow the apt or .deb steps in the desktop Linux guide.

Open the app. Click the Code tab in the sidebar. If the tabs show only icons, hover to see the labels. Choose the folder that holds the project you want Claude Code to work in.

That is the full install for the desktop path. Claude Code is built into the app, so no extra package is required. The same session can later move to the terminal if you want.

![Laptop and monitor showing code on a desk](https://images.unsplash.com/photo-1545665277-5937489579f2?auto=format&fit=crop&w=800&q=80)

## Install the terminal version

Open a terminal. On macOS use Terminal. On Windows use PowerShell (prompt starts with `PS`) or CMD. On Linux use your usual shell.

Paste the native installer for your system and press Enter. The download shows no progress bar. Wait until the command finishes.

For macOS, Linux, or WSL:

```
curl -fsSL https://claude.ai/install.sh | bash
```

For Windows PowerShell:

```
irm https://claude.ai/install.ps1 | iex
```

For Windows CMD:

```
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Close the terminal and open a new one. Run:

```
claude --version
```

A version number confirms the install. The binary lands in `~/.local/bin` (or the Windows equivalent). If the shell cannot find `claude`, add that directory to your PATH and restart the terminal.

Alternative install methods exist. Homebrew (`brew install --cask claude-code`) and WinGet (`winget install Anthropic.ClaudeCode`) work but do not auto-update. The native installer updates itself in the background. npm remains available for environments that require it (Node 18+; avoid sudo).

## Sign in and open your first session

If you used the desktop app, you are already signed in. Skip to the next section.

In the terminal, change to your project folder and run `claude`. The first launch opens a browser window. Approve the login. SSO works when your organization uses it.

Other auth options exist for Console API keys, Amazon Bedrock, or Google Vertex AI. The paid Claude plan path is the most common for individuals.

Once the prompt appears, Claude Code can see the files in the current directory and its subfolders. Ask a question first before you request edits. Example: “What does the main entry point do?”

## Make one safe change

Describe a small, reversible task. Example: “Add a comment at the top of the main file that explains its purpose.” Review the diff Claude Code proposes. Accept only what you want.

Use the Plan mode when the change is larger. Claude Code outlines the steps and waits for approval before it edits files. The desktop app and the terminal both support this workflow.

After the edit, commit the change yourself or ask Claude Code to prepare the commit message. The tool does not push unless you tell it to.

![Dark desk with laptop showing code and a notebook](https://images.unsplash.com/photo-1794851171501-9bac87f30d30?auto=format&fit=crop&w=800&q=80)

## Tips for the first week

Run `/init` once inside a project you will revisit. It writes a CLAUDE.md file with build commands and conventions so later sessions start with context.

Keep the desktop app and the terminal install on the same account. You can move between them without re-authenticating.

If the `claude` command is missing after a native install, the PATH update is the usual fix. Anthropic’s troubleshooting page lists the exact export line for each shell.

For parallel work across repositories, see the guide to Claude Code projects and cloud threads on this site.

## Sources

- Anthropic Claude Code Quickstart and Setup docs (code.claude.com)
- Claude Help Center: Your first day in Claude Code
- Claude Code desktop quickstart
- Official Claude channel video: Installing Claude Code

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0kILa02vKuI"
    title="Installing Claude Code"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Claude Code is ready once the Code tab opens or the terminal prompt appears. Start with a question in a project you already know. The first edit confirms the setup works.
