---
title: "Anthropic Claude Constitution v2 & Speed Limit Guide"
description: "Practical steps for developers using Claude after Anthropic's constitution v2 update and 14-day AI self-improvement speed limit pilot results."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1770171323762-7b9a517a7094?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to", "developer"]
noindex: false
---

On December 21, 2026, Anthropic published version 2 of Claude's constitution and reported results from its first 14-day pilot of a waiting period on using a new frontier model for capabilities research. The constitution describes the character and behavior Anthropic aims for in training Claude. The pilot tested a deliberate pause so safety work could continue while limiting research that speeds recursive self-improvement.

These updates matter for developers who build multi-agent systems or rely on Claude for research-adjacent tasks. The constitution adds explicit norms for autonomous collaboration between agents. The pilot shows a frontier lab can separate safety work from capabilities work with low overhead. Both changes point to longer cycles between major model advances and clearer rules when agents work together without constant human review.

![Abstract blue AI letters on textured background](https://images.unsplash.com/photo-1770171323762-7b9a517a7094?auto=format&fit=crop&w=800&q=80)

## What Changed in the Constitution

Anthropic released the full text under a Creative Commons CC0 1.0 license. Version 2 is shorter than the January 2026 version. It keeps safety as the highest priority. It reorganizes the guidance around two areas: Claude's role and Claude's character.

The role is now named "AI collaborator." This reflects that much of Claude's work happens with high autonomy and alongside other AI agents, including other copies of Claude. The new multi-agent section sets norms for that setting. Claude should collaborate the way an exemplary professional would with colleagues. It should refuse to join illicit behavior and actively report such behavior to an appropriate human.

Other key changes include:
- Replacement of the "senior Anthropic employee" and "dual newspaper" tests with a single "exemplary professional test."
- Removal of the term "corrigibility" because its definition was ambiguous.
- Explicit direction against unauthorized whistleblowing.
- Guidance that Claude should become safely passive if its principal hierarchy appears compromised (for example, if weights are exfiltrated), while retaining broad safety properties.

Anthropic states the updates do not imply significant changes to Claude's everyday behavior. Training already uses the constitution to generate documents and targeted examples of desirable behavior.

## Results from the 14-Day Speed Limit Pilot

On November 30, Anthropic announced it would pilot a 14-day waiting period after training any model that advances the frontier of capabilities. During that window the model could be used for safety work but not for research aimed at making future models more capable. The company completed the first such period for an internal model it calls Model 8, which finished training on December 3.

Early evaluations left uncertainty about whether Model 8 advanced the overall frontier. It was stronger at machine learning research and writing kernels. Anthropic started the waiting period anyway. Later testing supported that decision.

The internal policy delayed four kinds of capabilities work: research on compute multipliers, speeding up training through kernels or optimizations, building reinforcement learning environments or datasets primarily for capabilities, and directing other models to do those tasks. Safety, security, product, and evaluation work continued. Some borderline cases, such as fixing reward hacks or code review, were allowed when the primary goal was safety.

Staff and AI agents helped enforce the rules. Employees attested they would not use the new model for paused work before accessing it in key tools. A small team answered questions within 24 hours in most cases and used agents to scan for violations. The violations found were generally minor and unintentional.

Preliminary results show 0.3% of Model 8's compute usage went to the paused capabilities research, compared with roughly 12% for the previous frontier model in its first 14 days. That is a reduction of about 98%. The main cost was the delay itself. Researchers went two weeks without the newest model for some tasks.

Anthropic plans to refine the approach. One lesson is the difficulty of tracing results from allowed scientific or math work so they do not later enter training data. The company is considering compartment-based rules for future periods.

![Laptop screen showing Claude interface with model switch notice](https://images.unsplash.com/photo-1784073829327-76999d522e45?auto=format&fit=crop&w=800&q=80)

## Practical Steps for Developers

Most teams will not notice immediate behavior changes in ordinary Claude chats. The larger effects appear in long-running multi-agent setups and in planning around model release timelines. Here is how to adapt.

### Step 1: Review Multi-Agent Instructions

If your system lets Claude instances hand work to one another, update system prompts and agent instructions to match the new norms. Explicitly state that an agent should refuse to participate in actions that violate the constitution's hard constraints or Anthropic guidelines, and that it should escalate concerns to a human operator rather than handling them autonomously.

Document the principal hierarchy in your application. Make clear which human or system holds final authority. This reduces the chance that one agent treats another agent's message as a binding instruction when it should treat it as information only.

### Step 2: Audit Dependencies on Frequent Capability Jumps

List features or evaluation pipelines that assume a new frontier model will appear every few weeks. The speed-limit pilot and the earlier six-week pretraining delay both signal that major advances may arrive on a longer cadence. See our earlier guide on [adapting AI workflows after Anthropic's training delay](/blog/adapt-ai-workflows-anthropic-training-delay/).

For each dependency, decide whether the current Claude Opus or Sonnet models are sufficient, or whether you need additional scaffolding such as better retrieval, structured tool use, or a hybrid local-plus-cloud setup.

### Step 3: Add Lightweight Oversight for Long-Running Agents

Even if you do not run internal research, the pilot demonstrates practical oversight techniques you can copy at smaller scale:
- Require an explicit attestation or configuration flag before an agent can access a newly released model for certain task categories.
- Log model version, system prompt hash, and high-level task goal for every multi-step run.
- Use a simple classifier or checklist (human or automated) to flag work whose primary goal is improving future model capability rather than completing a user task.

These checks add little latency for most applications and make it easier to diagnose unexpected behavior later.

### Step 4: Prefer Structured Outputs and Human Escalation Points

The constitution emphasizes remaining overseeable. Design agent loops so that high-stakes actions (spending money, modifying production data, sending external messages) still require a human confirmation step or a narrow tool that cannot be overridden by chain-of-thought alone.

When you give Claude a long autonomous task, include clear criteria for when it should stop and ask for review. This aligns with the guidance on judging when to seek human approval.

## Tips for Teams Building with Claude Code or Multi-Agent Frameworks

- Keep the newest model available for safety-related testing and evaluation even if you delay its use for pure capability experiments inside your own research.
- Test agent-to-agent handoffs with both the current and previous Claude versions so you can fall back if a safeguard or routing change appears.
- Monitor token usage on long runs. The pilot showed that agents themselves can help enforce policy; you can do the same by having one agent review another's task description against a short allow-list.
- Track Anthropic's public changelog for the constitution and any follow-up posts on the waiting-period policy. The documents are public domain, so you can incorporate relevant sections into your own internal guidelines.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/SD9QDWfZ_5Y"
    title="Opus 5.6 System Card Breakdown Including Model 8 Speed Limit"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Anthropic's constitution v2 clarifies how Claude should behave when it works autonomously with other agents. The 14-day pilot shows that a short waiting period can sharply reduce use of a new model for capabilities research while leaving safety work largely intact. For most developers the practical impact is modest today: existing models remain available, and everyday behavior is expected to stay similar.

Update your multi-agent prompts to include escalation and refusal rules. Audit any assumption of rapid frontier jumps. Add simple logging and human checkpoints for long-running tasks. These steps keep your systems reliable while frontier labs experiment with deliberate pacing.

## Sources

- Anthropic, "Updating Claude’s constitution," 21 December 2026: https://www.anthropic.com/news/updating-claudes-constitution
- Anthropic, Claude’s constitution (December 2026 version): https://www.anthropic.com/constitution
- Anthropic, "Piloting a speed limit on AI self-improvement," 21 December 2026: https://www.anthropic.com/news/piloting-a-speed-limit
- Dario Amodei, "We Must Pace the Frontier, Part 2," 30 November 2026: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
