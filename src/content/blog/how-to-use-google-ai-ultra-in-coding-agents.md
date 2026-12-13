---
title: "How to Use Google AI Ultra in Coding Agents"
description: "Connect your personal Google AI Ultra plan to OpenCode, Amp, and other agents for Gemini 4 access during the pilot through January 9, 2027."
pubDate: 2026-12-13T17:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "developer"]
noindex: false
---

Google AI Ultra subscribers can now run Gemini 4 models inside selected third-party coding agents. The pilot, announced on December 9, 2026, gives eligible users a separate monthly allowance that does not touch limits in Google Antigravity, the Gemini app, or Google AI Studio. It runs through January 9, 2027.

This guide covers eligibility, the seven supported apps, the connection steps, available models, and important limits.

## Who Can Use the Pilot

Only personal Google AI Ultra plans on a personal @gmail.com account qualify. Individual subscribers and paying family plan managers are eligible. Shared family group members, Google AI Pro, Google AI Plus, Workspace, Education, and Google AI Ultra for Business accounts are not eligible during the pilot.

If your account does not qualify, connect a paid Gemini API key instead. The connection grants inference-only access. It does not open Gmail, Drive, Gemini chats, or your API keys.

![Developer working on a laptop with code on the screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Eligible Coding Agents

The officially listed apps are:

- Amp (ampcode.com)
- fx from Vercel (fx.sh)
- Hermes Agent (hermesagent.com)
- omp (stencil.so)
- OpenClaw (openclaw.ai)
- OpenCode (opencode.ai)
- Pi (pi.dev)

Only connect through the built-in “Google AI Ultra plan” option in these apps. Unofficial plugins or other tools may cause loss of access. Google Antigravity remains the primary place for heavy coding with the highest weekly limits.

## How to Connect Your Plan

1. Open the model provider settings in an eligible coding agent.
2. Select **Google AI Ultra plan**. Some CLI tools show “Sign in with Google (AI Ultra)” or “Continue with Google.”
3. Your system browser opens. Choose the personal Google Account linked to your Ultra plan.
4. Confirm the consent screen shows the partner app’s name and logo, then select **Connect**.
5. Return to the app and pick a Gemini 4 model.

The session binds to the machine where you start setup. On a remote machine, forward the callback port or paste the local callback URL into the terminal.

You can disconnect anytime in the app’s settings or at myaccount.google.com/connections.

## Available Models

Connecting unlocks four models that share one monthly third-party allowance:

- **Gemini 4 Neon** (`gemini-4-neon`): Deep reasoning with fast end-to-end completion for software engineering and science.
- **Gemini 4 Carbon** (`gemini-4-carbon`): Most capable model for long-horizon projects, deep debugging, and complex research.
- **Gemini 4 Hydrogen** (`gemini-4-hydrogen`): Speed and efficiency for everyday interactive coding.
- **Gemini 3.5 Flash-Lite** (`gemini-3.5-flash-lite`): Low-latency performance for fast searches and lightweight tasks.

Larger reasoning models consume the allowance faster. Use Hydrogen or Flash-Lite for routine work. Eligible apps can show remaining quota via a `/usage` or `/status` command or an in-app indicator.

![Close-up of code on a computer monitor](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Key Limits and Data Handling

The allowance is separate and does not affect your core Google AI limits. Google has not published the exact size. When it runs out, connect a Gemini API key to continue. You can also claim monthly API credits included with your Ultra plan in AI Studio.

Requests follow the Gemini API Additional Terms of Service for Unpaid Services. Prompts, code context, and responses may be logged and used to improve Google products. Do not send confidential or commercial enterprise code with a personal Ultra plan.

Features that require a Gemini API key (Google Search grounding, Deep Research, File Search, image generation, TTS) are not available through the plan connection.

The pilot ends January 9, 2027. Supported apps, models, and limits may change. Google says it may extend the pilot based on feedback.

## Tips for Best Results

Start with a short, read-only task after connecting to confirm the setup works. Check the consent screen carefully for the correct app name. Prefer Hydrogen for day-to-day edits to stretch the shared allowance. Keep proprietary work on a paid API key or inside Google Antigravity.

If you already use the Gemini agent for work, the same principles of clear prompts and source control apply here. See our guide on [getting started with the Gemini agent for work](/blog/gemini-agent-work-guide/).

Test the connection on a small public repository first. Ask the agent to summarize a README or list the test commands without making changes. This verifies that inference works and that the model responds correctly under your Ultra plan.

Monitor usage early. Because the allowance is shared across all seven apps and all four models, switching between tools does not give you a fresh pool. Larger models such as Carbon will deplete it faster than Hydrogen or Flash-Lite. Check the app’s usage display after a few sessions so you know how much remains.

For remote or containerized setups, complete the browser consent on the same machine where the agent runs, or use SSH port forwarding so the callback reaches the correct terminal. Saving credentials on one machine and copying them to another does not work.

## Conclusion

The pilot lets personal Google AI Ultra subscribers try Gemini 4 inside OpenCode, Amp, and five other coding agents without touching their main quotas. Follow the official connection path, respect the eligibility rules, and treat the allowance as a trial pool. For the heaviest daily coding, Google Antigravity still offers the deepest integration and highest limits.

## Sources

- Google Blog: Try your Google AI Ultra plan in eligible coding agents (December 9, 2026) — https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- Google AI Studio: Use your Google AI Ultra plan in eligible coding agents — https://aistudio.google.com/docs/google-ai-plan-in-other-apps
- Related: [How to Get Started with the Gemini Agent for Work](/blog/gemini-agent-work-guide/)
