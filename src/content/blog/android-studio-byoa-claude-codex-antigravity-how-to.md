---
title: "How to Use Claude, Codex & Antigravity in Android Studio"
description: "Complete setup guide for Bring Your Own Agent in Android Studio Rabbit 2. Connect Claude Agent, Codex, and Antigravity step by step."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

Android Studio Rabbit 2 (stable since 28 October 2026) lets you run the coding agent you already pay for inside the IDE. Bring Your Own Agent (BYOA) connects Claude Agent, OpenAI Codex, Google Antigravity, and over 40 other ACP-compliant agents through the open Agent Client Protocol. The agent receives the project graph, build diagnostics, Compose previews, emulator controls, and official Android skills.

This guide walks through setup for the three default agents, what each one receives, and practical habits that keep the results usable.

## What BYOA actually gives the agent

Android Studio injects structured project data instead of forcing the agent to reconstruct everything from raw files. The agent gets:

- Full project graph and symbol resolution
- Build diagnostics and Gradle status
- Emulator control and Logcat
- Jetpack Compose Preview rendering
- Android SDK tools and shell access
- Official Android skills and the Knowledge Base

It can read, write, and edit files, run tests, execute shell commands, and pause for approval on riskier actions. This cuts token use because the agent pulls only the files it needs.

![Laptop and phone workspace for Android development](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Update to Android Studio Rabbit 2

Download the latest stable Android Studio from the official site. Rabbit 2 (version 2026.2.2) includes BYOA as a stable feature, so no Canary channel is required.

Open an existing project. Open the Agent tool window from the right side or via View > Tool Windows > Agent.

## Connect Claude Agent

1. In the Agent window, open the agents dropdown.
2. Select Claude Agent (ACP wrapper for Anthropic’s Claude).
3. Sign in with your Anthropic account or paste an API key.
4. Confirm the connection. The agent immediately receives project context.

Claude Agent works well for longer reasoning tasks and multi-step refactors. It follows the same subscription or API-key model you already use outside the IDE. Switch to another agent if you hit a quota limit mid-session.

## Connect OpenAI Codex

1. Open the agents dropdown in the Agent window.
2. Choose Codex (ACP adapter for OpenAI’s coding assistant).
3. Authenticate with your OpenAI account or API key.
4. Start a prompt. Codex receives the same project graph, diagnostics, and emulator access as the other agents.

Codex tends to produce clean, structured edits. Use it for targeted changes such as updating a Compose screen or fixing a specific Gradle warning. You can install additional ACP agents later under Settings > Tools > AI > Agents.

## Connect Google Antigravity

1. Select Google Antigravity from the agents dropdown.
2. Sign in with a Google account, Google AI Pro or Ultra plan, Gemini Enterprise license, Enterprise Agent platform, or Gemini API key.
3. The agent gains access to the latest Gemini models (including Gemini 3.8 Flash and newer) plus higher usage quota.

Google continues to recommend Antigravity for the best Gemini experience inside Android Studio. The built-in Gemini agent remains available at no extra charge for basic use. Enterprise users keep the same Google Cloud security and privacy controls either way.

![Developer reviewing code on dual screens during an Android session](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Run a bounded first task

Start small so you can review the output carefully.

1. Open a module that needs a limited change (for example, making a Compose screen adaptive for foldables).
2. In the Agent chat, write a clear prompt: “Use the adaptive layout skill. Update only the settings screen. Keep the existing theme and do not touch the navigation graph.”
3. Review any plan the agent offers.
4. Accept the changes, then open the Compose preview and launch the emulator to verify.
5. Check Logcat if the agent runs the app.

The agent can invoke installed skills with the @ mention. Official skills cover XML-to-Compose migration, AGP upgrades, adaptive layouts, CameraX, and more. See the related guide on [using Android CLI and official skills with any agent](/blog/android-cli-skills-any-agent/) for details on installing and managing those skills.

## Tips that improve results

- Name the exact module and define “done” in every prompt.
- Review diffs before accepting. Rabbit 2’s Change Review feature groups related changes and suggests fixes.
- Use the emulator for visual checks. The agent can control it and read Logcat, so ask it to verify the change.
- Switch agents when one struggles with a particular library. Claude often handles long reasoning well; Codex is strong for structured edits; Antigravity gives the latest Gemini models.
- Keep skills updated. Patterns change with new Android releases and library versions.
- Approve shell commands and large edits only when needed. Permissions are granular.

You can install multiple agents and switch between them in the same session. Pricing follows each provider’s plan; Android Studio’s own built-in agent stays free.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/EeXse_cdbKk"
    title="Use Your Own AI Agent in Android Studio! BYOA Setup & Demo (2026)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related Rabbit 2 features that work with BYOA

Rabbit 2 also adds a Skills Manager (open from the Agent panel three-dot menu, by typing @ in chat, or via Settings > Tools > AI > Skills Manager), AI Change Review, LeakCanary integration with the agent, and stable XR Emulators. These tools work with both the built-in agent and any BYOA agent you connect.

For a broader overview of the Rabbit 2 release, see the [Bring Your Own Agent in Android Studio Rabbit 2 Guide](/blog/android-studio-rabbit-2-bring-your-own-agent-guide/).

## Conclusion

Bring Your Own Agent removes the friction of moving context between a terminal agent and the IDE. Connect Claude Agent, Codex, or Antigravity with your existing subscription, give it a clear bounded task, and review the result inside Android Studio. Combined with official Android skills, the setup keeps generated code aligned with current platform recommendations.

Start with a small change in an existing project. Once the workflow feels reliable, expand to larger refactors.

## Sources

- [Your favorite agents are now integrated in Android Studio](https://developer.android.com/blog/posts/ai-agents-android-studio-integration) — Android Developers Blog
- [Build your way: Use any AI agent of your choice in Android Studio](https://developer.android.com/blog/posts/build-your-way-use-any-ai-agent-of-your-choice-in-android-studio) — Android Developers Blog
- [Android Studio Rabbit 2 release notes](https://developer.android.com/studio/releases) — Android Developers
- [Overview of Android skills](https://developer.android.com/tools/agents/android-skills) — Android Developers
- [Use Your Own AI Agent in Android Studio! BYOA Setup & Demo](https://www.youtube.com/watch?v=EeXse_cdbKk) — YouTube
