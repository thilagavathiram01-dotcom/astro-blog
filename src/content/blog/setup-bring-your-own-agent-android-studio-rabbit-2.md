---
title: "Set Up Bring Your Own Agent in Android Studio Rabbit 2"
description: "Connect Claude Agent, Codex or Antigravity to Android Studio Rabbit 2 with Bring Your Own Agent and the Agent Client Protocol for faster builds."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

Android developers no longer need to stay locked to one AI coding agent. Android Studio Rabbit 2, which reached the stable channel on 28 October 2026, adds Bring Your Own Agent (BYOA). The feature lets you run Claude Agent, OpenAI Codex, Google Antigravity or any of more than 40 Agent Client Protocol (ACP) agents inside the IDE.

You keep the plan you already pay for. The built-in Gemini agent stays free. Agents receive the project graph, build diagnostics, emulator controls and other IDE tools. That reduces context switching and can cut token use on tasks that need real project knowledge.

This guide shows the exact steps from the Android Developers documentation.

![Developer working on a laptop with code on the screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What Bring Your Own Agent gives you

BYOA uses the open Agent Client Protocol. Any ACP-compliant agent can plug in. Google lists Claude Agent, Codex and Antigravity as the three defaults that appear in the agent window. You can add more from the registry.

Connected agents gain direct access to:

- The full project graph, modules and dependencies
- Build diagnostics and Android SDK tools
- Terminal and shell execution
- Emulator management and Logcat

Android Studio Rabbit 2 also ships a skills manager. You can discover, install and remove Android skills that give agents procedural guidance for tasks such as Compose performance or permissions. Change Review helps you inspect agent edits before you commit. LeakCanary integration lets the agent read leak reports and suggest fixes without leaving the IDE.

If you already use Android CLI for device streaming or Compose previews, the same agents can benefit from those tools outside the IDE. See our guide on [agentic real-device testing with Android CLI skills](/blog/agentic-real-device-testing-android-cli-skills/) for related workflows.

## Update to Android Studio Rabbit 2

Open Android Studio. Choose Help > Check for updates (or Android Studio > Check for updates on macOS). Install the stable Rabbit 2 release (version 2026.2.2 or later patches). Rabbit 2 works with Android Gradle plugin versions 7.1 through 9.5.

Cloud services and AI features require a recent stable or major release from the previous 10 months. Older versions lose those integrations.

After the update, restart the IDE and open your project.

![Laptop and code on a developer desk](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Connect an agent

1. Open the agent tool window. Look for the agent icon in the tool window bar.
2. Select one of the default agents: Claude Agent, Codex or Antigravity.
3. Sign in with your personal or enterprise account, or paste an API key when prompted.
4. For other agents, go to File (or Android Studio on macOS) > Settings > Tools > AI > Agents. Browse the registry, install the agent you need and authenticate.

You can install several agents and switch between them. The built-in agent remains available at no extra charge even after you connect others.

Google Antigravity sign-in also unlocks the latest Gemini models. Claude Agent uses your Anthropic subscription. Codex uses your OpenAI or ChatGPT plan.

## Run your first task

Start with a low-risk request. Ask the agent to summarise the module structure or list the main Compose screens. Review the plan it produces before you approve any file changes.

Once you trust the setup, give it a concrete task such as adding a new screen or fixing a build error. The agent can run the build, read the diagnostics and, if needed, launch the emulator to verify the result.

Use the skills manager to install Android skills that match your work. Invoke them with the @ symbol in the chat when the agent supports it. After the agent edits files, open Change Review to walk through the grouped diffs and apply recommended fixes.

## Tips for reliable results

- Keep the agent’s permissions limited at first. Review every change before you commit.
- Prefer short, specific prompts. Long open-ended requests tend to produce broader edits that need more review.
- Combine BYOA with Android skills for tasks that have known best practices, such as adaptive layouts or Glance widgets.
- If an agent fails to see a recent build error, run a clean build yourself and paste the key diagnostic lines.
- Enterprise teams can use admin policies to control which agents and skills are allowed.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Z1Kq_frLSOc"
    title="Android Studio Now Runs Claude Code, Codex and Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Common questions

**Does the built-in agent still work?** Yes. It remains free and available alongside any agents you connect.

**Can I use agents from the command line?** Yes. Official Android plugins exist for Claude Code, Codex and Antigravity. They add Compose preview rendering and device interaction.

**What if my preferred agent is missing?** Check the registry under Settings > Tools > AI > Agents. Only ACP-compliant agents appear. Contact the agent provider if it is not listed.

## Conclusion

Android Studio Rabbit 2 removes the single-agent limit. You connect the coding agent you already use, give it the project graph and IDE tools, and keep the built-in option free. Update to the stable release, authenticate once, and start with a small task. The combination of BYOA, skills and Change Review gives you more control over how AI helps you ship Android apps.

## Sources

- Android Developers Blog: Agentic and Flexible: A next era of Android development (28 October 2026)
- Android Studio release notes: Bring Your Own Agent section
- Android Developers documentation on Android Studio Rabbit 2
