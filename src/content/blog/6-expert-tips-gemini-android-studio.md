---
title: "6 Expert Tips for Using Gemini in Android Studio"
description: "Practical tips from Google engineers on using Gemini Agent mode, New Project Assistant, docs tools, and rules in Android Studio for better apps."
pubDate: 2026-12-26T13:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "gemini", "tutorials", "how-to", "developer", "ai-tools"]
noindex: false
---

Android developers now have Gemini built into Android Studio. Google engineers shared practical ways to get better results from the agent, the New Project Assistant, and the documentation tools. These tips come from the official Android Developers Blog post on supercharging development with Gemini.

The guidance focuses on setting clear boundaries, using official documentation, and iterating with the emulator. Applying them reduces wasted prompts and produces code that matches current Android practices.

## Start projects with the New Project Assistant

The New Project Assistant sits inside the New Project wizard in recent Canary builds. You describe the app in plain language and optionally upload design mockups. Gemini generates the scaffolding, architecture, and Jetpack Compose layouts.

It deploys the build to the Android Emulator and walks through the screens to check that the rendered UI matches the description. After the initial generation you switch to Agent Mode to refine features.

Add your own AI Studio API key so the assistant uses newer models such as Gemini 3.1 Pro or 3.0 Flash. The key also lets the system use image generation to improve visual fidelity of the UI.

![Android developer working on a laptop with code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Give the agent intentional context

Agent quality depends on the boundaries you set. Do not ask it simply to “fix this code.” State exactly what you want changed and what must stay the same.

List the libraries, architecture pattern, and design system the project already uses. Mention things the agent should not invent, such as new dependency versions or XML layouts when the app is Compose-only.

You can place these rules in two places. Android Studio settings let you define global rules that Gemini follows on every action. You can also add an Agents.md file in the project root with bullet-point instructions for architecture, preferred APIs, and review criteria.

## Pull official documentation into Agent mode

Models still invent APIs for new or niche libraries. Android Studio gives the agent two tools that search and fetch official Android documentation.

When you prompt the agent, add a line that tells it to search the docs or check the official documentation for the API you need. The tools pull the current guidance so the generated code matches the latest platform APIs instead of training-data versions.

This step is especially useful when you introduce CameraX, MediaPipe, or newer Compose APIs that the base model has seen less often.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UqSeno_HPQs"
    title="How to use Gemini in Android Studio Agent to improve your code"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Iterate with the emulator and Agent Mode

After the New Project Assistant creates the initial app, open Agent Mode. Describe the next change, then let the agent deploy to the emulator and walk through the flow. You stay in the loop to approve or correct each step.

The combination keeps the visual result aligned with the prompt. If a screen does not match the mockup or the described behavior, you point the agent at the mismatch and ask it to adjust only that part.

## Use rules and Agents.md for consistent style

Teams that share a codebase benefit from a short Agents.md file. List the architecture (for example single-activity Compose with a specific navigation library), the design system tokens, and the test patterns the project follows.

The file loads automatically when the agent works on the project. You can also store frequent prompts in the Android Studio Prompt Library so common requests such as “review this Composable for recomposition issues” appear in the right-click menu.

These two mechanisms keep output consistent across sessions and across different developers.

![Green Android robot figure next to a search bar](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Add an API key for newer models

The default model works for many tasks. Supplying an AI Studio API key unlocks newer Gemini models that handle longer agentic workflows better. The same key enables image-generation assistance inside the New Project flow so the generated UI more closely matches uploaded mockups.

You add the key once in Android Studio settings. The assistant then prefers the stronger models for project creation and multi-step edits.

For related setup details see our guide on [adding your Gemini API key in Android Studio](/blog/gemini-android-studio-api-key/).

## Conclusion

Gemini in Android Studio produces usable code when you give it clear boundaries, official documentation access, and an iteration loop with the emulator. The six practices above come directly from Google’s guidance: use the New Project Assistant, supply intentional context, call the docs tools, iterate on the emulator, codify rules in Agents.md or settings, and add an API key for stronger models.

Start with one existing screen or a small new feature. Apply the context and documentation tips on the next prompt. The difference in output quality appears after a few cycles.

Sources:
- Android Developers Blog: Supercharge your Android development with 6 expert tips for Gemini in Android Studio
- Android Developers: Create a new project with AI
- Android Developers: Gemini in Android Studio features
