---
title: "DeepMind MultiVerse Benchmark: Why AI Agents Fail 30% of Tasks"
description: "Google DeepMind’s MultiVerse benchmark shows top AI agents succeed on only 70% of everyday multi-app tasks. Learn what this means for real-world agent use."
pubDate: 2026-12-26T21:00:00
heroImage: "https://images.unsplash.com/photo-1485827404703-89b55fcc595e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "ai-tools", "tutorials"]
noindex: false
---

Google DeepMind’s new MultiVerse benchmark puts AI agents in a realistic sandbox with 35 simulated services and 809 tools. The strongest model-harness pair reaches only a 70.0% mean success rate. Agents often skip asking for missing details, which is a practical warning for anyone relying on them for multi-step work.

This guide explains the results, why agents fall short, and concrete steps to use them more safely today.

## What MultiVerse Actually Tests

MultiVerse evaluates agents on cross-service delegation tasks inside a self-contained sandbox. It simulates real services such as Gmail, Slack, WhatsApp, Instagram, Spotify, Stripe and others. Each task starts from the same state so runs are reproducible. There are 396 public validation tasks and 400 hidden test tasks held by MLCommons to prevent leakage.

The benchmark uses four settings:

- Single-turn execution (ST): one request, tools only.
- Instruction-following (IF): same plus behavioral constraints the agent must obey.
- Multi-turn clarification (MT): the agent must notice missing user-held information and ask a simulator.
- Multi-turn with instructions (MTIF): both clarification and steering.

Success is scored by checking final service states plus complementary LLM judges. Human audits confirmed high agreement with the judges (92–100% on reviewed cases) and strong simulator fidelity.

![Multiple computer screens showing dashboards and tools](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Key Results from the Paper

Researchers tested nine proprietary and three open-weight models under a bare harness (simple loop) and four end-user harnesses (Hermes, OpenCode, OpenHands, OpenClaw). Each combination ran three times.

GPT-6 Astra paired with OpenHands achieved the highest mean success rate of 70.0%. The strongest open-weight result was 52.4% (Kimi K3 with OpenClaw). On average, end-user harnesses scored almost the same as the bare harness, yet individual model-harness combinations varied by more than 10 points in either direction.

In multi-turn settings, 29.5% of attempts ended without the agent consulting the user for information needed to finish the task. In instruction-bearing settings, 30.6% of failed attempts still met the outcome requirements but violated the behavioral rules.

These numbers come directly from the arXiv paper “MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses” (submitted 27 November 2026).

## Why Agents Miss Everyday Tasks

The biggest gap is not raw tool calling. Agents frequently assume details instead of asking. A classic example in the paper is rescheduling a dinner: the preferred time lives only with the user, yet many agents pick a recurring calendar slot and proceed.

Instruction following also breaks down. Constraints on tool order, response format, or clarification style are violated even when the final service state looks correct. Harnesses change behavior too—system prompts, context management, and retry logic can help one model and hurt another.

Because the sandbox isolates infrastructure errors, the measured failures are mostly agent decisions, not API timeouts or verifier bugs.

## Practical Steps to Use Agents More Safely

You do not need to wait for perfect models. Apply these steps now when you delegate multi-app work.

1. Start with narrow, fully specified requests. Include every preference, format rule, and confirmation point in the first message.
2. Require explicit clarification. Add a standing instruction: “If any required detail is missing from the tools or context, ask me before acting.”
3. Prefer harnesses or apps that surface intermediate steps. Review the planned tool calls before execution when the interface allows it.
4. Test critical flows yourself first. Run the same request in a low-stakes sandbox or with dummy data and check whether the agent asks for the information it should.
5. Split long chains. Break multi-service tasks into smaller stages with human approval between them. This reduces the chance of compounding assumptions.
6. Log and review outcomes. After the agent finishes, inspect the actual service states (email sent, calendar updated, message posted) rather than trusting the summary.

These steps directly address the 29.5% clarification gap and the instruction-violation rate reported in MultiVerse.

![Developer reviewing code and agent outputs on a laptop](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Tips for Developers Building Agents

- Expose clear tools that surface missing-information errors early.
- Separate outcome checks from behavioral checks, exactly as MultiVerse does.
- Evaluate the same tasks across multiple harnesses; no single harness is consistently best.
- Use a reticent user simulator during testing so the agent must actively elicit details.
- Keep a hidden test set for final scoring to avoid overfitting.

For browser-based computer-use agents, see our earlier guide on the [Agents API for computer-use browser tasks](/blog/agents-api-computer-use-browser-tasks/).

## Watch a Real Agent Workflow

The video below shows a full workday spent almost entirely inside the Gemini agent, handling email, calendar, docs and more. Notice where the agent pauses for confirmation versus where it proceeds.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_1PG1s-ZGVM"
    title="We spent an entire workday without leaving the Gemini agent"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

MultiVerse is a clear reality check. Even the best current agents complete only about seven out of ten everyday multi-service tasks, and nearly one-third of multi-turn attempts skip asking for information only the user holds. The gap is solvable with better prompting, staged approvals, and evaluation practices that match the benchmark’s design.

Use the steps above on your next delegation. Measure whether the agent asks when it should, then tighten the instructions. Reliable agents are built by closing exactly these gaps, not by waiting for the next model release.

## Sources

- Yang et al., “MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses,” arXiv:2611.37957, 27 November 2026. https://arxiv.org/abs/2611.37957
- MultiVerse project page and data: https://multiverse-benchmark.com/
- Coverage summaries from The Decoder and AI Weekly, December 2025–2026.
