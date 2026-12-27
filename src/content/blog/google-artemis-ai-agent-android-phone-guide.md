---
title: "Give Your AI Coding Agent an Android Phone with Artemis"
description: "Install Google's open-source Artemis so Claude Code, Codex, or Antigravity can drive a real Android phone or emulator for testing via MCP."
pubDate: 2026-12-27T16:30:00
heroImage: "https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "how-to", "developer"]
noindex: false
---

AI coding agents write solid Android code, yet they stop at the emulator or a headless browser. Google’s open-source Artemis project closes that gap. It lets agents such as Claude Code, Codex, Antigravity, Cursor, and Windsurf observe a real phone screen, tap, type, swipe, and collect Logcat plus screenshots through a native Model Context Protocol (MCP) server.

Artemis (Apache-2.0) runs on your machine, talks to a device or emulator over ADB, and uses a multimodal model to decide the next action. The README reports 99%+ task completion on Google Research’s AndroidWorld benchmark of more than 100 multi-step tasks. Teams use it for end-to-end test flows, bug reproduction, and exploratory checks without writing brittle selectors.

## What Artemis actually does

Artemis turns a plain-English instruction into a sequence of device actions. It reads the accessibility tree when available and falls back to visual and coordinate targeting for custom UIs. Two profiles exist:

- **Flash** runs a tight observe-and-act loop, typically 3–5 seconds per step. Use it for straightforward navigation and data checks.
- **Pro** adds planning, pre-action safety checks, and verification. Steps take longer (roughly 15–40 seconds) but survive long-horizon tasks and produce structured reports.

The project ships a web console (live mirroring and execution replay), a CLI, a Python SDK for pytest/CI, and the MCP server that coding agents call.

![Hand holding smartphone displaying lines of code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Prerequisites

You need:

- An Android phone with USB debugging enabled (or an emulator).
- Python 3.12 or newer and the `uv` tool.
- A multimodal model API key (Gemini, Claude, GPT-4o, or Qwen-VL are supported). The key stays on your machine.
- Optional but recommended: an AI IDE that speaks MCP (Claude Code, Codex, Antigravity, Cursor, Windsurf, etc.).

Never point Artemis at a production account or real payment flows. Use a test device and test accounts.

## Install and start Artemis

Clone the repository and run the one-click script. It detects and installs ADB, scrcpy, FFmpeg, and Python dependencies, then opens the local console.

**macOS / Linux:**

```bash
git clone https://github.com/google/artemis.git && cd artemis
./start.sh
```

**Windows PowerShell:**

```powershell
git clone https://github.com/google/artemis.git
cd artemis
.\start.bat
```

The console opens at `http://localhost:8000` with a device connection wizard, live screen mirroring, a prompt sandbox, and execution replays. You can also drive it directly from the terminal:

```bash
uv run artemis run "Open Settings, find Battery and tell me the current level" --profile flash
```

During first launch the script offers to install the MCP server and the Artemis Mobile Testing Mindset rules into detected IDEs.

## Wire Artemis into your coding agent via MCP

The MCP server exposes tools such as `mobile_run_task`, `mobile_manage_task`, `mobile_get_device_state`, `mobile_inspect_trace`, and `mobile_diagnose`. One command configures the clients it finds:

```bash
uv run artemis mcp --install all
```

Or target a single client:

```bash
uv run artemis mcp --install antigravity
# or claude-code, codex, cursor, windsurf, etc.
```

After installation, restart your IDE. You can now ask the agent to build an APK, install it, open a login screen with a test account, dismiss unexpected dialogs, and return screenshots plus Logcat—all in one prompt. The rules file encourages active exploration, Flash-versus-Pro routing, and latency compensation so the agent behaves more like a careful mobile tester.

![Smartphone showing an AI chat interface](https://images.unsplash.com/photo-1788835363012-bcac6ca7a8f7?auto=format&fit=crop&w=800&q=80)

## Practical workflow example

1. Connect a device and confirm it appears in the Artemis console.
2. In your IDE, prompt: “Build the current changes, install the APK on the connected device, log in with the test account, and check whether the settings screen shows the new dark-mode toggle. Capture screenshots of any errors.”
3. Artemis (via MCP) drives the phone. Flash is usually enough for this path; switch to Pro if the flow is long or flaky.
4. Review the returned screenshots and Logcat. Iterate on the code and re-run.

This pattern pairs well with Android CLI skills for Compose preview rendering or APK analysis. See our guide on [analyzing APKs and rendering Compose previews with Android CLI](/blog/analyze-apk-render-compose-previews-android-cli/).

## Tips for reliable results

- Prefer Flash for deterministic screens and Pro when the agent must plan or recover from blocked actions.
- Keep the device unlocked and on a stable USB connection (or use wireless debugging once paired).
- The accessibility helper APK is installed automatically; UIAutomator is the fallback.
- Model choice matters. Stronger vision models improve targeting on dense or custom UIs.
- Watch costs: every step calls a multimodal model. Start with short tasks.
- Combine with existing Android CLI workflows for traces, heap dumps, or Crashlytics signals when you need deeper diagnostics.

## Limitations to keep in mind

Artemis is Android-only today. The 99%+ AndroidWorld figure is a self-reported result on a controlled benchmark; real apps with heavy animations, network flakiness, or permission dialogs can still fail. Security boundaries are yours to enforce—full ADB and accessibility access means an agent can do almost anything the device allows. Review the open-source code and run it only on test hardware.

## Conclusion

Artemis removes the last blind spot for AI coding agents working on Android. Once the MCP server is installed, your agent can treat a physical phone the way it already treats a browser or terminal: observe, act, verify, and report. Clone the repository, run the start script, connect a device, and give your agent a concrete test task. The combination of natural-language control, Flash/Pro profiles, and IDE integration makes end-to-end mobile verification practical instead of manual.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/BmasCpdRlfs"
    title="Google's ARTEMIS Can Run Your Phone Without You Touching It"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [google/artemis on GitHub](https://github.com/google/artemis) (official repository and README)
- AndroidWorld benchmark (Google Research)
