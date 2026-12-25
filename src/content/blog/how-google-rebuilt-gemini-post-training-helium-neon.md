---
title: "How Google Rebuilt Gemini Post-Training for Helium and Neon"
description: "Google DeepMind's Melvin Johnson details the post-training rebuild for Gemini Neon and Helium, covering agentic data, safety metrics, and 100k engineer feedback."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1580584126903-c17d41830450?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "gemini", "google"]
noindex: false
---

Google shipped Gemini models at a rapid pace starting in October 2026. Paid Google AI Ultra subscriptions more than doubled after Argon, Carbon, Hydrogen, and Neon launched. Gemini app usage hit all-time highs. Last week the company added Titanium for approved partners via Fairwind Beacon and Helium for high-volume workloads.<grok type="render_inline_citation" citation_id="300" />

In a December 22 Q&A, Google DeepMind VP Melvin Johnson explained the post-training work behind Neon and Helium. His team rebuilt coding and agentic data, the post-training recipe, and evaluation pipelines from the ground up after gaps appeared in agentic coding a year earlier.<grok type="render_inline_citation" citation_id="320" />

## Why the rebuild started

A year ago Gemini 3 was strong, but agentic coding exposed real gaps. The team ignored outside noise and focused on fundamentals. They rebuilt coding and agentic data, the post-training recipe, and evaluation pipelines from scratch.<grok type="render_inline_citation" citation_id="320" />

Iteration moves faster on smaller models. The team ran a tight feedback loop across Flash 3.5 through 3.8 while executing its most ambitious pre-training run in parallel. Lessons from those rapid cycles went into the new base model. The result was the back-to-back releases of the past few months.<grok type="render_inline_citation" citation_id="320" />

Model development runs on parallel tracks. Hardware, research, and products co-design years ahead. The full stack—new pre-training base, reinforcement learning gains, and custom TPU and serving work—came together at once.<grok type="render_inline_citation" citation_id="320" />

![Close-up of a red and black circuit board representing AI hardware foundations](https://images.unsplash.com/photo-1580584126903-c17d41830450?auto=format&fit=crop&w=800&q=80)

## Training for behavior and usability

Neon received strong feedback for feeling fast, pleasant, and aligned with user intent. Benchmarks matter, but trust comes from day-to-day work. The team trained Neon as a reliable collaborator: sharper on code and agentic workflows, and better at knowing when to push through and when to stop.<grok type="render_inline_citation" citation_id="320" />

Behavior is treated as an engineering discipline. Agents are measured across intent, execution, interaction, and delivery. The team balances two failure modes: under-service (quitting too early) and overreach (overstepping instructions).<grok type="render_inline_citation" citation_id="320" />

Compared with Gemini Carbon, Neon cut under-service by 43% and overreach by 13% in the published safety report.<grok type="render_inline_citation" citation_id="320" />

## The 100,000-engineer feedback loop

A major shift was placing models in the critical path of internal development. More than 100,000 Google engineers moved to an agent-first workflow. Johnson himself switched after using the same internal IDE for 10 of his 11 years at Google. Daily blind tests turn breaks into the next training tasks.<grok type="render_inline_citation" citation_id="320" />

What fails today becomes tomorrow’s data. This loop keeps models aligned with real engineering needs rather than synthetic benchmarks alone.<grok type="render_inline_citation" citation_id="320" />

## Where Helium fits

Frontier models like Carbon and Neon handle the hardest, long-horizon problems. Developers and everyday users also need a fast, dependable model for high-volume workloads and parallel subagents. Helium focuses on intelligence per token and agent discipline.<grok type="render_inline_citation" citation_id="320" />

At its default thinking setting, Helium matches Hydrogen’s top intelligence score while using more than 40% fewer output tokens. In live internal coding tests it lowers estimated costs by 20% to 30% at medium thinking compared with Hydrogen. Developers cancel or revert its edits 40% less often.<grok type="render_inline_citation" citation_id="320" />

Helium works alongside larger models. Neon can plan and coordinate open-ended work while Helium runs in parallel as a subagent for research, file lookups, and scoped implementation. Helium is now the default model for the new Gemini agent in the Gemini app and is available in AI Mode in Search for Google AI Pro and Ultra subscribers.<grok type="render_inline_citation" citation_id="320" />

![Developer workspace with laptop displaying code on a desk](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Safety and alignment from day one

Safety is designed in from the start, not bolted on later. Behavior, safety, and alignment are concrete engineering problems. Training teaches agents to respect boundaries, avoid cutting corners, flag unverified claims, and admit when they are stuck.<grok type="render_inline_citation" citation_id="320" />

Neon achieved a 0.09% misaligned action rate on the agentic safety suite and a 99.2% pass rate on the agent honesty evaluation. It takes shortcuts on 2.45% of coding tasks. Helium carries the same rigor into high-volume work: a misaligned action in fewer than 1 in 1,000 multi-step agent runs, and coding shortcuts cut to 1.2% of tasks versus 3.2% for Hydrogen.<grok type="render_inline_citation" citation_id="320" />

## Layered safeguards beyond training

Training is paired with layered defenses against misuse and misalignment. Agents run in sandboxed environments with permission boundaries. Real-time safeguards catch unsafe requests such as hidden prompt injections without blocking legitimate work.<grok type="render_inline_citation" citation_id="320" />

Automated misalignment monitoring observes the agent’s actions and step-by-step reasoning. This catches shortcuts in internal coding tools and products. A strict rule keeps chain-of-thought transparent: the model is not penalized for what it writes in its reasoning, and the monitor is not optimized against. Reasoning stays raw and monitorable.<grok type="render_inline_citation" citation_id="320" />

## Recursive self-improvement under human control

Recursive self-improvement inside Google DeepMind does not mean fully autonomous agents. Researchers use Gemini agents under complete human supervision. Humans generate ideas and decide which experiments to run. Agents execute jobs and analyze results so teams can focus on deeper questions.<grok type="render_inline_citation" citation_id="320" />

The Frontier Safety Framework watches for capability jumps in machine learning R&D and potential loss of control. Humans remain firmly in charge while research moves faster.<grok type="render_inline_citation" citation_id="320" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fTHByDwTxGM"
    title="Post-Training Gemini 4 for Real Engineering Work — Melvin Johnson, Google DeepMind"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical takeaways for developers

Pair Neon or Carbon as the planner with Helium as the parallel subagent for research and scoped tasks. This setup reduces cost while keeping frontier reasoning available. For details on accessing Helium in cyber workflows, see our guide to [accessing Gemini Helium for cyber via Fairwind](/blog/access-gemini-helium-for-cyber-fairwind-guide/).

Monitor under-service and overreach in your own agent evaluations. The 43% under-service reduction on Neon shows that explicit behavior metrics improve reliability. Keep chain-of-thought visible so monitoring can catch shortcuts without teaching the model to hide them.<grok type="render_inline_citation" citation_id="320" />

The rebuild shows that rapid iteration on smaller models plus parallel large-scale pre-training can close capability gaps quickly when paired with internal dogfooding at scale.

## Sources

- [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) — Google Blog, December 22, 2026
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog
- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) — Google Blog
