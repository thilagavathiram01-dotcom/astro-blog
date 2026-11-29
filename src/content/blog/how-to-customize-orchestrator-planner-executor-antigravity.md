---
title: "How to Customize Orchestrator Planner and Executor in Google Antigravity"
description: "Step-by-step guide to customizing Orchestrator Settings in Google Antigravity. Pair planner and executor models like Gemini 4 Neon with Hydrogen for better quota use."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google Antigravity now lets you choose exactly which model plans a coding task and which one carries it out. On 28 November 2026 the team opened Orchestrator Settings so paid Google AI Pro and Ultra users can pair a planner model with an executor model and set each thinking level independently.

This replaces the earlier fixed pairings. You no longer have to accept the system default of Neon planning and Hydrogen executing if a different mix fits the job better. The change is available in the Antigravity App under Settings > Models > Orchestrator Settings.

![Developer at a multi-monitor desk coding](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## What Orchestrator Actually Does

Orchestrator is not a router that looks at your first prompt and sends the whole job to one model. Every message starts with a read-only planning phase. The planner explores the codebase, resolves ambiguities, and writes a concrete plan that includes the conditions for re-planning. If the message is only a question or review, the planner answers it directly.

Once the plan is ready, the executor takes over. It searches, edits files, writes code, runs builds and tests, and checks results against the plan. If the executor hits friction—such as a verification step that fails twice or an unexpected interface—it hands control back to the planner. The planner inspects the state, repairs the plan, and hands execution back. On longer tasks the executor also reports progress so the planner can review and continue or update the plan.

These hand-offs happen inside a single conversation. You stay with one agent. For parallel work or agents that check each other, Antigravity still offers Swarm, subagents, Boost, and Teamwork.

## Available Models and Plans

Custom pairing is available on Google AI Pro (paid plans, or trials on eligible premium devices) and Google AI Ultra. Free and Google AI Plus accounts cannot use Orchestrator. Gemini Enterprise accounts see Orchestrator, but it is locked to Gemini 4 Carbon (High) as planner and Gemini 4 Hydrogen (High) as executor. No custom selection is offered there.

Planner (Orchestrator Model) options:
- Gemini 4 Neon (default)
- Gemini 4 Carbon
- Gemini 4 Argon
- Claude Opus 5.5 (Google AI Pro paid non-trial and Ultra only)

Executor Model options:
- Gemini 4 Hydrogen (default)
- Claude Sonnet 5.5 (same plan restrictions)

Thinking levels for most adjustable Gemini models are Low, Medium (default), and High. Neon and Hydrogen add a fourth level labeled Extra (xhigh in the CLI). Higher levels increase reasoning depth and token use. Claude models on the planner and executor sides follow their own thinking options when available.

In the Antigravity CLI the experience is narrower. `/model` shows a single Orchestrator row with a Planner selector (Neon, Carbon, or Argon) always paired with Gemini 4 Hydrogen. Effort is fixed and cannot be changed with `/effort`.

## How to Set the Defaults

1. Open the Antigravity App and sign in with a Google AI Pro or Ultra account.
2. Go to Settings > Models.
3. Find the Orchestrator Settings section.
4. Choose the Orchestrator Model (planner) and its thinking level.
5. Choose the Executor Model and its thinking level.
6. The new defaults apply to all new local Orchestrator conversations.

You can also override the planner for a single conversation without touching the global setting. Open the model selector under the prompt box, hover over Orchestrator, and pick a different planner model and thinking level for that conversation only. The executor stays on the default you set in Orchestrator Settings.

![Close-up of a mechanical keyboard on a coding desk](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Choosing a Useful Pairing

Start with the documented default: Gemini 4 Neon as planner and Gemini 4 Hydrogen as executor. Google tuned that combination, and it is the one most posts recommend for everyday feature work, bug fixes, and multi-file debugging.

Use a stronger planner when the task is vague or the codebase is unfamiliar. Carbon or Argon as planner spends more tokens on exploration and design decisions, then hands a clearer plan to Hydrogen. Claude Opus 5.5 as planner can be useful if you already prefer its style on architecture questions, provided your plan allows it.

For the executor, Hydrogen remains the practical choice for most people. It is fast and cheaper, which keeps overall quota lower while the planner handles the hard reasoning. Switch the executor to Claude Sonnet 5.5 only when you want its particular strengths on a specific coding style or when you are already testing mixed-vendor setups.

Thinking level is the second dial. High on the planner and Medium on the executor is a common starting point for balanced quality and speed. Raise the planner to Extra only on the hardest design problems. Drop both to Medium or Low when you are iterating quickly on small, well-understood changes and want to stretch the quota further.

## Practical Tips

- Change the pairing only when you have a reason. The default exists because it works for most day-to-day coding.
- Test a representative task after you change settings. Watch completion time, output quality, and quota use side by side with the previous pairing.
- Per-conversation planner overrides are useful for one-off hard problems. Leave the global default alone so ordinary work stays efficient.
- Enterprise users cannot customize. If you need different models, run the planner and executor as separate standalone models instead of Orchestrator.
- CLI users are limited to planner choice with Hydrogen as the fixed executor. For full control of both roles and thinking levels, use the App.

If you are still learning the basic Orchestrator flow, see our earlier guide on [using Orchestrator with Gemini 4 Hydrogen](/blog/how-to-use-orchestrator-google-antigravity-gemini-4-hydrogen/).

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KUtFranDRaw"
    title="Learn 90% of the NEW Google Antigravity in 20 Minutes (2026 Update)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Choose a model](https://antigravity.google/docs/models/) — Google Antigravity Docs (Orchestrator section, updated November 2026)
- Google Antigravity X post announcing custom Orchestrator Settings, 28 November 2026
- [Enterprise](https://antigravity.google/docs/enterprise/) — Google Antigravity Docs (fixed Carbon + Hydrogen pairing)
- App changelog notes on default thinking effort changes (v2.35.0)
