---
title: "How to Run Gemma 4 Locally in Android Studio Quail 4"
description: "Learn how to set up Gemma 4 for offline AI coding in Android Studio Quail 4. Private agentic tool-calling with no token limits or cloud uploads."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer", "productivity"]
noindex: false
---

Android Studio Quail 4 brings native Gemma 4 support so you can run a capable open model for coding assistance entirely on your machine. Your source code stays local. You skip token quotas and cloud round-trips. This guide shows the exact steps to enable it and put the agent to work.

Google announced the stable Quail 4 release on 1 September 2026. The update adds one-click Gemma 4 downloads, a bundled inference engine, and agentic tool-calling that works offline. Developers who previously needed third-party tools such as Ollama can now stay inside the IDE.

![Developer typing code on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## What Gemma 4 adds in Android Studio

Gemma 4 is Google’s most powerful open model. In Quail 4 it runs with a lightweight inference engine built into the IDE. The model supports native agentic tool-calling, so the agent can plan and execute multi-file changes without leaving your laptop.

Key benefits include:

- Source code never leaves the local machine.
- No token quota limits during long sessions.
- Complex refactoring plans run completely offline once the model is downloaded.
- Automatic download, verification, and updates handled by Android Studio.

The IDE also ships with 23 curated Android skills. These modular instruction sets guide the agent through Android-specific workflows such as AGP upgrades, Navigation 3 migrations, Adaptive layouts, and Profiler analysis. The agent selects relevant skills from your prompt automatically.

You can still use cloud Gemini models when you need them. Local Gemma 4 simply gives you a private option that works without an internet connection after the initial download.

## System requirements

The smallest Gemma 4 models run on machines with 12 GB of RAM. Machines with 32 GB or more deliver the best performance. Storage needs vary by model size. Official guidance points to the hardware requirements page for exact figures on each variant.

Confirm your machine meets the minimum before you start a download. Larger models improve reasoning quality for multi-step agent tasks. If your laptop sits near the 12 GB floor, start with the smallest available model and upgrade later if needed.

## Step-by-step: enable Gemma 4

Follow these steps in Android Studio Quail 4 Stable.

1. Update to Android Studio Quail 4. Open Help and choose Check for Updates, or download the stable channel from the official Android Studio page.
2. Open Settings (or Preferences on macOS). Navigate to Tools > AI > Model Providers > Gemma.
3. Select the model size you want. Android Studio downloads the weights, verifies them, and stores them locally.
4. Alternatively, open the Agent tool window and use the model selector dropdown. Choose Gemma and pick the model to download.
5. Wait for the download and verification to finish. The status appears in the Model Providers panel.
6. Switch the Agent to the Gemma model. Your next prompts now run locally.

Once the model is installed, you can work offline. The inference engine stays inside the IDE, so you do not manage a separate server process.

![Laptop and phone showing coding software](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Use the agent for real coding tasks

Open the Agent tool window (star icon in the toolbar). Confirm Gemma is selected. Then give it a concrete task.

Example prompts that work well with local Gemma 4:

- “Refactor this Activity into a Compose screen using Navigation 3 and keep the existing ViewModel logic.”
- “Add a Room database for the user table and generate the DAO plus repository following current Android guidelines.”
- “Profile the app for memory leaks and suggest fixes based on the Android Profiler skill.”

The agent can plan multi-file changes, call tools, and apply edits. Because the model supports native tool-calling, it handles the loop of reasoning, tool use, and code modification without sending your project to a remote service.

Parallel chats remain available. You can run one conversation with Gemma for a local refactor while another chat uses a cloud model for research. Status indicators in the Recent Chats panel show when a background agent finishes or needs input.

For broader Gemini tips that complement local models, see our earlier guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/lKqh34XT7Q8"
    title="What’s new: Android Studio Quail releases"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

Keep prompts specific. Name the files, the target architecture, and any constraints. The bundled Android skills activate more reliably when your request matches their domain (build upgrades, navigation, adaptive UI, profiling).

Review the Summary of Changes tab before you accept edits. The consolidated diff makes it easy to scan multi-file output. Hyperlinked symbols in responses let you jump straight to the relevant class or method.

If a task exceeds what the local model handles well, switch back to a cloud Gemini model for that conversation. You can also create custom skills for team-specific workflows and load them alongside the bundled ones.

Monitor RAM usage on lower-spec machines. Closing other heavy applications improves inference speed. After the first download, subsequent updates happen automatically when you check for model updates in Settings.

## Conclusion

Android Studio Quail 4 makes local AI coding practical. Gemma 4 runs with a bundled engine, supports agentic tool-calling, and keeps your code private. The one-click setup and preloaded Android skills remove most of the configuration friction that previously kept developers on cloud-only workflows.

Update to Quail 4, download a Gemma model that fits your hardware, and start with a focused refactoring task. The combination of offline capability and Android-specific skills gives you a reliable assistant that works even when you are on a plane or behind a strict network policy.

## Sources

- [Leverage Android skills and Gemma 4 in Android Studio Quail 4](https://android-developers.googleblog.com/2026/09/leverage-gemma-4-android-studio-quail.html) — Android Developers Blog, 1 September 2026
- [Use a local model](https://developer.android.com/studio/gemini/use-a-local-model) — Android Developers documentation
- [What’s new: Android Studio Quail releases](https://www.youtube.com/watch?v=lKqh34XT7Q8) — Android Developers YouTube, September 2026
- [Android Studio Quail 4 release notes](https://developer.android.com/studio/releases/past-releases/as-quail-4-release-notes) — Android Developers
