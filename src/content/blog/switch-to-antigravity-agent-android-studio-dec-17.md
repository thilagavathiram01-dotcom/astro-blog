---
title: "Switch to Antigravity Agent in Android Studio Before Dec 17"
description: "Step-by-step guide to switch from Gemini to the Antigravity agent in Android Studio before the Dec 17 2026 cutoff."
pubDate: 2026-12-15T19:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "how-to", "developer", "gemini"]
noindex: false
---

Android developers using the built-in Gemini agent in Android Studio face a hard deadline. After December 17, 2026, Gemini disappears from the Model Provider settings for the built-in agent. Google is moving users to the Antigravity agent for continued access to the latest Gemini models and higher quota.

This change was announced in the December 9 Android Developers Blog post about Views-to-Compose migration and confirmed on the official get-started page. The built-in agent continues to work with local models such as Gemma. Teams that rely on cloud Gemini need to act before the cutoff.

If you have not already switched, follow the steps below. The process takes only a few minutes once Android Studio is updated.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Why the Switch Matters

Google’s Antigravity agent gives Android Studio users access to newer Gemini models, including variants such as Gemini Flash 3.8, along with increased usage quota. It also integrates cleanly with Bring Your Own Agent support that has been rolling out since Rabbit 2.

The built-in agent’s Gemini provider is being removed. After the date, any project still pointed at that provider loses cloud model access. Local models remain available, but most teams that currently use Gemini will want the Antigravity path.

You can still add other agents (Claude, Codex, and others) through the same Agents settings. Antigravity is the recommended Google-supported route for Gemini continuity.

## Update Android Studio First

Make sure you are on a recent build. Rabbit 3 is the current stable channel that includes the migration tools and full agent support.

1. Open Android Studio.
2. On Windows or Linux choose **Help > Check for Updates**. On macOS choose **Android Studio > Check for Updates**.
3. Select the Stable channel if you prefer production builds, or Beta if you want the absolute latest preview features.
4. Accept the update and restart.

Confirm the version in **Help > About** (or **Android Studio > About**). You want a build that supports the Agents tool window and the Antigravity marketplace entry.

## Open the Agent Tool Window

The switch happens inside the Agent panel.

1. Open or create an Android project.
2. Click the **Agent** icon in the tool window bar, or go to **View > Tool Windows > Agent**.
3. Look for the agent picker drop-down at the top of the panel. It currently lists the Built-in Agent and any others you have already added.

If the panel is empty, click the gear or “Configure Agents” link to open the full settings.

## Select and Sign In to Antigravity

1. In the agent picker, choose **Google Antigravity**. Android Studio installs the agent if it is not already present.
2. You can also reach the same list from **Settings > Tools > AI > Agents** and the Marketplace tab.
3. Sign in when prompted. Acceptable credentials include:
   - Any Google Account (free Antigravity tier included)
   - Gemini Enterprise license
   - Enterprise Agent platform credentials
   - Gemini API key for pay-per-token usage

Once signed in, the model and thinking-level pickers appear under the prompt box. You are now running on Antigravity.

![Laptop displaying code on a desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)

## Configure Permissions and .aiexclude

Antigravity uses its own allow/deny permission rules rather than the classic `.aiexclude` file that the built-in agent respected. Review these rules before your first session on a client repository.

Open the agent settings or the Antigravity permission dialog and restrict file access if your team has source-code policies. The official Antigravity Android Studio extension docs note that `.aiexclude` is not applied by the agent’s built-in tools.

You can still keep a local model on the built-in agent for offline or restricted work. Switch between agents at any time from the same picker.

## Test a Simple Prompt

After the switch, verify the connection:

1. Type a short prompt such as “Explain the current module’s Gradle dependencies.”
2. Confirm that a Gemini model responds and that the response appears in the Agent window.
3. Check the model picker to see which Gemini variant is active.

If the response fails, re-check the sign-in status and internet connection. Enterprise users should confirm their Gemini Enterprise license is still valid.

## What Happens to Existing Conversations

Conversations started under the old Gemini provider are not automatically migrated. Start a fresh session after the switch. Progress from long agent tasks is saved with the conversation, so you can resume work inside the new agent once it is selected.

## Tips for a Smooth Transition

- Do the switch on a non-critical project first so you can confirm quota and model behavior.
- If your organization uses Gemini Code Assist, move the license to Gemini Enterprise before relying on Antigravity. Google has published a deprecation schedule for Code Assist.
- Keep a local Gemma model configured on the built-in agent as a fallback for offline days.
- After December 17 the Gemini entry will simply be gone from Model Providers. There is no grace period once the date passes.
- Pair the new agent with the Views-to-Compose migration tool if you are still converting XML layouts. The migration runs on whichever agent you have selected.

## Conclusion

Switching to the Antigravity agent before December 17 keeps your Android Studio Gemini access intact and unlocks newer models plus higher quota. The steps are straightforward: update the IDE, open the Agent window, select Google Antigravity, and sign in. Review permission rules for any sensitive repositories, then test with a short prompt.

For related guidance on migrating existing Views UI, see our earlier post on [Android Studio Rabbit 3 Views-to-Compose journeys](/blog/android-studio-rabbit-3-views-compose-migration-journeys-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1rwOVPybnDc"
    title="Use any coding agent directly in Android Studio"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: Migrate your Views UI to Jetpack Compose with Android Studio (9 December 2026)
- Get started with AI in Android Studio (official documentation, updated December 2026)
- Android Developers Blog: Build your way: Use any AI agent of your choice in Android Studio
- Google Antigravity docs: Android Studio IDE extension
