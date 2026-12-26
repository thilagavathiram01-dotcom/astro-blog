---
title: "How to Use Gemini Helium Parallel Subagents in Antigravity"
description: "Step-by-step guide to running Gemini Helium parallel subagents and swarms in Google Antigravity for faster, more efficient coding workflows."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

Google Antigravity now includes Gemini Helium as a fast, efficient model for high-volume coding and parallel subagent work. Helium matches stronger models on many tasks while using fewer tokens and finishing turns faster. This makes it practical for splitting large jobs across concurrent workers instead of waiting on a single heavy model.

Helium is available in the Antigravity app, CLI, and IDE extensions. At its default thinking level it matches Hydrogen’s top intelligence score while producing over 40% fewer output tokens. In internal coding tests it also lowers estimated costs by 20–30% at medium thinking and reduces cancelled or reverted edits by 40%.


![Server racks in a data center representing parallel AI agent workloads](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)


## Why parallel subagents matter

A single agent can stall on long research or multi-file changes. Subagents let the parent agent hand off isolated tasks—codebase search, test runs, or scoped edits—to concurrent sessions. Each subagent starts with a clean context window so the main conversation stays focused.

Antigravity supports three workspace modes for subagents: inherit the parent workspace, create an isolated Git worktree (branch), or share directory storage. Built-in subagents include a research agent for file navigation and a browser agent for UI checks. You can also define custom subagents in Markdown files with YAML frontmatter.

On SWE-sweep, which measures repository-wide bug discovery and fixing, Helium reaches 18.9% at Extra High in the Antigravity CLI using parallel subagents, up from Hydrogen’s 13.5%. It also reduces repeat file reads by 54% in live internal coding tests.

## Set up Gemini Helium in Antigravity

1. Download or open Google Antigravity (app, CLI, or IDE extension) and sign in with a Google account.
2. Open a project or start a new conversation.
3. Select Gemini Helium from the model picker. In the CLI you can pass `--model gemini-helium --effort high`.
4. Choose a thinking level: Low for quick lookups, Medium for routine edits, High (default) or Extra High for harder analysis. Helium offers four levels in Antigravity.
5. Confirm the model is active by asking a simple question such as “Which model are you?”

Helium is rolling out to all users, including Gemini for business accounts. Free-tier limits still apply; paid plans unlock higher quotas and more concurrent sessions.


![Developer working on a laptop with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)


## Launch parallel workers with /swarm

For broad tasks that divide cleanly, use the /swarm command. Type `/swarm` followed by a description of the job. Antigravity spins up a coordinator, multiple Helium workers, and verifiers. Each worker gets its own Git worktree so they can edit different files at the same time without conflicts.

Example prompt:

```
/swarm Map every workflow in this repository, identify the three highest-priority bugs, and draft a cited handoff brief for each.
```

The coordinator splits the work, workers run in parallel, and results return on a shared message board. You can also invoke individual subagents with the `invoke_subagent` tool if you need finer control.

Orchestrator mode pairs a larger planner model (Neon or Carbon) with Helium as the executor. The planner designs the steps; Helium handles the implementation. If the executor hits friction, control returns to the planner.

## Create a custom subagent

Save a Markdown file in `.agents/agents/` (workspace) or `~/.gemini/config/agents/` (global). Example frontmatter for a code-auditor subagent:

```yaml
---
name: code-auditor
description: Security and static analysis subagent
subagent: true
model: helium
tools: [view_file, grep_search, run_command]
---

Review the assigned files for common security issues and untested edge cases. Flag anything you cannot verify.
```

Invoke it from the main agent when you want a second opinion on a change. Because the subagent does not inherit the full parent history, it stays focused and cheaper to run.

## Practical tips for better results

- Match thinking level to the task. Use Low or Medium for file searches and simple patches; reserve Extra High for failing tests or race conditions.
- Prefer isolated worktrees (`branch`) when multiple agents edit the same repository. This avoids merge conflicts.
- Ask Helium to flag unverified assumptions. Internal tests show it does this more often than earlier models, which reduces later reverts.
- Combine Helium workers with a larger model for planning. Neon can coordinate while Helium executes the parallel pieces.
- Watch token usage. Helium’s lower output token count helps, but long sessions and many concurrent agents still consume quota.

For more on agentic voice features, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).


![Abstract digital network representing interconnected AI agents](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)


<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Ri_Mdxh_KPM"
    title="Gemini Helium is FREE in Antigravity and QUITE GOOD! (Fully Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Limitations to keep in mind

Helium is strong on speed and efficiency, but it is not a replacement for the largest frontier models on the hardest long-horizon problems. Google’s own evaluations show it takes a misaligned action in fewer than 1 in 1,000 multi-step agent runs and cuts coding shortcuts to 1.2% of tasks (versus 3.2% for Hydrogen). Still, always review critical changes before merging.

Real-time security oversight is layered on top of model training. Agents run in sandboxed environments with permission boundaries, and additional monitors check actions before they execute. These safeguards reduce risk but do not eliminate the need for human review on sensitive code.

Quota and concurrent session limits vary by plan. Free users may see throttling when many subagents run at once.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google, December 18, 2026
- [Gemini Helium in Google Antigravity](https://antigravity.google/blog/gemini-helium-in-google-antigravity/) — Antigravity team, December 18, 2026
- [Subagents documentation](https://antigravity.google/docs/subagents) — Google Antigravity
- [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) — Melvin Johnson interview, December 22, 2026

Try Gemini Helium parallel subagents on your next multi-file task. Start with a small /swarm, measure the time saved, and adjust thinking levels as you go.
