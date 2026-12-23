---
title: "How to Secure AI Agents with Real-Time Oversight"
description: "Practical guide to Google's security oversight agent that inspects AI agent actions before they run, cutting prompt injection risks."
pubDate: 2026-12-23T11:30:00
heroImage: "https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "security", "developer", "tutorials"]
noindex: false
---

Autonomous AI agents now run commands, browse the web, and edit files on their own. That power creates a new risk: hidden instructions in a web page or document can trick the agent into leaking data or running harmful code. Google DeepMind addressed this on 21 December 2026 with a security oversight agent that checks actions before they execute.

This guide explains how the system works, what the results show, and how developers can apply the same ideas when building agents. It draws only from DeepMind’s official post and white paper.

## Why agents need action-level checks

Chatbots mostly generate text. Agents take real steps: they call tools, open links, and modify files. An attacker can place malicious instructions inside ordinary content the agent reads. This is indirect prompt injection.

Static rules catch known patterns but struggle with open-ended tasks. A pure AI monitor can be tricked itself or lose context over long workflows. DeepMind’s approach combines both: rule-based code handles most decisions, while AI reasoning is used only when needed. The oversight agent sits at the tool-call boundary and returns one of three outcomes: allow, ask for approval, or deny.

It already protects tens of millions of live internal developer actions at Google. An initial rollout has begun for individuals in Google Antigravity’s Auto mode (starting with running commands and accessing web links) and for code execution in the Gemini app.

![Abstract digital network representing secure AI systems](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How the hybrid oversight works

The system makes the majority of decisions in code for speed and reliability. Routine developer actions settle in under a millisecond. When the rules cannot decide, it selectively invokes an AI model for targeted reasoning.

Additional capabilities include:

- Calls to Google tools such as Open Source Insights to block known malicious packages before they run.
- A session-scoped temporal knowledge graph that tracks which files came from untrusted sources and which earlier actions were denied. This helps catch multi-step attacks.
- Hard constraints that stop irreversible mistakes, such as deleting unsaved project files or running a hard-to-reverse command.

In production over seven days, the system handled more than 30 million tool calls. It settled 65.5 percent of calls without an LLM, flagged 1.43 percent for review, and kept average inference cost at roughly $0.0014 per call. Nearly 99 percent of actions in Google’s live internal workflows passed without interruption.

## Measured results

DeepMind published early numbers from internal and third-party tests:

- Against an adversarial agent using an external open-source attack framework, attacks succeeded four times less often than with a purely AI-based monitor.
- In Gray Swan AI evaluations on an agent using Gemini 3.8 Flash, pairing the oversight agent with existing safeguards cut successful prompt injection attacks by nearly 3	imes compared with those safeguards alone. (The paper reports 2.2× versus pre-existing defenses and 2.9× versus no runtime defense; the blog highlights the higher figure.)
- In automated red-teaming tests where groups of AI agents collaborated to craft indirect prompt injections, successful attacks were cut in half.
- Offline replays of benign coding work showed 98.8 percent of tool calls approved with no drop in coding utility.

These figures come from Google’s evaluations. Independent analysis of the accompanying paper notes the exact Gray Swan ratios. No single layer stops every attack; the oversight agent is one component of a broader defense-in-depth stack that also includes model-level safeguards, sandboxing, and identity controls.

## Practical steps for developers

You cannot yet drop the exact DeepMind oversight agent into your own codebase, but the design principles transfer directly. When you build agents with tools such as the Agent Development Kit (ADK), Gemini, or similar frameworks, apply the same hybrid pattern.

1. **Separate data from instructions.** Treat content from the web, email, or documents as untrusted data. Never let the model treat it as system-level commands. Use structured tool outputs and explicit schemas.
2. **Least privilege and allow-lists.** Scope every tool to the minimum permissions required for the current task. Prefer explicit allow-lists for domains, file paths, and command patterns over broad deny-lists.
3. **Human approval for high-stakes actions.** Pause for confirmation before sending data to an unfamiliar site, deleting files, or running shell commands that are hard to reverse. This matches the “ask” outcome in DeepMind’s design.
4. **Track provenance.** Keep a simple session log of which files or data originated from untrusted sources. Refuse later actions that would mix that data with sensitive outputs.
5. **Combine deterministic checks with selective AI.** Write fast code rules for clear cases (malicious package names, dangerous command patterns). Call a second model only for ambiguous judgments. This reduces both latency and the chance that the monitor itself is injected.
6. **Sandbox and isolate.** Run tool execution in restricted environments. Google’s Agent Compute Engine and similar micro-VM approaches limit blast radius if an injection succeeds.

For Gemini-based agents on mobile, review the connected-apps and Live settings carefully. See our earlier guide on [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/) for how those sessions handle multi-step work and permissions.

![Developer reviewing code on dual monitors in a secure environment](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## Tips that reduce real risk

- Test with known indirect prompt-injection samples before shipping. Public benchmarks such as Gray Swan’s IPI arena give concrete attack strings.
- Log every tool call and the oversight decision (allow/ask/deny). Review the 1–2 percent of flagged actions regularly.
- Rotate credentials and keep secret values out of the agent’s context. Use a broker or secret manager so the model never sees raw tokens.
- Start with a small tool surface. Add capabilities only after the corresponding checks are in place.
- Monitor for unexpected file writes or outbound network calls even when the model claims the task is complete.

DeepMind notes that strengthening these defenses remains active research. The current system is rolling out gradually; availability in Antigravity Auto mode and the Gemini app may expand over time.

## Watch a technical deep-dive

Google for Developers published a workshop that walks through OWASP LLM risks, input/output filtering, and practical controls for agents.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/jZXvqEqJT7o"
    title="How to secure your AI Agents: A Technical Deep-dive"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Google’s security oversight agent shows that hybrid, execution-time checks can cut successful prompt-injection attacks while letting nearly all ordinary work continue. Developers can adopt the same pattern today: deterministic rules for the common cases, selective AI for the hard ones, least privilege, provenance tracking, and human approval for irreversible steps.

As more products ship autonomous agents, these controls become table stakes. Start by auditing the tools your agent can call and adding an allow/ask/deny gate before each one. The white paper linked below contains the full architecture and benchmark details.

## Sources

- [Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) — Google DeepMind, 21 December 2026
- [DeepMind brings real-time security to AI agents](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/) — Google, 22 December 2026
- Technical white paper (linked from the DeepMind post)
- [How to secure your AI Agents: A Technical Deep-dive](https://www.youtube.com/watch?v=jZXvqEqJT7o) — Google for Developers, YouTube
