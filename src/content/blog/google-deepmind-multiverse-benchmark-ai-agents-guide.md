---
title: "Google DeepMind MultiVerse: AI Agents Fail 30% of Tasks"
description: "Google DeepMind MultiVerse tests AI agents across 35 services and 809 tools. Top models succeed 70% of the time but fail to ask users for missing info."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "ai-tools", "google", "tutorials"]
noindex: false
---

AI agents promise to handle everyday work across email, chat, and calendars. Google DeepMind's MultiVerse benchmark shows the gap between that promise and current performance.

The strongest model-harness pair reaches a 70% mean success rate. Open-weight models lag further. In multi-turn tasks, agents skip asking for needed information nearly 30% of the time.

## What MultiVerse Measures

MultiVerse evaluates agents on cross-service task delegation. It simulates 35 real-world services such as Gmail, Slack, WhatsApp, Instagram, and Spotify. The sandbox exposes 809 tools drawn from their documentation.

Tasks run in a self-contained environment with identical starting states. There are 396 public validation tasks and 400 hidden test tasks. Four settings cover single-turn execution, instruction following, multi-turn clarification, and combinations of both.

A user simulator holds information the agent must request. Behavioral instructions test whether agents follow constraints on tool order, response format, and assumptions.

![AI robots working on laptops representing agent evaluation](https://images.unsplash.com/photo-1684369175809-f9642140a1bd?auto=format&fit=crop&w=800&q=80)

## Key Results from the Paper

Researchers tested nine proprietary and three open-weight models under a bare harness and four end-user harnesses: Hermes, OpenCode, OpenHands, and OpenClaw. Each model-harness pair ran three times.

GPT-6 Astra paired with OpenHands achieved the highest mean success rate of 70.0%. The strongest open-weight result was Kimi K3 with OpenClaw at 52.4%. No single harness performed best across all models.

In multi-turn settings, 29.5% of attempts ended without the agent consulting the user for required information. Of those, only a small fraction succeeded. Instruction-following failures also appeared even when the final service state was correct.

The paper notes that end-user harnesses scored nearly the same as the bare harness on average, but individual model-harness-setting combinations showed gains or losses of more than 10 points.

## Why Agents Skip Questions

Many failures come from judgement rather than tool knowledge. An agent receives a request to reschedule dinner. The preferred time exists only with the user, not in any connected service. Instead of asking, the agent assumes a default from a recurring event and fails the task.

This pattern matters for production use. Agents that act inside email or messaging apps can send incorrect messages or miss constraints when they do not clarify.

The benchmark separates agent failures from infrastructure errors, harness issues, and verifier noise. User simulator accuracy was checked against human review. Verifier decisions agreed with humans in most audited cases.

![Network connections symbolizing multi-service tool use](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

## How to Use MultiVerse

The validation tasks and code are public. You can load the dataset from Hugging Face and run agents against the simulated services.

1. Review the arXiv paper (2611.37957) for design details and full results.
2. Download the validation split from the Hugging Face dataset.
3. Set up the sandbox environment described in the repository.
4. Choose a harness and model. Compare bare versus end-user setups.
5. Score outcomes with the provided verifiers on final service states.

Hidden test evaluation runs through MLCommons to reduce contamination risk. A model-submission leaderboard is planned.

For developers building agents, MultiVerse highlights the need for reliable clarification behavior and harness-aware testing. Results vary by model and scaffolding, so evaluate your specific combination.

If you work with on-device or Android agents, see our guide on [building on-device agents with ML Kit](/blog/build-on-device-agents-ml-kit-agentic-api/).

## Tips for Better Agent Performance

- Prompt agents to identify missing information before acting.
- Test under the same harness you plan to ship.
- Separate outcome success from instruction adherence.
- Use multi-turn scenarios in your own evaluations.
- Monitor for assumption errors on incomplete requests.

Current models handle many tool sequences but still fail on user interaction and constraint following at scale.

## Conclusion

MultiVerse provides a realistic view of agent reliability on everyday tasks. Top systems succeed about 70% of the time. The remaining failures often stem from not asking clarifying questions.

Teams shipping agents can use the public validation set to measure progress on clarification and cross-service work. The benchmark isolates agent behavior from infrastructure noise, making comparisons clearer.

As models and harnesses improve, repeated runs on MultiVerse will show whether those gains hold on multi-service, multi-turn work.

## Sources

- MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses. arXiv:2611.37957. November 2026.
- Hugging Face dataset: google/MultiVerse
- Coverage from The Decoder, Arageek, and Tech AI Magazine, 25 December 2026.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_iVIugwpiUI"
    title="How to Evaluate AI Agents: Benchmark Design | Stanford CS329Z Lecture 12"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
